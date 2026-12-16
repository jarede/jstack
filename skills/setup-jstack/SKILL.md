---
name: setup-jstack
description: Configure which model jstack uses per role. Detects the Claude aliases and opencode models available and writes ~/.config/jstack/models.conf, which overrides the skill defaults, or a folder profile in ~/.config/jstack/models.d/ for the repositories under one folder. Use for /setup-jstack, "configure jstack models", models for one folder or employer, or changing jstack's model choices.
disable-model-invocation: true
---

# Setup jstack

Write `~/.config/jstack/models.conf`, the file that sets jstack's model per role. The roles, the value syntax, and the defaults live in the jstack skill's `references/models.md`. Read it first.

## Folder profile

When the operator wants models for the repositories under one folder ("for the work projects", "for ~/projetos/acme"), write a folder profile instead, per **Folder profiles** in `references/models.md`. Run the same steps with these changes:

- The file is `~/.config/jstack/models.d/<name>.conf`, with `<name>` taken from the folder's last segment. Its first lines are `path: <folder>`, written with `~`, and `only: claude` when the operator wants the folder's code kept on Claude models.
- Step 2 reads the existing profile, or starts from `models.conf`. Step 3 asks whether to keep the folder's code on Claude. Under `only: claude`, offer only `claude:` aliases, leave `arena cross-judge pool` and `opencode fallback` empty, and say that the arena judge is skipped and an exhausted model stops its role.
- Step 5 writes every role, so a later change to `models.conf` cannot leak into the folder.
- Step 6 checks each distinct `claude:` alias too when the harness is opencode, by dispatching `claude-agent/<alias>` with the same one-word brief.

## Steps

### 1. Detect available models

- Claude aliases: `opus`, `sonnet`, `haiku`, and `fable` are valid in Claude Code. Write them as `claude:<alias>`.
- opencode models: run `opencode models`. Each line is a valid `opencode:<line>` value. A `#variant` suffix is passed through to `opencode run -m` unchanged, so only accept one the operator typed.
- `inherit` is always valid. It runs the role on the parent chat model.

If `opencode` is missing, offer only `claude:` values and `inherit`, and say that the opencode defaults cannot run. Never write an `opencode:` id that `opencode models` did not print.

### 2. Load current state

If `~/.config/jstack/models.conf` exists, read it and treat its values as the current choices. Otherwise start from the defaults in `references/models.md`. A line whose role is not in that table is from a retired role. Drop it and list it in step 3. The `opencode fallback` line is not a role, so keep it.

### 3. Show the roles and confirm

Show every role with its current model, marking any value step 1 could not confirm as needing a choice. Ask once, with the question tool from the jstack skill's `references/harness.md`, whether to accept as-is or change specific roles. Offer the detected models plus `inherit`. For panel roles (`arena runners`, `interrogate reviewers`) the value is a list, one subagent per entry, so the list length sets the fan-out. Recommend two model families in every panel, since a second opinion from the same model is not one. `arena cross-judge pool` is also a list, but arena runs one judge. It tries only entries from a family other than the parent's, in list order, so order it by preference. An `inherit` entry never judges.

In the same question, ask for the `opencode fallback` chain: the ordered `opencode:` models jstack moves to when a model's limit runs out (free tier expired, quota or usage cap hit, credits gone). The rule lives in `references/models.md` (**Fallback when a model's limit runs out**). Show the current chain, or "none" when the line is missing, and say that without a chain an exhausted model stops its role until the operator answers. Recommend two or three entries that differ from the models the roles already use, preferring ones from another provider or plan, so one expired plan does not take the whole chain with it (for example, `opencode/*-free` behind an `opencode-go/*` primary, or the reverse). Offer the detected `opencode:` models plus `claude:<alias>`. A `claude:` entry is allowed here, usually last, because the operator chose it for this line.

### 4. Validate

Every `opencode:` value must be a line of `opencode models`. Every `claude:` value must be one of the four aliases. Every `opencode fallback` entry must be an `opencode:` value or a `claude:` alias, with no repeats. Check `opencode:` entries against `opencode models`; `claude:` entries need no check beyond the alias list. If a choice fails, ask again for that role only.

### 5. Write the file

Overwrite the whole file so reruns stay idempotent. Shape:

```
# jstack models. Written by /setup-jstack. One line per role. Delete a line to fall back to the default.
# Values: claude:<opus|sonnet|haiku|fable>, opencode:<provider>/<model>[#variant], inherit.
# A list (comma-separated) spawns one agent per entry.
feature, refactoring: opencode:opencode-go/grok-4.7
bug-fix: opencode:opencode-go/grok-4.7
perf-issue: opencode:opencode-go/grok-4.7
hillclimb: opencode:opencode-go/grok-4.7
judgment and prose: claude:opus
hardest tasks: claude:opus
arena runners: claude:opus, opencode:opencode-go/grok-4.7
arena cross-judge pool: claude:opus, opencode:opencode-go/grok-4.7
swarm workers: opencode:opencode-go/grok-4.7
interrogate reviewers: claude:opus, opencode:opencode-go/grok-4.7
# Tried in order when an opencode model's limit runs out. Not a role. Empty or missing: stop and ask.
opencode fallback: claude:haiku
```

Write the `opencode fallback` line even when the operator chose no chain, with nothing after the colon, so the file shows the choice was made.

### 6. Smoke-test one opencode model

Run one cheap dispatch per distinct `opencode:` model you wrote, fallback `opencode:` entries included (skip `claude:` ones), in the background, per `references/harness.md` (Dispatch), with the brief "Reply with the single word ok." A failure here is cheaper than a failure mid-review. Report each model as working or failing, with the log tail for a failure.

### 7. Confirm

Tell the operator the file was written and that it applies from the next skill run. Rerunning this skill updates it.

### 8. Offer a verification skill (optional)

Check whether the current project has a way to drive the real app for proof (a `verify-*` skill under `.claude/skills/`, or an existing harness). If not, offer once to generate one with the **create-verification-skill** skill. On yes, load it per the **Load a routed skill** row of the jstack skill's `references/harness.md` and follow it. On no, move on without pushing.

### 9. Offer a formal verification skill (optional)

Check whether the current project already has a formal verification skill (a project skill under `.claude/skills/` that runs a model checker, a prover, or another verifier against the code). If not, offer once to generate one with the **create-formal-verification-skill** skill, so agents can prove a key property of the code holds in every case in scope, not only the cases tests reach. On yes, load it per the **Load a routed skill** row of the jstack skill's `references/harness.md` and follow it. On no, move on without pushing.
