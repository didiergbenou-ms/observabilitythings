---
title: 'What observability is: the watch analogy'
description: 'Understanding observability by looking at a simple watch.'
pubDate: 'Dec 20 2026'
heroImage: '../../assets/blog-placeholder-1.jpg'
---

Observability is the ability to understand the internal state of a system by analyzing its outputs.

A watch is a good example.

When you look at a watch through its glass, you cannot see every internal gear directly. But you can still tell whether it is healthy:

- The hands are moving.
- The time is about right.

Those outputs are evidence that the inside mechanism is working.

If the hands stop moving, or if the watch drifts and shows the wrong time, you can infer that something is broken internally.

This is exactly how observability works in software systems.

## The three pillars

The concept of observability has three pillars:

- Metrics
- Traces
- Logs

## Starting with metrics in the watch analogy

Following our watch example, we can define a measure that helps us know whether the watch is working.

For instance, we can define a metric such as:

`second_hand_moves_per_second`

If it moves **one time per second**, that is a strong signal that the second hand is working correctly.

In the next articles, we can extend this same watch analogy to traces and logs.

## Traces in the watch analogy

Metrics tell us **how often** something happens (for example, one move per second), but traces tell us **how one specific movement happened over time**.

With a watch, a trace is like following a single tick from the power source, through the gears, to the second hand. If the hand pauses or jumps, the trace helps us see where the delay started.

In software, traces work the same way: they follow one request end-to-end to reveal where latency or failure appears.

## Logs in the watch analogy

Logs are the **event history** of the watch.

They capture important moments such as:

- Battery replaced
- Watch dropped
- Time adjusted
- Crown pulled out

Metrics show that behavior changed, traces show where it changed, and logs explain what happened around that moment.

In software systems, logs provide the detailed context needed to confirm root cause.
