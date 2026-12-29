---
layout: post
title: "Leadership Is the Human System Around the AI"
date: 2027-01-04
description: "AI changes the speed of software work, but it does not remove the need for direction, trust, ownership, or judgment."
tags: ["Leadership", "AI"]
---

The first week of January is usually the week when I hear a familiar sentence in a slightly newer form.

"Our engineers are moving faster, so why does everything feel harder?"

The answer is rarely the model. It is usually the system around the model: unclear priorities, competing goals, too much work in progress, review queues, brittle ownership, and leaders treating speed as if it were the outcome.

AI changes the cost of producing an implementation. It does not change the cost of making a bad decision. If the decision is wrong, the team can now build the wrong thing faster.

That is why the work of engineering leadership is becoming less about controlling the work and more about shaping the conditions in which people do the work.

## The manager still owns the system

An engineering manager does not need to write every line of code. They do need to make sure the team can answer a few difficult questions:

- What are we trying to change for the customer?
- Which tradeoff are we making?
- What evidence would tell us we were wrong?
- Who owns the result when the first version is in production?
- What is allowed to fail, and what is never allowed to fail?

Those questions do not disappear because an agent can generate a pull request. They become more important. Google’s [Project Aristotle](https://rework.withgoogle.com/intl/en/guides/understanding-team-effectiveness) found that team effectiveness is strongly associated with psychological safety, dependability, structure and clarity, meaning, and impact. AI does not make those qualities irrelevant. It makes unclear ownership and unsafe disagreement more expensive.

The tool can draft a plan, but it cannot decide whether the plan deserves to exist. It can write an implementation, but it cannot carry the consequence of that implementation when customers are affected.

## More output exposes the constraints

I have watched teams celebrate faster generation and then discover that the work has simply moved. Pull requests wait for review. Tests are incomplete. Deployments are queued. Support cannot absorb the change. A person who did not ask for the feature is now responsible for operating it.

The system was always constrained somewhere. AI makes the constraint easier to see because the queue grows so quickly.

This is where leadership matters. The useful move is not to ask everyone to generate more. It is to find the waiting and decide whether the work should exist at all.

Some practical checks:

1. Limit work in progress before adding another tool.
2. Make ownership explicit from idea through operation.
3. Ask for a small, observable outcome instead of a complete feature list.
4. Keep one person accountable for the customer result even when several people, agents, or systems contribute.

## Human judgment is not a soft afterthought

In a fast-moving team, judgment looks ordinary. Someone notices that the migration is technically feasible but operationally unsafe. Someone asks why the customer asked for this feature when the underlying problem is elsewhere. Someone says the security boundary is unclear and stops the work.

Those are leadership moments, even when they are not in a planning meeting.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) describes risk management as a process that includes governance, measurement, and management rather than a one-time approval. That is a useful way to think about engineering leadership too. The human system needs to keep examining the work as it changes.

This series started by talking about teams that could ship more. The harder question is whether they could make better choices while doing it.

AI is an accelerant. Leadership is the part that gives the acceleration direction.
