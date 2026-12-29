---
layout: post
title: "The Secure SDLC Has to Move From Gates to Guardrails"
date: 2027-01-11
description: "AI-assisted delivery makes security more continuous: secure defaults, automated checks, review evidence, and clear exceptions replace a late approval gate."
tags: ["Security", "Leadership", "AI"]
---

The security review was scheduled for the last day of the sprint.

The feature was nearly complete. The pull requests were open. The deployment date had been announced. When the reviewer found a problem, the team had only two choices: delay the release or accept an exception.

That is the gate model. It is understandable, and it does not work very well when change becomes easier and more frequent.

AI can make a team produce more code, more configurations, and more dependency changes in the same sprint. A single review at the end cannot inspect or understand all of that work.

Security has to move closer to the work.

## A gate is a point in time

A gate asks whether the system is acceptable at the moment of review. An agent-assisted system is not stable in that sense. The model can change, the retrieval source can change, the tool can gain a new permission, and the dependency graph can move.

The [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final), published in February 2022, recommends practices across preparation, protection, production, and response. It does not depend on a single SDLC model. The practices have to be integrated throughout the one the organization uses.

CISA's [Secure by Design](https://www.cisa.gov/resources-tools/resources/secure-by-design) guidance makes a related leadership point: software manufacturers should take ownership of customer security outcomes, embrace transparency and accountability, and lead from the top.

The system should make secure behavior easier than unsafe behavior.

## Guardrails remove repeated decisions

A guardrail is a control that is applied where the work happens. Examples include:

- Secure defaults in templates and infrastructure modules.
- Pull request checks for secrets and dangerous patterns.
- Dependency policy and provenance checks.
- Identity and permission boundaries defined in code.
- Automatic blocking of unapproved model or tool endpoints.
- Required threat-model evidence for a new agent capability.
- Clear, time-bound exception handling.

The goal is not to automate every judgment. It is to make unsafe work difficult and to reserve human attention for decisions that need human context.

I have seen teams spend hours reviewing the same environment configuration in every pull request. Moving that decision into a secure module removed the repeated debate. The security team did not lose influence. It moved the influence earlier.

## Evidence has to travel with the change

If the team changes a model, prompt, tool, permission, or retrieval source, the review evidence should show it.

That evidence can include:

- A short threat-model update.
- The new data and tool boundaries.
- Tests for unsafe or unexpected output.
- Dependency and provenance results.
- Rollback or disable instructions.
- The person who accepted an exception.

The evidence does not need to become a large document. It needs to answer a question that a reviewer could not answer from the diff alone.

The [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) provides a useful vocabulary for application controls, while the [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) adds risks specific to generative AI. Both are references, not a substitute for a system-specific decision.

## The exception is part of the process

There will be exceptions. A team may need a temporary permission, a newer dependency, or a model endpoint that the standard policy does not cover.

An exception should have:

- A named owner.
- A reason.
- A risk and impact.
- An expiry date.
- A compensating control.
- A route for removal.

An exception that lasts forever is not an exception. It is an undocumented policy.

## Leadership has to make security easier

The leader's work is to remove the conflict between delivery and security.

That can mean funding secure templates, giving security engineers time to work on developer tooling, measuring the time spent resolving security debt, or stopping a release when the evidence is missing.

A late gate can make a leader feel in control. Guardrails make the organization safer.

The secure SDLC is not a stage. It is the way the team makes change understandable, reversible, and safe enough to operate.
