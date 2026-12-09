---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
draft: true
summary: ""
tags: ["distributed-systems", "outages"]
categories: ["Outage Teardowns"]
---

<!-- One paragraph: what broke, for how long, who noticed. -->

## Impact

<!-- Services, regions, duration. Numbers from the postmortem only. -->

## Timeline

| Time | What happened |
|------|---------------|
|      |               |

## Root cause

<!-- The mechanism in your own words, with one diagram. -->

## Why the defenses didn't catch it

<!-- Rollouts, alerts, retries, failover: what should have stopped this, and why it didn't. -->

## The fix

<!-- What they did during the incident, and what they changed afterwards. -->

## What I'd take away

<!-- What you'd change in a system you build. This is the part only you can write. -->

## Sources

- Postmortem: <!-- link -->
