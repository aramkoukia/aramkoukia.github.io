---
layout: post
title: "Security Is a Leadership Problem Before It Is a Tooling Problem"
date: 2027-01-18
description: "AI raises the speed and scale of change, but security still depends on clear boundaries, ownership, and leaders willing to stop unsafe work."
tags: ["Leadership", "Security", "AI"]
---

The most dangerous sentence in an AI-assisted team is not "the model wrote this."

It is "the model said it was secure."

I heard that sentence in a design review where the implementation looked polished. The assistant had explained the threat model, suggested the library, and produced a configuration that appeared reasonable. Everyone wanted to move forward.

One question was missing: who owns the consequence if the configuration is wrong?

The model could explain a control. It could not own the boundary. It could not decide whether the system was allowed to send customer data to a model endpoint, whether the dependency was trusted, or whether the recovery procedure would work at 2am.

Security becomes a leadership problem when the team has to decide what not to do.

## Faster change is a larger attack surface

More code means more places for secrets to appear, more dependencies to patch, more interfaces to understand, and more opportunities to automate unsafe behavior. AI can also make the risk harder to spot because generated code often reads confidently.

OWASP's [Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) highlights prompt injection, sensitive information disclosure, insecure output handling, and excessive agency. Those are not academic categories. They describe systems where a model can receive untrusted content, act on data it should not have, or produce output that is trusted without a check.

The exact control depends on the system. The leadership questions are more consistent:

- What data may this workflow access?
- What can the model or agent do without approval?
- How are credentials, tools, and network boundaries restricted?
- How will unsafe output be checked before it affects a user or system?
- Who is accountable for a failure, and how quickly can it be reversed?

## Secure is a property of the system

A model response is only one part of a system. The system includes prompts, retrieved context, tools, identities, data stores, logs, humans, and downstream applications.

This matters because generated code can pass a static check and still be unsafe in context. The library may be maintained. The call may still send confidential data to the wrong place. The permission may be broad enough that a bad prompt can cause real damage.

I ask teams to draw the boundary before discussing the implementation.

Put user input, model input, retrieved data, and tool calls on the diagram. Mark every place sensitive data crosses a boundary. Identify the smallest identity each tool needs. Decide which actions require a human approval.

The diagram does not need to be beautiful. It needs to expose the places where the team is making an assumption.

## The review at the end is too late

Security cannot remain a review at the end of a sprint. By then the team has committed to a design, a vendor, an architecture, and a timeline.

Bring security into the threat model when options are still open. Ask the team to make the riskiest assumption explicit. If no one can explain what happens when a tool fails or receives malicious input, the feature is not ready.

AI can help enumerate threats and suggest mitigations. That is useful. It does not transfer ownership to the model, or to the security team.

The leader's job is to create an environment where someone can stop a fast-moving project without being treated as the person slowing everyone down.

## The control is a decision

One team I worked with had a useful rule: an agent could propose a database migration, but it could not execute it against a customer environment.

The rule was not about distrust. It was about consequence. The team was willing to let the model save time on analysis and preparation. It was not willing to let a bad inference become an uncontrolled change.

That decision did more for safety than another generated checklist.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) treats AI risk as ongoing governance, measurement, and management rather than a one-time approval. Security leadership needs the same posture.

The system will change. The data will change. The model will change. The controls have to change with it.

The final question is not "did the model say it was secure?"

It is "who is willing to own the boundary, and what are they empowered to stop?"
