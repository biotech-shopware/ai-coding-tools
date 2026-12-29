# Shopware Knowledge Maintenance

> Scope and installation are described in the [plugin README](README.md).
> Runtime instructions live only in the skill directory below.

## Ownership

- `skills/shopware-development/`: runtime-neutral, self-contained instructions and examples. Keep platform invocation and installation outside it.
- Record evidence-backed corrections in the [plugin changelog](CHANGELOG.md).

Preserve business invariants. Before changing a rule, record the failure it addresses and the matching source evidence. Do not add private project details, feedback provenance, personal paths, or unsupported universal thresholds.

## Checks

The plugin adds no checks of its own. The repository workflows cover it: `validate.yml` checks versions and issue templates, `ci.yml` runs the Codex registry tests, and `build-agent-skills.yml` builds the portable export and validates it with `skills-ref`. To run the same checks locally from the repository root:

```bash
.github/scripts/validate-versions.sh
.github/scripts/validate-issue-templates.sh
.bats/bats-core/bin/bats plugin-tests/dev-tooling/codex_manifest.bats
uv run --project agent-skills-export --extra validate build-agent-skill plugins/shopware-knowledge/skills/shopware-development /tmp/agent-skills-out
claude plugin validate .
```

None of these test model behavior or whether a rule matches Shopware source. Check a behavior-sensitive rule against the installed source or a matching stable core tag before changing it.

## Review Cadence

Once per month and before a release, review supported Shopware patch notes and stable source changes, relevant PHPStan rules, installed Symfony/PHP compatibility, and reported skill failures. Record inspected versions and decisions in the changelog. The cadence is a maintenance commitment, not a background automation.

Ship `0.10.0` only after review. Keep Claude/Codex manifests, skill version, and plugin changelog synchronized using the host version-bump script. Do not publish a tag as part of the preparation branch.
