# Chitti Krishna AI Video Studio 🎬

A reusable, Markdown-first production knowledge base for **Chitti Krishna Insights**.
Designed for Telugu-first comedy, Modern Sri Krishna explainers, Jeevitha Vaikuntapali, health, finance, psychology, and multilingual shorts.

## Get started in 15 minutes
1. Read `START-HERE.md` and `AGENTS.md`.
2. Fill `00-Studio/brand-and-style-bible.md` and approve `02-Characters/modern-sri-krishna/character-bible.md`.
3. Add your actual approved photos to each character's `references/` directory (photos and videos are excluded from Git by default).
4. Duplicate `06-Episodes/_EPISODE-TEMPLATE/` to `06-Episodes/EP-001-topic-name/`.
5. Edit `brief.md`, `script-te.md`, `shot-list.md`, then `prompts/S01-SH01.md`.
6. Generate references first, approve them, and then generate only the shots that need motion.
7. Keep selected takes in `take-log.md`. Assemble in VN or another editor and log the result in `09-Publishing/episode-publishing-log.md`.

## The one-source-of-truth hierarchy
**Studio style** → **Series bible** → **Character/location/prop bibles** → **Episode brief** → **Shot cards** → **Tool adapter**.
Never rewrite a canonical character description based on a failed generation. Revise a shot or model adapter instead.

## Names and stable IDs
- Series: `JVP` (Jeevitha Vaikuntapali), `COM` (comedy), `HLT` (health), `FIN` (finance).
- Episodes: `JVP-001`; Scenes: `S01`; Shots: `SH01`; Takes: `T01`.
- Clip: `JVP-001_S01_SH01_T01_veo.mp4`.
- Approved frames: `JVP-001_S01_SH01_keyframe-APPROVED.png`.
- Keep all shots in chronological filename order; never rename them after editing has begun.

## Security / publishing
- **Do not publish** private photos, voice recordings, raw footage, API keys, or account details to a public repository.
- Store bulky media locally or in private Drive; commit textual metadata and prompt files to Git.
- Verify third-party quotations, music rights, and all factual medical/financial statements before publishing.

See `12-Resources/verified-references.md` for external websites and GitHub project inspirations.
