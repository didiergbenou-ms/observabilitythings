---
title: 'Building alerts that people trust'
description: 'How to reduce noisy alerts and keep on-call attention for real incidents.'
pubDate: 'Dec 18 2026'
heroImage: '../../assets/blog-placeholder-4.jpg'
---

The fastest way to break an on-call rotation is low-quality alerting.

An alert is useful only when it is:

- **Actionable**
- **Timely**
- **Linked to customer or business impact**

## A simple quality checklist

Before creating an alert, verify:

1. What user impact this represents
2. The exact action the responder should take
3. A runbook link exists
4. The threshold is based on historical behavior
5. The alert has enough context in the payload

If one of these is missing, the alert probably creates noise.

## Separate paging from awareness

- **Paging alerts**: wake someone up; use strict criteria.
- **Awareness alerts**: visible in channels and dashboards, but no pager.

Mixing both into the same severity level creates fatigue.

## Use multi-window logic

A common pattern:

- A short window catches fast failures.
- A long window catches slow degradation.

This reduces false positives from spikes while still detecting meaningful issues early.

## Track alert health

For each alert rule, review monthly:

- Trigger count
- False positive ratio
- Mean time to acknowledge
- Mean time to mitigate

Delete or rework alerts that repeatedly page with no customer impact.
