---
title: "AWS us-east-1, October 2025: How an Empty DNS Record Took Down a Region"
draft: true
summary: "A race between two DNS automation workers left DynamoDB's regional endpoint with no IP addresses. Then EC2, load balancers and half of AWS followed."
tags: ["distributed-systems", "outages", "aws", "dns", "race-conditions"]
categories: ["Outage Teardowns"]
---

On the night of October 19, 2025, `dynamodb.us-east-1.amazonaws.com` stopped resolving. DynamoDB itself was healthy. Its DNS record was empty. The record was fixed in under three hours, but the region took about fourteen and a half hours to fully recover, because a lot of AWS depends on DynamoDB, and the systems that recovered first then overloaded the ones behind them.

This post walks through the mechanism, using [AWS's post-event summary](https://aws.amazon.com/message/101925/). All times are Pacific.

## Impact

AWS's summary describes three distinct windows of impact:

| Window | What customers saw |
|--------|--------------------|
| 11:48 PM – 2:40 AM | DynamoDB API errors in us-east-1: the endpoint didn't resolve |
| 2:25 AM – 10:36 AM | EC2 instance launches failing, then new instances without network connectivity until 1:50 PM |
| 5:30 AM – 2:09 PM | Network Load Balancer connection errors |

On top of that: Lambda, ECS/EKS/Fargate, STS, IAM console sign-in, Amazon Connect, Redshift and AWS Support all had errors. One Redshift bug meant IAM-user queries failed in *every* region, because it called an IAM API in us-east-1.

## Timeline

| Time (PDT) | What happened |
|------------|---------------|
| Oct 19, 11:48 PM | DynamoDB's regional DNS record is emptied. Resolution fails. |
| Oct 20, 12:38 AM | Engineers identify DynamoDB's DNS state as the source. |
| 1:15 AM | Temporary mitigations let internal tooling reach DynamoDB again. |
| 2:25 AM | DNS records fully restored. |
| 2:25 AM | EC2's lease manager (DWFM) starts re-establishing leases and collapses under the backlog. Launches fail with "insufficient capacity". |
| 2:40 AM | Client DNS caches expire. DynamoDB recovered. |
| 4:14 AM | Throttling plus selective restarts of DWFM hosts. |
| 5:28 AM | DWFM has leases with all hosts. Network config propagation backlog begins. |
| 6:52 AM | Monitoring flags NLB health check failures. |
| 9:36 AM | Automatic AZ DNS failover for NLB disabled. NLB stabilises. |
| 10:36 AM | Network propagation back to normal. |
| 1:50 PM | All EC2 APIs and launches normal. |
| 2:09 PM | NLB automatic failover re-enabled. |
| 2:20 PM | Event over. |

## Root cause

DynamoDB manages its DNS with two pieces of automation:

- **DNS Planner** watches the health and capacity of the load balancers and periodically produces a *plan*: which load balancers each endpoint should point at, and with what weights. Each plan is a new *generation*.
- **DNS Enactor** applies plans to Route 53. There are three Enactors, one per Availability Zone, running independently for redundancy. Each applies a plan endpoint by endpoint, using Route 53 transactions so an endpoint never sees a half-applied plan.

An Enactor checks *once, when it starts*, that its plan is newer than the one already applied. After applying a plan, an Enactor also runs a *cleanup* that deletes plans many generations older than the one it just applied.

Here's the race:

```text
Planner:     gen N ......... gen N+1 ... gen N+2 ... ... gen N+k
Enactor A:   picks gen N, checks "newer than current?" -> yes
             ...unusually slow, retrying blocked endpoints...
Enactor B:                                     picks gen N+k, applies to all endpoints
                                               runs cleanup: deletes plans << N+k
Enactor A:   finally reaches the regional endpoint, applies gen N   <-- stale check, overwrites N+k
Enactor B:   cleanup deletes gen N (it's far older than N+k)        <-- but gen N is now the ACTIVE plan
Result:      regional endpoint record has no IP addresses
```

Two bugs combined:

1. **Time-of-check to time-of-use.** Enactor A's "is my plan newer?" check was true when it ran and false by the time A wrote. Nothing checked again at write time.
2. **Cleanup by age, not by liveness.** Cleanup decided what to delete by how old a plan was compared to the latest one *applied*, not by whether anything still pointed at it. It deleted the plan that was live.

Deleting the active plan left the system in an inconsistent state that stopped *every* Enactor from applying newer plans. The automation couldn't repair itself, so operators had to fix it by hand.

## Why the defenses didn't catch it

- **Redundancy made the race possible.** Three independent Enactors exist so one slow or failed Enactor doesn't block DNS updates. But that independence is exactly what let a slow one and a fast one interleave.
- **Transactions protected the wrong thing.** Route 53 transactions made each *write* atomic. The bug was across writes: a correct write of a stale plan.
- **Recovery paths are rarely exercised.** Once DynamoDB came back, EC2's DropletWorkflow Manager (DWFM) had to re-establish leases with every physical host at once. Lease attempts timed out, retries piled up, and DWFM went into what AWS called congestive collapse. There was no established recovery procedure for it, so engineers throttled incoming work and restarted DWFM hosts to drain the queues.
- **Health checks amplified the outage.** New instances came up before their network configuration had propagated, so NLB health checks against them failed. Healthy nodes flapped in and out of DNS. The flapping overloaded the health-check system, which slowed down, which triggered *automatic AZ failover*, which removed even more healthy capacity. The fix was to turn the automation off.

The pattern repeats at each layer: automation built for availability, acting on stale or wrong input, made things worse.

## The fix

During the incident: manual restoration of the DNS records, throttling and host restarts for DWFM, and disabling NLB's automatic failover.

What AWS said it is changing:

- **DynamoDB:** the DNS Planner and Enactor automation is disabled worldwide until the race is fixed and there are safeguards against applying an incorrect plan.
- **NLB:** a velocity control that caps how much capacity one load balancer can remove when health checks fail.
- **EC2:** a test suite that exercises DWFM's recovery workflow, and throttling that rate-limits incoming work based on queue size.

## What I'd take away

<!-- TODO(Yeshwanth): rewrite in your own words, with your own systems. Starting points: -->

1. **Check at write time.** A precondition checked at the start of a long operation is a guess by the time the operation finishes. Make the write itself conditional: "apply generation N only if the current generation is less than N" (compare-and-set), so a stale writer fails instead of winning.
2. **Garbage-collect by reference, not by age.** Never delete something that's still live. Ask "is anything using this?" rather than "is this old?"
3. **Rate-limit automation that removes capacity.** Any system that can take capacity away automatically needs a ceiling on how much and how fast. Past that, page a human.
4. **Test recovery, not just steady state.** Cold-start every dependency-holding system against a full backlog. If you've never seen it recover from zero, you don't know that it can.
5. **Know your hidden regional dependencies.** A "global" feature that calls a single-region API isn't global.

<!-- Optional: reproduce the Planner/Enactor race in a small simulation (two workers, a generation counter, an age-based cleanup) and show it fixed with a conditional write. -->

## Sources

- AWS: [Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/101925/)
