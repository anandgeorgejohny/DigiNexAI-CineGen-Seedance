# Credits and Attribution

## Upstream Project

**DigiNexAI CineGen — Seedance Edition** is built on and extends:

**Seedance 2.0 Skill OS** (v6.7.0)
- Repository: [https://github.com/Emily2040/seedance-2.0](https://github.com/Emily2040/seedance-2.0)
- Author: Emily / Iamemily2050 ([https://github.com/Emily2040](https://github.com/Emily2040))
- License: MIT
- Description: A modular agent-skill operating system for directing ByteDance Seedance 2.0 video. Turns vague ideas into production-ready prompts, directs each scene like a filmmaker, keeps platform facts source-dated, rewrites unsafe IP, and plans long-form stories across many clips.

All upstream content (skills, references, scripts, tests, data files, schemas, examples, documentation, and assets) is used under the MIT license and is preserved without modification except for the root skill name (`SKILL.md` front-matter changed from `seedance-20` to `diginexai-cinegen`) and the installer script's `SKILL_NAME` constant.

## This Fork

**DigiNexAI CineGen — Seedance Edition** (v7.0.0)
- Repository: [https://github.com/DigiNexAI-CineGen-Seedance/DigiNexAI-CineGen-Seedance](https://github.com/DigiNexAI-CineGen-Seedance/DigiNexAI-CineGen-Seedance)
- License: MIT

### New Content in This Fork

The following files are new additions authored for this fork and are not present in the upstream repository:

| File | Description |
|---|---|
| `skills/cinegen-storyboard-studio/SKILL.md` | Full screenplay → prompt pipeline skill |
| `skills/cinegen-genre-packs/SKILL.md` | Expanded genre intelligence library (8 genres) |
| `references/cinegen-directors-palette.md` | Mood board and cross-clip palette lock specification |
| `references/cinegen-multi-model-router.md` | Multi-model surface routing reference |
| `references/cinegen-production-dashboard.md` | Multi-episode production state tracker |
| `references/cinegen-eval-suite.md` | Automated quality gate specification |
| `agents/cinegen-router.yaml` | Router configuration file |
| `CREDITS.md` | This file |

### Changes to Upstream Files

| File | Change |
|---|---|
| `README.md` | Complete rewrite for DigiNexAI CineGen branding and new features |
| `SKILL.md` | Front-matter updated: name, description, version, tags; CineGen entries added to Load Map |
| `scripts/install_codex_skill.py` | `SKILL_NAME` constant changed from `seedance-20` to `diginexai-cinegen` |
| `CHANGELOG.md` | v7.0.0 entry prepended |

All other upstream files are unchanged.

## License

Both the upstream content and the new additions in this fork are released under the MIT License. See [LICENSE](LICENSE) for the full text.
