---
layout: post
title: "Execute by Narrowing the Problem"
date: 2027-03-15
description: "AI can multiply activity. Clear outcomes, written specifications, explicit tradeoffs, and narrow work are how leaders keep execution pointed at the right problem."
tags: ["Leadership", "Product & Agile", "AI"]
---

The planning document was ambitious.

It described a new workflow, a better interface, several integrations, a migration, and a small list of improvements that were clearly not small. The implementation would take a few months. The model could produce a detailed plan in minutes.

The one thing missing was a clear problem.

Everyone knew what the team was going to build. No one could say, in a sentence, what would be different for the customer.

Execution has a strange relationship with clarity. When a team is slow, leaders often respond by adding detail. More plans, more status, more requirements, more meetings. When AI makes implementation cheap, the opposite can happen: leaders provide a vague goal and expect the tools to fill in the blanks.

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

The [DORA research](https://dora.dev/research/) emphasizes fast feedback and learning in delivery. Narrow outcomes create a better feedback loop because the team can decide whether the change worked.

I have seen teams with a clear technical plan and no clear outcome. They finish the plan, ship the system, and spend the next quarter discovering whether anyone needed it.

## The spec is where ambiguity becomes visible

A useful specification is not a large requirements document. It is a written description that makes the hard assumptions discussable.

I look for:

- A customer problem rather than a solution.
- The smallest valuable behavior.
- Inputs and failure cases.
- Security and privacy boundaries.
- Operational ownership.
- A definition of done that includes the customer result.

The writing is not the goal. The conversation around the writing is.

An AI assistant can draft and challenge a specification. It cannot decide which tradeoff the organization is willing to accept.

The [GitHub spec-driven development guidance](https://github.com/github/spec-kit) treats specifications as durable artifacts for AI-assisted work. The important idea is not the format. It is making intent clear enough for implementation and review.

## Narrow work to make decisions reversible

Large projects create the illusion that uncertainty has been resolved. A team writes a long plan, commits to the plan, and discovers later that the customer did not need half of it.

Small releases do not remove uncertainty. They keep the team from paying for all of it at once.

That means shipping a thin slice before adding the broad workflow. It means using a feature flag where it changes the risk. It means choosing a temporary metric while the durable one is established. It means recording assumptions with the work.

The first version should answer a question, not prove that the team can build everything.

## Execution is mostly choosing

AI can generate options, code, tests, and plans. Leadership remains responsible for choosing.

The leader should make tradeoffs explicit enough that the team can act without waiting for a daily permission. If everything is important, the team has no outcome.

I remember one project where the team removed two integrations from the plan. The room became uncomfortable. Those integrations were impressive and easy to explain.

The customer did not need them yet. The system could learn without them. Removing them was the work.

Execution improves when the problem gets smaller, the boundary gets clearer, and the evidence becomes observable.
