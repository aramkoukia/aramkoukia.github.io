---
layout: post
title: "Engineering Leaders Own the Security Operating System"
date: 2027-01-25
description: "Engineering leaders make security repeatable through ownership, standards, funding, metrics, exception management, coaching, and decisions about risk."
tags: ["Security", "Leadership", "AI"]
---

The security program had plenty of policies.

There were standards, checklists, training modules, dashboards, and a review process. The team could point to every document and explain why security mattered.

The system was still inconsistent.

One team used a secure template. Another copied an old configuration. One agent had narrow permissions. Another had a broad credential. Security findings were discussed in one product area and ignored in another.

The policy existed. The operating system did not.

## A security program is how work happens

The secure SDLC is not only a set of controls. It is the way the organization prepares work, makes decisions, assigns ownership, funds remediation, and learns.

CISA's [Secure by Design](https://www.cisa.gov/resources-tools/resources/secure-by-design) guidance argues that software manufacturers should take ownership of customer security outcomes, embrace transparency and accountability, and lead from the top. That leadership is not an abstract statement. It appears in standards, budgets, release decisions, and exception handling.

The [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) organizes outcomes around govern, identify, protect, detect, respond, and recover. Engineering leaders do not need to turn every team into a framework expert. They do need to make these outcomes visible in the way software is delivered.

## Ownership has to be explicit

For every critical system, the team should know:

- Who owns the service.
- Who owns the data.
- Who owns the model or agent integration.
- Who owns the tool permissions.
- Who accepts risk.
- Who can stop the release.
- Who is responsible for recovery.

"The security team" is not a complete answer. Security may provide expertise, policy, and independent challenge. Engineering owns the system and the consequences of how it is built.

The [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) recommends practices for preparing, protecting, producing, and responding. Those practices need an owner and a place in the delivery system.

## Metrics should change behavior

A security dashboard can show a lot of activity and very little progress.

Useful metrics might include:

- Percentage of critical services with a current threat model.
- Time to revoke unsafe credentials.
- Number of expired exceptions.
- Time to remediate critical findings.
- Percentage of builds with provenance evidence.
- Frequency of secure-template use.
- Time to contain and disable an unsafe agent workflow.

No metric should be treated as a complete measure of security. A high test pass rate does not prove the system is safe. A low number of findings may mean the team is not looking.

The best metrics help leaders see where risk is accumulating and whether the organization is improving its response.

## Budget for the operating system

Security work includes:

- Secure templates and developer tooling.
- Threat modeling and architecture review.
- Dependency and provenance systems.
- Identity and permission design.
- Testing and monitoring.
- Incident exercises.
- Remediation and technical debt.
- Training that is connected to real work.

If the budget only funds a security review at the end, the organization has bought a gate. It has not built an operating system.

The leader should make sure the team has time to remove known risk, not only to add features.

## Exceptions require management

An exception process is a leadership tool.

It should show:

- The owner.
- The reason.
- The risk.
- The compensating control.
- The expiry date.
- The route to removal.

An exception with no expiry is a hidden policy. An exception without an owner is a transfer of risk with no accountability.

## The leader's role

Engineering leaders make security repeatable by setting expectations and making the secure path practical.

They decide what risk is acceptable, who has authority, what evidence is required, and which problems deserve investment. They coach teams to reason about systems rather than memorize a checklist. They create room to stop unsafe work.

AI changes the speed and shape of software. It does not change the leader's responsibility for the system the organization is shipping.
