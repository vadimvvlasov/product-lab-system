# Git Hooks Setup

## First-time Setup

After cloning this repository, configure git to use custom hooks:

```bash
git config core.hooksPath .githooks
```

This enables:
- **commit-msg hook**: validates conventional commits format before each commit
- Future hooks as they are added

## Verification

Test that hooks are working:

```bash
# Should fail with validation error
git commit --allow-empty -m "bad commit"

# Should succeed
git commit --allow-empty -m "test(hooks): verify hook setup"
```

If the first command succeeds (doesn't show validation error), hooks are not configured. Run the setup command above.

## Troubleshooting

### Hooks not running

```bash
# Check current hooks path
git config core.hooksPath

# Should output: .githooks
# If empty or different, run setup command
```

### Permission errors

```bash
# Make all hooks executable
chmod +x .githooks/*
```

### Bypass hooks (emergency only)

```bash
git commit --no-verify -m "emergency fix"
```

**Warning:** Bypassing commit-msg hook will break semantic versioning. Use only for fixing the hook itself or other exceptional cases.

## See Also

- `README.md` — hook descriptions and format rules
- `_docs/commit-conventions.md` — full conventional commits guide
- `_docs/versioning.md` — versioning workflow
