---
layout: post
title: "Growing Juniors When AI Handles the Junior Work"
date: 2027-02-08
description: "If AI removes the small tasks that used to build engineering judgment, leaders need to replace accidental learning with deliberate practice."
tags: ["Leadership", "Career", "AI"]
---

I have worried about this for a while.

The tasks that used to introduce junior engineers to a codebase are exactly the tasks AI can handle well: add a field, write a first test, wire an endpoint, fix a localized bug, explain a function. Those tasks were not only productive. They were a learning environment.

Remove them and you can improve today's throughput while making next year's senior engineers weaker.

## The risk is experience without growth

An engineer can complete a year of work and have less understanding than the amount of code suggests. The model produced the implementation, the review passed, and the ticket closed. If no one asked how the system works or what could go wrong, the learning may never have happened.

The [OECD's work on skills and learning](https://www.oecd.org/education/skills-beyond-school/skills-for-a-changing-world.htm) is a useful reminder that useful capability includes reasoning and application, not only access to information. Junior development needs active practice.

The goal is not to make learning artificially slow. It is to choose the parts that are worth learning and remove the friction that is not.

## Protect useful struggle

Not every struggle is learning. Waiting for a build, guessing a deployment process, or searching for an undocumented secret is mostly friction.

Useful struggle looks different:

- Debugging a real, poorly understood failure with a senior nearby.
- Designing a small system and defending the tradeoffs.
- Reading generated code for assumptions.
- Testing a hypothesis against production evidence.
- Explaining why a passing test is not enough.

I try to route junior engineers toward problems where the outcome matters and the scope is small enough to recover from. The engineer owns the investigation and the explanation. A senior person supplies context, reviews the reasoning, and stays available.

## Give ownership that is real

"Own this ticket" is not enough. Ownership means deciding what to include, what to exclude, how to verify the result, and what to do when the assumptions change.

One useful exercise is to give a junior engineer a small design problem:

- Write a one-page problem statement.
- List two or three options.
- Name the riskiest assumption.
- Choose an approach.
- Explain how the team would detect failure.

An agent can help implement the result. The engineer still owns the choice.

The [National Academies' mentoring research](https://nap.nationalacademies.org/catalog/25568/the-science-of-effective-mentorship-in-stemm) also points to the importance of an intentional relationship and opportunities to practice. Junior growth needs both.

## On-call and production are learning systems

Shadowing an incident, reading a corrected-on-error document, and joining a post-incident review teach things no prompt reliably does. They expose the relationship between code, operations, customers, and human decisions.

The junior engineer should not be abandoned in the incident channel. They should have a clear role, a senior partner, and an expectation that understanding is the goal.

## Hiring juniors is a leadership choice

The short-term math can make junior hiring look expensive. An experienced engineer with agents can cover a lot of work.

The long-term math is harder to ignore. Every senior engineer starts somewhere. If the industry stops creating that path, experience becomes scarce and expensive.

There is also a benefit many teams overlook: junior engineers often understand the tools and their limitations in ways experienced engineers do not. Let them teach the team.

AI should remove the boring parts of the work, not the path into the profession.
