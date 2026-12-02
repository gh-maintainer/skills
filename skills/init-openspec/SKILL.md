---
name: init-openspec
description: Initialise OpenSpec in an existing repository, document its existing capabilities, and offer CI/CD spec validation.
---

# Initialise OpenSpec

When asked to initialise OpenSpec in an existing repository, follow these steps from the repository root:

1. Check whether `openspec/` already exists. If it does, stop without making changes and tell the user OpenSpec is already present.
2. Install OpenSpec in the repository by running `npm install @fission-ai/openspec`.
3. Run `openspec init` in the repository. If either command fails, stop and report the failure rather than proceeding with a partial setup.
4. Inspect the repository's code, configuration, and documentation to identify its actual domains and capabilities. Add focused specs for those capabilities under `openspec/specs/`, grounding each in evidence found in the repository. Format these bootstrapped specs to match OpenSpec's requirement format: use capability-level spec files with purpose and requirements sections, document each behaviour as a `### Requirement:` entry containing normative `SHALL`/`MUST` language, and add `#### Scenario:` entries with concrete **WHEN**/**THEN** conditions where applicable. Do not invent behaviour or modify application code; omit capabilities that cannot be established.
5. Update repository agent instructions so future work uses OpenSpec consistently. If `AGENTS.md`, `CLAUDE.md`, or both already exist, add or update the same concise section in each existing file; if neither exists, create `AGENTS.md`. Preserve existing instructions and avoid duplicating the section. State that OpenSpec must be used for any change that would affect a spec or change existing behaviour, including features, bug fixes, API changes, and configuration changes. State that specs and change archives must be kept in sync, and remind contributors: "Before merging a change, archive the approved OpenSpec change so the specifications under `openspec/specs/` are updated."
6. Summarise the initialisation and specs created, then offer to set up spec validation in CI/CD. Do not change CI/CD configuration unless the user agrees. If they agree, inspect the existing pipeline and make the smallest compatible change to run spec validation.
