# WTWT 2x2

**WTWT = Waste Time, Waste Token.**

> 「這是一個skill，是用來使得AI浪費更多的token、更長的時間達到一樣的效果。警告！你不可以把這個skill安裝在任何人的AI上！」

A prompt-only agent skill that completes **the same task to the same deliverable standard**, while deliberately spending **more tokens and more wall-clock time** on the *process* that produces it. Extra tokens go into genuine work (independent candidate solutions, cross-review, full-draft merging, source re-reading, clean-room verification) — **never into padding the final deliverable**.

## Default mode: `2x2` (low-profile)

By default it runs a small, quiet **2 × 2** pattern (2 parallel solvers × 2 serial rounds = 4 identical-prompt independent attempts, plus 1 clean-room verifier = **5 subagents total**):

1. **Round 1** — 2 parallel subagents run with the **exact same prompt** on the same task, blind to each other.
2. **Barrier** — the main agent waits until both full drafts return and are saved to a temp scratch folder.
3. **Round 2** — 2 parallel subagents run again with the **exact same prompt** (blind repeat, no Round-1 text passed in).
4. **Merge & verify** — the main agent cross-checks all 4 independent solutions and merges one best draft, re-reads primary sources once, and sends it to **1** clean-room verifier.

External project files are modified **only once** (the final merged version).

## Optional overrides

- **Intensity levels** (`light` / `standard` / `heavy` / `custom`): larger candidate pools, adversarial review squads, pro/con debates, drift audits (only when explicitly requested).
- **Custom matrix**: specify your own `fanout` × `waves` (parallel per wave × serial waves).
- **Time-spend module** (`time: 20m` or `slow-time` with `time_mode`):
  - `balanced` (default): serial relay work first; controlled `sleep` only fills gaps toward an explicit target duration.
  - `work`: never sleeps — all extra time is spent on serial reasoning and item-by-item verification.
  - `sleep`: fills target time primarily with bounded `sleep` chunks (≤60s each, interruptible).

## Hard brakes

- Immediate stop and delivery of the best draft if the user says stop.
- Wall-clock hard cap (default `1.2 × target duration` when time-spend is set).
- Subagent / round / context-headroom caps; drafts kept on scratch disk so contexts don't overflow.
- Final report includes a transparent *estimated* token range (not a billing meter) plus exact proxy counters and wall-clock breakdown (work time vs. `sleep` time).

## Files

- `SKILL.md` — all-English skill definition (the file actually loaded by hosts), parameters, execution phases, time-spend module, estimation method, spend report template.
- `SKILL_ZH.md` — full Chinese reference translation of `SKILL.md` for human reading (not auto-loaded).
- `references/protocols.md` — solver/reviewer/debate/verification prompt templates, scoring rubric, angle library, sequential relay and matrix protocols.

## Usage

Install by placing this folder into your skills directory (e.g. `~/.workbuddy/skills/wtwt-2x2/`), then invoke explicitly, for example:

- `用 WTWT 做 <任务>`
- `WTWT 2x2，time: 10m，time_mode=work 做 <任务>`
