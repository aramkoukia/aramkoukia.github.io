---
layout: post
title: "The Incident Is a Leadership Test"
date: 2027-01-21
description: "AI-related incidents require prepared authority, fast containment, clear communication, and learning that changes the system—not a model-focused postmortem."
tags: ["Security", "Leadership", "AI"]
---

The first alert was ordinary.

A model endpoint began returning unexpected data. A few users saw confidential text in a draft. The on-call engineer could not tell whether the model had been compromised, the retrieval source had changed, or a tool was returning the wrong context.

The incident was not ordinary.

The team had to contain a system that could interpret content, call tools, and produce output quickly. The usual questions were still important: what happened, what is affected, and how do we stop it? There were new ones too: can the agent continue to act, what data did it see, which tool permissions are active, and can we disable the workflow without taking down unrelated systems?

The incident was a leadership test.

## Preparation is part of the system

NIST SP 800-61 Rev. 3, published in April 2025, describes incident response as part of broader cybersecurity risk management across preparation, detection, response, recovery, and learning. The [publication](https://csrc.nist.gov/pubs/sp/800/61/r3/final) is useful for AI-assisted systems because the incident may involve both traditional software and model behavior.

A team should prepare by knowing:

- How to disable the model, agent, or tool.
- Which identities and credentials can be revoked.
- Which data sources can be isolated.
- How to preserve prompts, outputs, tool calls, and relevant logs.
- Who can make customer and regulatory decisions.
- How to continue the service without the unsafe workflow.

The runbook should be tested. A diagram that says "disable agent" is not enough if no one knows which key, endpoint, feature flag, or downstream permission must change.

## Contain the capability, not only the service

The team may need to stop several things at once:

- Model calls.
- Tool execution.
- Retrieval.
- Agent memory or state.
- Data exports.
- Automated notifications.
- A downstream integration.

The first priority is to reduce consequence. The second is to preserve evidence. Those goals can conflict. A leader must decide who has authority to make the tradeoff.

In a traditional incident, the on-call engineer may have clear authority to stop a deployment. In an agent incident, the right action may be to disable a tool while leaving the model available. Someone needs to know that boundary before the incident.

## Communication should be specific

An AI-related incident invites vague language: "the model behaved unexpectedly."

That is not enough.

The team should communicate what is known, what is not known, what has been contained, and what is still at risk. Customer messages should avoid claiming that a model is "safe" or "under control" before the system has been verified.

NIST's incident response guidance emphasizes coordination and risk management. The same discipline applies to internal communication. Security, product, legal, support, and operations need a shared view without everyone becoming the incident commander.

## Learn without turning blame into a story

A post-incident review should ask:

- What assumption failed?
- Which control did not exist or did not work?
- Where did the system permit more action than it needed?
- Which detection was missing or too slow?
- Did the runbook give the team enough authority?
- What changed in the system after the incident?

The model may have produced unsafe output, but the incident usually reveals a system design problem: excessive permissions, weak validation, unclear ownership, stale data, or missing containment.

The review should change the system. A list of reminders is not a fix.

## The leader's test

During an incident, leaders make decisions with incomplete evidence. They decide whether to stop a service, contain a workflow, notify customers, preserve evidence, or accept a temporary risk.

The test is not whether they know every technical detail. It is whether the organization has given the team enough authority, preparation, and clarity to act.
