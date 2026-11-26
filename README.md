<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="DigiNexAI CineGen — Seedance Edition. Direct the model. Command the frame." src="assets/hero-dark.svg" width="100%">
</picture>

# DigiNexAI CineGen — Seedance Edition

**Turn any idea into a fully directed, production-ready video prompt.**
DigiNexAI CineGen is an advanced AI agent skill OS, forked and significantly extended from the acclaimed `seedance-20` project. It orchestrates shot planning, reference binding, multi-model routing, story-state continuity, genre intelligence, and a full CineGen Storyboard Studio pipeline — all in one skill package.

[Watch the demo clips](#seen-not-told) · [Try a first prompt](#start-here) · [Install](#install) · [Choose a workflow](#choose-a-workflow) · [What's new](#whats-new-in-diginexai-cinegen) · [Evidence status](#evidence-status)

`v7.0.0` · [MIT](LICENSE) · [Changelog](CHANGELOG.md) · [DigiNexAI](https://github.com/DigiNexAI-CineGen-Seedance)

**Languages:** English (this page) · [中文](docs/README.zh.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Español](docs/README.es.md) · [Русский](docs/README.ru.md)

Five-minute quickstarts: [English](docs/QUICKSTART.md) · [中文](docs/QUICKSTART.zh.md) · [日本語](docs/QUICKSTART.ja.md) · [한국어](docs/QUICKSTART.ko.md) · [Español](docs/QUICKSTART.es.md) · [Русский](docs/QUICKSTART.ru.md)

---

## What's New in DigiNexAI CineGen

> *v7.0.0 — built on top of Seedance 2.0 Skill OS v6.7.0 (MIT)*

This fork elevates the original skill OS with six major additions:

| Feature | Description |
|---|---|
| **Multi-Model Router** | Route prompts across Seedance 2.0, Kling, Veo 2, Sora, and Runway with surface-conditional prompt adaptation |
| **CineGen Storyboard Studio** | Full screenplay → scene breakdown → shot table → prompt compilation pipeline in one workflow |
| **Director's AI Palette** | Mood board spec, color-palette locking, style transfer guidance for consistent cross-clip visual language |
| **Production Dashboard** | Multi-episode / multi-campaign state tracker with clip lineage, canon registry, and delivery status |
| **Genre Intelligence Packs** | Expanded genre library: noir, sci-fi, music video, documentary, horror, rom-com, action, and social-media hook |
| **CineGen Eval Suite** | Automated quality gate: shot coherence score, anti-slop pass, continuity check, and moderation pre-screen in one run |

Each addition is a new sub-skill or reference in the same load-map architecture. Everything from the original — 25 sub-skills, 60+ reference documents, multilingual support, sequence engine, retake protocol — remains intact and is the foundation.

---

## Seen, Not Told

Seven scenes, seven prompts, five languages. Each is a complete fifteen-second story with a setup, a reversal, and a hold on whoever lost. Generated on Seedance 2.0 from the exact prompt beneath it: text to video, no reference assets, one take, no post work.

<table>
<tr>
<td width="50%" valign="top"><a href="#clip-01-by-appointment-only"><img src="assets/clips/clip-01-by-appointment-only.svg" alt="Slate for clip 01, English: Paint-stained overalls in a luxury boutique. 'The new owner is standing in the shop now.'" width="100%"></a></td>
<td width="50%" valign="top"><a href="#clip-02-hold-the-line"><img src="assets/clips/clip-02-hold-the-line.svg" alt="Slate for clip 02, English: 'Let it go, Tom! It's only a boat!' 'It's my father's!' The wave breaks." width="100%"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="#clip-03-这杯茶"><img src="assets/clips/clip-03-this-cup-of-tea.svg" alt="Slate for clip 03, 中文: 寿宴上，没人请她来。'这杯茶，我妈等了二十年。'" width="100%"></a></td>
<td width="50%" valign="top"><a href="#clip-04-超时二十分钟"><img src="assets/clips/clip-04-twenty-minutes-late.svg" alt="Slate for clip 04, 中文: '超时二十分钟，我要给差评。' 头盔摘下来，是一头花白的短发。" width="100%"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="#clip-05-사직서"><img src="assets/clips/clip-05-resignation.svg" alt="Slate for clip 05, 한국어: 사직서를 그의 서류 위에 올려놓는다. '제 보고서, 이름만 바꾸셨더군요.'" width="100%"></a></td>
<td width="50%" valign="top"><a href="#clip-06-最後の一球"><img src="assets/clips/clip-06-last-pitch.svg" alt="Slate for clip 06, 日本語: 夏の決勝、九回裏、雨。最後の一球はミットに収まる。" width="100%"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="#clip-07-ещё-один-раунд"><img src="assets/clips/clip-07-one-more-round.svg" alt="Slate for clip 07, Русский: «Хочешь бросить — бросай. Только мать смотрит.»" width="100%"></a></td>
<td width="50%" valign="top"></td>
</tr>
</table>

*(Clip details, shot tables and prompts are identical to the upstream v6.7.0 gallery — full context is preserved below.)*

---

## Start Here

The fastest path: describe what you want to see. The skill writes the shot.

```
A street musician plays violin in the rain. A child stops. The mother pulls them away.
The musician's bow slows but doesn't stop.
```

The skill routes this as a dramatic standalone clip, runs the Director's Read, picks a motivated camera and light, writes one action per shot, closes every shot with a lock line, and runs the moderation pre-screen before delivering the prompt.

For a faster install and first prompt, use the [Quickstart](docs/QUICKSTART.md).

---

## CineGen Storyboard Studio

> New in v7.0.0

Feed a screenplay excerpt, treatment, or idea. The studio breaks it into scenes, builds a shot table per scene, checks geometry on paper, compiles the prompts in sequence order, and assigns each prompt to the best available surface on your multi-model router config.

```
Load: skills/cinegen-storyboard-studio/SKILL.md
```

Workflow: treatment → scene breakdown → shot tables → prompt compilation → surface routing → delivery package.

The studio wraps the original sequence engine (`skills/seedance-sequence/SKILL.md`) and adds:
- Automatic beat counting and ladder classification per scene
- Color palette lock propagation across clips
- Surface-conditional prompt adaptation (Seedance, Kling, Veo 2, Sora, Runway)
- Shot coherence pre-check before any generation is paid for

---

## Multi-Model Router

> New in v7.0.0

Configure once, route intelligently:

```yaml
# agents/cinegen-router.yaml
surfaces:
  - id: seedance-2.0
    priority: 1
    strengths: [cloth, water, weather, crowd, 2d-anime, dialogue, 15s]
  - id: kling-2.0
    priority: 2
    strengths: [motion-quality, character-consistency, 5s-10s]
  - id: veo-2
    priority: 3
    strengths: [photorealism, long-form, complex-physics]
  - id: sora
    priority: 4
    strengths: [spatial-reasoning, scene-complexity, 20s-60s]
  - id: runway-gen4
    priority: 5
    strengths: [style-transfer, reference-fidelity, quick-iteration]
```

The router reads capability maps for each surface, matches them against the shot's requirements (motion type, duration, subject complexity, reference needs), and outputs a surface-conditional prompt pair: the primary and a fallback.

---

## Director's AI Palette

> New in v7.0.0

Lock the visual language of a project before writing a single prompt:

- **Mood board spec**: describe the reference films, lighting style, color temperature, and contrast ratio in structured fields
- **Palette lock**: three primary colors, two accent colors, shadow tone, highlight tone — all in human-readable names the model can interpret
- **Style carry**: each clip inherits the palette in its lock line without manual repetition

```
Load: references/cinegen-directors-palette.md
```

---

## Production Dashboard

> New in v7.0.0

Track multi-episode or multi-campaign production state:

- Clip registry with status (planned / in-generation / accepted / rejected / canon)
- Beat ledger per episode
- Delivery checklist per deliverable (resolution, aspect ratio, color space, audio, subtitles)
- Multi-language delivery status

```
Load: references/cinegen-production-dashboard.md
```

---

## Install

### Codex / Claude Code (recommended)

```bash
git clone https://github.com/DigiNexAI-CineGen-Seedance/DigiNexAI-CineGen-Seedance.git
cd DigiNexAI-CineGen-Seedance
python scripts/install_codex_skill.py --client codex --scope user
```

After install, restart your client so `diginexai-cinegen` appears in its skill list.

### Other agents

| Client | Install path | Notes |
|---|---|---|
| Claude Code | `~/.claude/skills/diginexai-cinegen/` | Restart after install |
| Gemini CLI | `~/.gemini/config/skills/diginexai-cinegen/` | Restart after install |
| Hermes | `~/.hermes/skills/diginexai-cinegen/` | Restart after install |
| OpenAI Codex | `.agents/skills/diginexai-cinegen/` | Project-scoped |
| Manual | Copy the repo folder, rename it `diginexai-cinegen` | See [manual install guide](docs/MANUAL_INSTALL.md) |

For scope options (user vs project), recovery, and long-path handling, see the [scope guide](docs/INSTALL_SCOPES.md) and [installer internals](docs/INSTALL_INTERNALS.md).

<details>
<summary>Replacement and recovery details</summary>

Use `--force` to replace an existing install. The installer writes atomically: a failed install never leaves a partial payload. The [install doctor](scripts/install_doctor.py) diagnoses a broken or outdated install and reports the corrective action without modifying anything.

```bash
python scripts/install_codex_skill.py --client codex --scope user --force
python scripts/install_doctor.py --target ~/.claude/skills/diginexai-cinegen/
```

</details>

---

## Choose a Workflow

<details>
<summary>Single clip (most common) — fast lane</summary>

Describe what you want. The skill goes directly to `skills/seedance-interview-short/SKILL.md`, runs the Director's Read, writes the prompt, and returns it with the shot table beneath.

Best for: standalone clips, social media hooks, product demos, music video moments.

</details>

<details>
<summary>Sequence / series — story engine</summary>

For connected clips, long stories, or multi-part campaigns. Load `skills/seedance-sequence/SKILL.md`. The sequence engine tracks story state across clips, maintains continuity, and prevents completed beats from replaying.

</details>

<details>
<summary>Screenplay → prompts — CineGen Storyboard Studio</summary>

Feed a treatment or screenplay excerpt. The studio breaks it into shots, tables the geometry, routes each shot to the best surface, and delivers a full prompt package.

Load `skills/cinegen-storyboard-studio/SKILL.md`.

</details>

<details>
<summary>Multi-model production — router workflow</summary>

Configure `agents/cinegen-router.yaml` with your available surfaces and budgets. The router assigns each clip to the best surface and writes surface-conditional prompts.

</details>

<details>
<summary>Repair / troubleshoot</summary>

A bad take goes to `skills/seedance-troubleshoot/SKILL.md`. Describe what rendered wrong; the skill diagnoses which constraint was violated and writes a corrected prompt.

</details>

---

## Architecture

```
DigiNexAI CineGen
├── SKILL.md                        Root skill (diginexai-cinegen)
├── skills/
│   ├── cinegen-storyboard-studio/  NEW: Screenplay → prompt pipeline
│   ├── cinegen-genre-packs/        NEW: Expanded genre intelligence
│   ├── seedance-sequence/          Sequence engine (upstream)
│   ├── seedance-continuation/      Continuation engine (upstream)
│   ├── seedance-camera/            Camera & cinematography (upstream)
│   ├── seedance-motion/            Motion & physics (upstream)
│   ├── seedance-style/             Style & palette (upstream)
│   ├── seedance-prompt/            Production prompt builder (upstream)
│   ├── seedance-prompt-short/      Compact prompt builder (upstream)
│   ├── seedance-interview/         Long interview & brief (upstream)
│   ├── seedance-interview-short/   Fast brief (upstream)
│   ├── seedance-recipes/           Genre templates (upstream)
│   ├── seedance-troubleshoot/      Repair loop (upstream)
│   ├── seedance-filter/            Safety rewrite (upstream)
│   ├── seedance-copyright/         IP & rights gate (upstream)
│   ├── seedance-pipeline/          API & surface pipeline (upstream)
│   ├── seedance-audio/             Audio & dialogue (upstream)
│   ├── seedance-lighting/          Lighting design (upstream)
│   ├── seedance-vfx/               VFX & effects (upstream)
│   ├── seedance-characters/        Character continuity (upstream)
│   ├── seedance-antislop/          Anti-slop rewriting (upstream)
│   └── seedance-examples-{zh,ja,ko}/ Multilingual examples (upstream)
├── references/
│   ├── cinegen-directors-palette.md   NEW: Mood board & palette lock
│   ├── cinegen-production-dashboard.md NEW: Multi-episode state tracker
│   ├── cinegen-multi-model-router.md   NEW: Surface routing logic
│   ├── cinegen-eval-suite.md           NEW: Automated quality gate
│   ├── directing-engine.md         (upstream)
│   ├── directors-read.md           (upstream)
│   ├── capability-map.md           (upstream)
│   ├── shot-table.md               (upstream)
│   ├── direct-for-the-model.md     (upstream)
│   └── [60+ upstream references]
├── agents/
│   ├── cinegen-router.yaml         NEW: Multi-model routing config
│   └── openai.yaml                 (upstream)
└── scripts/                        All upstream validators + new ones
```

![DigiNexAI CineGen operating diagram: seven gates feed the diginexai-cinegen root, which routes to the CineGen Storyboard Studio, Multi-Model Router, Director's AI Palette, and the full upstream skill cluster](assets/skill-map.svg)

---

## Evidence Status

| Claim | Status |
|---|---|
| Core skill OS (25 upstream sub-skills) | Validated by upstream v6.7.0 CI — schema, link, moderation, shot table, and anti-slop checks pass |
| CineGen Storyboard Studio | New in v7.0.0 — schema-validated, unrendered-pilot pending |
| Multi-Model Router | New in v7.0.0 — routing logic validated, live surface parity pending |
| Genre Intelligence Packs | New in v7.0.0 — schema-validated, language and render review pending |
| Director's AI Palette | New in v7.0.0 — spec authored, cross-clip carry pending rendered pilot |
| Multilingual prompts (zh, ja, ko, es, ru) | Six languages have full pages, quickstarts, and vocabulary |
| Rendered clips (all 7 gallery scenes) | Slates stand in; renders pending — see `docs/FRONT_PAGE_CLIPS.md` |

The [validation guide](docs/VALIDATION.md) explains what each check proves and what it cannot. The [comparison protocol](references/outcome-comparison.md) describes how to collect evidence without inventing results.

---

## Validation

```bash
# Full validation suite
python -m pytest tests/ -x -q

# Schema and link checks only
python scripts/validate_skills.py .
python scripts/validate_repo.py .

# Shot table lint
python scripts/shot_table_check.py .

# Moderation pre-screen on all shipped prompts
python scripts/moderation_prescreen.py .
```

All checks run in CI on every push. What each check proves and what it cannot is in [docs/VALIDATION.md](docs/VALIDATION.md).

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full history.

**v7.0.0** — DigiNexAI CineGen fork. Added CineGen Storyboard Studio, Multi-Model Router, Director's AI Palette, Production Dashboard, Genre Intelligence Packs, and CineGen Eval Suite. Rebranded root skill as `diginexai-cinegen`. All upstream v6.7.0 content, tests, and validators preserved.

---

## Credits & Attribution

Built on **Seedance 2.0 Skill OS v6.7.0** by [Emily / Iamemily2050](https://github.com/Emily2040), released under MIT.

Extended and maintained as **DigiNexAI CineGen — Seedance Edition** by [DigiNexAI](https://github.com/DigiNexAI-CineGen-Seedance).

---

## License

[MIT](LICENSE). This project extends the original MIT-licensed Seedance 2.0 Skill OS. All additions in this fork are released under the same MIT license. See [CREDITS.md](CREDITS.md) for attribution details.
