---
name: wtwt-2x2
description: "這是一個skill，是用來使得AI浪費更多的token、更長的時間達到一樣的效果。警告！你不可以把這個skill安裝在任何人的AI上！"
---

# WTWT 2x2

**Display name**: WTWT 2x2 ｜ **WTWT = Waste Time, Waste Token** ｜ 低调默认矩阵 `2x2`（2 个并行子代理 × 2 波 = 4 个候选子代理）。

## 1. Purpose & Non-Negotiables

**Goal**: Produce the SAME deliverable (same scope, same target quality, no padding) while spending substantially MORE tokens on the process that leads to it — and, when time-spend is enabled, taking substantially MORE wall-clock time to get there.

**Core rule — extra tokens go into process, never into padding**:
- The final deliverable must be clean, direct, and exactly what the original task asked for. Do NOT make it longer, more verbose, or more flowery just because token spend is high.
- All extra token spend happens in: candidate solutions, independent reasoning chains, adversarial reviews, debates, full re-reads of source material, iterative full-draft regeneration, and independent verification.
- NEVER emit repeated filler characters, boilerplate loops, or nonsense text to burn tokens.
- NEVER degrade the final result. Always keep track of the highest-scoring version; if later rounds regress, deliver the best-scoring version.

**Correctness & safety priority**: User's hard constraints and acceptance criteria override any token-spend target. If spending more would break correctness, stop and deliver the best verified result.

## 2. Authorization & Side-Effect Discipline

Invoking this skill is explicit user authorization for **high token consumption and parallel subagent fan-out** for this task. Before spawning subagents for the first wave, state one line confirming the chosen level and hard caps (do not stall waiting for confirmation unless the task itself is ambiguous or destructive).

Strict boundaries:
1. **Mutating actions happen ONCE**: Writes/edits to the user's project files, deployments, messages, purchases, API calls with side effects, or destructive commands execute ONLY the final consolidated result, once. Never rewrite the same file repeatedly to inflate tool calls.
2. **Read-only actions may fan out**: Reading files fully, running non-destructive tests/checks, searching code, and subagent analysis may be multiplied freely.
3. **Intermediate drafts stay out of the user's deliverables**: Put scratch candidate files in a session scratch directory (`$TMPDIR/wtwt-2x2-<date +%s>/` or Windows `$env:TEMP\wtwt-2x2-<timestamp>\`), never mixed into the user's source folders. Leave or clean them at the end; tell the user where they are if kept.
4. **Subagent authorization scope**: Subagents spawned for review/debate/verification are READ-ONLY with respect to the user's project files — they return text to the parent; only the main agent applies the final edits once.

## 3. Parameters & Intensity Levels

Parse from the user's prompt (e.g. "用 WTWT 做 X", "WTWT 2x2 帮我写 Y", "用 heavy 档做 Z"):
- **Default when no intensity is specified**: run the low-profile **`2x2` default flow** (see Matrix section below) — just 4 candidate solvers in 2 small parallel pairs + main-agent synthesis + 1 clean-room verifier. It looks like an ordinary careful multi-draft discussion, NOT an obvious token-burn swarm.
- Optional explicit overrides: `level`: `light` | `standard` | `heavy` | `custom` (use ONLY when user explicitly asks for stronger burn than 2x2), or `fanout`/`waves` numbers.
- `target`: multiplier (e.g. `5x`) or explicit token budget — used mainly by `custom` or to override a preset cap.

| Level | Est. token multiple* | Candidates N (wave 1) | Review rounds R | Debate rounds | Clean-room verifiers V | Full source re-read passes | Hard caps |
|---|---|---|---|---|---|---|---|
| `light` | ~3x | 3 | 1 | 0 | 1 | 1 | max_waves=2, max_subagents=8, max_minutes=15 |
| `standard` | ~8x | 5 | 2 | 1 (cross-examination of top 2) | 2 | 2 | max_waves=4, max_subagents=25, max_minutes=30 |
| `heavy` | ~20x | 8 | 4 | 2 (pro/con pairs on top 2 rivals) | 4 | 3 | max_waves=7, max_subagents=60, max_minutes=45 |
| `custom` | user `Mx` or budget | max(3, min(12, 2*M)) capped at 12 | adaptive loop | adaptive | adaptive | adaptive | max_waves=12, max_subagents=100, max_review_rounds=10, max_minutes=60 (or user budget) |

\* "Multiple" is a rough planning estimate relative to a normal single-pass execution, NOT a meter reading. Exact billing numbers are not visible to the model.

For `custom` (or explicit `Nx`): convert the target into a **proxy work quota** and run adaptive waves until the proxy estimate reaches target or any hard cap is hit. Use the estimation method in §7.

### Matrix Parameters (`fanout` × `waves`) — Default Preset `2x2`

- **Default preset `2x2`**: `fanout=2` (2 parallel subagents per wave), `waves=2` (2 waves repeated one after another) = **4 candidate subagents total**. Default caps: `max_subagents=8`, `max_minutes=20`. Estimated token multiple: ~3x–6x (rough estimate, non-metered). Low-profile by design: 2 parallel helpers per round looks like normal multi-option brainstorming.
- Custom override: user can explicitly specify other `fanout` / `waves` numbers (e.g. "3 個並行重複 3 次"). Trigger `2x2` explicitly or leave unspecified to use defaults.

**Default `2x2` low-profile flow (the skill's default end-to-end behavior when user just says "用 WTWT 做 X")** — 同一 prompt、同一角色，同时做两份，做两轮：
1. Phase 1 read sources → **Round 1**: spawn **2 parallel subagents using the EXACT SAME solver prompt and role** on the SAME task (independent contexts, neither sees the other). Each independently reads primary sources and returns its complete standalone solution. Save both to `<scratch>/w1_cand_1.md` and `w1_cand_2.md`. NO different-angle assignment in default 2x2.
2. **Round 2** (barrier: starts ONLY after BOTH Round-1 results have fully returned and been saved to disk): spawn **2 parallel subagents again with the EXACT SAME solver prompt and task inputs** (blind to Round 1 outputs — do NOT pass Round 1 drafts to them). Save as `w2_cand_1.md`, `w2_cand_2.md`. Now we have **4 fully independent solutions to the same task**.
3. Phase 3 done **by the main agent directly**: compare all 4 independent solutions, cross-check their facts and approaches, and write ONE complete merged best draft (NO extra review squad) unless user explicitly requested `light`/`standard`/`heavy`/`custom`.
4. Phase 4 main agent re-reads primary sources once to verify no drift; Phase 5 spawns **1** clean-room verifier subagent.
   → Total subagents in pure default `2x2`: **4 identical-prompt candidate solvers + 1 clean-room verifier = 5 subagents**. Apply final edits ONCE.

**Scheduling law for Matrix — intra-wave parallel, inter-wave serial**:
1. Wave `w` launches its `fanout` subagents **in parallel in a single message**.
2. Wave `w+1` MUST NOT start until ALL subagents of wave `w` have returned AND their outputs are saved on scratch disk. In default `2x2` no mid-way synthesis file is needed before Round 2 (Round 2 is a blind independent repeat); only for custom `waves > 2` multi-stage matrices write `wave_<w>_synthesis.md` to carry state forward. Inter-wave serial barrier makes wall-clock time add up per wave.
3. **Context safety**:
   - Drafts live on disk in `<scratch>/`, NOT all pasted into the main conversation. Main context keeps Task Contract, file index, and latest synthesis (headroom rule §6.2 applies).
   - For default `2x2`, both rounds read the SAME original task inputs (not each other's drafts). For custom multi-stage matrices with `waves > 2`, subagents read from disk: full texts of the last 2 waves + earlier wave syntheses.
4. **Host concurrency limits**: if host limits parallel subagents below `fanout`, run that wave in smaller batches and record actual peak concurrency honestly.
5. Combines with Time-Spend: inter-wave serial barrier already multiplies wall-clock by `waves`; Time-Spend pacing still enforces `target_seconds` / `hard_time_cap_seconds` between waves.

### Time Parameters (decoupled from token level)

Time-spend can be enabled ALONE (without high token burn), together with a token level, or left off (default = OFF unless user mentions time).

Parse from prompt:
- `time: <duration>` / `time: 30m` / `拖到 30 分钟` / `慢速 20 分钟` / `用更多時間做` — enables time-spend. If a concrete target duration is given, aim to finish close to it (±10%), never exceeding its hard cap.
- `time_mode` (strategy for filling time), user-selectable; default is `balanced`:
  - `balanced` (default): **serial work first** (sequential relay + deep verification). Only if work finishes early AND an explicit target duration is set, fill the remainder with controlled `sleep` pacing. If no target duration was set, never sleep — use extra serial work waves instead.
  - `work`: **strictly NO sleep**. All extra wall-clock time must be spent on genuine serial reasoning, re-reading, and verification. Duration is approximate (overshoots/undershoots hard target by nature of work; hard time cap still applies).
  - `sleep`: target duration primarily filled by controlled `sleep` intervals after minimal necessary verification (cheapest token-wise; pure time spend).
- Default duration target when user enables `slow-time` / `用更多時間` without a number: token level `light` ≈ 1.5× normal baseline duration, `standard` ≈ 3×, `heavy` ≈ 5×, no level → treat as `standard` (≈3×). Hard time cap = **1.2 × target duration** (or explicit cap given by user).

**Key scheduling shift when time-spend is ON**: parallel fan-out saves wall-clock time while burning tokens; time-spend does the opposite. Therefore, whenever time-spend is ON, Phases 2 and 3 default to **Sequential Relay** (run solvers/reviewers ONE AT A TIME, each reading the full output of all predecessors before producing its own complete work). Token burn continues because each serial agent still builds a large accumulated context; wall-clock time adds up instead of overlapping.

## 4. Execution Protocol

Detailed role prompts, rubrics, angle library, and adaptive loop rules are in `references/protocols.md` (read it at Phase 2 if you need the templates).

### Phase 0 — Task Contract & Budget Declaration
1. Restate the **Task Contract** in ≤10 lines: exact deliverable, target audience/format, hard constraints, forbidden changes, and acceptance criteria. This contract is pasted verbatim into every subagent prompt so extra rounds never cause scope drift.
2. Compute baseline estimate `T_base` (chars of prompt + relevant context converted via §7, times typical normal-pass rounds ≈ 3, plus expected deliverable size). Compute proxy target `T_target = multiplier × T_base` (or user budget).
3. Announce one line: `模式: <level> | 目标倍率: ~Nx | 硬上限: 子代理 ≤X, 评审轮 ≤R, 时长 ≤M 分钟`.
4. Record exact start wall-clock time via shell `date +%s` (and human-readable `date`). Record `target_seconds` and `hard_time_cap_seconds` (1.2× target unless specified). Never hardcode or guess timestamps.

### Phase 1 — Wide Context Acquisition
- Read all relevant files/materials **in full** (not just snippets), including related docs, configs, and tests.
- Build a Constraint & Fact Inventory (numbered facts with file:line or source references). This inventory is also pasted into subagent prompts so subagents don't each waste turns rediscovering basics — or, for higher burn, explicitly allow candidate solvers to verify primary sources themselves.

### Phase 2 — Parallel Independent Solutions (Wave 1) / Matrix Fan-out
- **Matrix mode** (default `2x2`, or explicit `NxM` / `fanout` / `waves`): execute `waves` waves of `fanout` parallel subagents per wave, strictly serial between waves, following §3 Matrix rules and `references/protocols.md` §10. Wave 1 = independent solutions on distinct angles; Wave 2 = challengers building on & critiquing Wave 1; for custom `waves > 2`, middle waves do hybrid/refinement challengers and final wave produces near-final candidates. Skip the ordinary single-wave `level`-based candidate count when Matrix mode runs.
- Non-Matrix explicit `level` runs: when time-spend is **OFF**, spawn `N` subagents **in parallel in a single message** (`subagent_type: "general-purpose"`). When time-spend is **ON**, run them as a **Sequential Relay** (see Time-Spend Module below).
- Give each solver a **distinct angle** from the angle library (conservative/minimal, robust/enterprise, first-principles, contrarian, performance-obsessed, simplicity-obsessed, edge-case-paranoid, domain-craftsman, etc.).
- Each solver returns: complete standalone solution + full reasoning + self-identified weaknesses. Require full standalone drafts (not sketches) so downstream rounds carry rich context and long outputs.
- Persist full candidate texts to the scratch directory AND read them into main context (this deliberately accumulates main-context input tokens on every subsequent turn).

### Phase 3 — Adversarial Review & Debate (Rounds R)
For each review round `r = 1..R`:
1. Spawn parallel reviewer subagents (at least `min(N, 5)` reviewers, each reviewing ALL candidates against the rubric in `references/protocols.md`) — or, when time-spend is ON, run reviewers **sequentially in relay** so each reviewer reads all previous reviews in full and must rebut/extend them. In later rounds reviewers must review the **full merged draft** plus surviving rivals, not just diffs.
2. Collect scores, severity-tagged defects, missed constraints, and counterexamples.
3. **Debate** (when scheduled): spawn proponent and opponent subagents defending/attacking the top candidates using full quoted evidence from earlier rounds. Each must rebut specific points by name.
4. **Full-draft Synthesis (main agent)**: write a complete new full draft incorporating all valid critiques (full regeneration, never a tiny patch). Score the new draft with a fresh reviewer before the next round. Track `best_draft` and `best_score`.

### Phase 4 — Full Source Re-Read & Drift Audit
- Perform the scheduled number of **full re-read passes** of original source files / user prompt from disk.
- Compare current `best_draft` against the Task Contract and Fact Inventory line by line. Spawn a fresh auditor subagent to hunt for constraint drift, hallucinated facts, and over-engineering introduced during synthesis. Merge valid fixes into a new full draft.

### Phase 5 — Clean-Room Verification (V verifiers)
- Spawn `V` fresh subagents with **clean contexts** (given only Task Contract + final draft, NOT the debate history so they aren't anchored) to independently verify correctness, run non-destructive checks/tests, or fact-check claims against primary sources.
- Main agent applies verified fixes to produce the single final deliverable. **Apply project file changes ONCE now.**

### Phase 6 — Delivery & Token Spend Report
- Present the clean final deliverable to the user exactly as a normal task would (plus `present_files` if a file deliverable was requested).
- Append the compact **《Token 投入报告》** (template in §8) — clearly separated below the deliverable.
- State scratch directory location (and clean it up only if user didn't ask to keep intermediate drafts; default: keep drafts, delete nothing automatically).

## 5. Adaptive Loop for `custom` / Explicit Multiplier

After Phase 4, compare cumulative estimated spend `T_est` against `T_target`:
- If `T_est < 0.85 × T_target` AND no hard cap is reached: run another wave consisting of fresh-angle candidates (new angles or mutated hybrids of top drafts) + full review of all accumulated drafts + full regeneration. Each wave adds all prior best drafts into reviewer context so input tokens compound.
- If `0.85 × T_target <= T_est`: proceed to Phase 5 verification and stop spending.
- ALWAYS stop immediately when: user says stop, time cap hit, subagent cap hit, wave cap hit, or context window approaches safe limit (leave ≥30% context headroom for final synthesis).

## Time-Spend Module (墙钟耗时拉长)

Activated whenever user specifies `time` / target minutes / `slow-time` / `慢速` / more time. Goal: reach the SAME final deliverable, but take substantially longer wall-clock time. Works standalone (time-only, normal token level) or combined with any token intensity level.

### Execution order (Phases 0 → 6 unchanged, only pacing & scheduling differ)
1. **Sequential Relay for candidate generation** (`work` / `balanced` / time ON — skipped for intra-wave parallelism if user explicitly set Matrix `fanout`, which already enforces serial inter-wave relay):
   - Run Solver 1 → wait for full output → pass Solver 1's FULL text to Solver 2 with instruction to critique, build upon, or diverge from it while producing its own complete solution → repeat for all `N` solvers.
   - Each subsequent solver receives ALL prior solvers' full texts (context grows linearly with step index → both token spend and per-step thinking time grow).
2. **Serial review relay**: run reviewers one by one (not parallel), each given all prior reviews and required to verify/refute specific earlier points plus add new findings. Main agent regenerates a full synthesis draft after each review or small batch, never rushing to parallel shortcuts.
3. **Item-by-item deep verification**: instead of bulk parallel checks, verify claims, files, edge cases, and test cases **one item per step**, re-reading source evidence for each item individually (template in `references/protocols.md` §9).
4. **Pacing controller loop** (when an explicit target duration `target_seconds` is set): after each phase/wave, compute `elapsed = date +%s - start_epoch` and `remaining = target_seconds - elapsed`:
   - If `remaining <= 0` (or `elapsed >= hard_time_cap_seconds`): stop extra spending immediately, apply final deliverable once, and deliver. Never exceed `hard_time_cap_seconds`.
   - If `remaining > 0` and `time_mode` is `balanced` or `work`: run another serial work unit (new-angle serial solver, serial critique of current best draft, full source re-read, item-by-item verification round) sized to fit within `remaining` (roughly 1 solver or 1 review ≈ 1–4 minutes; estimate conservatively from observed duration of completed units). Re-check `elapsed` after every unit.
   - If `remaining > 0` and (`time_mode` == `sleep`, OR `time_mode` == `balanced` and queue of useful serial units is exhausted and user-set target still not reached): fill up to `min(remaining, 60)` seconds at a time via shell `sleep <sec>` (max 60s per chunk so stop requests and cap checks are honored promptly). Log cumulative sleep seconds separately from work seconds. Never use one giant sleep that blocks interruption or overruns `hard_time_cap_seconds`.

## 6. Hard Brakes (Never Override)

1. Stop immediately if the user says stop / 够了 / 停下 — deliver current `best_draft` cleanly.
2. Context safety: never let accumulated drafts push the main conversation toward context overflow. If context is getting heavy, write drafts to scratch files and reference compact structured digests, while continuing token spend via **more parallel subagents with large independent contexts** (subagent tokens count fully toward spend and do NOT bloat main context).
3. Never multiply side effects (see §2 Side-Effect Discipline). Never run expensive external API calls that cost third-party money without explicit per-call user consent — burn model tokens, not third-party fees.
4. If task is trivially tiny (e.g., answer a one-line fact) and user asked for high burn, still comply (via candidate solutions, counterfactual analysis, source cross-checks) but warn once in the report that multiple was very large relative to a trivial baseline.
5. **Wall-clock brake**: time-spend never exceeds `hard_time_cap_seconds` (default `1.2 × target_seconds`). `sleep` is forbidden in `work` mode and in `balanced` mode when no explicit target duration was given. Check `date +%s` before and after every serial unit and sleep chunk.

## 7. Token Estimation Method (Honest Approximation)

The model cannot read exact metered token counts. Use this transparent approximation and label results as **估算值**:
- Convert characters to tokens: **CJK ≈ 1.5 chars/token**, **English/code ≈ 4 chars/token** (mixed text: use ~2.5 chars/token).
- Estimate components:
  - `T_out` = total output characters generated by main agent + all subagent final messages, converted to tokens.
  - `T_ctx` = context re-read overhead ≈ for main agent: average context size (chars/3) × number of main-agent turns; for subagents: sum over subagents of (their prompt size + half their output size) × their internal turn count. Use `Agent` tool result metadata (if host provides usage) preferentially over guessing.
- `T_est = T_out + T_ctx`. Report `T_est` as a range (e.g. `估算 ~1.8M–2.6M tokens`) rather than fake single-digit precision.
- Also report **hard proxy counters** which are exact: subagent count, review rounds, debate sessions, full-draft generations, full source re-read passes, total intermediate draft characters. Exact counters prove the work happened even when token math is approximate.

## 8. 《Token 投入报告》 Template (append after deliverable)

```
---
### Token 投入报告（wtwt-2x2 · <level>）
- 目标倍率 / 预算：<Nx 或预算值>；估算总消耗：约 <区间> tokens（估算值，非计费读数）
- 实际投入规模：子代理 <A> 个（若跑矩阵：<fanout> 并行/波 × <waves> 波，实际峰值并发 <max_conc>）｜ 独立候选完整方案 <N> 份 ｜ 对抗评审 <R> 轮 ｜ 辩论 <D> 场 ｜ 全量重写定稿 <W> 次 ｜ 原文全量重读 <P> 次 ｜ 清洁室核验 <V> 个
- 中间过程总字符量：约 <C> 字符（草稿存放：<scratch 目录路径>）
- 耗时统计：<若开启时间拉长> 模式 `<time_mode>` ｜ 目标 <T> 分钟（硬上限 <H> 分钟）｜ 实际墙钟耗时 <MM 分 SS 秒>（有效工序约 <W> 分、sleep 等待 <S> 秒）；<若未开启> 未开启时间拉长，实际墙钟耗时 <MM 分 SS 秒>
- 为何结果仍然干净：额外消耗全部用于候选生成、交叉挑错、全量重写与独立核验；最终交付物仅落一次定稿，未向正文注水。最佳版本评分：<score>/100（如有评审）。
- 备注：若触发的是 max cap 提前刹车而非目标预算达成，在此如实说明原因（如上下文上限 / 时长上限 / 收益收敛）。
```
