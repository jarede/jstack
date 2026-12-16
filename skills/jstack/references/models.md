# Models per role

Each jstack role runs on a model the operator chose once with `/setup-jstack`. The choices live in `~/.config/jstack/models.conf`, outside this repository, and in folder profiles under `~/.config/jstack/models.d/` (**Folder profiles** below). **Never pick a model yourself.** The cost is the operator's. `harness.md` (Dispatch) says how to spawn each kind of value.

## The file

```
# jstack models. One line per role. Delete a line to fall back to the default below.
# Values: claude:<opus|sonnet|haiku|fable>, opencode:<provider>/<model>[#variant], inherit.
# A list (comma-separated) spawns one agent per entry.
feature, refactoring: opencode:opencode-go/grok-4.7
bug-fix: opencode:opencode-go/grok-4.7
...
opencode fallback: opencode:opencode/ling-3.1-flash-free, opencode:opencode/mimo-v2.6-flash-free
```

## Roles and defaults

The defaults split work by model strength, as pstack does. Code delegates go to a fast code model through opencode. The hardest changes, prose, and judgment go to Claude Opus. Review panels pair the two families so a second opinion is a different model, not the same one twice.

| Role | Used by | Default |
|---|---|---|
| `feature, refactoring` | Feature and Refactoring code delegates | `opencode:opencode-go/grok-4.7` |
| `bug-fix` | Bug fix code delegates | `opencode:opencode-go/grok-4.7` |
| `perf-issue` | Perf issue code delegates | `opencode:opencode-go/grok-4.7` |
| `hillclimb` | Hillclimb code delegates | `opencode:opencode-go/grok-4.7` |
| `judgment and prose` | prose, review judgment, verdicts | `claude:opus` |
| `hardest tasks` | cross-cutting design, concurrency, subtle algorithms | `opencode:opencode-go/grok-4.7` |
| `arena runners` | **arena** candidates (list) | `opencode:opencode-go/grok-4.7, opencode:opencode-go/deepseek-v4.1-flash` |
| `arena cross-judge pool` | **arena** judge, tried in order, only entries from a family other than the parent's; skipped when none runs | `claude:opus, opencode:opencode-go/grok-4.7` |
| `swarm workers` | **swarm** workers | `opencode:opencode-go/grok-4.7` |
| `interrogate reviewers` | **interrogate** reviewers (list) | `claude:opus, opencode:opencode-go/grok-4.7` |

Code lines (`feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `hardest tasks`, `arena runners`, `swarm workers`) take any value the operator chose: `opencode:`, `claude:`, or `inherit`. Whatever the value, the parent never writes the code itself; it briefs and reviews the delegate.

## Looking up a role

1. Find the folder profile that matches the working directory (**Folder profiles** below). If it has a line for the role, use it.
2. Otherwise read the line in `models.conf` whose key equals the role name, followed by `:`. Trim spaces. A list means one agent per entry, and its length sets the fan-out.
3. No file, or no line for the role. Use the default above.
4. The operator named models for this run ("review with kimi and glm"). Those replace the whole role for this run only. Do not edit the file. A short name becomes a full id only when exactly one line of `opencode models` contains it. Otherwise ask.
5. Before the first `opencode:` dispatch in a session, confirm the id still exists with `opencode models | grep -x '<provider>/<model>'`, ignoring a `#variant` suffix. A missing id stops that role. Ask the operator once, covering every missing role, and suggest `/setup-jstack`. Never dispatch with only the valid part of a list unless the operator says so.

Without opencode (no `opencode` on `PATH`), skip every `opencode models` check above and resolve each `opencode:` value to `inherit`. Do not ask the operator to install opencode.

When a skill's text says "the `<role>` line", it means this lookup.

## Folder profiles

A folder profile sets models for every repository under one folder, such as an employer's projects. Each profile is one file in `~/.config/jstack/models.d/`, outside every repository, so colleagues are not affected:

```
path: ~/projetos/bistek
only: claude
feature, refactoring: claude:haiku
judgment and prose: claude:sonnet
interrogate reviewers: claude:sonnet, claude:opus
arena cross-judge pool:
opencode fallback:
```

- `path` is required. A profile matches when the repository root (`git rev-parse --show-toplevel`, or the working directory outside git) is that path or inside it, comparing at `/` boundaries after expanding `~` and resolving symlinks. Worktrees under the path match too. When several match, the longest path wins. Resolve the profile once per session and name it in the first reply that dispatches.
- Role lines and the `opencode fallback` line replace the same lines of `models.conf`. A line the profile leaves out falls through to `models.conf`, then to the default. A line with nothing after the colon means "none": an empty panel role stops that role and asks, an empty `arena cross-judge pool` skips the judge, and an empty `opencode fallback` stops on the first exhausted model.
- `only: claude` keeps the folder's code on Claude models. Every value a role resolves to, from any of the three sources, must be `claude:<alias>`, or `inherit` while the parent chat itself runs a Claude model. Any other value stops that role: ask the operator once, covering every such role, and suggest `/setup-jstack` for the profile. The operator naming models for a run (step 4 above) is held to the same rule. The `opencode fallback` chain never fires, so a model whose limit runs out stops its role. A skill that asks for a reviewer from another family (**show-me-your-work**) uses a different Claude alias and says the second opinion is from the same family.

## Fallback when a model's limit runs out

The `opencode fallback` line is an ordered list of `opencode:` values, chosen in `/setup-jstack`. It is not a role. It is the only case where jstack runs a model the role line did not name, and the operator chose it in advance.

```
opencode fallback: opencode:opencode/ling-3.1-flash-free, opencode:opencode/mimo-v2.6-flash-free
```

It applies only when an `opencode:` dispatch fails because the model's limit ran out: a free tier expired, a quota or usage cap was hit, credits ran out, or a rate limit that does not clear on a single retry. `harness.md` (**Dispatch failures**) says how to recognize it. Any other failure keeps its own rule, and an auth or unknown-model error still stops the role.

1. Mark the failed model exhausted for the rest of the session. Do not try it again in this session, in any role.
2. Take the first entry of `opencode fallback` that is not exhausted, still prints in `opencode models`, and is not already running in the same panel (a panel keeps distinct models). Re-dispatch the same brief on it, keeping the same title and log paths with a `-fb<N>` suffix.
3. A fallback swap does not count toward the two retries in **Dispatch failures**. A fallback that fails for its own limit is marked exhausted and the next entry is tried.
4. No line, an empty line, or every entry exhausted: stop that role and ask the operator once, covering every exhausted model, and suggest `/setup-jstack`.
5. Say which model replaced which in the reply that reports the role's result, so the operator sees the swap.

Entries are `opencode:` values or `claude:<alias>`. A `claude:` entry on this line is the operator's explicit choice for the last-resort swap. Without opencode the chain never fires, since no `opencode:` dispatch runs.
