---
name: cinegen-genre-packs
description: "This skill should be used when the user names a genre or tone (noir, sci-fi, music video, documentary, horror, rom-com, action, social-media hook, western, period drama) and wants the camera language, lighting grammar, blocking style, palette, and directing approach pre-loaded for that genre."
license: MIT
user-invocable: true
tags: [cinegen, genre, directing, templates]
metadata:
  version: "7.0.0"
  parent: "diginexai-cinegen"
---

# CineGen Genre Intelligence Packs

## Intent

Supply pre-loaded directing profiles for eight genres so that every shot table, palette choice, and prompt lock line reflects the genre's established camera language, lighting grammar, blocking conventions, and anti-slop vocabulary without the user having to specify each element. Load this skill when the user names a genre or describes a tonal intent; apply the matching profile before writing any shot table or prompt.

Pre-loaded directing profiles for eight genres plus the upstream recipe library. Each genre pack defines:

- **Camera language**: preferred focal lengths, axis conventions, movement style
- **Lighting grammar**: key-to-fill ratio, color temperature, motivated source types
- **Blocking style**: spatial use, staging distance, power geometry
- **Palette**: primary color family, shadow tone, accent
- **Directing voice**: what the camera reveals vs hides; where the tension lives
- **Model strengths to load into**: which surface renders this genre best and why
- **Anti-slop for the genre**: the five words that make this genre look generic; what to write instead
- **Failure modes**: the common mistakes in this genre that the model will amplify

---

## Genre Profiles

### Noir

**Identity**: Moral ambiguity made visible through light that hides. The camera knows more than the character. The audience knows more than the camera.

**Camera**: Low-angle medium shots, Dutch tilt reserved for the moment of revelation, not decoration. 40mm–50mm equivalent. No wide-angle distortion in character close-ups. Rack focus from prop to face. The camera stands just outside the action, never inside it.

**Light**: Single practical source (desk lamp, street lamp, venetian blind slat) doing double duty as motivation and bar. Key-to-fill ratio: 8:1 or higher. Cool blue spill from one window; warm amber from one lamp. Faces half in shadow, half lit. The shadow side tells the truth.

**Blocking**: The power figure is always slightly higher in frame or further from the lens. The threatened figure is closer to the camera. Exits are deliberate; nobody lingers in the door — they either stay or they go.

**Palette**: Deep charcoal, ash grey, amber, cold blue. No pure white; replace with cream or pale amber. No pure black; replace with deep blue-grey.

**Directing voice**: The camera is a witness, not a participant. It observes through windows, around corners, from behind objects. The viewer should feel they are watching something they were not meant to see.

**Model strengths**: Seedance 2.0 — lamp light + shadow + single-figure medium shots. Veo 2 — complex interior architectural geometry.

**Anti-slop**: Avoid "mysterious", "moody", "atmospheric", "shadow-drenched", "rain-slicked". Instead: name the light source, the shadow shape, the specific thing hidden.

**Failure modes**: Placing characters in front of bright backgrounds (flattens the shadow); using fog or haze without a source (generic); framing the face in full light (removes the ambiguity).

---

### Sci-Fi

**Identity**: The familiar made strange. The camera shows the world before it shows the technology. Technology is in the background; the human cost is in the foreground.

**Camera**: 28mm–35mm for environmental wide shots; 85mm for character close-ups. The rule: if the technology is in frame, the character is also in frame. Never a beauty shot of hardware with no human reference. Push-in on the moment of realization; pull-out on the moment of loss.

**Light**: The environment is a light source. Screen glow, holographic scatter, lens flare from a single point source. Blue-white for technology; warm amber for the human space. The character's warmth against the environment's cold.

**Blocking**: Space reveals hierarchy. The figure who controls the technology owns the center; the figure who does not stands to one side. Distance from a prop signals relationship to it.

**Palette**: Deep navy, electric blue, warm skin tones as contrast, desaturated green for environmental hazard, amber for memory or home.

**Directing voice**: The camera is curious, not afraid. It investigates. It lingers on details that do not quite make sense — not to explain them, but to let the viewer notice.

**Model strengths**: Veo 2 — complex environmental physics; Sora — large architectural spaces; Seedance 2.0 — 15s dramatic human moment against sci-fi backdrop.

**Anti-slop**: Avoid "futuristic", "high-tech", "advanced", "sleek", "otherworldly". Instead: name the specific material, the specific light, the specific object.

**Failure modes**: Overwhelming the human moment with environmental detail; losing the character in a wide shot; blue-only palette with no warm contrast.

---

### Music Video

**Identity**: The image is the instrument. The cut is the rhythm. Every frame change is a beat; every held frame is a held note.

**Camera**: The camera is never neutral. It dances with the subject or against them. Handheld for energy; locked-off for isolation; slow-push for longing. Dutch tilt on the chorus; dead level on the verse. Eye-level on resolution.

**Light**: Bold and committed. Single-color practicals; hard-edged spots; motivated or unmotivated — both are acceptable as long as the choice is consistent within a section. Color temperature shifts on key transitions.

**Blocking**: The subject commands the frame. No incidental bystanders unless they are part of the composition. The subject's movement is choreographed to the beat implied by the action — write one beat per shot, let the cut carry the rhythm.

**Palette**: Defined by the artist's visual identity or the song's emotional register. Pick one dominant hue per section; shift hue on the bridge or the hook.

**Directing voice**: The camera is in love with the subject. Or alienated from them. Never indifferent.

**Model strengths**: Seedance 2.0 — cloth motion, hair, light changes; Kling 2.0 — character-consistent close-up sequences.

**Anti-slop**: Avoid "vibrant", "electric", "dynamic", "energetic", "powerful". Instead: name the color, the motion, the specific held beat.

**Failure modes**: Too many shots per clip (the model cannot cut); writing the rhythm into the prompt (the model ignores timing instructions); inconsistent subject description across shots.

---

### Documentary

**Identity**: The camera is an observer, not a director. It follows; it does not stage. Even when staging, it must look like following.

**Camera**: 50mm–85mm for observational proximity. Handheld with intentional drift — the camera is a person watching, not a tripod. Push-in slowly during moments of revelation; hold still during testimony. Never a zoom unless the subject moves unexpectedly.

**Light**: Available or motivated only. No unmotivated fill. Faces can be in imperfect light; the imperfection is the truth. Window light + a single reflector (described as a wall or a surface catching the light).

**Blocking**: The subject moves naturally; the camera follows, slightly late. The camera arrives at a composition, not the other way around. Subjects look just off-lens for interviews; direct-to-lens is a moment of decision, not a default.

**Palette**: Desaturated naturalistic. The light source determines the color; there is no imposed palette. Warmth comes from indoor practicals; cool comes from sky or shadow.

**Directing voice**: The camera believes the subject. It gives them space. It does not editorialize with angle or movement — it records.

**Model strengths**: Seedance 2.0 — naturalistic face light + 15s observational moments; Veo 2 — extended naturalistic sequences.

**Anti-slop**: Avoid "raw", "authentic", "real", "gritty", "unfiltered". Instead: describe the specific observational behavior — the camera settling, the slight delay, the found composition.

**Failure modes**: Too composed (looks staged); too close for observational distance; subject facing the lens without motivation.

---

### Horror

**Identity**: The threat is in the periphery, not the center. The camera shows what the character cannot see. The viewer knows before the character does.

**Camera**: Wide-angle for spatial distortion (28mm or wider); low angle for environmental menace; held high for vulnerability. The camera does not move toward the threat — it moves toward the character while the threat moves into the background. Never handheld for the monster's perspective; handheld is the human's.

**Light**: Motivated and sparse. One source, low and raking. What the light does not reach is as important as what it does. Underexpose by one stop from normal; let the shadow contain the threat.

**Blocking**: The character's back is exposed to the camera or to the direction the audience knows the threat is coming from. Space is a weapon against the character; they are always slightly too far from safety.

**Palette**: Desaturated green-grey for the environment; deep shadow with no warmth. Reserve amber or red as a single accent for the moment of contact or revelation.

**Directing voice**: The camera has seen this before. It is patient. It knows what is coming and it shows the audience first, in the corners of the frame, before the character turns.

**Model strengths**: Seedance 2.0 — single-figure low-light atmosphere; Veo 2 — architectural environmental dread.

**Anti-slop**: Avoid "terrifying", "creepy", "eerie", "spine-chilling", "dreadful". Instead: describe the specific spatial relationship between the character and the unlit space.

**Failure modes**: Showing the threat too clearly (removes ambiguity); centering the threat (removes the peripheral dread); bright light (removes shadow as a tool).

---

### Rom-Com

**Identity**: The world is conspiring for them. The camera is in on the joke. It sees the almost-connection before they do.

**Camera**: 50mm–85mm; warm and slightly soft at the edges. Rack focus between two faces; hold on the moment of near-contact. The two-shot is the currency of this genre — when they are in the same frame, the audience is happy; when they are apart, the audience is impatient.

**Light**: Warm, motivated, abundant. Golden hour, café practicals, string lights, screen glow. No strong shadows on faces. The world is well-lit because the world is on their side.

**Blocking**: The smallest gap between them is the tension. They find reasons to be close; the scene gives them reasons to stay apart. The camera marks the gap with negative space.

**Palette**: Warm amber, soft peach, cream, forest green for contrast. The warm tones belong to the shared space; the cool tones belong to the moment before they are together.

**Directing voice**: The camera is a fond friend watching. It smiles before the characters do. It holds just long enough on the face that is trying not to smile.

**Model strengths**: Seedance 2.0 — 15s dialogue moment; Kling 2.0 — character-consistent two-shot sequence.

**Anti-slop**: Avoid "charming", "adorable", "sweet", "heartwarming", "cute". Instead: name the specific behavior — the held breath, the hidden smile, the accidental touch.

**Failure modes**: Too much separation (the two-shot is the whole genre); too neat a composition (the charm is in the almost-right frame); overlit faces (removes the shy half-shadow).

---

### Action

**Identity**: The body under maximum stress. Every shot is about what the body can do and what it costs.

**Camera**: The camera earns its position with every cut. Wide for spatial stakes (where can they go, where can they not); close for physical cost. Never handheld during the peak — the most violent moment is the stillest camera. Movement is for anticipation and aftermath.

**Light**: Hard, motivated, directional. No fill light; the shadow tells the audience which side is dangerous. High contrast is the register.

**Blocking**: Space is solved and then destroyed. The character has a plan; the shot shows the plan being executed or failing. Every shot has one clear physical problem and one physical answer.

**Palette**: Desaturated except for one accent: the signal color (a red vest, a yellow door, a blue fire). The accent is the target; it moves through the sequence.

**Directing voice**: The camera respects the physics. It watches the body solve the problem. It does not celebrate the violence — it observes the cost.

**Model strengths**: Seedance 2.0 — single-body physical action up to 15s; Kling 2.0 — character-consistent physical performance; Veo 2 — extended complex physics.

**Anti-slop**: Avoid "explosive", "intense", "adrenaline", "thrilling", "epic". Instead: describe the specific physical problem, the specific constraint, the specific solution.

**Failure modes**: Too many moving elements in one shot (the model assigns agency incorrectly); unclear spatial geography (viewer cannot track the stakes); over-long sequences (the model loses the physical consistency).

---

### Social-Media Hook

**Identity**: The thumb stops in 1.5 seconds. The question is answered by second 3. The payoff is complete by second 7. The final frame is worth a screenshot.

**Camera**: The first frame is the hook frame — it must contain the visual contradiction, the unexpected detail, or the face in the moment before the reaction. Vertical (9:16) is the default; 1:1 for feed. No wide shots in the first two seconds.

**Light**: Bright, clear, no ambiguity. The subject is lit first; the background is secondary. No dark-on-dark.

**Blocking**: One subject, one action, one clear spatial relationship. No background business that competes. The body is the instrument; the face is the payoff.

**Palette**: High contrast and saturated for the hook frame; it can soften in the resolution. One dominant color in the first frame.

**Directing voice**: The camera has seen the ending. The first frame already contains the seed of the last. Write the last frame first; build the first frame to contain its opposite.

**Model strengths**: Seedance 2.0 — 5–10s single-subject hook moments; Kling 2.0 — 5s character-consistent reaction shots.

**Anti-slop**: Avoid "viral", "scroll-stopping", "engaging", "captivating", "surprising". Instead: name the specific visual contradiction in the first frame.

**Failure modes**: Starting too wide (the thumb does not stop for a wide shot); burying the hook in the middle (the thumb is gone); no final frame worth holding (the clip does not complete).

---

## Using Genre Packs with the Storyboard Studio

When CineGen Storyboard Studio loads a genre pack, it automatically:

1. Applies the genre's camera language to every shot table row
2. Carries the genre's palette into every lock line
3. Checks every shot action description against the genre's anti-slop list
4. Flags any shot that uses one of the genre's listed failure modes

Genre packs do not override the Director's Read gate. The Director's Read runs first; the genre pack refines the output.

---

## Load Map

| Situation | Load |
|---|---|
| Directing profile for a named genre | This skill, the matching genre section |
| Camera language detail | [skills/seedance-camera/SKILL.md](../seedance-camera/SKILL.md) |
| Lighting design for a genre | [skills/seedance-lighting/SKILL.md](../seedance-lighting/SKILL.md) |
| Genre example card or worked trace | [references/genre-guides.md](../../references/genre-guides.md), [references/directing-engine-genre-library.md](../../references/directing-engine-genre-library.md) |
| Anti-slop check for the genre | [skills/seedance-antislop/SKILL.md](../seedance-antislop/SKILL.md) |
| Full storyboard pipeline with genre | [skills/cinegen-storyboard-studio/SKILL.md](../cinegen-storyboard-studio/SKILL.md) |
