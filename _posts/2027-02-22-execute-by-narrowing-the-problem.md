---
layout: post
title: "Execute by Narrowing the Problem"
date: 2027-02-22
description: "AI can multiply activity. Clear outcomes, written specifications, explicit tradeoffs, and narrow work are how leaders keep execution pointed at the right problem."
tags: ["Leadership", "Product & Agile", "AI"]
---

Execution has a strange relationship with clarity.

When a team is slow, leaders often respond by adding detail. More plans, more status, more requirements, more meetings. When AI makes implementation cheap, the opposite can happen: leaders provide a vague goal and expect the tools to fill in the blanks.

Both approaches create rework.

The work that matters is narrowing the problem before the team builds.

## A goal is not an outcome

"Add AI to the support experience" is not an outcome. "Reduce the time a customer waits for a reliable answer, without sending confidential information to a third-party model" is closer. It gives the team a result and a boundary.

Good execution requires a few explicit choices:

- Who is affected?
- What change should they notice?
- What should not happen?
- How will we know?
- What is out of scope?
- What evidence can change our mind?

The [DORA research](https://dora.dev/research/) has repeatedly emphasized fast feedback and learning in delivery. Narrow outcomes create a better feedback loop because the team can decide whether the change worked.

## The spec is where ambiguity becomes visible

A useful specification is not a large requirements document. It is a written description that makes the hard assumptions discussable.

I look for:

- A customer problem rather than a solution.
- The smallest valuable behavior.
- Inputs and failure cases.
- Security and privacy boundaries.
- Operational ownership.
- A definition of done that includes the customer result.

An AI assistant can help draft and challenge this. It cannot decide which tradeoff the organization is willing to accept.

The [GitHub spec-driven development guidance](https://github.com/github/spec-kit) is one example of treating specifications as executable artifacts for AI-assisted work. The important idea is not the format. It is making intent durable enough for implementation and review.

## Narrow work to make decisions reversible

Large projects create the illusion that uncertainty has been resolved. A team writes a long plan, commits to the plan, and discovers later that the customer did not need half of it.

Small releases do not remove uncertainty. They keep the team from paying for all of it at once.

That means:

- Shipping a thin slice before adding the broad workflow.
- Using a feature flag where it changes the risk.
- Choosing a temporary metric while the durable one is established.
- Recording assumptions with the work.
- Creating a stop condition for experiments.

## Execution is mostly choosing

AI can generate options, code, tests, and plans. Leadership remains responsible for choosing.

The leader should make tradeoffs explicit enough that the team can act without waiting for a daily permission. If everything is important, the team has no outcome.

Execution improves when the problem gets smaller, the boundary gets clearer, and the evidence becomes observable.
