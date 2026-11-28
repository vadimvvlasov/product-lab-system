# Versioning and Release Workflow

## Overview

Product Lab System uses **semantic versioning** (semver.org) with **automated version bumps** based on conventional commits. The `semantic-release` tool analyzes commit history since the last tag and determines the appropriate version increment.

**Key principles:**
- Git tags are the source of truth for versions
- Conventional commits determine version bumps automatically
- CHANGELOG.md is generated from commit messages
- Owner approval required before pushing version tags

## Version Number Format

`vX.Y.Z` where:
- **X (major)**: breaking changes, incompatible API changes
- **Y (minor)**: new features, backward-compatible additions
- **Z (patch)**: bug fixes, documentation, refactoring, chores

**Current policy:**
- First release after 0.1.0 will be 1.0.0 (graduation to stable)
- After 1.0.0: breaking changes bump major (1.x → 2.0.0), features bump minor (1.0.x → 1.1.0), fixes bump patch (1.0.0 → 1.0.1)

## When to Create a Version

**After merging issue branches to main**, when:
1. One or more issues have QA PASS and are merged locally to main
2. Changes are ready to be pushed to remote
3. Owner approves creating a new version

**Do not version:**
- After every single commit (too granular)
- Before QA PASS (premature)
- For work-in-progress issue branches (only main gets versioned)

**Recommended cadence:**
- **Batch releases**: weekly or when a meaningful set of changes accumulates
- **Hotfixes**: immediately after critical bug fix merge

## Pre-Release Checklist

Before running `semantic-release version`:

- [ ] All target issues have QA PASS
- [ ] All issue branches merged to main locally (squash merge preferred)
- [ ] Working tree is clean: `git status` shows no uncommitted changes
- [ ] Currently on `main` branch: `git branch --show-current` returns `main`
- [ ] Recent commits follow conventional format (verify with `git log --oneline`)
- [ ] Reviewed what version will be created: `semantic-release version --print`

## Release Steps

### 1. Verify commit history

```bash
# Show commits since last version tag
git log v0.1.0..HEAD --oneline
```

Review the list:
- Each commit should follow conventional format: `type(scope): subject`
- Identify which changes will trigger version bump (feat, fix, BREAKING)
- Verify no commits should be excluded or amended

### 2. Preview version bump (dry run)

```bash
source .venv/bin/activate
semantic-release version --print
```

**Expected output: `1.0.0`** (graduation from 0.x to stable) or higher version if subsequent releases exist.

**Verify:**
- Version number makes sense for the changes
- No unexpected major bump (unless intentional)

### 3. Create version

```bash
source .venv/bin/activate
semantic-release version
```

This command will:
1. Analyze commits since last tag
2. Determine next version number
3. Update `pyproject.toml` → `version = "X.Y.Z"`
4. Update `graph_engine/version.py` → `__version__ = "X.Y.Z"`
5. Add new section to `CHANGELOG.md`
6. Create commit: `chore: release vX.Y.Z`
7. Create annotated git tag: `vX.Y.Z`

**Output example:**
```
Creating new version: 0.2.0
Updating pyproject.toml
Updating graph_engine/version.py
Updating CHANGELOG.md
[main abc123d] chore: release v0.2.0
Created tag 'v0.2.0'
```

### 4. Verify created artifacts

Check the version commit:
```bash
git show HEAD
```

Should show changes in:
- `pyproject.toml` (version field)
- `graph_engine/version.py` (__version__)
- `CHANGELOG.md` (new section at top)

Check the tag annotation:
```bash
git tag -l -n9 vX.Y.Z
```

Should show release notes extracted from commits.

Check the changelog:
```bash
head -n 30 CHANGELOG.md
```

Should show new version section with grouped changes (Features, Bug Fixes, Documentation, etc.).

### 5. Owner approval (required)

**Stop here** and present to owner:
- Proposed version number
- Changelog preview
- Diff of version commit: `git show HEAD`
- List of included issues/changes

**Wait for explicit approval** to push.

### 6. Push version to remote

After owner approval:
```bash
git push origin main --follow-tags
```

The `--follow-tags` flag pushes both the commit and the annotated tag together.

### 7. Verify remote state

```bash
# Verify tag is on remote
git ls-remote --tags origin

# Verify commit is reachable from remote main
git log origin/main --oneline -1
```

Both should show the new version.

### 8. Record release in issues

For each issue included in the version:
- Add comment: "Included in release vX.Y.Z"
- Add label: `released-vX.Y.Z` (optional)
- Close the issue if not already closed

## Rollback Scenarios

### Before push (local only)

If version was created incorrectly before push:

```bash
# Delete the tag
git tag -d vX.Y.Z

# Revert the version commit
git reset --hard HEAD~1

# Verify rollback
git log --oneline -1
git tag -l
```

Then:
1. Fix the issue (amend commit message, fix typo, etc.)
2. Repeat release steps from beginning

**Cost:** low, no remote state affected

### After push (requires owner decision)

If version was pushed to remote incorrectly:

**Do NOT delete the pushed tag** — this violates git immutability and may break CI/CD, installations, or user expectations.

**Instead:**
1. Document the issue in the tag's GitHub release notes
2. Create a **hotfix** immediately if the version is broken
3. Create next patch version: vX.Y.(Z+1)

Example:
- Pushed v0.2.0 with incorrect changelog → create v0.2.1 with corrected changelog
- Pushed v0.3.0 that should have been v0.2.0 → document discrepancy, continue from v0.3.0

**Cost:** high, requires new version and explanation

**Prevention:** Always verify with `--print` and owner approval before push.

## Hotfix Workflow

For critical bugs in production/released version:

1. Create hotfix branch from `main`:
   ```bash
   git checkout -b hotfix/critical-bug-description
   ```

2. Fix the bug, commit with conventional format:
   ```bash
   git commit -m "fix(scope): describe the critical bug fix"
   ```

3. Run tests, get QA PASS as usual

4. Merge to main (squash merge):
   ```bash
   git checkout main
   git merge --squash hotfix/critical-bug-description
   git commit -m "fix(scope): describe the critical bug fix"
   ```

5. Create version immediately:
   ```bash
   semantic-release version
   # Will create patch bump: v0.2.0 → v0.2.1
   ```

6. Get owner approval and push:
   ```bash
   git push origin main --follow-tags
   ```

7. Delete hotfix branch:
   ```bash
   git branch -D hotfix/critical-bug-description
   ```

**Key difference from normal workflow:** hotfix goes through full cycle (fix → merge → version → push) in one session, not batched.

## Special Cases

### No version change commits

If all commits since last tag are `chore`, `test`, or `docs` (no features or fixes), semantic-release will still create a **patch bump**.

Rationale: any change merged to main is releasable, even if it's just documentation.

To skip versioning: don't run `semantic-release version` until there are meaningful changes.

### First major version (1.0.0)

The first release after v0.1.0 will automatically be v1.0.0, signaling that Product Lab System has graduated from initial development (0.x) to stable release.

**What this means:**
- v0.1.0: initial release, unstable, methodology still evolving
- v1.0.0: first stable release, methodology is production-ready
- After v1.0.0: standard semver applies (breaking → major, feature → minor, fix → patch)

This transition happens automatically when creating the first version after v0.1.0. No special commit message or manual intervention needed.

### Pre-release versions (alpha, beta, rc)

Not currently configured. If needed, requires:
- Branch-specific configuration (`[tool.semantic_release.branches]`)
- Prerelease tag format: `v1.0.0-alpha.1`

Request owner approval before implementing pre-release workflow.

## Commands Reference

| Command | Purpose | Side Effects |
|---------|---------|--------------|
| `semantic-release version --print` | Preview next version | None (dry run) |
| `semantic-release version` | Create version | Commits, creates tag |
| `semantic-release version --noop` | Validate config | None |
| `semantic-release changelog` | Regenerate changelog | Modifies CHANGELOG.md |
| `git describe --tags` | Show current version | None |
| `git tag -l -n9` | List tags with annotations | None |

**Always activate venv first:**
```bash
source .venv/bin/activate
# or just use: source .venv/bin/activate && semantic-release ...
```

## Integration with Process

Versioning fits into the review-issue workflow:

```mermaid
flowchart TD
    A[Issues have QA PASS] --> B[Merge issue branches to main]
    B --> C[Orchestrator: semantic-release version --print]
    C --> D{Owner approves version?}
    D -->|No| E[Wait or adjust]
    D -->|Yes| F[Orchestrator: semantic-release version]
    F --> G[Verify commit + tag created]
    G --> H{Owner approves push?}
    H -->|No| I[Tag stays local]
    H -->|Yes| J[git push origin main --follow-tags]
    J --> K[Update issues: included in vX.Y.Z]
    K --> L[Continue with next batch]
```

**Key points:**
- Versioning happens **after** issue implementation and QA, **before** remote push
- Owner approval required at **two gates**: creating version, pushing version
- One version can include multiple issues (batch release)

## Troubleshooting

### "No version to bump"

**Cause:** No commits since last tag, or all commits are excluded types.

**Solution:** Verify commits exist: `git log v0.1.0..HEAD`. If no meaningful changes, skip versioning.

### "Version already exists"

**Cause:** Tag vX.Y.Z already exists locally or remotely.

**Solution:** Check `git tag -l`. If local only, delete with `git tag -d vX.Y.Z`. If remote, cannot reuse.

### "Token value is missing" warning

**Cause:** GitHub token not configured (optional, only needed for GitHub releases).

**Solution:** Ignore warning if not using GitHub releases. To suppress: set `GITHUB_TOKEN=none` or configure GitHub release workflow separately.

### Version not incrementing correctly

**Cause:** Commits don't follow conventional format.

**Solution:** Review `git log --oneline` and ensure each commit has `type(scope): subject`. Amend commits if needed (before push only).

### CHANGELOG.md not updating

**Cause:** File structure incompatible, or commits don't have parseable messages.

**Solution:** Regenerate manually: `semantic-release changelog`, then review and commit.

## References

- [Semantic Versioning Specification](https://semver.org/)
- [Python Semantic Release Documentation](https://python-semantic-release.readthedocs.io/)
- [Conventional Commits](_docs/commit-conventions.md)
- [Process Workflow](_docs/process.md)
