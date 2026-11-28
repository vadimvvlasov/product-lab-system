# Commit Conventions

## Purpose

Product Lab System uses **conventional commits** to automatically determine semantic version bumps and generate changelogs. Every commit message must follow a structured format that semantic-release can parse.

## Format

```
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

**Rules:**
- `<type>`: one of the allowed types (see below)
- `(<scope>)`: optional, describes what area of the system is affected
- `<subject>`: short description in imperative mood, lowercase, no period
- Body and footer are optional; use footer `BREAKING CHANGE:` for major bumps

## Types and Version Bumps

| Type | Bump | Description | Example |
|------|------|-------------|---------|
| `feat` | **minor** (0.1.0 → 0.2.0) | New feature or capability | `feat(experiment): add concierge method` |
| `fix` | **patch** (0.1.0 → 0.1.1) | Bug fix | `fix(template): correct evidence fields alignment` |
| `docs` | **patch** | Documentation only changes | `docs(process): clarify QA handoff SHA requirement` |
| `test` | **patch** | Adding or updating tests | `test(graph-engine): add scheduler recovery tests` |
| `refactor` | **patch** | Code change without functionality change | `refactor(scoring): extract confidence calculation` |
| `chore` | **patch** | Infrastructure, dependencies, tooling | `chore(deps): update pytest to 8.1.0` |
| `style` | **patch** | Formatting, whitespace, linting | `style(template): fix markdown table alignment` |
| `perf` | **patch** | Performance improvement | `perf(parser): optimize YAML loading` |

**Breaking changes** trigger a **major** bump (0.1.0 → 1.0.0):
- Add `!` after scope: `feat(gate)!: change G2 required fields`
- Or use footer: `BREAKING CHANGE: G2 now requires evidence L3+`

## Scopes

Recommended scopes for this repository:

**Methodology:**
- `discover` — sweep, evidence, clustering (system/10-discover.md)
- `screen` — scoring, confidence, prioritization (system/20-screen.md)
- `experiment` — design, methods, review (system/30-experiment.md)
- `deliver` — build, release checklist (system/40-deliver.md)
- `model` — core definitions, gates, statuses (system/00-model.md)

**Templates:**
- `template` — changes to templates/ files
- `idea`, `evidence`, `experiment`, `lead` — specific template changes

**Process:**
- `process` — workflow, roles, branches (_docs/process.md, _docs/team/roles.md)
- `versioning` — semantic versioning configuration and documentation

**Code:**
- `graph-engine` — workflow execution engine (graph_engine/)
- `evidence-tools` — signal collection tools (pls_evidence/)
- `cli` — command-line interface
- `deps` — dependencies

**Projects:**
- `project` — project-specific artifacts (projects/)
- Or specific project slug: `anti-scope-creep`, `employer-services`, `fieldsr-demo`

**Omit scope** when the change affects multiple areas equally or is truly global.

## Examples

### Good commits

```
feat(experiment): add paid post worked example
```
Adds new content to experiment methodology → minor bump.

```
fix(template): correct evidence L3 definition
```
Fixes incorrect field description → patch bump.

```
docs(process): clarify QA handoff SHA requirement
```
Improves existing documentation → patch bump.

```
test(graph-engine): add scheduler recovery tests
```
Adds missing test coverage → patch bump.

```
refactor(scoring): extract confidence calculation into helper
```
Restructures code without changing behavior → patch bump.

```
chore(deps): update pytest to 8.1.0
```
Updates development dependency → patch bump.

```
feat(gate)!: require evidence L3+ for G1

BREAKING CHANGE: G1 now requires at least one L3 evidence item.
All existing ideas with L2-only evidence must be re-screened.
```
Changes acceptance criteria for G1 gate → major bump (note `!` after scope).

```
feat(template): add project risk assessment fields

Add new frontmatter fields to project template:
- risk_level: low | medium | high
- compliance_requirements: list of applicable regulations
```
Multi-line commit with detailed body → minor bump.

### Bad commits (avoid)

```
❌ Update files
```
No type, no scope, no meaningful subject.

```
❌ feat experiment add concierge
```
Missing colon after scope, missing parentheses.

```
❌ docs: Updated the process documentation.
```
Subject should be imperative ("update"), lowercase, no period.

```
❌ FEAT(EXPERIMENT): ADD CONCIERGE METHOD
```
Type and subject should be lowercase.

```
❌ fix(experiment): fixes the issue with evidence table

Fixed the alignment of the evidence table because it was broken.
```
Subject should be concise, avoid "fixes the issue with" (redundant with `fix` type).

## Multi-commit PRs and Squash Merge

When using squash merge (recommended in process.md), the PR title becomes the commit message. **Verify the PR title follows conventional format before merging.**

Example workflow:
1. Issue branch contains commits: `wip`, `fix typo`, `add tests`
2. PR title: `feat(experiment): add concierge method`
3. Squash merge uses PR title → produces one clean conventional commit

## Special Cases

### Merge commits
When merging an issue branch, use the conventional format:
```
docs(process): clarify versioning workflow (#42)
```
Include issue/PR number if available.

### Release commits
Created automatically by semantic-release:
```
chore: release v0.2.0
```
Do not create these manually.

### Revert commits
```
revert: feat(experiment): add concierge method

This reverts commit abc123def456.
Reason: concierge method requires more evidence.
```
Revert type triggers patch bump.

## Validation

Before committing, ask:
1. ✅ Does the message have a type from the allowed list?
2. ✅ Is the scope in parentheses (or omitted)?
3. ✅ Does the subject start with a verb in imperative mood?
4. ✅ Is the subject lowercase and under 72 characters?
5. ✅ If this is a breaking change, did I add `!` or `BREAKING CHANGE:` footer?

## References

- [Conventional Commits Specification](https://www.conventionalcommits.org/en/v1.0.0/)
- [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
- [Python Semantic Release](https://python-semantic-release.readthedocs.io/)

## Integration with Process

This convention is enforced by:
- `AGENTS.md` — agents must use conventional commits
- `_docs/process.md` — orchestrator verifies PR titles before squash merge
- `pyproject.toml` — semantic-release parses commits to determine version

Engineers and orchestrators must follow this format. QA verifies that merged commits comply.
