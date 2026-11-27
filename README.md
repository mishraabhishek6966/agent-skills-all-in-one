# Agent Skills All-in-One

<p align="center">
  <strong>2,041 ready-to-use agent skills from 56 open-source repos — in one place.</strong><br>
  Copy a skill into Claude Code, Codex, or any agent that reads <code>SKILL.md</code>, and it just works.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-2041-blue" alt="2041 skills">
  <img src="https://img.shields.io/badge/source%20repos-56-black" alt="56 source repos">
  <img src="https://img.shields.io/badge/license-MIT*-green" alt="MIT for the collection">
  <img src="https://img.shields.io/badge/verbatim-100%25%20unaltered-orange" alt="100% unaltered">
  <img src="https://img.shields.io/badge/files-22%2C463-blue" alt="22460 files">
</p>

<p align="center">
  <a href="#quick-start">⬇ Get started</a> ·
  <a href="#categories">Browse categories</a> ·
  <a href="#sources--credits---all-56-repos">All 56 sources</a>
</p>

| | |
|---|---|
| **Skills** | **2,041** |
| **Source repos combined** | **56** |
| **Categories** | **9** |
| **Files verified identical** | **23,538** |
| **Size** | 216 MB zipped · 440 MB unzipped |

> *MIT covers only this collection's own files. Every skill inside keeps the license its author shipped — see [License](#license).

## Contents

- [What is this?](#what-is-this)
- [Preview](#preview)
- [Categories](#categories)
- [Quick start](#quick-start)
- [Repo structure](#repo-structure)
- [Sources & credits — all 56 repos](#sources--credits---all-56-repos)
- [License](#license)
- [How this was built](#how-this-was-built)
- [Contributing](#contributing)

## What is this?

Every skill in this repo started life in a different GitHub project. Hunting across 56 repos to find the right workflow is slow — so this collection brings them together, **exactly as the original authors wrote them**, with their licenses and credits kept in place.

Open **SKILLS.md**, find the workflow you need, copy that one folder into your agent — done. No build step, no conversion, no edits.

- ✅ **Verbatim, always.** 23,538 files checked byte-for-byte against their sources.
- ✅ **Credit where it's due.** Every source is listed below and in **ATTRIBUTION.md**.
- ✅ **Licenses preserved.** Each folder keeps its original license. MIT covers only this collection's own files.

> **About the large tools** — MuJoCo and REA are now vendored in full under `projects/mujoco/` and `projects/rea/` (their complete upstream code, not just their skills). Topcoat and the other large codebases still aren't vendored as code; they're included as clearly labelled guides that point you to the original project.

## Preview

A few examples of what these skills produce — the full media for each skill lives in its own folder.

| | |
|---|---|
| <img src="skills/presentations/mck-ppt-design/mck-ppt-design/docs/img/hero.png" alt="McKinsey-style presentation" width="300"> | <img src="skills/video-media/lanshu-presenter-video/lanshu-create-ai-presenter-video/explainer/gallery/nine-styles-kv-cache.jpg" alt="AI presenter video styles" width="300"> |
| **Presentations** — McKinsey-style decks | **Video & Media** — AI presenter video styles |
| <img src="skills/deep-research/last30days/last30days/assets/dog-as-human.png" alt="Deep research example" width="300"> | <img src="skills/web-ui-ux/taste-skill/taste-skill/assets/scenes/_demo/photo-c391.jpg" alt="Taste skill design demo" width="300"> |
| **Deep Research** — research example output | **Web UI / UX** — design demo photo |
| <img src="projects/mujoco/doc/images/models/humanoid.gif" alt="MuJoCo humanoid simulation" width="300"> | <img src="projects/rea/assets/rea-plugin.png" alt="REA reverse engineering plugin" width="300"> |
| **Tools** — MuJoCo humanoid simulation | **Coding** — REA reverse-engineering plugin |

## Categories

| Category | Skills | What you can do with them |
|---|---:|---|
| 📊 **Presentations & Documents** | 1003 | PowerPoint & McKinsey-style decks, Word, Excel, PDFs, frontend design, docs co-authoring — including official pptx / docx / xlsx / pdf skills |
| 💻 **Coding, Thinking & Architecture** | 667 | TDD, code review, debugging, refactoring, system design & architecture. Python, TypeScript, React, Next.js, Django, Laravel, Rust, Go — plus Karpathy-style thinking and 482 Copilot-style skills |
| 🎬 **Video & Media** | 41 | Explainer videos, AI presenters & influencers, short-form video, Seedance 2 generation, editing and media workflows |
| 🔎 **Deep Research** | 21 | Structured research, multi-step investigation, fact-checking and synthesis — including DeerFlow and open deep-research workflows |
| 🛠️ **Tools** | 39 | MuJoCo physics, Topcoat (Rust), reverse engineering with REA, and other developer tooling guides |
| 🎨 **Web UI / UX & Design** | 34 | Modern interfaces, design systems, scroll animation and polished web experiences |
| 🤖 **Agents & Memory** | 4 | Multi-agent systems, very long context, and 500 AI agent project examples to learn from |
| 📣 **Marketing** | 53 | CRO, copywriting, SEO, ads, analytics, launches, and growth |
| 🔬 **Science** | 177 | Biology, chemistry, medicine, drug discovery, and scientific computing |

The full catalog — every skill, its source, license, and status — is in [`SKILLS.md`](./SKILLS.md). The build audit log for all 56 sources is in [`INVENTORY.md`](./INVENTORY.md).

## Quick start

### 1. Clone the repo

```bash
git clone <your-repo-url> agent-skills-all-in-one
cd agent-skills-all-in-one
```

### 2. Find your skill

Search [`SKILLS.md`](./SKILLS.md) or browse by category in `skills/`.

### 3. Drop it in

Copy the skill folder into your agent. It activates automatically for that task.

```bash
# Claude Code — copy one skill into your personal skills folder
cp -r skills/presentations/anthropics/pptx ~/.claude/skills/

# or into a single project only
cp -r skills/coding/awesome-copilot/<skill-name> ./.claude/skills/
```

Works the same way for Codex and any other agent that reads `SKILL.md` — just use that agent's skills folder.

### Push your own copy to GitHub

```bash
git init && git add . && git commit -m "Agent Skills All-in-One: 2,041 skills from 56 repos"
git branch -M main
git remote add origin https://github.com/<your-username>/agent-skills-all-in-one.git
git push -u origin main
```

## Repo structure

```
agent-skills-all-in-one/
├── README.md          ← you are here
├── SKILLS.md          ← searchable index of all 2,041 skills
├── ATTRIBUTION.md     ← full credits for all 56 sources
├── INVENTORY.md       ← every file + its license
├── LICENSE            ← MIT, for this collection only
├── skills/
    ├── presentations/     991 skills
    ├── coding/            667 skills
    ├── video-media/        41 skills
    ├── deep-research/      21 skills
    ├── tools/              39 skills
    ├── web-ui-ux/          33 skills
    ├── agents-memory/       4 skills
    ├── marketing/          53 skills
    └── science/           177 skills
└── projects/          MuJoCo + REA, vendored in full (not skills)
```

## What each skill folder contains

- `SKILL.md` — the skill itself, exactly as published upstream.
- Supporting files (scripts, references, templates, demo media) where the original skill shipped them.
- `LICENSE` / `LICENSE.txt` — the original license, preserved verbatim at the collection level (and per skill where the source shipped one that way).

Attribution for every skill (source repository, owner, license) is in [`ATTRIBUTION.md`](./ATTRIBUTION.md) and [`SKILLS.md`](./SKILLS.md). No attribution files were added inside `skills/` — the folders contain only the upstream files (plus the 13 labelled guides).

## Sources & credits — all 56 repos

Every skill belongs to its original author. Go star the originals — they did the work.

### Presentations (6 repos)

- [mattpocock/skills](https://github.com/mattpocock/skills) — Skills for presentations & workflows
- [affaan-m/ECC](https://github.com/affaan-m/ECC) — Large all-in-one skill collection
- [likaku/Mck-ppt-design-skill](https://github.com/likaku/Mck-ppt-design-skill) — McKinsey-style presentation design
- [siril9/presentation-skill](https://github.com/siril9/presentation-skill) — Presentation generation
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official skills
- [blader/humanizer](https://github.com/blader/humanizer) — Rewrites AI-sounding text to read human

### Video & media (11 repos)

- [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) — Media & creative skills
- [iart-ai/explainer-video-skills](https://github.com/iart-ai/explainer-video-skills) — Explainer video production
- [cclank/lanshu-create-ai-presenter-video](https://github.com/cclank/lanshu-create-ai-presenter-video) — AI presenter videos
- [video-db/skills](https://github.com/video-db/skills) — VideoDB workflows
- [Bomx/super-video-maker-skill](https://github.com/Bomx/super-video-maker-skill) — End-to-end video making
- [SamurAIGPT/AI-Influencer-Generator](https://github.com/SamurAIGPT/AI-Influencer-Generator) — AI influencer generation
- [beatra-ai/ai-video-generator-skill](https://github.com/beatra-ai/ai-video-generator-skill) — AI video generation
- [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) — Open generative AI studio
- [dexhunter/seedance2-skill](https://github.com/dexhunter/seedance2-skill) — Seedance 2 video skill
- [SamurAIGPT/seedance-2-generator](https://github.com/SamurAIGPT/seedance-2-generator) — Seedance 2 generator
- [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) — Write video as HTML scenes, render frame-exact MP4

### Deep research (6 repos)

- [Weizhena/Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills) — Deep research skills
- [pminervini/deep-research-mcp](https://github.com/pminervini/deep-research-mcp) — Deep research MCP server
- [bytedance/deer-flow](https://github.com/bytedance/deer-flow/blob/main/skills/public/deep-research/SKILL.md) — DeerFlow deep-research skill
- [nickscamara/open-deep-research](https://github.com/nickscamara/open-deep-research) — Open deep research
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) — Internet research across X/Reddit/YouTube/GitHub
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — Research any topic, last 30 days

### Web UI / UX & design (8 repos)

- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) — UI/UX design skill
- [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) — Scroll animation craft
- [meta/astryx](https://github.com/meta/astryx) — Meta design tooling
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — Anti-slop art direction
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — Design vocabulary + anti-slop detector
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) — Editorial diagrams as HTML+SVG
- [emilkowalski/skills](https://github.com/emilkowalski/skills) — Motion/interaction polish, Apple design rules
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark) — Anti-slop design, 50 themes, browser linter

### Coding, thinking & architecture (14 repos)

- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — Karpathy-style thinking skills
- [tjboudreaux/cc-thinking-skills](https://github.com/tjboudreaux/cc-thinking-skills) — Thinking frameworks
- [ersinkoc/project-architect](https://github.com/ersinkoc/project-architect) — Project architecture
- [github/awesome-copilot](https://github.com/github/awesome-copilot) — 482 Copilot-style skills & prompts
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Engineering agent skills
- [morluto/rea](https://github.com/morluto/rea) — Reverse engineering anything — guide
- [obra/superpowers](https://github.com/obra/superpowers) — Full engineering method: brainstorm, plan, TDD, review
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — Lazy senior dev mode
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) — Codebase → queryable knowledge graph — guide
- [garrytan/gstack](https://github.com/garrytan/gstack) — CEO/reviewer/QA/release-engineer pipeline
- [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) — Terse output, fewer tokens
- [tt-a1i/archify](https://github.com/tt-a1i/archify) — Idea/codebase → interactive architecture diagram
- [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) — Codebase → interactive knowledge graph
- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — Multi-phase security audits

### Agents & memory (4 repos)

- [Anil-matcha/suparagent](https://github.com/Anil-matcha/suparagent) — Multi-agent framework
- [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context) — Very long context
- [ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) — 500 agent project examples
- [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) — ADHD-friendly agent replies

### Marketing (1 repo)

- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — Marketing: CRO, copy, SEO, ads, analytics, launches

### Science (1 repo)

- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) — AI scientist: biology, chemistry, medicine, drug discovery

### Tools (3 repos)

- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) — Agent skills for Obsidian
- [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) — Rust CLI letting an agent drive Chrome
- [herdrdev/herdr](https://github.com/herdrdev/herdr) — Terminal multiplexer for running many coding agents

### Related tools (2 repos · guides, not vendored code)

- [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) — Physics simulation — guide
- [tokio-rs/topcoat](https://github.com/tokio-rs/topcoat) — Rust framework — guide

## License

**MIT for the collection, original licenses for the skills.** The README, index, and curation in this repo are MIT. Every skill inside keeps the license its author shipped — see the LICENSE file in each folder and **INVENTORY.md** before redistributing a specific skill.

Two sources had **no license found** (all rights reserved by default): Bomx's super-video-maker and SamurAIGPT's seedance-2-generator. Bomx's skill files are included verbatim for reference with full attribution; if the owner asks for removal, they will be removed on request. Seedance-2-generator has no skill file in its repo, so it is represented by an original guide only — no upstream files were copied for it.

Large codebases (Topcoat, Astryx, DeerFlow, Suparagent, billion-context, 500-AI-Agents-Projects, Open-Generative-AI, AI-Influencer-Generator, Open Deep Research, Seedance-2-Generator, and the other large skill collections) were **not vendored** — only their small skill definitions (where they exist) were copied verbatim, plus the 13 original guide skills that are clearly labelled as guides and link back to the upstream projects. The guides are not the original tools.

**MuJoCo and REA are the exception, at the owner's request:** their complete upstream code is vendored in full under `projects/mujoco/` and `projects/rea/` (MuJoCo 2,476 files, REA 9,708 files, Apache-2.0 / MIT respectively, no file over 100 MB). Their skill folders in `skills/` hold the usual verbatim skill copies. REA's `projects/rea/licenses/` folder contains third-party license texts only — including GPL-3.0.txt and LGPL-2.0.txt as required notices for runtime dependencies (MinGW-w64 / GCC runtime, Ghidra, Frida) — not REA source code under GPL; no GPL-licensed source code was found in REA or MuJoCo.

No GPL/AGPL/LGPL content is included. Trademarks belong to their owners; this collection is independent and is not affiliated with, endorsed by, or sponsored by any upstream project.

Found your work here and want a credit changed or a skill removed? Open an issue — it will be fixed promptly.

## How this was built

1. Each of the 56 source repositories was cloned (`git clone --depth 1`).
2. Its license was read and recorded.
3. Permissive and no-license sources: skill files copied verbatim, with attribution and the original license preserved. Byte-identical duplicate files were kept once; same-name collisions were resolved by suffixing the folder name.
4. Huge non-skill codebases: not vendored. Only their skill definitions were copied, plus original guide skills clearly labelled as guides.
5. Verified: every copied file checked byte-for-byte against its source (see [`INVENTORY.md`](./INVENTORY.md)), every `SKILL.md` checked for valid frontmatter, no GPL-licensed source code, no secrets, no leftover placeholders. v2 added 23 more repos (418 new skills) the same way, plus MuJoCo and REA vendored in full under `projects/`.

Full detail: [`INVENTORY.md`](./INVENTORY.md).

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). The short version: never rewrite, reword, or edit anyone else's skill; copy verbatim with the original `LICENSE` and attribution; never copy GPL work; never commit secrets or large binaries.

Want to add a skill? Fork, add the folder verbatim with its license, update SKILLS.md and ATTRIBUTION.md, and open a PR.
