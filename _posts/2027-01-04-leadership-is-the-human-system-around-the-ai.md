---
layout: post
title: "Leadership Is the Human System Around the AI"
date: 2027-01-04
description: "AI changes the speed of software work, but it does not remove the need for direction, trust, ownership, or judgment."
tags: ["Leadership", "AI"]
---

About once a week, someone asks me a version of the same question.

"Our engineers are moving faster, so why does everything feel harder?"

The question usually comes after the team has adopted a tool that can turn a reasonably clear description into a pull request in an afternoon. The demo looked excellent. The team shipped the first few things quickly. A few weeks later, the review queue was longer, the on-call rota was busier, and three people were asking who actually owned the production result.

The model was not the problem. The model was only the part of the system that had become faster.

That is the uncomfortable part of leading engineering in the age of AI. The cost of producing an implementation is falling. The cost of making a bad decision is not. If the decision is wrong, the team can now build the wrong thing faster.

## The work moves, it doesn't disappear

I have seen this pattern on more than one team.

The first sign is usually not a failure. It is a backlog that grows during a period when everyone says they are more productive. A few engineers finish work in the morning that would have taken them a day. By the end of the week, there are twice as many pull requests waiting for review. The people who know the system are now spending most of their time judging code they did not write.

Then the work moves again. Testing becomes the queue. Deployment becomes the queue. Security review becomes the queue. Eventually someone notices that the team's overall lead time has not improved at all.

Nothing disappeared. The team simply made the first step cheaper and left the rest of the system unchanged.

This is where it is tempting to talk about throughput in the abstract. "Let's reduce review time." "Let's ask everyone to use the tool." "Let's get more people in the queue."

I would rather go and look at the work that is waiting.

Which pull requests are old? Why are they old? Which review comments are asking for the same kind of information over and over? Which work is blocked by a person who is on vacation, or a product decision that no one wants to make?

The answers usually tell you more about the team than another productivity chart.

## What managers own

An engineering manager does not need to write every line of code. It would be a mistake to use AI as a reason to become the team's most active implementation machine. The manager's job is to own the system around the work.

That means making a few difficult questions normal:

- What are we trying to change for the customer?
- Which tradeoff are we making?
- What evidence would tell us we were wrong?
- Who owns the result when the first version is in production?
- What is allowed to fail, and what is never allowed to fail?

Those questions do not disappear because an agent can generate a pull request. They become more important.

Google's [Project Aristotle](https://rework.withgoogle.com/intl/en/guides/understanding-team-effectiveness) found that team effectiveness is associated with psychological safety, dependability, structure and clarity, meaning, and impact. I do not read that as a reason for managers to become therapists or to fill every silence with a process. It says something simpler: people do better work when they understand the goal, trust the team, and know what will happen when something goes wrong.

AI does not remove that need. It makes unclear ownership and unsafe disagreement more expensive.

## Judgment has to live somewhere

A model can draft a plan. It can produce alternatives. It can explain a dependency graph. It cannot decide whether the plan deserves to exist.

I was reminded of that during a recent planning conversation that was going well on the surface. The proposal was detailed, the implementation seemed straightforward, and the agent had produced a clean migration sequence. Everyone was ready to move.

Then someone asked, "What happens to the older clients that do not understand this new contract?"

The room went quiet. The migration plan had been technically complete and operationally incomplete. It was a useful question, and it was a human one.

Someone had to know the customers. Someone had to understand the support contract. Someone had to decide whether the team would run both versions, accept a compatibility break, or change the plan.

That decision could not be outsourced to the model. It was a leadership moment, even though it happened in a design meeting.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) describes AI risk management as an ongoing process of governance, measurement, and management. Engineering leadership needs a similar view. The risk does not end when the pull request is approved. The system changes as data, usage, assumptions, and dependencies change.

## A few things worth doing

I do not think this requires a new operating model. It requires a few habits that become slightly more deliberate:

First, limit work in progress before adding another tool. A faster team that starts twice as much work is not automatically a faster team.

Second, make ownership explicit from idea through operation. "The team owns it" is usually too vague. Someone has to make the final decision and someone has to carry the consequence.

Third, ask for a small, observable outcome rather than a complete feature list. The smaller result gives the team a chance to learn before the cost becomes large.

Fourth, keep a person accountable for the customer result even when several people, agents, or systems contribute. Shared assistance is useful. Shared responsibility for the outcome is not.

Finally, protect the conversations where someone can say "I don't think this is the right problem." Those conversations are not a distraction from speed. They are how the team avoids spending speed in the wrong direction.

AI is an accelerant. Leadership is the part that gives the acceleration direction.
