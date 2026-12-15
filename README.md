# Anime Production Skill for Claude Code — Drawn, Frame by Frame

A Claude Code skill that turns Claude into a professional Japanese anime studio animator: **every frame is drawn digitally, frame by frame — never AI video generation.**

The full studio pipeline: story lock (kikaku), character model sheets, storyboard (e-konte), layout, key animation (genga), in-betweens (douga), cleanup and cel coloring (shiage), painted backgrounds (bijutsu), compositing (satsuei), lip-sync, and publishing packages for YouTube / Dailymotion / Instagram.

Core law: the character design never changes between frames. Every drawing is checked against the locked model sheet (onion-skin, overlay, line test); a frame that drifts is rejected and redrawn. Give it one word or idea and it expands it into a full drawn production.

Drawing happens with free tools on your PC — OpenToonz, Krita, Blender Grease Pencil — or vector frames drawn by code (SVG → PNG sequence → ffmpeg).

Built from the real production workflow of **Velora Studios** (ONE CINDER anime series), redesigned to the owner's spec: real drawn anime, like a studio makes it.

## Install

Copy the skill folder into your Claude Code skills directory:

- All projects: `~/.claude/skills/anime-production/` (Windows: `C:\Users\<you>\.claude\skills\anime-production\`)
- One project: `<project>/.claude/skills/anime-production/`

Then ask Claude Code naturally ("animate a boy catching a falling star") or invoke `/anime-production`.

## Layout

- `anime-production/SKILL.md` — the skill itself
