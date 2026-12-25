# meridian-base-models

The model aliases every Meridian package shares, in `mars.toml`. meridian-base depends on it.

## Adding or changing a model

Each model is a `[models.<alias>]` entry in `mars.toml`. Define an alias with the bare canonical model ID and no `provider`, and let Mars resolve the runnable provider through
harness discovery. Set `provider` only when two providers serve the same model ID and Mars picks the wrong one.

```toml
[models.kimi]
harness = "opencode"
model = "kimi-k3"
```

Every agent choosing a model reads its `description` and `note` (`meridian spawn subagents`), so they say what the
model is like, never how to set its effort: profiles set effort, and advice there invites spawners to override it.
Keep effort advice for profile authors in a comment above the alias.

After changing a `[models.*]` entry, run `uv run scripts/models_table.py` to regenerate the README table; `--check`
fails when it is stale.

## Releasing

Dependents take any 0.1.x, so a patch reaches them without a release of their own. That makes a removed or renamed
alias a minor version: agents in other packages may still name it. A new alias, a new pattern or new words are a patch.
