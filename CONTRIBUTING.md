# Contributing

Contributions are welcome. Please follow these rules — they are what keep this collection faithful to its sources.

1. **Do not rewrite, reword, or edit anyone else's skill.** Skills are copied verbatim from their source repositories. If a skill has a mistake, fix it upstream or open an issue here — do not silently edit the copy.
2. **New skills** go in `skills/<category>/<collection>/<skill-name>/` as verbatim copies of the upstream skill folder, with the upstream `LICENSE` preserved in the collection folder and an entry added to `ATTRIBUTION.md` and `SKILLS.md` (owner, repo URL, license).
3. **No-license sources** may be included verbatim for reference with attribution and a note that no license was found, all rights reserved by the original owner, remove on request. Do not rewrite them to get around the missing license.
4. **Do not vendor whole codebases.** For large tools, include only their skill definitions, or add a separate original guide file clearly labelled as a guide (not the original tool) — see the existing `*-guide` skills.
5. **Never copy GPL/AGPL/LGPL-licensed code or text.** If a source turns out to be copyleft-licensed, do not include it; note it in `INVENTORY.md` instead.
6. **Keep it lean.** Do not add large binaries, videos, or datasets beyond what the skill itself ships. Link to heavy assets instead of vendoring them.
7. **No secrets.** No API keys, tokens, or `.env` files — ever.
