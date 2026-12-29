---
layout: post
title: "Security Is a Leadership Problem Before It Is a Tooling Problem"
date: 2027-01-18
description: "AI raises the speed and scale of change, but security still depends on clear boundaries, ownership, and leaders willing to stop unsafe work."
tags: ["Leadership", "Security", "AI"]
---

The dangerous sentence in an AI-assisted team is not "the model wrote this."

It is "the model said it was secure."

An assistant can explain a control, suggest a library, or produce a configuration that looks reasonable. It cannot own the consequence of that configuration. It cannot tell you whether the system is allowed to send customer data to a model endpoint, whether a dependency is trusted, or whether the recovery procedure will work at 2am.

Security becomes a leadership problem when the team has to decide what not to do.

## Fast generation increases the attack surface

More code means more places for secrets to appear, more dependencies to patch, more interfaces to understand, and more opportunities to automate unsafe behavior. AI can also make those problems harder to spot because generated code often reads confidently.

OWASP's [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) highlights issues such as prompt injection, sensitive information disclosure, insecure output handling, and excessive agency. The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) also treats AI risk as ongoing governance and measurement rather than a single approval.

The exact control will depend on the system, but the leadership questions are consistent:

- What data may this workflow access?
- What can the model or agent do without approval?
- How are credentials, tools, and network boundaries restricted?
- How will unsafe output be checked before it affects a user or system?
- Who is accountable for a failure, and how quickly can it be reversed?

## "Secure" is a property of the system

A model response is only one part of a system. The system includes prompts, retrieved context, tools, identities, data stores, logs, humans, and downstream applications.

This matters because generated code can pass a static check and still be unsafe in context. The library may be maintained. The call may still send confidential data to the wrong place. The permission may be broad enough that a bad prompt can cause real damage.

I like to ask teams to draw the boundary before discussing the implementation:

1. Put user input, model input, retrieved data, and tool calls on the diagram.
2. Mark every place sensitive data crosses a boundary.
3. Identify the smallest identity each tool needs.
4. Decide which actions require a human approval.
5. Define logging that helps investigate without leaking the secrets themselves.

## Stop asking security to approve the finished thing

Security cannot remain a review at the end of a sprint. By then the team has committed to a design, a vendor, an architecture, and a timeline.

Bring security into the threat model when options are still open. Ask the team to make the riskiest assumption explicit. If no one can explain what happens when a tool fails or receives malicious input, the feature is not ready.

AI can help enumerate threats and suggest mitigations. That is useful. It does not transfer ownership to the model, or to the security team.

The leader's job is to create an environment where someone can stop a fast-moving project without being treated as the person slowing everyone down.
