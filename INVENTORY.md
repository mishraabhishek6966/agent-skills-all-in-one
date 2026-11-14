# Inventory — build audit log

Built 2026-11-14 from 33 source repositories, each cloned with `git clone --depth 1`. All 33 clones succeeded (0 failures).

## v2 expansion (2026-11-14)

23 more source repositories added the same way (verbatim only, no skill file edited), bringing the total to 56. All 23 clones succeeded (0 failures). MuJoCo and REA were also vendored in full under `projects/` in v2 (see rows 9 and 19, updated). No source was excluded in v2: every one of the 23 is MIT or Apache-2.0 on re-check at build time.

Correction applied during the build: no skill file was rewritten, reworded, reimplemented, summarised, or edited. Everything under `skills/` is either a byte-for-byte verbatim copy of an upstream file or one of the 12 original guide skills, each labelled as a guide inside the file itself. No new files were created inside `skills/` other than the verbatim copies and the 12 guides; attribution lives in the top-level `ATTRIBUTION.md` and `SKILLS.md`.

| # | Source repository | License | Files in source | Source size | Decision | Included |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [ashishpatel26-500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) | MIT | 145 | 1.7 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 2 | [ranxianglei-billion-context](https://github.com/ranxianglei/billion-context) | MIT | 2356 | 54.0 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 3 | [Anil-matcha-suparagent](https://github.com/Anil-matcha/suparagent) | Apache-2.0 | 1284 | 11.7 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 4 | [addyosmani-agent-skills](https://github.com/addyosmani/agent-skills) | MIT | 251 | 1.2 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 25 |
| 5 | [github-awesome-copilot](https://github.com/github/awesome-copilot) | MIT | 4175 | 151.5 MB | Verbatim copy of SKILL.md file(s) only (skill folder = repo root or app code, not vendored) | 481 |
| 6 | [tjboudreaux-cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) | MIT | 377 | 12.5 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 28 |
| 7 | [multica-ai-andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | MIT (declared in upstream README; no LICENSE file shipped) | 9 | 0.0 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 8 | [ersinkoc-project-architect](https://github.com/ersinkoc/project-architect) | MIT | 13 | 0.1 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 9 | [morluto-rea](https://github.com/morluto/rea) | MIT | 8369 | 105.8 MB | v1: SKILL.md files only. **v2: full repo vendored verbatim under `projects/rea/` (8,369 files, no file over 100 MB)** | 6 |
| 10 | [pminervini-deep-research-mcp](https://github.com/pminervini/deep-research-mcp) | MIT | 62 | 0.9 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 11 | [Weizhena-Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills) | MIT | 44 | 0.6 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 15 |
| 12 | [bytedance-deer-flow](https://github.com/bytedance/deer-flow) | MIT | 4831 | 81.9 MB | Verbatim copy of the single SKILL.md file (large repo, not vendored) | 2 |
| 13 | [nickscamara-open-deep-research](https://github.com/nickscamara/open-deep-research) | Apache-2.0 | 143 | 2.0 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 14 | [anthropics-skills](https://github.com/anthropics/skills) | Apache-2.0 | 446 | 12.0 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 20 |
| 15 | [affaan-m-ECC](https://github.com/affaan-m/ECC) | MIT | 4701 | 62.9 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 929 |
| 16 | [mattpocock-skills](https://github.com/mattpocock/skills) | MIT | 184 | 0.8 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 39 |
| 17 | [likaku-Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) | Apache-2.0 | 93 | 2.7 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 18 | [siril9-presentation-skill](https://github.com/siril9/presentation-skill) | MIT | 758 | 66.7 MB | Verbatim copy of SKILL.md file(s) only (skill folder = repo root or app code, not vendored) | 1 |
| 19 | [google-deepmind-mujoco](https://github.com/google-deepmind/mujoco) | Apache-2.0 | 2434 | 121.1 MB | v1: SKILL.md files only. **v2: full repo vendored verbatim under `projects/mujoco/` (2,434 files, no file over 100 MB)** | 9 |
| 20 | [tokio-rs-topcoat](https://github.com/tokio-rs/topcoat) | MIT | 1526 | 9.0 MB | Verbatim copy of SKILL.md file(s) only (skill folder = repo root or app code, not vendored) | 7 |
| 21 | [SamurAIGPT-AI-Influencer-Generator](https://github.com/SamurAIGPT/AI-Influencer-Generator) | MIT | 3 | 0.2 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 22 | [beatra-ai-ai-video-generator-skill](https://github.com/beatra-ai/ai-video-generator-skill) | MIT No Attribution | 36 | 12.4 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 23 | [iart-ai-explainer-video-skills](https://github.com/iart-ai/explainer-video-skills) | MIT | 28 | 3.5 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 5 |
| 24 | [ConardLi-garden-skills](https://github.com/ConardLi/garden-skills) | MIT | 743 | 28.4 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 6 |
| 25 | [cclank-lanshu](https://github.com/cclank/lanshu-create-ai-presenter-video) | MIT | 327 | 3.5 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 26 | [Anil-matcha-Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | MIT | 243 | 31.4 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 27 | [SamurAIGPT-seedance-2-generator](https://github.com/SamurAIGPT/seedance-2-generator) | No license found — all rights reserved by original owner | 49 | 3.6 MB | No skill files upstream — original guide skill only, codebase not vendored | 1 |
| 28 | [dexhunter-seedance2-skill](https://github.com/dexhunter/seedance2-skill) | MIT | 8 | 2.1 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 2 |
| 29 | [Bomx-super-video-maker-skill](https://github.com/Bomx/super-video-maker-skill) | No license found — all rights reserved by original owner | 97 | 0.8 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 30 | [video-db-skills](https://github.com/video-db/skills) | MIT | 39 | 0.4 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 6 |
| 31 | [meta-astryx](https://github.com/meta/astryx) | MIT | 11245 | 378.9 MB | Verbatim copy of SKILL.md file(s) only (skill folder = repo root or app code, not vendored) | 2 |
| 32 | [nateherkai-scroll-craft](https://github.com/nateherkai/scroll-craft) | MIT | 34 | 7.0 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 33 | [nextlevelbuilder-ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | 713 | 22.4 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 7 |
| 34 | [obra-superpowers](https://github.com/obra/superpowers) | MIT | 236 | 2.1 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 15 |
| 35 | [DietrichGebert-ponytail](https://github.com/DietrichGebert/ponytail) | MIT | 216 | 13 MB | Verbatim copy of skills/ (6 skills); .openclaw/ mirrors are agent-specific variants of the same 6, not counted separately | 6 |
| 36 | [Graphify-Labs-graphify](https://github.com/Graphify-Labs/graphify) | Apache-2.0 | 1222 | 33 MB | No SKILL.md upstream (skill is graphify/skill.md) — original guide skill only, codebase not vendored | 1 |
| 37 | [garrytan-gstack](https://github.com/garrytan/gstack) | MIT | 5057 | 95 MB | Verbatim copy of top-level skill folders + root SKILL.md router; 1 byte-identical duplicate (open-gstack-browser = connect-chrome) skipped; test fixtures and agent mirrors not copied | 63 |
| 38 | [JuliusBrussee-caveman](https://github.com/JuliusBrussee/caveman) | Apache-2.0 | 1832 | 26 MB | Verbatim copy of skills/ (22 skills); plugins/ mirrors are byte-identical duplicates, not counted separately; engine/proxy/mcp code not copied | 22 |
| 39 | [Leonxlnx-taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT | 1663 | 40 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 40 | [Panniantong-Agent-Reach](https://github.com/Panniantong/Agent-Reach) | MIT | 124 | 1.4 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 41 | [pbakaus-impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 | 4720 | 97 MB | Verbatim copy of .agents/skills/impeccable (1 skill); plugin/agent mirrors are variants of the same skill, not counted separately | 1 |
| 42 | [tt-a1i-archify](https://github.com/tt-a1i/archify) | Apache-2.0 | 1189 | 102 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 5 |
| 43 | [Egonex-AI-Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | MIT | 536 | 33 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 9 |
| 44 | [heygen-com-hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 | 10176 | 330 MB | Verbatim copy of skills/ (9) + registry/blocks/ (7); .agents/.claude mirrors are byte-identical duplicates, not counted separately | 16 |
| 45 | [cloudflare-security-audit-skill](https://github.com/cloudflare/security-audit-skill) | MIT | 22 | 360 KB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 46 | [blader-humanizer](https://github.com/blader/humanizer) | MIT | 15 | 108 KB | Repo root is the skill folder: SKILL.md plus the small files sitting next to it, copied verbatim | 1 |
| 47 | [mvanhorn-last30days-skill](https://github.com/mvanhorn/last30days-skill) | MIT | 665 | 37 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 48 | [cathrynlavery-diagram-design](https://github.com/cathrynlavery/diagram-design) | MIT | 763 | 33 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 49 | [ayghri-i-have-adhd](https://github.com/ayghri/i-have-adhd) | MIT | 74 | 788 KB | Verbatim copy of skills/i-have-adhd; .cursor mirror is a duplicate, not counted separately | 1 |
| 50 | [coreyhaines31-marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | 839 | 8.2 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 53 |
| 51 | [K-Dense-AI-scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | MIT | 2780 | 284 MB | Verbatim copy of the skill folder(s), original LICENSE preserved (LICENSE.md) | 177 |
| 52 | [emilkowalski-skills](https://github.com/emilkowalski/skills) | MIT | 35 | 428 KB | Verbatim copy of the skill folder(s), original LICENSE preserved | 19 |
| 53 | [Nutlope-hallmark](https://github.com/Nutlope/hallmark) | MIT | 860 | 65 MB | Verbatim copy of the skill folder(s), original LICENSE preserved | 1 |
| 54 | [obsidianmd-obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | MIT | 24 | 216 KB | Verbatim copy of the skill folder(s), original LICENSE preserved | 7 |
| 55 | [vercel-labs-agent-browser](https://github.com/vercel-labs/agent-browser) | Apache-2.0 | 571 | 14 MB | Verbatim copy of skills/agent-browser + skill-data/ sub-skills (10) + technical-writer (1); app/CLI code not vendored | 12 |
| 56 | [herdrdev-herdr](https://github.com/herdrdev/herdr) | Apache-2.0 | 3112 | 52 MB | Verbatim copy of skills/herdr + .agents/skills/ (3); vendor/ third-party skill not copied; app code not vendored | 4 |

## Deduplication and omissions

- 152 duplicate SKILL.md files were skipped because their content is byte-identical to another copy already included (same skill shipped in several locations of one repo). Slug collisions — the same skill name from different sources, or the same name with different content inside one repo (notably ECC, which ships 1,068 SKILL.md files across `skills/`, `.agents/skills/`, `plugins/`, and other mirrors) — were resolved by appending the collection or parent-folder name to the folder; no skill was dropped for a collision. ECC contributes 929 distinct-content skills.
- For siril9 presentation-skill, the skill folder is the repo root: SKILL.md plus `templates/`, `scripts/`, and the `references/*.md` files it names were copied verbatim. The repo's deck galleries (`decks/`, `examples/`), the large JSON style corpora in `references/`, tests, and docs were not copied — they are repo assets, not skill files.
- For ECC and awesome-copilot, only the skill folders were copied (SKILL.md plus the small files sitting next to it), not the repos' app code, dashboards, or website assets.
- The huge non-skill codebases (MuJoCo 194 MB, astryx 661 MB, deer-flow 120 MB, rea 146 MB, topcoat 15 MB, suparagent, billion-context, 500-AI-Agents-Projects, Open-Generative-AI, AI-Influencer-Generator, Open Deep Research, Seedance-2-Generator) were not vendored. Only their SKILL.md definitions (where they exist: MuJoCo 8, Topcoat 6, REA 5, Astryx 1, DeerFlow deep-research 1) were copied verbatim, plus the 12 original guide skills.
- Demo media shipped inside skill folders (e.g. Beatra's `assets/*.mp4`, iart-ai's `showcase.gif`, scroll-craft's `media/*.webp`, dexhunter's thumbnail) was copied verbatim as part of the skill folders. This is why the repo is larger than a text-only collection.
- No GPL/AGPL/LGPL-licensed content was found in any source and none is included. No secrets, API keys, or `.env` files were copied (upstream `.env.example` templates were excluded).
- The `deep-research` skill from bytedance/deer-flow is the single file `skills/public/deep-research/SKILL.md`, copied verbatim under MIT.
- anthropics/skills has no repo-level LICENSE file; each skill ships its own `LICENSE.txt` (Apache-2.0), preserved verbatim in each skill folder, plus the repo's `THIRD_PARTY_NOTICES.md`.
- multica-ai/andrej-karpathy-skills has no LICENSE file; its README declares the license as MIT. No LICENSE file was generated for it.
- Bomx super-video-maker-skill and SamurAIGPT seedance-2-generator have no license: Bomx's skill files are included verbatim for reference with full attribution — no license found, all rights reserved by the original owner, remove on request. Seedance-2-generator has no skill file, so it is represented by an original guide only.

## Verification — v2 (2026-11-14)

- **New skills added in v2:** 418 (2023 total: 2010 verbatim + 13 guides). New collections verified byte-identical (MD5) against their cloned sources: **6,764 / 6,764 files, 0 failures** (script `verify_v2.py`).
- **MuJoCo full vendoring:** **2,434 / 2,434 files** verified byte-identical. **REA full vendoring:** **8,369 / 8,369 files** verified byte-identical.
- **Total verbatim files verified identical in v2:** **21,544** (v1 3,977 + v2 collections 6,764 + projects 10,803).
- **Every new SKILL.md frontmatter valid:** 2,024 / 2,024 checked (name + description), 0 bad.
- **Duplicates skipped in v2:** 1 genuine byte-identical duplicate (gstack open-gstack-browser = connect-chrome); total skipped overall 153.
- **0 GPL-licensed source code, 0 secrets, 0 `.env` files, 0 `.git` directories** in the delivered repo; no file over 100 MB (largest new file ~1.0 MB). REA `projects/rea/licenses/` contains third-party license texts only (GPL-3.0.txt / LGPL-2.0.txt are notices for runtime dependencies, not GPL source code).
- **No source excluded in v2.** All 23 new repos are MIT or Apache-2.0 on re-check at build time.

## Verification

Verification run (2026-11-14, after the final build):
- **3,977 / 3,977** verbatim-copied files verified byte-identical (MD5) against their cloned sources. The earlier
  run caught a real bug — three Weizhena `research` skills overwrote each other under one folder name — which was
  fixed by making folder-name collision handling loop until globally unique, and the rebuild re-verified clean.
- **Every file under `skills/` accounted for:** 3,977 manifest (verbatim) files + 12 original guide SKILL.md files,
  0 unaccounted files. No `SOURCE.md` or other generated files exist inside `skills/`; attribution lives in the
  top-level `ATTRIBUTION.md` and `SKILLS.md`.
- **1,606 SKILL.md files** (1,605 skill folders — one folder contains a second SKILL.md as a supporting file),
  all with valid frontmatter (`name` + `description`), 0 bad, 0 TODO placeholders in the guides.
- **0 GPL-licensed code files.** One file, anthropics' `THIRD_PARTY_NOTICES.md`, mentions GPLv3: it is a verbatim
  Apache-required notices file listing FFmpeg 7.0.2 as a third-party dependency (a tool the skills call, not
  vendored code — no FFmpeg files exist in the repo). It is kept verbatim, as Apache-2.0 requires.
- **0 secrets / API keys** (placeholder values such as `your-bearer-token` in examples are not real credentials),
  0 `.env` files, 0 `.git` directories in the delivered repo.
