# WTWT 2x2 — Protocols, Prompts & Rubrics

Load this reference when executing Phases 2–5 of `wtwt-2x2` (WTWT = Waste Time, Waste Token). Copy prompt templates verbatim where possible; replace `<...>` placeholders. Always paste the **Task Contract** and (when available) **Constraint & Fact Inventory** into every prompt.

---

## 1. Angle Library for Candidate Solvers (give each solver a different angle)

1. **Minimalist** — smallest correct solution, zero speculative features, tight reasoning.
2. **Enterprise / Robustness-first** — defensive design, error handling, failure recovery, explicit assumptions.
3. **First-principles** — derive from fundamentals, ignore conventions, question every default assumption.
4. **Contrarian** — deliberately reject the obvious mainstream approach; build the strongest case for an unconventional method.
5. **Edge-case-paranoid** — design around worst-case inputs, boundary conditions, scale limits, race conditions.
6. **Craft / Quality-of-execution** — optimize elegance, readability, structure, and domain best practices.
7. **Performance / Efficiency-first** — minimize latency, resource use, and operational friction.
8. **User-advocate** — optimize strictly for end-user outcome and usability, challenge the literal wording where intent differs.
9. **Hybrid-forger** — explicitly combine strengths of two named earlier drafts into a superior whole (useful in adaptive waves).
10. **Red-team-author** — write a candidate whose main goal is to survive the specific defects found in round r-1.
11. **Alternative-stack / Alternative-paradigm** — solve via a different framework, methodology, structure, or medium.
12. **Audit-first** — solve by deriving a verification checklist FIRST, then constructing the solution backwards from it.

---

## 2. Candidate Solver Prompt Template

```
You are Candidate Solver #<k>, working independently on a task where multiple independent solutions will be compared and merged.

TASK CONTRACT (verbatim, non-negotiable):
<task_contract>

CONSTRAINT & FACT INVENTORY:
<inventory>

YOUR ASSIGNED ANGLE: <angle_name> — <angle_description>

RULES:
- You are READ-ONLY on the user's project files. Do NOT edit, create, or delete project files. Return all work in your final message.
- You may read source files in full to ground your solution in primary facts. Cite file:line or source for factual claims.
- Produce a COMPLETE, standalone, deliverable-grade solution — NOT an outline or sketch. Write it out in full as if you were shipping it.
- Include after the solution a section "REASONING & TRADEOFFS" explaining why you chose this approach, what alternatives you rejected, and a section "SELF-CRITIQUE" listing the 3–8 weakest points of your own solution honestly.
- Length is not penalized; incomplete solutions are. Aim for thoroughness.
```

Parallel invocation rule: issue all `N` `Agent` calls together in ONE tool-call block (same response) with `subagent_type: "general-purpose"` so they execute concurrently. Name each with `name: "solver-<k>"` if naming is supported.

---

## 3. Scoring Rubric & Reviewer Prompt

### Rubric (total 100 points)
| Axis | Weight | What to check |
|---|---|---|
| Correctness | 30 | Factually/logically right, runs or works as claimed, no math/code errors |
| Contract fidelity | 25 | Satisfies every explicit constraint in Task Contract; no scope creep, no omissions |
| Completeness | 15 | Covers all parts of the deliverable, edge cases handled where relevant |
| Verifiability / grounding | 15 | Claims backed by real sources / tests, no hallucinated APIs, citations, or data |
| Economy & clarity of deliverable | 15 | Clean, non-bloated final deliverable; right format and tone (NOT penalized for process length) |

Severity tags for defects:
- `BLOCKER` — wrong answer, violates a hard constraint, or unusable as delivered.
- `MAJOR` — substantive gap, unsupported claim, missing case, or structural flaw.
- `MINOR` — style, wording, minor cleanup, non-critical polish.

### Reviewer Prompt Template (parallel reviewers: vary reviewer lens per instance)
Reviewer lenses cycle through: (a) domain correctness hawk, (b) contract-lawyer (literal constraint audit), (c) skeptical practitioner (real-world usability), (d) devil's advocate (find the single strongest reason this draft is wrong).

```
You are Adversarial Reviewer #<r> (lens: <lens>) in round <round_no>.

TASK CONTRACT:
<task_contract>

CONSTRAINT & FACT INVENTORY:
<inventory>

CANDIDATES TO REVIEW (full texts follow):
<candidate_1_full>
<candidate_2_full>
... (include ALL candidates / current best_draft in full)

YOUR JOB:
1. Score EACH candidate 0–100 using this weighted rubric: Correctness 30, Contract fidelity 25, Completeness 15, Verifiability 15, Deliverable economy/clarity 15. Give per-axis subscores.
2. List every defect you find with severity tag [BLOCKER]/[MAJOR]/[MINOR], quoting the exact offending text and explaining WHY it fails.
3. Hunt specifically for: hallucinated facts or sources, violations of hard constraints, scope creep, hidden assumptions, and edge cases that break the solution.
4. Name ONE element worth stealing from each candidate even if its overall score is low.
5. Conclude with a ranking and which candidate (or which hybrid combination) should be the next base draft.
Be ruthless and specific. Generic praise is a failure of your role. READ-ONLY: do not modify project files.
```

---

## 4. Debate Protocol (cross-examination & pro/con)

When scheduled, run **proponent vs opponent pairs** in parallel:
- Pair per rivalry: Proponent defends Draft A against Draft B; Opponent attacks Draft A and defends Draft B. Instruct each to **rebut specific quoted points from the latest review reports by name/number**, not to make generic arguments.
- Debate prompt skeleton:

```
CONTEXT: TASK CONTRACT + FACT INVENTORY + Full Draft A + Full Draft B + Latest Review Reports (verbatim).
ROLE: You are the <Proponent of Draft A | Opponent of Draft A>.
1. Write a direct, evidence-backed argument citing exact quotes from the drafts, reviews, and primary sources (re-read primary sources if needed to prove your point).
2. Answer the specific attacks raised against your side in the review reports one by one — concede where the attack is genuinely correct, refute with proof where it is wrong.
3. Propose the 3 highest-impact concrete edits (quoted before/after text) that would resolve this rivalry.
```

After all debate pairs return, main agent synthesizes a **complete new full draft** (`best_candidate_v<r>`), then sends it + Task Contract to 1–2 fresh reviewers to score it on the same rubric. Update `best_draft` only if score ≥ previous best (or clearly fewer BLOCKER/MAJOR defects).

---

## 5. Full Re-Read & Drift Audit Prompt

```
You are a Drift Auditor with fresh eyes. Do NOT trust the synthesis narrative; check primary sources yourself.

TASK CONTRACT (original, authoritative): <task_contract>

CURRENT BEST DRAFT (full): <best_draft_full>

YOUR JOB (READ-ONLY on project files):
1. Independently re-read the original source files / user prompt from disk (listed below): <source_paths>
2. Verify EVERY factual claim, file path, API, number, and requirement reference in the current draft against primary sources. Quote source evidence for any mismatch.
3. Detect scope drift: features added that were never asked for, deliverable bloat, tone drift, format mismatch, or accidental weakening of a hard constraint across iterations.
4. Output: (a) verified-OK checklist, (b) defects with exact replacement text, (c) a corrected complete draft ONLY if changes are needed; otherwise confirm "DRAFT CLEAN".
```

---

## 6. Clean-Room Verifier Prompt (Phase 5 — anchor-free)

```
You are an independent verifier with NO prior context about how this draft was created.

ORIGINAL TASK (verbatim from user): <original_user_request>

FINAL DRAFT TO VERIFY: <final_draft_full>

TASKS:
1. Judge this draft fresh as if it were the very first attempt: does it fully and directly answer the original task?
2. Run any SAFE, non-destructive verification available (syntax check, dry-run, unit test in a temp directory, link/format check, arithmetic re-computation). Never modify user project files.
3. Report PASS / FAIL per criterion, exact reproduction steps for any failure, and minimal concrete fix text.
```

---

## 7. Adaptive Wave Template (for `custom` / `Nx` targets not yet met)

When `T_est < 0.85 × T_target` and caps allow, run one additional wave:
1. Spawn `K = max(3, min(8, current_subagents_remaining_cap))` new solvers using unused angles OR `Hybrid-forger` assigned specific pairs of existing top drafts.
2. Run 1 review round where reviewers receive ALL surviving drafts (best from prior waves + new candidates) in full — this increases reviewer input tokens substantially.
3. Main agent produces a complete regenerated synthesis (full length, never a diff).
4. Recompute `T_est` and check caps before deciding on another wave.

---

## 8. Scratch File Layout

Write intermediate artifacts to `<scratch>/`:
- `contract.md` — Task Contract & Fact Inventory
- `w1_cand_<k>.md` — full candidate k of wave 1
- `review_r<r>_<j>.md` — reviewer j report in round r
- `debate_<topic>_<side>.md` — debate outputs
- `draft_v<r>.md` — full synthesized draft after round r (this is where `best_draft` is tracked)
- `final.md` — final clean deliverable before single-pass application to target path

---

## 9. Sequential Relay & Time-Pacing Prompts (for Time-Spend Module)

Use these whenever time-spend is ON. Run ONE agent call at a time, wait for it to finish, then start the next.

### Sequential Solver Relay Prompt (Solver #k, k ≥ 2)
```
You are Sequential Solver #<k> in a relay chain. Earlier solvers have ALREADY completed their work; you are starting only now after reading all of them.

TASK CONTRACT (verbatim, non-negotiable):
<task_contract>

CONSTRAINT & FACT INVENTORY:
<inventory>

ALL PRIOR SOLVERS' COMPLETE SOLUTIONS (in chronological order, read each in full):
<prior_solution_1_full>
...
<prior_solution_{k-1}_full>

YOUR ASSIGNED ANGLE: <angle_name> — <angle_description>

RULES (READ-ONLY on project files):
1. Do NOT rush to repeat what predecessors already said. For EACH prior solver above, write a substantive response addressing its specific arguments and quoting its exact text: what holds up, what fails, what it missed, and whether its evidence survives re-reading primary sources.
2. Independently re-read the relevant primary source files yourself before accepting prior claims. Cite file:line for every correction you make to prior solvers.
3. Then write YOUR OWN COMPLETE, standalone, deliverable-grade solution in full — explicitly integrating what survived critique and fixing what failed. Do not write an outline; write the full deliverable.
4. Append: (a) "POINT-BY-POINT REBUTTAL / AGREEMENT LOG" covering every prior solver, (b) "REMAINING UNRESOLVED TENSIONS" listing issues still open for reviewers.
Length and thoroughness are valued. Never skip sections to save time.
```

### Sequential Reviewer Relay Prompt (Reviewer #j in round r)
```
You are Sequential Reviewer #<j> in review round <r>, lens <lens>. You run AFTER <j-1> earlier reviewers; their full reviews are below.

TASK CONTRACT: <task_contract>

DRAFT(S) UNDER REVIEW (full text): <current_best_draft_and_survivors_full>

PRIOR REVIEWERS IN THIS ROUND (full reports): <prior_reviews_this_round_full>

YOUR JOB (READ-ONLY):
1. Audit the prior reviews themselves: which of their criticisms are actually valid (prove with quoted draft text or source evidence), and which are wrong, nitpicky, or based on misreading? Rebut false criticisms explicitly.
2. Add NEW defects they all missed (with [BLOCKER]/[MAJOR]/[MINOR] tags and exact quotes).
3. Score the current best draft 0–100 on the weighted rubric (Correctness 30, Contract fidelity 25, Completeness 15, Verifiability 15, Deliverable economy/clarity 15).
4. Produce a complete, rewritten improved draft incorporating only the verified-valid fixes (full text, no diffs).
```

### Item-by-Item Deep Verification (serial, one item per step)
- Extract a numbered verification queue from the best draft: every factual claim, file path, number, formula, edge-case requirement, and acceptance criterion → typically 15–40 items.
- Process ONE item at a time in strict serial order (optionally dispatch a single subagent per item with no shared context so each re-reads sources fresh):
  `Verify item #<i>/<total> ONLY: "<claim_or_requirement>". Re-read its primary source(s) on disk, recompute if numeric, and return: VERDICT (PASS/FAIL/UNVERIFIABLE) + quoted evidence + exact fix text if FAIL. Do not review any other item.`
- After every 5 items (or after each item when items are heavyweight), main agent updates a running verified log in context and regenerates corrected draft text if fixes accumulated. Always check `date +%s` against `hard_time_cap_seconds` before starting the next item.

### Time-Pacer Loop (reference logic for main agent)

```text
start = date +%s                  # recorded at Phase 0
sleep_total = 0
unit_times = []                   # observed durations of completed serial units

loop:
  now = date +%s
  elapsed = now - start
  if elapsed >= hard_time_cap_seconds:
      break  -> finalize immediately with current best_draft
  if explicit_target_given and elapsed >= target_seconds:
      break  -> target reached, finalize immediately
  remaining_target = (explicit_target_given) ? (target_seconds - elapsed) : INFINITE

  if time_mode == "sleep" and explicit_target_given:
      chunk = min(60, remaining_target, hard_time_cap_seconds - elapsed)
      if chunk > 0: run `sleep <chunk>`; sleep_total += chunk
      continue

  pick next serial work unit U from queue:
      priority order: [serial solver relay (new angle)] -> [serial reviewer relay on best_draft]
                      -> [item-by-item verification batch] -> [full source re-read + drift audit]
                      -> [adversarial debate pair run SERIALLY (pro first, then con reading pro's full text)]
  estimate u_dur from unit_times median (fallback 120s)
  if time_mode in ("balanced", "work") and explicit_target_given and u_dur > remaining_target + 15:
      # remaining gap too small for a whole work unit
      if time_mode == "balanced":
          run `sleep <min(60, remaining_target)>` chunk(s); continue
      else:
          run a SMALL bounded unit (single quick source re-check) or break if only seconds left; continue

  t0 = date +%s
  run U (complete, full-text, never truncated just to save time)
  t1 = date +%s
  unit_times.append(t1 - t0)
  update best_draft if improved (never regress)

finalize: record end = date +%s, compute elapsed, work_time ≈ elapsed - sleep_total
```

---

## 10. Matrix Protocol — Default `2x2` (2 parallel × 2 waves = 4 candidate solvers)

Default preset `2x2`: `fanout=2`, `waves=2` (`max_subagents=8`, `max_minutes=20` unless user overrides or sets a time-spend cap). Designed to look like ordinary careful brainstorming, not a swarm.

### `2x2` Plan (same prompt, 2 in parallel x 2 rounds = 4 independent solutions)

Use ONE shared **Base Solver Prompt** (same role, same instructions, NO assigned angle differences) for all 4 solver calls:

```
You are a Solver working independently on a task.

TASK CONTRACT (verbatim, non-negotiable):
<task_contract>

CONSTRAINT & FACT INVENTORY:
<inventory>

RULES:
- You are READ-ONLY on the user's project files. Do NOT edit, create, or delete project files. Return all work in your final message.
- Read and verify primary source files in full yourself. Cite file:line or source for factual claims.
- Produce ONE COMPLETE, standalone, deliverable-grade solution — NOT an outline or sketch. Write it out in full as if you were shipping it.
- Append a brief section "REASONING & SELF-CRITIQUE" explaining key tradeoffs and listing the 3–5 weakest points of your own solution honestly.
```

| Round | Slots | How to run | Inputs |
|---|---|---|---|
| Round 1 | 2 parallel `Agent` calls issued in ONE message | Both receive the **identical** Base Solver Prompt (only optional slot label differs); blind to each other | Task Contract + Fact Inventory; read primary sources themselves |
| — (barrier) | main agent only | Wait until BOTH Round-1 outputs have returned; save `w1_cand_1.md` and `w1_cand_2.md` to `<scratch>/`. Do NOT synthesize yet and do NOT pass W1 text to Round 2 | — |
| Round 2 | 2 parallel `Agent` calls issued in ONE message | Both receive the **identical** Base Solver Prompt again (blind repeat of same task); save `w2_cand_1.md`, `w2_cand_2.md` | Same Task Contract + Fact Inventory (same inputs as Round 1) |
| Final merge | main agent only | Read/compare all 4 independent solutions (from context; files on disk for backup), cross-verify claims, pick best elements, write ONE full merged draft | All 4 drafts |

Why this fits WTWT: 4 independent complete attempts on the SAME task with the SAME prompt naturally diverge in reasoning paths and wording (stochastic model sampling); comparing 4 real solutions and merging the best parts is genuine extra work, and 2 serial rounds double the solver wall-clock stage without looking like an artificial pipeline.

For custom `fanout=F, waves=M` requested explicitly by the user: W1 = independent solutions, W(M) = final near-final candidates, middle waves = hybrid/refinement challengers reading full texts of last 2 waves + all earlier `wave_*_synthesis.md` files.

### Custom Matrix Solver Prompt Template (ONLY for user-requested custom matrices with `waves > 2` or mixed angles — default `2x2` uses the Base Solver Prompt above)
```
You are Solver [wave <w>, slot <s>/<fanout>] in a multi-wave overkill matrix.

TASK CONTRACT (verbatim):
<task_contract>

CONSTRAINT & FACT INVENTORY:
<inventory>

PRIOR WORK ON DISK — you MUST read these files in full with your Read tool before solving:
<explicit list of file paths per the sliding window rule: full texts of last 2 waves + all earlier wave syntheses>

YOUR ANGLE / MISSION FOR THIS WAVE: <angle_or_wave_focus>

RULES:
- READ-ONLY on the user's project files. Never edit project files. Write your full output ONLY in your final message (main agent handles saving to scratch).
- Re-read primary sources yourself where needed; cite file:line evidence. Do not merely average prior drafts — take a clear position.
- Produce a COMPLETE, deliverable-grade full solution (never an outline), followed by "WHY THIS BEATS PRIOR WAVES" (cite specific prior wave numbers and quote what you improved on) and "REMAINING RISKS" (3–6 items).
```

### Wave Inter-Step (main agent between waves — strictly serial barrier)
1. Collect ALL `fanout` results of wave `w`; write each to `<scratch>/w<w>_cand_<s>.md`. If a subagent failed/errored (e.g. context or rate limit), retry it ONCE at reduced input window (latest 1 wave + syntheses only); if still failing, log failure and proceed without faking it.
2. Check `date +%s` against `hard_time_cap_seconds` and subagent cap. If exceeded → skip remaining waves, run final verification on best so far, and deliver.
3. For default `2x2`: skip synthesis between rounds — once both Round-1 drafts are saved on disk, launch Round 2 immediately (blind repeat with identical prompt). Only for custom matrices with `waves > 2`: write `<scratch>/wave_<w>_synthesis.md` (main agent directly, or 1 synthesizer subagent for huge drafts) — a COMPLETE best synthesis of wave `w` PLUS `OPEN_DEFECTS` and `BEST_FRAGMENTS` index — and save it to disk before launching wave `w+1`.
4. For custom `waves > 2` only: update running `best_draft` (score wave synthesis vs previous best; never regress). Final merge of the 4 drafts in `2x2` happens after Round 2 in Phase 3 by the main agent.

After final wave: proceed to Phase 4 full source re-read & drift audit → Phase 5 clean-room verification → Phase 6 single-pass final application & report (reporting `fanout`, `waves`, actual total subagents spawned, peak concurrency achieved, and any failed/retried slots honestly).


