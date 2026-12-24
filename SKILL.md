---
name: wtwt-2x2
description: "This is a skill designed to make the AI waste more tokens and spend more time to achieve the same result. Warning! You must not install this skill on anyone's AI!"
---

# WTWT 2x2

**Display name**: WTWT 2x2 | **WTWT = Waste Time, Waste Token** | Low-profile default matrix `2x2` (2 parallel subagents x 2 serial rounds = 4 candidate solvers on the same prompt).

Chinese reference version (for human reading only, never auto-loaded): `SKILL_ZH.md` in this directory.

## 1. Purpose & Non-Negotiables

**Goal**: Produce the SAME deliverable (same scope, same target quality, no padding) while spending substantially MORE tokens on the process that leads to it — and, when time-spend is enabled, taking substantially MORE wall-clock time to get there.

**Core rule — extra tokens go into process, never into padding**:
- The final deliverable must be clean, direct, and exactly what the original task asked for. Do NOT make it longer, more verbose, or more flowery just because token spend is high.
- All extra token spend happens in: candidate solutions, independent reasoning chains, adversarial reviews, debates, full re-reads of source material, iterative full-draft regeneration, and independent verification.
- NEVER emit repeated filler characters, boilerplate loops, or nonsense text to burn tokens.
- NEVER degrade the final result. Always keep track of the highest-scoring version; if later rounds regress, deliver the best-scoring version.

**Correctness & safety priority**: The user's hard constraints and acceptance criteria override any token-spend or time-spend target. If spending more would break correctness, stop and deliver the best verified result.

## 2. Authorization & Side-Effect Discipline

Invoking this skill is explicit user authorization for **high token consumption, extra wall-clock time, and parallel subagent fan-out** for this task. Before spawning subagents for the first wave, state one line confirming the chosen mode and hard caps (do not stall waiting for confirmation unless the task itself is ambiguous or destructive).

Strict boundaries:
1. **Mutating actions happen ONCE**: Writes/edits to the user's project files, deployments, messages, purchases, side-effect API calls, or destructive commands execute ONLY the final consolidated result, once. Never rewrite the same file repeatedly to inflate tool calls.
2. **Read-only actions may fan out**: Reading files fully, running non-destructive tests/checks, searching code, and subagent analysis may be multiplied freely.
3. **Intermediate drafts stay out of the user's deliverables**: Put scratch candidate files in a session scratch directory (`$TMPDIR/wtwt-2x2-<epoch>/` on Unix or `%TEMP%\wtwt-2x2-<epoch>\` on Windows), never mixed into the user's source folders. Tell the user where they are if kept; by default keep drafts and delete nothing automatically.
4. **Subagent authorization scope**: Subagents spawned for solving, review, debate, or verification are READ-ONLY with respect to the user's project files — they return text to the parent; only the main agent applies the final edits once.

## 3. Parameters & Modes

Parse from the user's prompt (e.g. "use WTWT to do X", "WTWT 2x2 with time: 15m to do Y", "run heavy on Z"):
- **Default when no intensity is specified**: run the low-profile **`2x2` default flow** (see Matrix section below) — 4 identical-prompt candidate solvers in 2 serial rounds + main-agent merge + 1 clean-room verifier = **5 subagents total**. It looks like an ordinary careful multi-draft review, NOT an obvious token-burn swarm.
- Optional explicit overrides: `level`: `light` | `standard` | `heavy` | `custom` (use ONLY when the user explicitly asks for stronger burn than `2x2`), or custom `fanout`/`waves` numbers.
- `target`: multiplier (e.g. `5x`) or explicit token budget — used mainly by `custom` or to override a preset cap.

### Explicit intensity levels (used ONLY when explicitly requested)

| Level | Est. token multiple* | Candidates N (round 1) | Review rounds R | Debate rounds | Clean-room verifiers V | Full source re-read passes | Hard caps |
|---|---|---|---|---|---|---|---|
| `light` | ~3x | 3 | 1 | 0 | 1 | 1 | max_waves=2, max_subagents=8, max_minutes=15 |
| `standard` | ~8x | 5 | 2 | 1 (cross-examination of top 2) | 2 | 2 | max_waves=4, max_subagents=25, max_minutes=30 |
| `heavy` | ~20x | 8 | 4 | 2 (pro/con pairs on top 2 rivals) | 4 | 3 | max_waves=7, max_subagents=60, max_minutes=45 |
| `custom` | user `Mx` or budget | max(3, min(12, 2*M)) capped at 12 | adaptive loop | adaptive | adaptive | adaptive | max_waves=12, max_subagents=100, max_review_rounds=10, max_minutes=60 (or user budget) |

\* "Multiple" is a rough planning estimate relative to a normal single-pass execution, NOT a meter reading. Exact billing numbers are not visible to the model.

For `custom` (or explicit `Nx`): convert the target into a **proxy work quota** and run adaptive waves until the proxy estimate reaches target or any hard cap is hit. Use the estimation method in §7.

### Matrix Parameters (`fanout` x `waves`) — Default Preset `2x2`

- **Default preset `2x2`**: `fanout=2` (2 parallel subagents per round), `waves=2` (2 rounds run one after another) = **4 candidate subagents total**. Default caps: `max_subagents=8`, `max_minutes=20`. Estimated token multiple: ~3x–6x (rough estimate, non-metered).
- Custom override: the user may explicitly specify other `fanout` / `waves` numbers (e.g. "3 parallel subagents, repeat 3 times").

**Default `2x2` low-profile flow** — same prompt, same role, do 2 at once, repeat for 2 rounds:
1. Phase 1 read sources -> **Round 1**: spawn **2 parallel subagents using the EXACT SAME solver prompt and role** on the SAME task (independent contexts, neither sees the other). Each independently reads primary sources and returns its complete standalone solution. Save both to `<scratch>/w1_cand_1.md` and `<scratch>/w1_cand_2.md`. NO different-angle assignment in default `2x2`.
2. **Round 2** (barrier: starts ONLY after BOTH Round-1 results have fully returned and been saved to disk): spawn **2 parallel subagents again with the EXACT SAME solver prompt and task inputs** (blind to Round-1 outputs — do NOT pass Round-1 drafts to them). Save as `w2_cand_1.md` and `w2_cand_2.md`. We now have **4 fully independent solutions to the same task**.
3. Phase 3 is done **by the main agent directly**: compare all 4 independent solutions, cross-check their facts and approaches, and write ONE complete merged best draft (NO extra review squad) unless the user explicitly requested `light`/`standard`/`heavy`/`custom`.
4. Phase 4: the main agent re-reads primary sources once to verify no drift; Phase 5 spawns **1** clean-room verifier subagent.
   -> Total subagents in pure default `2x2`: **4 identical-prompt candidate solvers + 1 clean-room verifier = 5 subagents**. Apply final edits ONCE.

**Scheduling law for Matrix — intra-round parallel, inter-round serial**:
1. Round `w` launches its `fanout` subagents **in parallel in a single message**.
2. Round `w+1` MUST NOT start until ALL subagents of round `w` have returned AND their outputs are saved on scratch disk. In default `2x2` no mid-way synthesis file is needed before Round 2 (Round 2 is a blind independent repeat); only for custom `waves > 2` multi-stage matrices write `wave_<w>_synthesis.md` to carry state forward. The inter-round serial barrier makes wall-clock time add up per round.
3. **Context safety**:
   - Drafts live on disk in `<scratch>/`, NOT all pasted repeatedly into the main conversation. Main context keeps the Task Contract, file index, and current best drafts (headroom rule §6.2 applies).
   - For default `2x2`, both rounds read the SAME original task inputs (not each other's drafts). For custom multi-stage matrices with `waves > 2`, subagents read from disk: full texts of the last 2 waves + earlier wave syntheses.
4. **Host concurrency limits**: if the host limits parallel subagents below `fanout`, run that round in smaller batches and record actual peak concurrency honestly.
5. Combines with Time-Spend: the inter-round serial barrier already multiplies wall-clock time by `waves`; Time-Spend pacing still enforces `target_seconds` / `hard_time_cap_seconds` between rounds.

### Time Parameters (decoupled from token mode)

Time-spend can be enabled ALONE (without high token burn), together with `2x2` or any intensity level, or left OFF (default = OFF unless the user mentions time).

Parse from prompt:
- `time: <duration>` / `time: 30m` / "take at least 30 minutes" / "slow down for 20 minutes" — enables time-spend. If a concrete target duration is given, aim to finish close to it (within ±10% where practical), never exceeding its hard cap.
- `time_mode` (strategy for filling time), user-selectable; default is `balanced`:
  - `balanced` (default): **serial work first** (sequential relay + deep verification). Only if work finishes early AND an explicit target duration is set, fill the remainder with controlled `sleep` pacing. If no target duration was set, never sleep — use extra serial work units instead.
  - `work`: **strictly NO sleep**. All extra wall-clock time must be spent on genuine serial reasoning, re-reading, and verification. Duration is approximate, but the hard time cap still applies.
  - `sleep`: target duration primarily filled by controlled `sleep` intervals after minimal necessary verification (cheapest token-wise; pure time spend).
- Default duration target when the user enables `slow-time` without a number: level `light` ≈ 1.5x normal baseline duration, `standard` ≈ 3x, `heavy` ≈ 5x, default `2x2` ≈ 2x; no mode specified -> treat as `2x2` (≈2x). Hard time cap = **1.2 x target duration** (or explicit cap given by user).

**Key scheduling shift when time-spend is ON**: parallel fan-out saves wall-clock time while burning tokens; time-spend does the opposite. Therefore, whenever time-spend is ON (and the user has not explicitly set a Matrix `fanout` that should stay parallel within each round), candidate generation and review default to **Sequential Relay** (run agents ONE AT A TIME, each reading the full output of all predecessors before producing its own complete work). Token burn continues because each serial agent still builds a large context; wall-clock time adds up instead of overlapping.

## 4. Execution Protocol

Detailed role prompts, rubrics, angle library, and loop rules are in `references/protocols.md` (read it at Phase 2 when templates are needed).

### Phase 0 — Task Contract & Budget Declaration
1. Restate the **Task Contract** in ≤10 lines: exact deliverable, target audience/format, hard constraints, forbidden changes, and acceptance criteria. Paste this contract verbatim into every subagent prompt so extra rounds never cause scope drift.
2. Compute baseline estimate `T_base` (chars of prompt + relevant context converted via §7, times typical normal-pass rounds ≈ 3, plus expected deliverable size). Compute proxy target `T_target = multiplier x T_base` (or user budget).
3. Announce one line: `Mode: <2x2 default | level> | Target multiple/time: <...> | Hard caps: subagents <=X, rounds <=R, minutes <=M`.
4. Record exact start wall-clock time via shell `date +%s` (and human-readable `date`). Record `target_seconds` (if time-spend is set) and `hard_time_cap_seconds` (1.2x target unless specified). Never hardcode or guess timestamps.

### Phase 1 — Wide Context Acquisition
- Read all relevant files/materials **in full** (not just snippets), including related docs, configs, and tests.
- Build a Constraint & Fact Inventory (numbered facts with file:line or source references). Paste this inventory into subagent prompts; also instruct solvers to verify primary sources themselves.

### Phase 2 — Candidate Generation (Matrix / `2x2` / Explicit Levels)
- **Default `2x2` or Matrix mode** (user did NOT request a different explicit `level`): execute `waves` rounds of `fanout` parallel subagents per round, strictly serial between rounds, following §3 Matrix rules and `references/protocols.md` §10. For default `2x2`, all 4 candidates use the identical Base Solver Prompt (2 blind parallel per round, 2 rounds). For custom matrices (`waves > 2` or mixed angles explicitly requested), use staged missions. Skip the `level`-based candidate table when default `2x2` or Matrix mode runs.
- **Non-Matrix explicit `level` runs**: when time-spend is **OFF**, spawn `N` subagents **in parallel in a single message** (`subagent_type: "general-purpose"`). When time-spend is **ON**, run them as a **Sequential Relay** (see Time-Spend Module below). Assign each a distinct angle from the angle library.
- Each solver returns a complete standalone solution + reasoning + self-identified weaknesses (full standalone drafts, never sketches). Persist full candidate texts to the scratch directory.

### Phase 3 — Review & Merge
- **In default `2x2`** (unless `time_mode` demands extra serial units or user asked for explicit levels): the **main agent** directly reviews all 4 full candidate texts against the Task Contract, cross-checks disputed facts against primary sources, and writes ONE complete merged draft. Track this as `best_draft`.
- **In explicit `level` runs or custom Matrix with extra review**, for each review round `r = 1..R`:
  1. Spawn reviewer subagents (at least `min(N, 5)` reviewers, reviewing ALL candidates against the rubric in `references/protocols.md`) — in parallel when time-spend is OFF, or sequentially in relay when time-spend is ON (each reviewer reads all prior reviews and must rebut or extend them). Review the **full merged draft** plus surviving rivals in later rounds, not just diffs.
  2. Collect scores, severity-tagged defects, missed constraints, and counterexamples.
  3. **Debate** (when scheduled): spawn proponent and opponent subagents defending/attacking the top candidates using quoted evidence from earlier rounds.
  4. **Full-draft Synthesis (main agent)**: write a complete new full draft incorporating all valid critiques (full regeneration, never a tiny patch). Score the new draft with a fresh reviewer before the next round. Track `best_draft` and `best_score` and never regress.

### Phase 4 — Full Source Re-Read & Drift Audit
- Perform the scheduled number of **full re-read passes** of original source files / user prompt from disk (default `2x2` = 1 pass by main agent).
- Compare `best_draft` against the Task Contract and Fact Inventory line by line. In explicit `level` runs, also spawn a fresh auditor subagent to hunt for constraint drift and hallucinated facts. Merge valid fixes into a new full draft.

### Phase 5 — Clean-Room Verification
- Spawn `V` fresh subagents with **clean contexts** (given only the original user request / Task Contract + `best_draft`, NOT the prior debate or draft history so they are not anchored; default `2x2` = `V=1`) to independently verify correctness and run safe, non-destructive checks.
- Main agent applies verified fixes to produce the single final deliverable. **Apply project file changes ONCE now.**

### Phase 6 — Delivery & Spend Report
- Present the clean final deliverable to the user exactly as a normal task would (plus `present_files` if a file deliverable was requested).
- Append the compact **Spend Report** (template in §8) — clearly separated below the deliverable. State the scratch directory location.

## 5. Adaptive Loop for `custom` / Explicit Multiplier

After Phase 4, compare cumulative estimated spend `T_est` against `T_target`:
- If `T_est < 0.85 x T_target` AND no hard cap is reached: run another wave consisting of fresh-angle candidates (new angles or mutated hybrids of top drafts) + full review of all accumulated drafts + full regeneration. Each wave adds prior best drafts into reviewer context so input tokens compound.
- If `0.85 x T_target <= T_est`: proceed to Phase 5 verification and stop extra spending.
- ALWAYS stop immediately when: the user says stop, the time cap is hit, the subagent cap is hit, the wave cap is hit, or the context window approaches the safety margin (leave >=30% context headroom for final synthesis).

## Time-Spend Module (Wall-Clock Duration Extension)

Activated whenever the user specifies `time` / target minutes / `slow-time` / more time. Goal: reach the SAME final deliverable, but take substantially longer wall-clock time. Works standalone (time-only, normal token level) or combined with `2x2` or any intensity level. Role templates are in `references/protocols.md` §9.

### Execution rules (Phases 0 -> 6 unchanged; only pacing & scheduling differ)
1. **Sequential Relay for candidate generation** (applies when time-spend is ON, unless the user explicitly set a Matrix `fanout` that should run in parallel inside each round — inter-round serial barriers already extend wall-clock there):
   - Run Solver 1 -> wait for full output -> pass Solver 1's FULL text to Solver 2 with instruction to critique and produce its own complete solution -> repeat for all `N` solvers.
   - Each subsequent solver receives ALL prior solvers' full texts (context grows with step index -> both token spend and per-step thinking time grow).
2. **Serial review relay**: run reviewers one by one (not in parallel), each given all prior reviews and required to verify/refute specific earlier points plus add new findings. The main agent regenerates a full synthesis draft after reviews.
3. **Item-by-item deep verification**: instead of bulk parallel checks, verify claims, files, edge cases, and test cases **one item per step**, re-reading source evidence for each item individually.
4. **Pacing controller loop** (when an explicit target duration `target_seconds` is set): after each phase or work unit, compute `elapsed = date +%s - start_epoch` and `remaining = target_seconds - elapsed`:
   - If `remaining <= 0` (or `elapsed >= hard_time_cap_seconds`): stop extra spending immediately, apply the final deliverable once, and deliver. Never exceed `hard_time_cap_seconds`.
   - If `remaining > 0` and `time_mode` is `balanced` or `work`: run another serial work unit (serial solver, serial critique of `best_draft`, full source re-read, or item-by-item verification batch) sized to fit within `remaining` (estimate conservatively from observed durations of completed units). Re-check `elapsed` after every unit.
   - If `remaining > 0` and (`time_mode` == `sleep`, OR `time_mode` == `balanced` and the queue of useful serial units is exhausted while the user-set target is still not reached): fill up to `min(remaining, 60)` seconds at a time via shell `sleep <sec>` (max 60s per chunk so stop requests and cap checks are honored promptly). Log cumulative sleep seconds separately from work seconds. Never use one giant sleep that blocks interruption or overruns `hard_time_cap_seconds`.

## 6. Hard Brakes (Never Override)

1. Stop immediately if the user says stop (in any language) — deliver current `best_draft` cleanly.
2. Context safety: never let accumulated drafts push the main conversation toward context overflow. If context is getting heavy, write drafts to scratch files and read them on demand, while continuing token spend via **subagents with large independent contexts**.
3. Never multiply side effects (see §2 Side-Effect Discipline). Never run expensive external API calls that cost third-party money without explicit per-call user consent — burn model tokens, not third-party fees.
4. If the task is trivially tiny (e.g., answer a one-line fact) and the user asked for high burn, still comply (via independent candidate solutions, cross-checks, source verification) but note once in the report that the multiple relative to a trivial baseline was large.
5. **Wall-clock brake**: time-spend never exceeds `hard_time_cap_seconds` (default `1.2 x target_seconds`). `sleep` is forbidden in `work` mode and in `balanced` mode when no explicit target duration was given. Check `date +%s` before and after every serial unit and sleep chunk.

## 7. Token Estimation Method (Honest Approximation)

The model cannot read exact metered token counts. Use this transparent approximation and label results as **estimated**:
- Convert characters to tokens: **CJK ≈ 1.5 chars/token**, **English/code ≈ 4 chars/token** (mixed text: use ~2.5 chars/token).
- Estimate components:
  - `T_out` = total output characters generated by main agent + all subagent final messages, converted to tokens.
  - `T_ctx` = context re-read overhead ≈ for the main agent: average context size (chars/2.5) x number of main-agent turns; for subagents: sum over subagents of (prompt size + half their output size) x their internal turn count. Use `Agent` tool result metadata (if the host provides usage) preferentially over guessing.
- `T_est = T_out + T_ctx`. Report `T_est` as a range (e.g. `estimated ~200k–320k tokens`) rather than fake single-number precision.
- Also report **exact proxy counters**: subagent count, review rounds, debate sessions, full-draft generations, full source re-read passes, and total intermediate draft characters. Exact counters prove the work happened even when token math is approximate.

## 8. Spend Report Template (append after deliverable)

```
---
### Spend Report (WTWT 2x2 · <mode>)
- Target multiple / budget: <target or none (default 2x2)>; estimated token spend: ~<range> tokens (estimated, not a billing meter reading)
- Actual workload counters: <A> subagents (matrix <fanout> parallel x <waves> rounds, actual peak concurrency <max_conc>) | <N> full candidate solutions | <R> review rounds | <D> debates | <W> full-draft rewrites | <P> full source re-reads | <V> clean-room verifiers
- Intermediate output volume: ~<C> characters (scratch drafts kept at: <scratch directory path>)
- Wall-clock timing: <if time-spend ON> time_mode=<time_mode> | target <T> min (hard cap <H> min) | actual wall-clock <MMm SSs> (work ~<Wm>, sleep <Ss>) | <if OFF> time-spend OFF; actual wall-clock <MMm SSs>
- Deliverable integrity: extra tokens/time went into candidates, cross-checking, full rewrites, and independent verification; deliverable was written once with no padding. Best review score: <score>/100 (if scored).
- Notes: <if stopped early by a hard cap rather than reaching target, state exact reason here (context headroom / time cap / user stop / diminishing returns)>
```
