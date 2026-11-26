# CineGen Director's AI Palette

A structured specification for locking the visual language of a project before writing any prompts. Load this reference when the user wants consistent cross-clip aesthetics, is starting a multi-clip project, or describes a visual style they want to maintain.

The palette is an internal specification, not prompt prose. Its values are carried into prompt lock lines automatically; they are never inserted as decorative adjectives.

---

## Why a Palette Specification

Without a locked palette, each clip defaults to its own visual logic. The model is consistent within a clip; it is not consistent across clips. A palette specification propagates the visual constraints that must survive every cut.

The palette does not describe a "look". It describes a set of constraints that the model uses to make decisions. Each constraint names one thing the model must decide consistently: which direction the key light comes from, which color dominates the shadows, which surface material the environment is made of.

---

## Palette Specification Format

```yaml
palette_id: [short identifier, e.g. "rain-noir-2026"]
project_id: [the sequence project_id this palette belongs to]

# Light sources — name the motivated sources in this project; the model must choose from these
light_sources:
  key: "[direction] [source type] [color temperature]"
  fill: "[direction] [source type] [color temperature] | none"
  accent: "[direction] [source type] [color temperature] | none"
  environment: "[ambient description] | none"

# Color palette — use human-readable color names the model interprets reliably
# Avoid hex codes; the model maps names to visual language, not mathematical values
palette_colors:
  dominant: "[color name]"       # the color that owns the most visual real estate
  shadow: "[color name]"         # the color of shadow areas
  highlight: "[color name]"      # the color of lit surfaces
  accent_1: "[color name]"       # a signal color; use sparingly and consistently
  accent_2: "[color name] | none" # a second signal color if needed
  skin_treatment: "[warm | cool | neutral]" # how faces are treated relative to the environment

# Contrast and exposure — describe in terms the model can interpret as staging decisions
exposure:
  level: "[low key | balanced | high key]"
  key_to_fill_ratio: "[number]:1 | unspecified"
  shadow_density: "[open | medium | closed]"  # open = detail visible; closed = solid black

# Environment material — what surfaces dominate the environment
# The model uses these to pick consistent texture and light behavior
environment:
  primary_material: "[concrete | wood | glass | fabric | stone | steel | mixed]"
  surface_quality: "[matte | semi-gloss | reflective]"
  age_treatment: "[new | worn | aged | weathered]"

# Camera language — the default for this project; individual shots may override
camera:
  default_focal_length: "[wide 28-35mm | normal 50mm | portrait 85mm | telephoto 135mm+]"
  movement_style: "[static | slow push | observational handheld | motivated only]"
  default_framing: "[close | medium | medium-wide | wide]"
  axis_convention: "[strict 180° | loose observational | dutch permitted on [condition]]"

# Style reference — describe in terms of lighting and camera approach, not film titles
# Film titles are not passed to the model; translate them into craft terms first
style_description: |
  [One paragraph describing the visual language in terms of light direction,
  shadow quality, camera distance, movement energy, and color temperature.
  No film titles. No adjectives that the model cannot render as a staging decision.]

# Palette carry rule — which fields must appear in every lock line
carry_in_lock_line:
  - light_source_name     # always
  - dominant_color        # always
  - shadow_tone           # for interior and low-key shots
  - camera_side           # always (from shot table, not palette)
```

---

## Example Palette: Rain Noir

```yaml
palette_id: rain-noir-2026
project_id: proj-003

light_sources:
  key: "low side, left, sodium street lamp, amber 2700K"
  fill: "none"
  accent: "above and behind, cold blue window, 6500K"
  environment: "rain-reflected amber from wet pavement"

palette_colors:
  dominant: "deep blue-grey"
  shadow: "near-black with cold blue cast"
  highlight: "pale amber"
  accent_1: "amber-orange (street lamp only)"
  accent_2: "none"
  skin_treatment: "cool"

exposure:
  level: "low key"
  key_to_fill_ratio: "8:1"
  shadow_density: "closed"

environment:
  primary_material: "concrete and glass"
  surface_quality: "semi-gloss (wet)"
  age_treatment: "worn"

camera:
  default_focal_length: "normal 50mm"
  movement_style: "static"
  default_framing: "medium"
  axis_convention: "strict 180°"

style_description: |
  One sodium street lamp at low-left angle supplies the only warm light; it hits
  one side of the face and the wet pavement beneath. A cold blue window high and
  behind provides a rim that separates the subject from the background. No fill.
  The camera stands still and watches from medium distance. Movement is in the
  subject, not the camera. Shadows are closed; nothing legible lives in the dark
  side of the frame. The environment is wet concrete and glass, everything
  semi-reflective, the colour of old cities at 2 a.m.

carry_in_lock_line:
  - light_source_name
  - dominant_color
  - shadow_tone
  - camera_side
```

---

## Example Palette: Documentary Warmth

```yaml
palette_id: doc-warmth-2026
project_id: proj-007

light_sources:
  key: "right side, window, 5500K daylight"
  fill: "left wall bounce, indirect, 5000K"
  accent: "none"
  environment: "room ambient from window"

palette_colors:
  dominant: "warm cream"
  shadow: "cool grey-blue"
  highlight: "clean white with slight warmth"
  accent_1: "none"
  accent_2: "none"
  skin_treatment: "warm"

exposure:
  level: "balanced"
  key_to_fill_ratio: "3:1"
  shadow_density: "open"

environment:
  primary_material: "wood and fabric"
  surface_quality: "matte"
  age_treatment: "aged"

camera:
  default_focal_length: "portrait 85mm"
  movement_style: "observational handheld"
  default_framing: "medium"
  axis_convention: "loose observational"

style_description: |
  Right-side window provides a soft, warm daylight key. The left wall
  bounces enough to open the shadows without filling them completely.
  Faces are warm and legible; shadows are open and show detail.
  The camera is hand-held at documentary observational distance: it
  arrives at compositions rather than setting them. The environment is
  wood and aged fabric — nothing reflective. The palette is what
  late-afternoon daylight looks like in a lived-in room.

carry_in_lock_line:
  - light_source_name
  - dominant_color
  - camera_side
```

---

## Carrying the Palette into Lock Lines

Every shot lock line must include the values listed in `carry_in_lock_line`. Translate them from palette spec to prompt-ready language:

**Palette spec**: `light_source_name: "low side, left, sodium street lamp, amber 2700K"`
**Lock line carry**: `...one sodium street lamp at low-left, amber light on the left side of the face...`

**Palette spec**: `dominant_color: "deep blue-grey"`, `shadow_tone: "near-black with cold blue cast"`
**Lock line carry**: `...the walls deep blue-grey, the shadow side of the face near-black with a cold blue cast...`

The palette values become spatial and material descriptions in the lock line. They are never adjectives attached to the subject's emotional state.

---

## Palette Conflicts

A genre pack or a scene requirement may conflict with the palette. Resolve using the authority order in the root skill:

- Safety (tier 1) always overrides
- Surface limits (tier 2) always override — if the surface cannot render closed shadows, open the shadow density
- User explicit must-haves (tier 3) override palette defaults
- Palette (tier 8 — style) is the first thing sacrificed for a higher tier

When a conflict is resolved, state which tier won and what changed: "The scene requires outdoor noon sun (scene requirement, tier 3); the shadow density is opened for this clip; the dominant colour and light source name are preserved."

---

## Related References

| Situation | Load |
|---|---|
| Carrying palette into shot tables | [references/shot-table.md](shot-table.md) — lock line section |
| Cross-clip continuity of visual language | [references/continuity-qc.md](continuity-qc.md) |
| Surface-specific prompt adaptation for palette values | [references/surface-prompt-profiles.md](surface-prompt-profiles.md) |
| Genre pack palette profiles | [skills/cinegen-genre-packs/SKILL.md](../skills/cinegen-genre-packs/SKILL.md) |
| Full storyboard pipeline with palette carry | [skills/cinegen-storyboard-studio/SKILL.md](../skills/cinegen-storyboard-studio/SKILL.md) |
