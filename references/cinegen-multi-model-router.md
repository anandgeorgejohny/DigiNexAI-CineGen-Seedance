# CineGen Multi-Model Router

A surface-assignment system for routing individual clips to the AI video surface best suited to render them. Load when the user has access to more than one surface, is planning a campaign where different shots suit different models, or when the primary surface cannot handle a specific requirement.

---

## Why Multi-Model Routing

Different AI video surfaces have different strength profiles. No single surface is best for all shot types. A 15-second dialogue scene with fabric motion renders best on Seedance 2.0; a 30-second photorealistic architectural establishing shot may render better on Veo 2 or Sora; a 5-second character-consistent reaction close-up may render better on Kling 2.0.

Routing is not a quality judgment. It is a capability alignment: assign each clip to the surface whose known strengths match what the shot needs most.

---

## Surface Capability Profiles

### Seedance 2.0

**Strengths**:
- Cloth, hair, and fabric motion (industry-leading as of source date)
- Water behavior: rain, splashes, waves at a distance
- Atmospheric: fog, dust, fire, weather
- 2D anime and cel-style motion
- 15-second dramatic moments: single reversal, dialogue, silence
- Multi-shot prompts with up to 5 shots
- Shot order-based timing (not timestamp-based)

**Limitations**:
- Body-to-body contact: keep simple and singular
- Body-to-mechanism contact: keep simple and singular
- Complex crowd behavior at close range
- Very long durations (beyond 15s on most routes)
- Involuntary outcomes written as endpoints (renders as deliberate acts)

**Default duration**: 5s, 10s, 15s (surface-specific; verify on your route)

**Prompt style**: Natural language. Shot-order blocks. Lock line at the end of every shot. No timestamp brackets on 2.0 routes.

**Source date note**: Capability values here are sourced from the data in `references/capability-map.md` with the date in `data/sources.seedance-2026-05-30.json`. Verify before making platform claims.

---

### Kling 2.0

**Strengths**:
- Character consistency across close-up sequences
- Short-duration motion quality (5s–10s)
- Facial expression fidelity in close-up
- Consistent identity across a 10-shot project when using reference frames

**Limitations**:
- Multi-shot prompts: limited compared to Seedance 2.0
- Cloth and weather motion: weaker than Seedance 2.0
- Longer durations: quality degrades

**Default duration**: 5s, 10s

**Prompt style**: Natural language. Single-shot or reference-frame assisted. Keep dense blocking simple.

**Source date note**: Values here are CineGen v7.0.0 field observations. Verify against current Kling documentation before platform claims.

---

### Veo 2

**Strengths**:
- Photorealism at high resolution
- Complex environmental physics (water interaction, structural collapse, fire)
- Long-form sequences beyond 15s
- Architectural and large-scale spatial geometry
- Complex crowd at distance with physical realism

**Limitations**:
- Cloth and hair: not Seedance 2.0 quality
- 2D anime / stylized: not a Veo 2 strength
- Multi-shot prompt structuring: less predictable than Seedance 2.0
- Surface availability: region and account specific

**Default duration**: 8s, 16s, up to 60s (verify on your route)

**Prompt style**: Natural language. Longer, more descriptive prompts up to 150 words per shot block. Physics-first descriptions: name the material, the mass, the friction before the motion.

**Source date note**: Values here are CineGen v7.0.0 field observations. Verify against current Veo 2 documentation before platform claims.

---

### Sora

**Strengths**:
- Spatial reasoning: complex multi-object spatial relationships
- Scene complexity: many elements in the frame with individual behaviors
- Long-form: up to 60s with narrative coherence
- Creative interpretive fidelity: complex written descriptions rendered literally
- 3D spatial consistency within a clip

**Limitations**:
- Surface availability: OpenAI Pro/API access required
- Consistency across clips: weaker than reference-frame methods
- Cloth and fabric: not Seedance 2.0 quality
- Regional availability variable

**Default duration**: 5s, 10s, 20s, up to 60s

**Prompt style**: Natural language. Up to 200 words per shot. Describe spatial relationships explicitly. Name which direction every object faces relative to other objects.

**Source date note**: Values here are CineGen v7.0.0 field observations. Verify against current Sora documentation before platform claims.

---

### Runway Gen 4

**Strengths**:
- Style transfer fidelity with reference images
- Quick iteration (fast generation time)
- Reference-frame consistency: first frame, last frame, style reference
- 5s–10s creative exploration shots

**Limitations**:
- Multi-shot prompts: single-shot oriented
- Long-form: weaker beyond 10s
- Complex physics: not Veo 2 or Sora quality

**Default duration**: 5s, 10s

**Prompt style**: Concise. 50–120 words. Lead with visual result, not action sequence. Reference frames are primary.

**Source date note**: Values here are CineGen v7.0.0 field observations. Verify against current Runway documentation before platform claims.

---

## Routing Decision Matrix

For each clip, score these dimensions, then read the routing recommendation:

| Dimension | Score 1 | Score 2 | Score 3 |
|---|---|---|---|
| Duration | 5s | 10–15s | 20s+ |
| Subject type | Single person, controlled | Multiple people or object | Complex crowd/environment |
| Motion type | Static or simple movement | Cloth, hair, water, weather | Complex physics, multi-body |
| Shot count | 1 shot | 2–3 shots | 4+ shots |
| Style | Naturalistic | Stylized/anime | Photorealist |
| Reference assets | None | 1 reference | Multiple references |
| Duration need | Short (5s) | Medium (15s) | Long (30s+) |

**Routing recommendations**:

- **Score mostly 1 + motion type = cloth/hair/water + style = any**: → Seedance 2.0
- **Score mostly 1 + character close-up consistency**: → Kling 2.0
- **Duration 20s+ + photorealism + complex physics**: → Veo 2
- **Duration 20s+ + spatial complexity + many objects**: → Sora
- **Style transfer + reference-frame priority + 5–10s**: → Runway Gen 4

When scores are mixed, weight by: (1) what the shot cannot lose vs (2) what the shot can compromise. A shot that cannot lose cloth fidelity routes to Seedance 2.0 even if the duration would suit Veo 2.

---

## Routing Record Format

For each routed clip, record:

```json
{
  "clip_id": "C01",
  "scene_id": "S01",
  "routing_scores": {
    "duration": 2,
    "subject_type": 1,
    "motion_type": 2,
    "shot_count": 2,
    "style": 1,
    "reference_assets": 1
  },
  "surface_primary": "seedance-2.0",
  "surface_fallback": "kling-2.0",
  "routing_reason": "cloth motion (rain-soaked overalls) + 15s dialogue scene — Seedance 2.0 primary strength; fallback to Kling for character-consistent close-up if cloth is not critical",
  "prompt_primary_word_count": 94,
  "prompt_fallback_word_count": 61,
  "surface_conditional_notes": "Seedance version uses shot-order blocks; Kling version compresses to single-shot with reference frame"
}
```

---

## Surface-Conditional Prompt Adaptation

The same scene requires different prompt structures on different surfaces. When writing a primary + fallback pair:

**Seedance 2.0 (primary)**:
- Multi-shot block structure
- Shot-order timing
- Lock line at the end of every shot
- Full identity description per shot
- 40–110 words per shot block

**Kling 2.0 (fallback for character consistency)**:
- Single-shot or two-shot maximum per prompt
- Reference frame carries identity; prompt describes the action and frame
- 30–80 words
- No multi-shot block structure

**Veo 2 (fallback for physics/environment)**:
- Single shot per prompt, physicality-first
- Material, mass, and motion described before the character's action
- Up to 150 words

**Sora (fallback for spatial complexity)**:
- Spatial relationships named explicitly (X faces Y, Z is to the right of Y)
- Up to 200 words
- Object behaviors listed separately from character behaviors

---

## Configuration File

If `agents/cinegen-router.yaml` is present, it overrides the default routing recommendations. The config fields:

```yaml
surfaces:
  - id: [surface identifier]
    priority: [1 = highest]
    available: [true | false]
    strengths: [list of strength tags from the capability profiles above]
    budget_per_clip: [optional cost ceiling]
    region_lock: [optional region string]

routing_policy:
  tiebreak: [priority | budget | strength_match]
  fallback_always: [true | false]
  require_fallback: [true | false]
```

When `available: false`, the surface is excluded from routing. When all surfaces are unavailable, the router reports an error rather than guessing.

---

## What the Router Cannot Do

The router assigns prompts to surfaces based on capability profiles. It cannot:
- Verify that the user has an active account or API key on the target surface
- Verify that the surface's current rate limits, region availability, or model version match the profile
- Predict generation quality — the profile describes tendencies, not guarantees
- Replace the shot coherence pre-check or moderation pre-screen

Always verify surface availability and current documentation before committing to a generation budget.

---

## Related References

| Situation | Load |
|---|---|
| Seedance 2.0 surface-specific details | [references/api-status.md](api-status.md), [references/source-registry.md](source-registry.md) |
| Seedance surface prompt profiles | [references/surface-prompt-profiles.md](surface-prompt-profiles.md) |
| Capability map for Seedance 2.0 | [references/capability-map.md](capability-map.md) |
| Full storyboard pipeline with routing | [skills/cinegen-storyboard-studio/SKILL.md](../skills/cinegen-storyboard-studio/SKILL.md) |
| Router config | [agents/cinegen-router.yaml](../agents/cinegen-router.yaml) |
