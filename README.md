# Anime Production Skill for Claude Code — Drawn, Frame by Frame

A Claude Code skill that turns Claude into a professional Japanese anime studio animator: **every frame is drawn digitally, frame by frame — never AI video generation.**

## Main promise — give a story, get anime directly

Paste a story of any length, in any language, and the skill autonomously makes the finished anime end-to-end: scenes/cuts, dialogue, storyboard, every frame drawn, color, backgrounds, effects, voice + word-by-word lip-sync, music/SFX plan, editing, delivery — without unnecessary questions. **Every word and every scene is animated, nothing skipped** (scene checklist built from your story text, ticked off in the ledger; mouth, expression, gesture, and camera sync to each spoken word). Production runs **one cut at a time, fast** — locked parts, background library, cycles, and templates reused; each cut line-tested immediately; progress reported with numbers without stopping work. Fast never means sloppy: QC gates stay, design drift gets redrawn, and the bar is plain — it must look like real broadcast anime, not AI-generated.

## It asks first — style, story, language, accent

Before drawing, the skill asks with numbered options (answer with just numbers):

- **Style — anime or cartoon?** 26 styles in the library: Demon Slayer/ufotable cinematic, MAPPA gritty, Wit clean action, Kyoto Animation soft, Ghibli hand-painted, Makoto Shinkai photoreal-light, shonen classic, shoujo, seinen realistic, chibi/kawaii, retro 80s/90s cel, mecha, sports, horror, isekai, slice-of-life moe, Pokémon/kids, Dragon Ball muscle-action, classic Disney, Looney Tunes, Cartoon Network flat, Avatar-style hybrid, Pixar-look 3D, stop-motion look, stickman, manga-panel motion — each with exact drawing specs (proportions, eyes, line, shading, palette, backgrounds, motion, effects).
- **Story** — yours, or the skill creates it; genre, hero, villain, world, mood.
- **Length + detail** — 10-second scene, 60–90 s short, or full episode; standard detail up to **Demon Slayer-level maximum detail**.
- **Language + accent — every language internationally**, asked region → language → accent: Indian (Hindi regional accents, Urdu, Punjabi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Odia, Assamese, Nepali), East Asian (Japanese, Korean, Mandarin, Cantonese, Thai, Vietnamese, Indonesian/Malay, Filipino), European (English, Spanish, French, German, Italian, Portuguese, Russian, Dutch, Polish, Nordic, Greek, Czech, Ukrainian, Romanian, Hungarian), Middle East/Africa (Arabic, Turkish, Persian, Hebrew, Swahili, Hausa, Yoruba, Amharic), Americas variants — with accent/dialect options per major language (English: Indian/American/British/Australian/Canadian; Spanish: Spain/Mexico/Argentina/Colombia; Portuguese: Brazil/Portugal; Arabic: Egyptian/Gulf/Levantine/Moroccan; French: France/Canada/Africa; German: Germany/Austria/Switzerland; Chinese: Mandarin/Cantonese; Hindi: standard/UP-Bihari/Haryanvi/Rajasthani/Mumbaiya/Delhi). Any unlisted language can simply be typed. **Per-character accents** (hero one, villain another), subtitle language asked separately (RTL handled for Arabic/Urdu/Hebrew), and **multi-language dub/subtitle versions** of the same drawn animation for international release. Accent drives dialogue writing, voice description, and lip-sync timing.
- **Writing scripts + ancient languages** — every script for subtitles and in-world writing (signboards, books, scrolls, magic circles, inscriptions drawn correctly and identically in every frame, never fake letters): Indian scripts, Latin, Arabic, Hebrew, Cyrillic, Greek, Armenian, Georgian, Ethiopic, Hanzi, Kanji/Hiragana/Katakana, Hangul, Thai, Lao, Khmer, Myanmar, Tibetan, Mongolian, Cherokee, Canadian Aboriginal syllabics, Tifinagh and more. Plus all ancient languages — Egyptian (hieroglyphs/hieratic/demotic/Coptic), Sanskrit, Pali, Prakrit, Brahmi, Kharosthi, Indus Valley (undeciphered — mystery symbols only), Ancient Greek, Classical Latin, Biblical Hebrew, Aramaic, Sumerian cuneiform, Akkadian, Phoenician, Old Persian, Avestan, Old Norse runes, Classical Chinese, Oracle Bone, Mayan glyphs, Nahuatl, Linear B, Etruscan, Ogham, Hittite and more — as inscriptions only, spoken ancient dialogue with translation subtitles, or a fictional script invented for the world with its own locked alphabet chart.
- **Color mood** — bright, dark cinematic, pastel, neon.

Say "you decide" or give one word, and it picks the best defaults and starts without more questions.

## Demon Slayer-level detail

A dedicated maximum-detail standard: detailed varying-weight line art, gradient + rim light, frame-by-frame drawn effects (water/fire/lightning breathing-technique style), particles (embers, droplets, petals), cinematic camera (low angles, rotating camera, slow-motion sakuga), rich painted backgrounds with depth, per-scene color grading, impact frames and speed lines — with honest drawing/time cost, applied full on climax cuts.

## The studio pipeline

Story lock (kikaku) → character model sheets → storyboard (e-konte) → layout → key animation (genga) → in-betweens (douga) → cleanup + cel coloring (shiage) → painted backgrounds (bijutsu) → compositing (satsuei) → lip-sync → publishing packages for YouTube / Dailymotion / Instagram.

Core law: the character design never changes between frames. Every drawing is checked against the locked model sheet (onion-skin, overlay, line test); a frame that drifts is rejected and redrawn.

Drawing happens with free tools on your PC — OpenToonz, Krita, Blender Grease Pencil — or vector frames drawn by code (SVG → PNG sequence → ffmpeg).

Built from the real production workflow of **Velora Studios** (ONE CINDER anime series), redesigned to the owner's spec: real drawn anime, like a studio makes it — every style, every animation technique, Demon Slayer-level detail.

## Install

Copy the skill folder (whole folder, including `references/`) into your Claude Code skills directory:

- All projects: `~/.claude/skills/anime-production/` (Windows: `C:\Users\<you>\.claude\skills\anime-production\`)
- One project: `<project>/.claude/skills/anime-production/`

Then ask Claude Code naturally ("anime banao" — it will offer style/story/language options) or invoke `/anime-production`.

## Layout

- `anime-production/SKILL.md` — the skill itself (intake questions, pipeline, Demon Slayer detail standard)
- `anime-production/references/styles.md` — 26-style library with drawing specs
- `anime-production/references/animation-techniques.md` — every animation technique, how to draw it
- `anime-production/references/languages-scripts.md` — every language, writing script, and ancient language menu
