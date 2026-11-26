---
name: cinegen-storyboard-studio
description: "This skill should be used when creating a full prompt package from a screenplay excerpt, treatment, brief, or multi-scene idea — including scene breakdown, floor plans, shot tables, prompt compilation, surface routing, and delivery spec. Use for multi-shot or multi-scene projects requiring a complete deliverable package."
license: MIT
user-invocable: true
tags: [cinegen, storyboard, screenplay, pipeline]
metadata:
  version: "7.0.0"
  parent: "diginexai-cinegen"
---

# CineGen Storyboard Studio

## Intent

Turn a treatment, screenplay excerpt, brief, or multi-scene idea into a complete prompt package: scene breakdown, floor plans, shot tables, prompt compilation, surface routing, and delivery spec. This skill wraps the upstream sequence engine and adds CineGen pipeline scaffolding that connects scene breakdown → geometry check → prompt compilation → surface routing into a single workflow.

A full pipeline that takes a treatment, screenplay excerpt, brief, or idea and delivers a complete prompt package: scene breakdown → floor plans → shot tables → prompt compilation → surface routing → delivery spec.

This skill wraps the upstream `seedance-sequence` engine and adds the CineGen layers on top. Every upstream rule (story state, continuity invariants, sequence invariants, Director's Read gate, moderation pre-screen) applies. The studio only adds the pipeline scaffolding that connects them into a single workflow.

---

## When to Use This Skill

Use CineGen Storyboard Studio when:
- The user provides a treatment, screenplay excerpt, or multi-scene brief
- The request involves more than three connected shots across scenes
- The deliverable is a full prompt package (shot tables + prompts + surface assignments) rather than a single clip
- The user wants the geometry checked on paper before paying for any generation

Do not use this skill for a single standalone clip. The fast lane in the root skill is faster for that.

---

## Pipeline

### Stage 1: Scene Breakdown

Parse the brief into scenes. For each scene, record:

```
scene_id: S01
narrative_job: [setup | reversal | hold | bridge | peak | coda]
felt_intent: one sentence describing what this scene should make the viewer feel
duration_budget: [5s | 10s | 15s | 30s | 60s] — conservative surface assumption unless known
clip_count: how many clips this scene needs at the duration budget
active_surface: [seedance-2.0 | kling-2.0 | veo-2 | sora | runway-gen4 | unknown]
```

Do not write a shot table until the scene breakdown is accepted or the user confirms to proceed.

### Stage 2: Floor Plan (per scene)

Write the floor plan in words before any shot table. The floor plan names:
- The space (room, street, field, interior, exterior)
- The permanent light source(s) and their direction
- Where each principal starts and faces
- Any key props that change hands or position
- The camera's available sides relative to a named landmark

A floor plan that cannot be written in one paragraph is too complex for one generation. Split the scene or simplify the space.

### Stage 3: Shot Table (per scene)

Build the shot table from the floor plan. One row per shot. Required columns:

| Shot | Camera | In frame | Eye-line | Action | Others | Light | Last frame |
|---|---|---|---|---|---|---|---|

Rules (from `references/shot-table.md`, which governs):
- Every shot has a camera side relative to a named landmark
- Every shot has a named light source
- One action per shot; everyone else is kept alive with idle business
- Every reaction is a plain feeling word plus one physical anchor
- Lock line in every shot repeats light, each principal's identity, position, facing, and camera side
- Every crossing of a room is its own shot
- Prop actions are written as a hand and a tilt
- The ending must be a frame the camera can hold

Run `scripts/shot_table_check.py` on the table before proceeding. Any shot block missing a camera side or a light fails; trap phrases fail.

### Stage 4: Prompt Compilation

Render the prompt from the shot table rows. The prompt is natural language. Shot-block order: cut call → camera position and frame → who is in frame and where → what happens → what everyone else does → light → lock line.

Apply the [Director's Read](references/directors-read.md) for each scene before writing prose. Apply the [moderation pre-screen](references/moderation-prescreen.md) on every draft before delivery.

Compact the prompt to the active surface's word budget:
- Seedance 2.0: 40–110 words per shot block (unless API surface requires stricter)
- Kling 2.0: 30–80 words per shot block
- Veo 2: up to 150 words per shot block
- Sora: up to 200 words per shot block
- Runway Gen4: 50–120 words per shot block

### Stage 5: Surface Routing

For each compiled prompt, assign a surface using `references/cinegen-multi-model-router.md`. Record:

```
clip_id: C01
scene_id: S01
surface_primary: seedance-2.0
surface_fallback: kling-2.0
routing_reason: cloth motion + 15s duration + dialogue — Seedance strength
prompt_primary: [the surface-conditional prompt for the primary surface]
prompt_fallback: [the surface-conditional prompt for the fallback surface]
```

If `agents/cinegen-router.yaml` is present, use its priority and strength config. If not, use the default routing in `references/cinegen-multi-model-router.md`.

### Stage 6: Delivery Package

The delivery package contains:
- One floor plan per scene
- One shot table per scene
- One compiled prompt per clip (primary + fallback surface variants)
- Surface assignments and routing reasons
- Shot coherence check result (pass / fail + flagged rows)
- Moderation pre-screen result (pass / flagged cues + rewritten wording)
- Continuity ledger: for each accepted take, the observed end state that the next clip must match

---

## Shot Coherence Pre-Check

Before any generation is paid for, check each shot for:

1. **Camera continuity**: the camera side does not cross the axis between the same two people across adjacent shots without an on-axis shot or a walk to establish the new side
2. **Identity lock**: each principal's physical description (hair, clothing, props in hand) is stated in every shot where they appear
3. **Light lock**: the same named light source appears in every shot; a change in the source is an event and must be motivated
4. **Action count**: no shot has more than one primary action; a secondary action (everyone else's idle business) is permitted but must not compete with the primary
5. **Ending containment**: the last frame of every shot is a state the camera can hold without an edit — not a motion about to happen, not a consequence about to arrive

A failed pre-check blocks prompt delivery. Fix the shot table first.

---

## Palette Carry

If the project has a Director's AI Palette (`references/cinegen-directors-palette.md`), every lock line in every shot must inherit:
- Primary color name
- Shadow tone name
- Light source name (from the palette, not invented)

The palette carry is automatic; do not ask the user to repeat it. If the palette conflicts with the narrative (a noir project whose scene requires bright outdoor light), surface the conflict and ask which tier controls.

---

## Continuity Ledger

After each accepted take, update the continuity ledger:

```json
{
  "clip_id": "C01",
  "scene_id": "S01",
  "verdict": "accepted",
  "observed_end_state": {
    "subject_position": "standing at the counter, facing the door",
    "subject_description": "white overalls stained with paint, dark hair tied back",
    "light": "soft grey daylight from the front window, warm spotlights on the shelves",
    "camera_side": "back of the shop",
    "props_in_hand": "none"
  }
}
```

No continuation prompt is written until the preceding clip's observed end state is recorded. The planned end state from the shot table is a prediction; only the observed end state from an accepted take becomes canon.

---

## Load Map

| Situation | Load |
|---|---|
| Scene breakdown of a treatment | This skill, Stage 1 |
| Shot table for a scene | [references/shot-table.md](../../references/shot-table.md), Stage 3 |
| Prompt compilation | [skills/seedance-prompt/SKILL.md](../seedance-prompt/SKILL.md), Stage 4 |
| Routing a clip to a surface | [references/cinegen-multi-model-router.md](../../references/cinegen-multi-model-router.md), Stage 5 |
| Palette carry across clips | [references/cinegen-directors-palette.md](../../references/cinegen-directors-palette.md) |
| Continuity ledger and accepted-take canon | [references/sequence-project-state.md](../../references/sequence-project-state.md) |
| Shot coherence pre-check script | [scripts/shot_table_check.py](../../scripts/shot_table_check.py) |
| Moderation pre-screen | [references/moderation-prescreen.md](../../references/moderation-prescreen.md) |
| Take review and repair | [references/retake-protocol.md](../../references/retake-protocol.md) |
