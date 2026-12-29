---
layout: post
title: "Productivity Is About Flow, Not Speed"
date: 2027-03-08
description: "Individual acceleration does not equal team throughput. Engineering leaders need to manage queues, work in progress, and system constraints."
tags: ["Leadership", "Product & Agile", "AI"]
---

The team had a good week.

Every engineer was able to finish a task faster than before. An assistant wrote the first test, another summarized the code, and several pull requests appeared before lunch. The screenshot for the weekly update showed a big increase in completed work.

The following Monday, the team had more work waiting than they had at the start of the week.

The review queue was full. Testing was slower. One dependency was blocked. The most experienced engineers were spending most of their time reading generated code. The team was faster at starting work and slower at finishing it.

That is the difference between speed and flow.

## Local speed can hide a system problem

An engineer's typing speed can improve while the team's lead time gets worse. More work enters the system, review capacity stays fixed, and the queue grows. The model made the first step cheaper. The system became slower.

It is tempting to respond with another tool or another target. "Let's add more reviewers." "Let's ask people to respond faster." "Let's generate less code."

I prefer to go and look at the work.

Which pull requests are waiting longest? Which are waiting for a person, a product decision, or a test environment? How many items are in progress? How often does a completed item come back because an assumption was wrong?

The answers usually show a constraint that the team already knew about.

The [Kanban Guide for Scrum Teams](https://www.scrum.org/resources/kanban-guide-scrum-teams) describes flow metrics such as work item age and cycle time and emphasizes making work visible. The point is not to pretend all work is identical. It is to stop pretending that starting more work means finishing more.

## Work in progress is the hidden cost

Little's Law gives a useful relationship between work in progress, arrival rate, and cycle time. I do not turn every leadership conversation into a queueing equation, but the intuition is important: if work enters faster than the system can finish it, waiting increases.

AI makes that easy to miss because starting work becomes inexpensive. The cost of having five partially finished ideas is still real. The team pays in context switching, stale assumptions, delayed feedback, and a larger set of changes that can break together.

One of the most useful conversations is: "What would we stop to finish this?"

It is a harder question than "how quickly can we start it?"

## The bottleneck is usually where the work waits

Common constraints include:

- Review capacity concentrated in a few people.
- Tests that run slowly or fail unpredictably.
- Product questions that wait until implementation is nearly complete.
- Security review performed too late.
- Deployments that require a scarce person.
- Operational ownership that is unclear.

AI can make the first constraint worse. It gives people more work to start, and the existing bottleneck receives more material.

The leadership move is to look at the queue, not just the producer.

For a weekly view, I ask:

- Where is work waiting longest?
- How much work is in progress?
- Which work was stopped or restarted?
- How often did we return to completed work?
- Did the change make customers or operators better off?

These questions are not a substitute for outcomes. They are a way to understand whether the team is creating useful flow or simply generating activity.

## Productivity includes quality

A team can finish more work and create more incidents, rework, or customer support. That is not productivity.

The [DORA research](https://dora.dev/research/) treats delivery performance as a combination of throughput and stability, with capabilities such as fast feedback and limiting work in progress. The useful measure is not "how much did we produce?" It is "how quickly and safely did useful work reach the customer?"

This is why I am cautious about individual productivity charts. A person can look excellent because they started a lot of work that someone else has to finish. The team may look slower even though the work is more complete.

## Remove the waiting

Some fixes are organizational:

- Reduce review concentration.
- Keep work small enough to finish.
- Define an owner for every handoff.
- Automate a slow, unreliable check.
- Move security and operations questions earlier.
- Stop work that no longer has a clear outcome.

The temptation is to ask for more speed. The better question is: what is preventing the useful work from arriving at the customer?

AI can make individual steps faster. Leadership decides whether the system flows.
