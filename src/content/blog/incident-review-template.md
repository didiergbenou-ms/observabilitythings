---
title: 'Incident review template that improves reliability'
description: 'A practical post-incident structure focused on learning and measurable follow-through.'
pubDate: 'Dec 19 2026'
heroImage: '../../assets/blog-placeholder-2.jpg'
---

A good incident review is not a blame document. It is an engineering learning system.

Here is the structure I use.

## 1) Timeline

Capture key moments with UTC timestamps:

- Detection
- Acknowledgment
- Mitigation start
- Recovery
- Communication updates

Make the timeline objective and short.

## 2) Customer impact

Document impact in plain terms:

- Who was affected
- What failed
- For how long
- Error rate and latency deltas

If impact is unclear, priorities become fuzzy.

## 3) Technical root causes

List direct and contributing causes:

- Trigger condition
- Missing guardrails
- Why observability did or did not help quickly

Avoid "human error" as a stopping point. Keep asking why the system allowed the mistake to propagate.

## 4) Corrective actions

Split actions into:

- Immediate fixes
- Preventive engineering work
- Detection and alerting improvements
- Runbook or communication updates

Each action needs an owner and due date.

## 5) Verification

Close the review only when actions are validated:

- New alert tested
- Dashboard updated
- Runbook exercised
- Regression test added

Without verification, action items become intent instead of reliability gains.
