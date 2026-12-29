---
layout: post
title: "Coaching for Judgment, Not for Compliance"
date: 2027-02-15
description: "The goal of coaching in an AI-assisted team is not perfect prompt use. It is better reasoning, clearer choices, and the courage to challenge an answer."
tags: ["Leadership", "Career", "AI"]
---

The engineer had followed every instruction.

The prompt was clear. The model had asked for context. It had produced tests and explained the tradeoffs. The pull request looked thoughtful.

The engineer could not tell me why the chosen approach was right.

They could tell me what the model had recommended. They could explain the implementation. They could not explain the decision.

That was the moment I realized that AI adoption can produce very polished compliance without producing judgment.

## The tool makes the answer easier to accept

There is a common mistake in early AI adoption: leaders coach people to use the tool, and stop there.

"Use the assistant."
"Write a better prompt."
"Ask for tests."
"Try again."

Those instructions can improve the output. They do not teach judgment.

A model can produce a coherent explanation for an answer that is wrong in context. The explanation is often good enough to make the answer easier to accept than to examine.

The more useful coaching question is: why did you choose this answer?

I want to hear the assumptions that carried the most risk. I want to know what alternative was rejected, and why. I want to know what would make the answer wrong.

Those questions are not an interrogation. They are a way to make the reasoning visible.

## Explain it or it does not ship

I have used a version of this rule for years, and AI makes it more important: if a person cannot explain the code, they should not own it yet.

That is not a test of memory. It is a test of understanding.

An engineer may not know every implementation detail. They should know the purpose of the change, the most important failure modes, the tradeoffs they accepted, and how they would diagnose a problem in production.

When a junior engineer opens a pull request with AI-generated code, I do not ask them to recite the prompt. I ask them to walk through the decision. Why this approach? What happens if that call fails? Which tests are enough, and which are not?

The conversation turns the pull request into a learning moment. It also shows whether the engineer is making the work their own.

## Coach the process

The manager's coaching should include the environment as well as the person.

Keep examples of decisions that went wrong and what the team learned. Make time for design conversations before implementation starts. Pair a less experienced engineer with someone who narrates their reasoning. Ask reviewers to explain the concern behind a comment, not only the correction.

The [DORA research](https://dora.dev/research/) describes delivery performance as a system of fast feedback, small changes, stability, and learning. Coaching fits into that system. It helps people improve the decisions that precede the change.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) makes a similar point in another context: effective governance requires measurement and adjustment rather than a one-time approval. Judgment is not installed once. It is practiced and recalibrated.

## Questions that reveal thinking

I have a small set of questions that comes up repeatedly:

- What problem are we actually trying to solve?
- Which assumption carries the most risk?
- What did you reject, and why?
- What evidence is missing?
- Where would this fail in production?
- What would make you change your mind?

The questions are not meant to make someone defensive. They are meant to expose the place where the decision can improve.

If the engineer has a reasonable answer, I may ask them to argue against it. If they are stuck, I may offer a story from a similar system. If they are unsure, I may ask them to run a small experiment.

The manager should not always have to supply the answer.

## The hardest move

Sometimes the right coaching move is to stop answering.

The engineer has a reasonable answer and needs to evaluate it. The manager should not jump in merely because they can reach the result faster.

That can feel inefficient. It is an investment in the one capability the team cannot cheaply generate: the ability to decide what deserves to exist, what is safe, and what should be changed.
