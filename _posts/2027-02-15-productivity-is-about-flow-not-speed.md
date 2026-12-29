---
layout: post
title: "Productivity Is About Flow, Not Speed"
date: 2027-02-15
description: "Individual acceleration does not equal team throughput. Engineering leaders need to manage queues, work in progress, and system constraints."
tags: ["Leadership", "Product & Agile", "AI"]
---

The first productivity metric after adopting AI is usually a local one.

An engineer completes a task faster. An agent generates tests. A pull request appears in minutes. The screenshot looks good.

Then the team discovers that the work is waiting elsewhere.

Flow is about the time from useful work entering the system to useful work reaching the customer. It is different from individual speed.

## Speed has a unit; flow has a system

An engineer's typing speed can improve while the team's lead time gets worse. More work enters the system, review capacity stays fixed, and the queue grows. The model made the first step faster. The system became slower.

This is why work-in-progress limits matter. The [Kanban Guide for Scrum Teams](https://www.scrum.org/resources/kanban-guide-scrum-teams) describes flow metrics such as work item age and cycle time and emphasizes making work visible. The point is not to pretend all work is identical. It is to stop pretending that starting more work means finishing more.

Little's Law gives the basic relationship: average work in progress, average arrival rate, and average cycle time are connected. I am not going to turn every leadership conversation into a queueing equation, but the intuition is useful. If you add work faster than the system can finish it, waiting increases.

## Find the real constraint

Common constraints include:

- Review capacity concentrated in a few people.
- Tests that run slowly or fail unpredictably.
- Product questions that wait until implementation is nearly complete.
- Security review performed too late.
- Deployments that require a scarce person.
- Operational ownership that is unclear.

AI can make the first constraint worse. It gives people more work to start, and the existing bottleneck receives more material.

The leadership move is to look at the queue, not just the producer.

## Productivity is also quality

A team can finish more work and create more incidents, rework, or customer support. That is not productivity. The [DORA research](https://dora.dev/research/) treats delivery performance as a combination of throughput and stability, with capabilities such as fast feedback and limiting work in progress.

For a useful weekly view, I ask:

- Where is work waiting longest?
- How much work is in progress?
- Which work was stopped or restarted?
- How often did we return to completed work?
- Did the change make customers or operators better off?

These questions are not a substitute for outcomes. They are a way to understand whether the team is creating useful flow or simply generating activity.

## The leader's job is to remove waiting

Some fixes are organizational:

- Reduce review concentration.
- Keep work small enough to finish.
- Define an owner for every handoff.
- Automate a slow, unreliable check.
- Move security and operations questions earlier.
- Stop work that no longer has a clear outcome.

The temptation is to ask for more speed. The better question is: what is preventing the useful work from arriving at the customer?

AI can make individual steps faster. Leadership decides whether the system flows.
