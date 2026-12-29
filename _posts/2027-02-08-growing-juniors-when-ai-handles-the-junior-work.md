---
layout: post
title: "Growing Juniors When AI Handles the Junior Work"
date: 2027-02-08
description: "If AI removes the small tasks that used to build engineering judgment, leaders need to replace accidental learning with deliberate practice."
tags: ["Leadership", "Career", "AI"]
---

The first pull request was good.

The junior engineer had used an assistant to add a field, update the API contract, and write tests. The implementation was clean. The review took less time than usual. We merged it.

Later, I asked a simple question: "What happens if the producer sends this field twice?"

The engineer did not know. They had not been expected to think about it, and the model had not been asked.

That is when the concern became concrete.

The tasks that used to introduce junior engineers to a codebase are exactly the tasks AI can handle well: add a field, write a first test, wire an endpoint, fix a localized bug, explain a function. Those tasks were not only productive. They were a learning environment.

Remove them and you can improve today's throughput while making next year's senior engineers weaker.

## Experience without growth

An engineer can complete a year of work and have less understanding than the amount of code suggests. The model produced the implementation, the review passed, and the ticket closed. If no one asked how the system works or what could go wrong, the learning may never have happened.

The risk is not that junior engineers become useless. They are often very productive with these tools. The risk is that they become fluent at producing answers before they have developed the judgment to know when the answer is wrong.

I have seen people with five years of experience who can prompt fluently and still avoid debugging a production problem. The tool is always ready. The mental model is missing.

The [OECD's work on skills for a changing world](https://www.oecd.org/education/skills-beyond-school/skills-for-a-changing-world.htm) describes capability as more than access to information. People need to apply knowledge, reason, and adapt. Junior development needs active practice.

## Protect useful struggle

Not every struggle is learning. Waiting for a build, guessing a deployment process, or searching for an undocumented secret is mostly friction.

Useful struggle looks different:

- Debugging a real, poorly understood failure with a senior nearby.
- Designing a small system and defending the tradeoffs.
- Reading generated code for assumptions.
- Testing a hypothesis against production evidence.
- Explaining why a passing test is not enough.

I try to route junior engineers toward problems where the outcome matters and the scope is small enough to recover from. The engineer owns the investigation and the explanation. A senior person supplies context, reviews the reasoning, and stays available.

That is slower than letting the model solve the bug. It should be. The goal is not to preserve the old pace. It is to preserve the lesson.

## Give ownership that is real

"Own this ticket" is not enough. Ownership means deciding what to include, what to exclude, how to verify the result, and what to do when the assumptions change.

One exercise I use is to give a junior engineer a small design problem:

- Write a one-page problem statement.
- List two or three options.
- Name the riskiest assumption.
- Choose an approach.
- Explain how the team would detect failure.

The model can help implement the result. The engineer still owns the choice.

The [National Academies' mentoring research](https://nap.nationalacademies.org/catalog/25568/the-science-of-effective-mentorship-in-stemm) reinforces the importance of an intentional relationship and opportunities to practice. Junior growth needs both. A mentor cannot make the engineer's decisions. They can make the decisions visible and discussable.

## On-call is a classroom

Shadowing an incident, reading a corrected-on-error document, and joining a post-incident review teach things no prompt reliably does. They expose the relationship between code, operations, customers, and human decisions.

The junior engineer should not be abandoned in the incident channel. They should have a clear role, a senior partner, and an expectation that understanding is the goal.

The first time can be uncomfortable. I would rather have someone learn how to read a dashboard and ask a good question during a low-severity incident than discover the gap during a difficult one.

## Hiring juniors is a leadership choice

The short-term math can make junior hiring look expensive. An experienced engineer with agents can cover a lot of work.

The long-term math is harder to ignore. Every senior engineer starts somewhere. If the industry stops creating that path, experience becomes scarce and expensive.

There is also a benefit many teams overlook: junior engineers often understand the tools and their limitations in ways experienced engineers do not. Let them teach the team.

AI should remove the boring parts of the work, not the path into the profession.
