# meridian-base-models

The model names Meridian's agents use, such as `opus` or `neon`: which model each one means, and what it is
good at. It ships no agents or skills.

[meridian-base](https://github.com/haowjy/meridian-base) depends on it, so a project that uses `meridian-base`
already has these names. The list lives in its own package so a new model reaches every project without a release of
the packages in between, and so a tool can use the names alone.

## Models

Each name means the newest model its pattern matches, or the model it pins. Agents pick models from these
descriptions.

<!-- models-table:start -->
| Alias | Description |
|---|---|
| `astra` | Persistent toward a result it can check, with strong 3D and spatial sense. |
| `carbon` | Complex coding, math and science over long runs, and long-form fiction; costs more than neon. |
| `deepseek` | Cheap; good at bounded repo changes and bulk drafting. |
| `fable` | The deepest judgment on whether a design is right at all. Slowest, and heavy on tokens. |
| `flash-lite` | Fast, very cheap worker for small, focused subagent tasks in bulk. |
| `glm` | Open-weight; strong at fiction and roleplay over long sessions and at backend, repo-scale coding, middling at frontend UI and design taste. |
| `glm-flash` | Cheapest open-weight worker: bounded searches, summaries and tool loops. |
| `grok` | Long-horizon coding and knowledge work. |
| `haiku` | Summaries, classification, notes and light parallel subagents. |
| `helium` | Fast, cheap worker for agentic coding, UI builds and tool loops. |
| `hy4-flash` | Fast and cheap at short-context prose: cold reads and drafting. |
| `kimi` | Long coding and research over large inputs; good at frontend. |
| `luna` | Cheap general worker for bounded implementation, exploration and summaries. |
| `muse` | Coding and computer use on simpler and UI tasks. |
| `neon` | Literal; strongest at layout and structural organization (information density, willing to delete), weaker at blank-slate visual styling. |
| `opus` | Careful, with strong taste, design judgment, and visual/spatial reading; fits new work into what is already there. |
| `sol` | Brute strength on long, hard technical work and math. |
| `sonnet` | Daily implementation, frontend polish, documents and bounded review. |
| `terra` | Fast computer use and clear technical writing. |
<!-- models-table:end -->

## Install

Only a project without `meridian-base` needs this:

```bash
meridian mars add haowjy/meridian-base-models
```

## Change what a name means

Set it in your own config, which wins over this package key by key. In `~/.mars/config.toml` it applies to all your
projects, and in a project's `mars.toml` to that project:

```toml
[models.opus]
model = "claude-opus-5-5"
```

To stop using a model, see
[Disable models, labs, or providers](https://github.com/haowjy/mars-agents/blob/main/docs/config/choosing-models.md#disable-models-labs-or-providers).
