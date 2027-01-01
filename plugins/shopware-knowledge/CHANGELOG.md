# Changelog

## [0.10.0] - Unreleased

### Packaging and Integration

- Package `shopware-knowledge` in the Shopware AI Coding Tools plugin layout, retaining the `shopware-development` skill trigger and all domain owners. Add Claude/Codex manifests, marketplace registration, and portable export without a required MCP service.
- Include CMS, environment-aware local development, version-sensitive core facts, and Administration/storefront extension patterns. Original contribution history remains in the source preparation branch.
- Remove tool pre-approvals and runtime-specific UI metadata. Let installed host plugins own their specialized workflows, with standalone fallbacks.
- Bundle the original MIT notice inside the installed skill so portable exports retain it.

### Instruction Quality

- Add an "Always Apply" block to `SKILL.md`: ten rules that hold in every mode, each linked to its reference, so they do not depend on which topic is opened.
- Add a review step and an always-apply rule: check that every core class, interface, and constant the reviewed code uses still exists in the target version. A removed class fails only on the path that uses it, and a `catch` on it silently never matches.
- Link every reference directly from `SKILL.md` (`messenger-handlers.md` becomes `29-messenger-handlers.md`) and open every reference over 100 lines with a contents line.
- Extend the skill description with the terms people use when they ask, and open it with the instruction to load the skill before reading or changing Shopware code. Haiku 5.5 loaded the skill in 0 of 4 review cases before that change and in 4 of 4 after it.
- Replace duplicate entrypoint descriptions and global execution rules with mode selection and direct relative topic links. Preserve one explicit constraint against limiting reasoning, investigation, or solution breadth.
- Keep detailed PR/QA and findings templates in task-specific references. Make review depth, runtime validation, report creation, and patch output follow the request and risk rather than a mandatory static-only three-pass format.
- Preserve enumeration, sibling comparison, source-of-record checks, prior-finding verification, DRY/KISS, coherent changes, and high-impact direction-choice discipline. Assign severity from evidence and impact, not missing-test counts or category labels.

### Technical Corrections

- Check every reference statement by statement against Shopware v6.7.15.1 (v6.6.10.30 for 6.6 statements) and correct the 149 of 974 checkable statements that did not match the source, including code examples that failed or misbehaved as written.
- Correct static cookie-helper use and consent lifecycle behavior; preserve scoped storefront initialization, repeated-component safety, semantic markup, and keyboard/focus requirements.
- Replace fixed cart-cache TTL/key/invalidation requirements with provider-specific freshness and authority contracts; keep deterministic recalculation and request deduplication.
- Clarify feature-flag-dependent HTTP cache variation, hash validation, response policy, and reverse-proxy rollout checks. Remove unsupported catalog-size thresholds and mandatory diagnostic-tool installation.
- Distinguish bounded ID reads from paginated discovery; preserve batch completeness. Clarify normal versus explicitly invoked destructive migrations and deployment/version triggers.
- Treat payment and renewal timeouts as unknown outcomes requiring reconciliation. Preserve server authority, ownership, signed callbacks, operation uniqueness, and financial-state consistency.
- Retain complete indexer contracts, targeted versus full reindex routes, transport-sensitive delay restrictions, complete test fixtures, CMS translations, and 6.6 compatibility boundaries.

### Maintenance

- Document monthly source/framework/PHPStan review. No plugin-specific checks, fixtures, or MCP runtime ship in this iteration; the existing repository workflows cover the plugin.

Earlier release history remains in the [source repository changelog](https://github.com/biotech-shopware/claude-shopware-skill/blob/34145c3f4e00eead8aa47b7c948a6a266d53df44/CHANGELOG.md).
