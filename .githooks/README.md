# Git Hooks

This directory contains git hooks for Product Lab System.

## Setup

Hooks are automatically activated when you clone the repository if `core.hooksPath` is configured:

```bash
git config core.hooksPath .githooks
```

This command is included in the repository setup and should be run once per clone.

## Available Hooks

### commit-msg

Validates that commit messages follow the [conventional commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <subject>
```

**Allowed types:**
- `feat` — new feature (minor version bump)
- `fix` — bug fix (patch version bump)
- `docs` — documentation changes (patch version bump)
- `test` — adding or updating tests (patch version bump)
- `refactor` — code refactoring without behavior change (patch version bump)
- `chore` — infrastructure, dependencies, tooling (patch version bump)
- `style` — formatting, whitespace (patch version bump)
- `perf` — performance improvements (patch version bump)

**Scope:** optional, describes the area of change (e.g., `experiment`, `template`, `graph-engine`)

**Subject:** brief description in imperative mood

**Breaking changes:** add `!` after scope or use `BREAKING CHANGE:` footer

**Examples:**
```
feat(experiment): add concierge method
fix(template): correct evidence fields alignment
docs(versioning): update release workflow
feat(gate)!: require evidence L3+ for G1
```

## Bypassing Hooks

In exceptional cases (e.g., fixing a broken hook), you can bypass hooks with:

```bash
git commit --no-verify -m "message"
```

**Warning:** Bypassing the commit-msg hook will result in incorrect semantic versioning. Only use `--no-verify` for commits that won't be merged to main (e.g., fixing the hook itself).

## Exceptions

The hook automatically allows:
- Merge commits (`Merge ...`)
- Revert commits (`Revert ...`)
- Release commits (`chore: release vX.Y.Z`)

## Troubleshooting

### Hook not running

Check that hooks path is configured:
```bash
git config core.hooksPath
# Should output: .githooks
```

If not, run:
```bash
git config core.hooksPath .githooks
```

### Permission denied

Make hooks executable:
```bash
chmod +x .githooks/*
```

### Hook fails on valid message

Report the issue with:
1. Your commit message
2. Output of: `git --version`
3. Output of: `bash --version`

## See Also

- `_docs/commit-conventions.md` — full conventional commits guide
- `_docs/versioning.md` — versioning and release workflow
