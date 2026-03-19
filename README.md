# bilingual-video-note-enhancer

A Codex skill for turning English YouTube or transcript-based notes into bilingual Obsidian study notes.

It focuses on three things:
- adding a concise Chinese TL;DR near the top
- inserting paragraph-level Chinese translations directly under English source content
- upgrading timestamp screenshots with readable high-quality frames selected from local `yt-dlp` video clips

## Structure

- `SKILL.md`: core skill metadata and workflow
- `references/`: note-shape, translation, and screenshot rules
- `scripts/`: reusable extraction and frame bookkeeping utilities

## Local Development

This repository is intended to be the single source of truth.
A local Codex installation can point `~/.codex/skills/bilingual-video-note-enhancer` to this repo with a symlink.

## Distribution

The intended public workflow is to publish this repo on GitHub and let users install or update it from the repo URL.
