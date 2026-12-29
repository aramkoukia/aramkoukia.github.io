---
layout: post
title: "The Threat Model Has to Include the Agent"
date: 2027-01-07
description: "An AI agent changes the threat model because it can read instructions, call tools, move data, and act across boundaries."
tags: ["Security", "Leadership", "AI"]
---

The first version of the threat model described the application.

There was a user, a web tier, a database, an identity provider, and a few external services. The model looked familiar. Everyone understood where the data moved and which service could call another.

Then the team added an agent.

The agent read a customer request, searched internal documents, called a ticket API, summarized the result, and could write a draft response. The diagram still looked mostly the same. The trust boundaries had changed completely.

The agent was now a component that could interpret untrusted content and turn it into action.

## Instructions are not a security boundary

A model receives instructions from more places than the application developer: the system prompt, the user, retrieved documents, tool results, prior context, and sometimes content created by another agent.

OWASP's [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) identifies prompt injection and sensitive information disclosure as recurring risks. The OWASP [Top 10 for Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/) goes further, describing risks such as excessive agency and unsafe tool use.

The important point is not that every retrieved document is malicious. It is that an instruction can arrive through data and be treated as if it were authority.

A useful threat model starts by naming every instruction source and every place the model can act.

## Draw the system as it behaves

The threat model should include:

- The model and the application that surrounds it.
- The data sent to the model and returned from it.
- Retrieval sources and their trust levels.
- Tools and their identities.
- Memory or state that persists across requests.
- Network destinations and data stores.
- Human approval points.
- Logging, telemetry, and incident evidence.

This is more than a data-flow diagram. It is a map of what can influence the agent and what the agent can influence.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) describes AI risk management as an ongoing process of governance, mapping, measurement, and management. Mapping is the first step. The agent cannot be secured by a prompt that says "be safe."

## Model the chain of consequences

The useful question is not "could the model be tricked?"

It is "what could a tricked model cause?"

If the model can read confidential documents and call a write-capable tool, the consequence may be disclosure or unauthorized modification. If it can retrieve untrusted web content and pass that content to another system, the consequence may propagate.

One team I worked with drew a single line from "customer message" to "support ticket update." The threat model looked straightforward until someone asked whether the ticket contained instructions from another customer.

The next diagram included that path. It also included a rule: the agent could draft the update, but a support engineer had to approve it.

That was a threat-model decision, not a prompt trick.

## Threat modeling is a leadership habit

The leader's job is to make the conversation visible early enough to change the design. That means asking teams to identify the riskiest assumption before implementation is complete.

It also means accepting that a threat model will become stale. New tools, models, retrieval sources, and integrations change the system. A review should happen whenever the agent gains a new capability or access.

The agent is not an assistant sitting outside the system. It is a component that can interpret, decide, and act. The threat model has to include that reality.
