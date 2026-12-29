---
layout: post
title: "Generated Code Does Not Make Supply Chain Risk Smaller"
date: 2027-01-18
description: "AI-generated code and dependencies make provenance, lockfiles, package policy, and build evidence more important—not less."
tags: ["Security", "Leadership", "AI"]
---

The package had a good name.

The model suggested it, the example looked clean, and the implementation worked. The pull request included a new dependency and a short explanation. It passed the tests.

No one knew who maintained the package or whether the version was the one the team intended to use.

That is not a story about a malicious model. It is a story about a supply chain that became easier to change and harder to understand.

## Generation can amplify dependency decisions

An assistant can suggest a library, generate a lockfile entry, or produce code that assumes a package exists. It can make a dependency decision look routine.

The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) identifies supply-chain vulnerabilities as a risk for LLM applications. The [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final) recommends practices for protecting the software, including provenance and the integrity of components.

The problem is larger than the package itself. The system includes the model, the package registry, the build system, the source repository, the artifact store, and every identity that can change them.

## Provenance is a leadership requirement

A dependency policy should answer:

- Which sources are approved?
- Who can add or update a dependency?
- Which versions are allowed?
- How are package signatures or attestations checked?
- How are transitive dependencies reviewed?
- What happens when a maintained package is abandoned?
- How quickly can the team identify every place a component is used?

The [SLSA specification](https://slsa.dev/spec/v1.0/) provides an industry framework for describing and improving supply chain security through build integrity and provenance. The [CISA Software Bill of Materials guidance](https://www.cisa.gov/sbom) describes SBOMs as a way to understand components and enable vulnerability and license management.

An SBOM is not a guarantee. It is evidence that helps the team understand what was built.

## Lock the build, not only the application

AI-generated code can make a build change appear small. The build itself may still pull an unreviewed package or execute an untrusted script.

The team should protect:

- The source commit.
- The build identity.
- Dependency resolution.
- Build configuration.
- Artifact signatures.
- Deployment provenance.

The [CISA Secure by Design guidance](https://www.cisa.gov/resources-tools/resources/secure-by-design) urges software manufacturers to take ownership of customer security outcomes and build accountability into the product lifecycle.

The same idea applies inside the organization. A team should be able to explain how a deployed artifact relates to source, dependencies, build systems, and approvals.

## Package policy needs to be understandable

Complex policy that no engineer can explain does not make the supply chain safer. The policy should be small enough to use and strict enough to matter.

I favor a few clear rules:

- Default to an approved registry and approved source.
- Require a review for new dependencies.
- Generate and verify lockfiles.
- Record provenance for builds and releases.
- Automatically identify affected applications when a component changes.
- Remove unused dependencies, not only vulnerable ones.

An assistant can help with the research. It should not be the final authority on whether a package is trustworthy.

## The leader owns the tradeoff

Every dependency gives the team speed and creates responsibility. The leader should know which dependencies are critical, who owns them, and how quickly the team can respond.

Generated code does not make supply chain risk smaller. It can make more of the risk appear in a single pull request.
