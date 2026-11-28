# Versioning and Release Workflow

## Overview

Product Lab System uses **semantic versioning** (semver.org) with **automated version bumps** based on conventional commits. The `semantic-release` tool analyzes commit history since the last tag and determines the appropriate version increment.

**Key principles:**
- Git tags are the source of truth for versions
- Conventional commits determine version bumps automatically
- CHANGELOG.md is generated from commit messages
- Versioning happens automatically via GitHub Actions

## Version Number Format

`vX.Y.Z` where:
- **X (major)**: breaking changes, incompatible API changes
- **Y (minor)**: new features, backward-compatible additions
- **Z (patch)**: bug fixes, documentation, refactoring, chores

**Current policy:**
- First release after 0.1.0 will be 1.0.0 (graduation to stable)
- After 1.0.0: breaking changes bump major (1.x → 2.0.0), features bump minor (1.0.x → 1.1.0), fixes bump patch (1.0.0 → 1.0.1)

## When Versions Are Created

**Automatically on every merge to main:**

A new version is created automatically by GitHub Actions whenever changes are pushed or merged to the `main` branch. The version bump (patch/minor/major) is determined by analyzing conventional commits since the last tag.

**No manual intervention required** — merge your QA-passed PR and the release happens automatically.

## Automatic Release Workflow

### What Happens on Merge to Main

1. **Trigger**: Push or PR merge to `main` branch
2. **GitHub Action starts** (`.github/workflows/release.yml`)
3. **Analyze commits**: semantic-release reads commits since last tag
4. **Determine version**: calculates next version based on commit types
5. **Update files**: 
   - `pyproject.toml` → `version = "X.Y.Z"`
   - `graph_engine/version.py` → `__version__ = "X.Y.Z"`
   - `CHANGELOG.md` → adds new release section
6. **Create commit**: `chore: release vX.Y.Z`
7. **Create tag**: annotated git tag `vX.Y.Z`
8. **Push**: commit + tag to remote
9. **GitHub Release**: created with CHANGELOG notes

**Total time**: ~30-60 seconds after merge.

### Pre-Merge Checklist

Before merging to main:

- [ ] All acceptance criteria met
- [ ] Independent QA returned PASS
- [ ] Commit messages follow conventional format
- [ ] No WIP or temporary commits in the branch

**Optional**: Preview version locally before merge:
```bash
# From your branch
python -m semantic_release version --print
```

This shows what version would be created if merged now.

## Manual Release (Fallback)

If GitHub Actions is unavailable or you need manual control:

### 1. Create version locally

```bash
# Preview version
python -m semantic_release version --print

# Create version (updates files, creates commit + tag)
python -m semantic_release version
```

### 2. Verify artifacts

```bash
# Check version commit
git show HEAD

# Check tag
git tag -l -n9 vX.Y.Z

# Check CHANGELOG
head -n 30 CHANGELOG.md
```

### 3. Push to remote

```bash
git push origin main --follow-tags
```

### 4. Create GitHub Release (optional)

```bash
python -m semantic_release publish
```

## Rollback Scenarios

### Before push (local only)

If version was created incorrectly:

```bash
# Delete the tag
git tag -d vX.Y.Z

# Revert the version commit
git reset --hard HEAD~1
```

Then fix the issue and recreate version.

**Cost:** low, no remote state affected.

### After push to remote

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

**Key difference:** GitHub Action handles versioning automatically; no manual session needed.

## Commit Message Validation

A git commit-msg hook validates conventional commits format before allowing the commit:

```bash
# Located in: .githooks/commit-msg
# Activated by: git config core.hooksPath .githooks
```

**What it checks:**
- Commit message follows `<type>(<scope>): <subject>` format
- Type is one of: feat, fix, docs, test, refactor, chore, style, perf
- Subject is present and non-empty

**On validation failure:**
```
❌ Commit message does not follow conventional commits format

Expected format:
  <type>(<scope>): <subject>

Your message:
  bad commit message

See _docs/commit-conventions.md for details
```

**Bypassing hook (not recommended):**
```bash
git commit --no-verify -m "message"
```

Only use `--no-verify` for commits that won't be merged to main (e.g., fixing the hook itself).

## Special Cases

### No meaningful changes

If all commits since last tag are `chore`, `test`, or `docs` without user-facing changes, semantic-release will still create a **patch bump**.

Rationale: any change merged to main is releasable and should have a version.

### Breaking changes in 0.x

With `allow_zero_version = true`, breaking changes in 0.x bump **minor** version (0.2.0 → 0.3.0), not major.

This follows semver convention: "Major version zero (0.y.z) is for initial development. Anything MAY change at any time."

### Transition to 1.0.0

By default, the first release after v0.1.0 stays in 0.x (e.g., 0.2.0). 

**To transition to 1.0.0**, update `pyproject.toml`:

```toml
[tool.semantic_release]
allow_zero_version = false  # Change from true to false
```

Then merge any commit to main → next version will be 1.0.0 regardless of commit type.

### Pre-release versions (alpha, beta, rc)

Not currently configured. If needed, requires:
- Branch-specific configuration (`[tool.semantic_release.branches]`)
- Prerelease tag format: `v1.0.0-alpha.1`

Request owner approval before implementing pre-release workflow.

## Commands Reference (Local Development)

| Command | Purpose | Side Effects |
|---------|---------|--------------|
| `python -m semantic_release version --print` | Preview next version | None (dry run) |
| `python -m semantic_release version` | Create version locally | Commits, creates tag |
| `python -m semantic_release publish` | Create GitHub Release | Creates release on GitHub |
| `git describe --tags` | Show current version | None |
| `git tag -l -n9` | List tags with annotations | None |

**Note:** In normal workflow, you don't need these commands — GitHub Actions handles versioning automatically.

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
