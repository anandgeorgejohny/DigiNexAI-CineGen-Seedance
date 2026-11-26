# CineGen Production Dashboard

A multi-episode and multi-campaign production state tracker. Load when managing more than one sequence project, tracking delivery across multiple clips, or running a campaign with separate episodes or languages.

This reference defines the state schema and the update protocol. It is a specification, not a live system — the agent maintains the state in conversation or in a JSON file at `data/cinegen-production-state.json`.

---

## When to Use This Reference

Use the Production Dashboard when:
- The project has more than one episode or more than one campaign strand
- Clips are in different states (planned, in-generation, accepted, rejected, canon)
- The user needs a delivery checklist across multiple deliverables
- Multi-language delivery is required (different language prompts for the same scene)
- The user wants to track progress toward a delivery deadline

Do not use this reference for a single standalone clip. The sequence project state in `references/sequence-project-state.md` handles single-sequence tracking.

---

## Production State Schema

The production state is a JSON object (or described in conversation using this structure):

```json
{
  "dashboard_id": "[short identifier]",
  "project_name": "[human-readable name]",
  "created": "[ISO date]",
  "last_updated": "[ISO date]",

  "episodes": [
    {
      "episode_id": "E01",
      "episode_title": "[optional title]",
      "status": "in_progress",
      "beat_ledger": [
        {
          "beat_id": "B01",
          "description": "[one sentence]",
          "status": "completed"
        }
      ],
      "clips": [
        {
          "clip_id": "C01",
          "scene_id": "S01",
          "narrative_job": "setup",
          "duration": "15s",
          "surface_primary": "seedance-2.0",
          "surface_fallback": "kling-2.0",
          "generation_status": "accepted",
          "canon_status": "canon",
          "take_count": 2,
          "accepted_take": "take-002",
          "observed_end_state": {
            "subject_position": "[description]",
            "subject_description": "[description]",
            "light": "[description]",
            "camera_side": "[description]",
            "props_in_hand": "[description]"
          },
          "language_variants": {
            "en": "accepted",
            "zh": "planned",
            "ja": "not_started"
          }
        }
      ]
    }
  ],

  "delivery": [
    {
      "deliverable_id": "D01",
      "description": "[e.g. E01 final cut, 16:9, ProRes, English + Chinese subtitles]",
      "resolution": "1920x1080",
      "aspect_ratio": "16:9",
      "color_space": "Rec.709",
      "audio": "stereo 48kHz",
      "subtitles": ["en", "zh"],
      "status": "pending",
      "clips_included": ["C01", "C02", "C03"],
      "qc_checklist": {
        "shot_coherence": "pass",
        "moderation_prescreen": "pass",
        "anti_slop": "pass",
        "continuity_qc": "pending",
        "color_pipeline": "pending",
        "subtitle_sync": "not_started"
      }
    }
  ],

  "palette": {
    "palette_id": "[from cinegen-directors-palette.md]",
    "applied_to_episodes": ["E01"]
  },

  "open_issues": [
    {
      "issue_id": "I01",
      "clip_id": "C02",
      "description": "[what failed or what is unclear]",
      "status": "open",
      "resolution": null
    }
  ]
}
```

---

## Clip Status Values

| Status | Meaning |
|---|---|
| `planned` | Shot table written; prompt not yet compiled |
| `compiled` | Prompt compiled; not yet sent to generation |
| `in_generation` | Sent to surface; result not yet received |
| `reviewing` | Take received; under review |
| `accepted` | Take accepted; not yet promoted to canon |
| `canon` | Accepted take is locked into continuity state; next clip can proceed |
| `rejected` | Take rejected; not in canon; retake required |
| `blocked` | Clip cannot proceed until an upstream clip reaches `canon` |

Clips cannot move from `accepted` to `canon` without the `observed_end_state` being recorded. Clips cannot be `blocked` without naming the upstream clip they are waiting for.

---

## Update Protocol

After each accepted take:

1. Set `generation_status` to `accepted` on the clip
2. Record the `observed_end_state` from the actual accepted footage, not the planned ending
3. Set `canon_status` to `canon` only after the observed end state is confirmed
4. Update any downstream clip with `blocked` status if the unblocking condition is now met
5. Update the beat ledger: mark beats completed by this clip as `completed`
6. Set `last_updated` on the dashboard

After each rejected take:

1. Set `generation_status` to `rejected`
2. Add an open issue describing what failed
3. Do not update the observed end state or beat ledger
4. The clip remains at `rejected` until a new take is reviewed

---

## Multi-Language Tracking

For projects with language variants (different prompts for different language audiences), track each language as a separate `generation_status` per clip:

```json
"language_variants": {
  "en": "accepted",
  "zh": "in_generation",
  "ja": "planned",
  "ko": "not_started",
  "es": "not_started",
  "ru": "not_started"
}
```

A clip is fully `canon` only when all required language variants have been accepted. If a language variant is not required for a deliverable, mark it `not_applicable` rather than leaving it `not_started`.

---

## Delivery Checklist

Each deliverable must pass these checks before shipping:

| Check | Tool | Reference |
|---|---|---|
| Shot coherence | `scripts/shot_table_check.py` | `references/shot-table.md` |
| Moderation pre-screen | `scripts/moderation_prescreen.py` | `references/moderation-prescreen.md` |
| Anti-slop | `scripts/prompt_lint.py` | `references/anti-slop-lexicon.md` |
| Continuity QC | `scripts/continuity_chain_check.py` | `references/continuity-qc.md` |
| Color pipeline | manual | `references/color-pipeline-aces.md` |
| Aspect ratio | manual | `references/aspect-ratio-delivery.md` |
| Subtitles | manual | `references/subtitles-localization.md` |
| Audio post | manual | `references/audio-post-delivery.md` |
| Delivery QC | manual | `references/delivery-qc.md` |

A deliverable with any check at `pending` or `failed` does not ship. The dashboard records the check result, not the agent's judgment about whether it matters.

---

## Open Issues Protocol

An open issue is a named problem with a clip, a deliverable, or the project. It is not a task. Issues are closed by resolution, not by time.

When recording an issue:
- Name the specific clip or deliverable it affects
- Describe the failure or ambiguity in one sentence
- Do not propose a resolution; that is the user's decision or the retake protocol's job

When closing an issue:
- Record the resolution in one sentence
- Link to the accepted take or the changed decision that resolved it
- Set `status` to `resolved`

Do not delete issues. The issue record is part of the project's decision history.

---

## Related References

| Situation | Load |
|---|---|
| Single sequence project state | [references/sequence-project-state.md](sequence-project-state.md) |
| Continuity QC across clips | [references/continuity-qc.md](continuity-qc.md) |
| Take review and repair | [references/retake-protocol.md](retake-protocol.md) |
| Delivery QC checklist | [references/delivery-qc.md](delivery-qc.md) |
| Color pipeline | [references/color-pipeline-aces.md](color-pipeline-aces.md) |
| Subtitles and localization | [references/subtitles-localization.md](subtitles-localization.md) |
| Multi-language prompt quality | [references/multilingual-native-review.md](multilingual-native-review.md) |
