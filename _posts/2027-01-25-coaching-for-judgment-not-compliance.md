---
layout: post
title: "Coaching for Judgment, Not for Compliance"
date: 2027-01-25
description: "The goal of coaching in an AI-assisted team is not perfect prompt use. It is better reasoning, clearer choices, and the courage to challenge an answer."
tags: ["Leadership", "Career", "AI"]
---

There is a common mistake in early AI adoption: leaders coach people to use the tool, and stop there.

"Use the assistant."
"Write a better prompt."
"Ask for tests."
"Try again."

Those instructions can improve the output. They do not teach judgment.

The better question is: why did you choose this answer?

## Compliance produces confident operators

An engineer can follow every prompt pattern and still accept a design that is expensive, unsafe, or solving the wrong problem. The model will often provide a coherent explanation, which makes the answer easier to accept than to examine.

Coaching for judgment means asking the questions that reveal the reasoning:

- What assumption is carrying the most risk?
- What alternative did you reject, and why?
- What would make this answer wrong?
- What evidence is missing?
- Where would this fail in production?
- Which part did you change, and what did you learn?

The aim is not to make people skeptical of every answer. It is to make their decision process visible enough that they can improve it.

## Explain it or it does not ship

I have used a version of this rule for years, and AI makes it more important: if a person cannot explain the code, they should not own it yet.

That is not a test of memory. It is a test of understanding.

An engineer may not know every implementation detail. They should know the purpose of the change, the most important failure modes, the tradeoffs they accepted, and how they would diagnose a problem in production.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) describes effective risk management as governance, measurement, and adjustment rather than a one-time approval. In a code review, the equivalent is asking "what happens if this call fails?" before offering the answer.

## Coaching the process, not just the person

A manager's coaching should include the environment:

- Keep examples of decisions that went wrong and what the team learned.
- Make time for design conversations before implementation starts.
- Pair a less experienced engineer with someone who narrates their reasoning.
- Ask reviewers to explain the concern behind a comment, not only the correction.
- Reward someone who changes a bad plan early, even if the first attempt was polished.

The [DORA research](https://dora.dev/research/) makes a similar point in delivery practice: human performance depends on how teams understand, measure, and improve the system around automation. The goal is not blind trust or permanent doubt. It is calibrated judgment.

## A coach's hardest move

Sometimes the right coaching move is to stop answering.

The engineer has a reasonable answer and needs to evaluate it. The manager should not jump in merely because they can reach the result faster.

That can feel inefficient. It is an investment in the one capability the team cannot cheaply generate: the ability to decide what deserves to exist, what is safe, and what should be changed.
