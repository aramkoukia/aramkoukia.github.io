---
layout: post
title: "Least Privilege for Humans, Agents, and Tools"
date: 2027-01-14
description: "AI agents need narrower identities, smaller permissions, explicit approvals, and reversible tool access—not broad credentials that make convenience easy."
tags: ["Security", "Leadership", "AI"]
---

The agent worked perfectly in the demo.

It could read the repository, inspect the deployment, update a ticket, and restart the service. The integration used a single credential that the team already had.

It was fast.

It was also more powerful than the task required.

The problem was not that the agent was malicious. The problem was that a mistake or compromised prompt could use the credential for every action the credential allowed.

## Broad access turns a model mistake into a system incident

An agent is not just software that generates text. It can call tools, read data, and create effects. The OWASP [Top 10 for Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/) includes excessive agency and unsafe tool use as concerns. The OWASP [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) also identifies sensitive information disclosure and insecure output handling.

The issue is not solved by telling the model to behave.

It is solved by giving the agent the smallest identity and the smallest set of capabilities that can complete the task.

## Least privilege is a design question

For every tool an agent can call, ask:

- What is the smallest read or write capability required?
- Does the action need a separate identity?
- Can the agent complete the task without access to production?
- What network destinations are allowed?
- Which actions require approval?
- Can the action be reversed?
- How will the identity and tool call be logged?

NIST SP 800-53 Rev. 5 includes access control and information-flow controls that can inform this design. The [NIST SP 800-53 control catalog](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) is broad, but the useful principle is familiar: permissions should be limited to the work being performed.

The same rule applies to humans. A person reviewing a generated change should not need standing production access to approve it.

## Separate proposal from execution

There is a useful pattern for high-consequence actions:

1. The agent proposes the change.
2. The system validates the change.
3. A human or a separate policy evaluates the consequence.
4. A narrowly scoped identity executes it.
5. The system records the result.

The agent can produce a database migration without receiving the credential that applies it. It can draft a deployment without being able to promote a change.

This separates capability from convenience.

## Tool access should expire

Temporary access is often safer than standing access. The team should be able to grant a tool permission for a specific task and remove it when the task ends.

Some actions should remain human-only. Deleting production data, approving a release, changing a trust boundary, or granting a permission are examples. The right boundary depends on the system, but the default should be explicit rather than inherited.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) emphasizes ongoing management and monitoring. Tool permissions are part of that lifecycle. A permission that was reasonable in a prototype may be unsafe in production.

## Leadership makes the tradeoff explicit

A narrowly scoped agent may be slower or require more setup. Broad access may make the demo impressive.

The leader has to make the tradeoff visible. The question is not "can the agent do this?"

It is "what is the consequence if it does the wrong thing, and what has the system done to limit that consequence?"

Least privilege is not a security feature added after implementation. It is the shape of the system.
