# CineGen Eval Suite

An automated quality gate for prompt packages. Runs the upstream validators in sequence plus CineGen-specific checks, and produces a single pass/fail verdict with a per-check breakdown.

Load this reference when:
- Finalizing a prompt package before sending to generation
- Running CI on a new skill contribution
- Debugging a prompt that was refused or produced a bad take

---

## Suite Overview

The CineGen Eval Suite is a wrapper that calls existing validators in a defined order. It does not duplicate their logic — it sequences them and aggregates the results. The underlying checks are owned by their respective scripts and references.

**Execution order** (all checks must pass for the suite to pass):

| Step | Check | Tool | Failure blocks? |
|---|---|---|---|
| 1 | Schema validation | `scripts/schema_check.py` | Yes |
| 2 | Skill link validation | `scripts/validate_skills.py` | Yes |
| 3 | Shot table lint | `scripts/shot_table_check.py` | Yes |
| 4 | Prompt lint (anti-slop) | `scripts/prompt_lint.py` | Yes |
| 5 | Moderation pre-screen | `scripts/moderation_prescreen.py` | Yes |
| 6 | Continuity chain check | `scripts/continuity_chain_check.py` | Yes |
| 7 | Multilingual coverage | `scripts/language_coverage.py` | Warn only |
| 8 | Behavior contract | `scripts/behavior_contract_check.py` | Yes |
| 9 | Source registry freshness | `scripts/source_registry_check.py` | Warn only |
| 10 | CineGen shot coherence | (see below) | Yes |
| 11 | CineGen palette carry | (see below) | Warn only |
| 12 | CineGen router record | (see below) | Warn only |

A check marked "Warn only" does not block the suite but is included in the report. A check marked "Yes" blocks the suite on any failure.

---

## Running the Suite

```bash
# Full suite on the current repo
python scripts/validate_repo.py . --cinegen

# Suite on a single prompt file
python scripts/prompt_lint.py <path/to/prompt.md> --strict
python scripts/shot_table_check.py <path/to/prompt.md>
python scripts/moderation_prescreen.py <path/to/prompt.md>

# Full CI run (same as GitHub Actions)
python -m pytest tests/ -x -q
```

The `--cinegen` flag activates the three CineGen-specific checks (steps 10–12). Without it, only the upstream checks run.

---

## CineGen Shot Coherence Check (Step 10)

Checks every shot block in a prompt for the five coherence rules:

1. **Axis rule**: the camera does not cross the axis between two people between adjacent shots without an on-axis shot or an established walk
2. **Identity lock**: each principal's physical description is present in every shot where they appear
3. **Light lock**: the same named light source is in every shot; a source change is a motivated event
4. **Action count**: no shot has more than one primary action
5. **Ending containment**: the last frame of every shot is a held state, not a pending outcome

**Failure output format**:

```
SHOT COHERENCE FAIL — Clip C01, Shot 3
  Rule violated: identity_lock
  Description: "she" appears in Shot 3 without a physical description
  Shot 1 description: "thirties, dark hair tied back, white overalls stained with paint"
  Fix: repeat the physical description in Shot 3's lock line
```

---

## CineGen Palette Carry Check (Step 11)

If a palette specification is active (a `palette_id` is set in the project state), checks every lock line for the values listed in `carry_in_lock_line`.

**Warning output format**:

```
PALETTE CARRY WARN — Clip C03, Shot 2
  Missing: dominant_color ("deep blue-grey")
  Lock line present: yes
  Fix: add "walls deep blue-grey" to the lock line of Shot 2
```

This is a warning, not a block, because the palette carry depends on the user's decision about visual consistency. The user may have intentionally changed the color in a specific clip.

---

## CineGen Router Record Check (Step 12)

If a routing record is expected (a `cinegen-router.yaml` is present), checks that every clip in the prompt package has a routing record with:
- `surface_primary` set to a known surface
- `routing_reason` present
- `prompt_primary_word_count` within the surface's word budget

**Warning output format**:

```
ROUTER RECORD WARN — Clip C02
  Missing: surface_primary
  Fix: run surface routing for this clip and add a routing record
```

---

## Reading the Eval Report

The suite produces a report in this format:

```
CineGen Eval Suite — [repo path]
Timestamp: [ISO datetime]
Version: v7.0.0

RESULTS:
  schema_check              PASS
  validate_skills           PASS
  shot_table_check          PASS
  prompt_lint               PASS
  moderation_prescreen      PASS
  continuity_chain_check    PASS
  language_coverage         WARN  (3 languages missing quickstart)
  behavior_contract         PASS
  source_registry_freshness WARN  (api-status.md > 90 days old)
  shot_coherence            FAIL  (1 violation — see below)
  palette_carry             WARN  (2 clips missing dominant_color in lock line)
  router_record             WARN  (1 clip missing routing record)

VERDICT: FAIL

FAILURES:
  shot_coherence — Clip C01, Shot 3: identity_lock violation
  [full failure output]

WARNINGS (non-blocking):
  [full warning output]
```

A `FAIL` verdict means at least one blocking check failed. The report names every failure. Fix all failures and re-run before sending any clip to generation.

A `WARN` verdict means all blocking checks passed but warnings are present. The suite passes, but warnings should be reviewed before shipping.

---

## CI Integration

The CineGen Eval Suite runs in GitHub Actions on every push via `.github/workflows/validate-skills.yml`. The workflow:

1. Installs pinned dependencies from `requirements-validation.lock`
2. Runs `python -m pytest tests/ -x -q` (all tests including CineGen tests)
3. Runs `python scripts/validate_repo.py . --cinegen` (all validators including CineGen checks)
4. Fails the workflow on any blocking check failure
5. Posts the eval report as a workflow artifact

No prompt change is considered validated until CI passes.

---

## Related References

| Situation | Load |
|---|---|
| Shot table rules | [references/shot-table.md](shot-table.md) |
| Anti-slop lexicon | [references/anti-slop-lexicon.md](anti-slop-lexicon.md) |
| Moderation pre-screen | [references/moderation-prescreen.md](moderation-prescreen.md) |
| Palette carry spec | [references/cinegen-directors-palette.md](cinegen-directors-palette.md) |
| Router record format | [references/cinegen-multi-model-router.md](cinegen-multi-model-router.md) |
| Continuity QC | [references/continuity-qc.md](continuity-qc.md) |
| Validation guide | [docs/VALIDATION.md](../docs/VALIDATION.md) |
