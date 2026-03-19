---
name: bilingual-video-note-enhancer
description: Enhance English YouTube, transcript-based, or timestamped Obsidian notes into bilingual study notes. Use when a note needs a Chinese TL;DR at the top, paragraph-level Chinese translations inserted directly after English source content, and high-quality timestamp screenshots selected from local yt-dlp video segments instead of blurry storyboard or browser captures.
---

# Bilingual Video Note Enhancer

Enhance an English video note into a bilingual Obsidian note that stays readable, compact, and visually useful. Keep the original English source, add a concise Chinese TL;DR near the top, insert Chinese translations directly under the corresponding English blocks, and replace weak screenshots with readable content frames.

Default to Obsidian-compatible Markdown and stable asset handling. Preserve the note's existing structure unless the user explicitly asks for a larger rewrite.

## Workflow

1. Read the target note.
2. Detect frontmatter, section headings, timestamp guide, transcript layout, and image embeds.
3. Decide whether the note is:
- a video note with timestamps and screenshots
- a transcript note with timestamps but no screenshots
- an English article-like note that still needs bilingual enhancement

## Add Chinese TL;DR

Add a short Chinese summary near the top of the note after the title.

Default output for YouTube or video notes:
- Add only the Chinese TL;DR.
- Do not add extra `abstract`, `info`, `note`, or `Key Takeaways` blocks unless the user explicitly asks for them or the note already depends on that structure.
- Prefer 3 to 5 concise bullets or one short paragraph, whichever matches the note better.

TL;DR requirements:
- Summarize the whole piece, not only the opening.
- Prefer concrete takeaways over vague praise.
- Keep terminology consistent with the body translation.

Read [references/obsidian-note-shape.md](references/obsidian-note-shape.md) if you need note placement rules.

## Insert Chinese Translations

Insert each Chinese translation directly below the English source block it translates.

Translation rules:
- Do not prefix the Chinese block with `译文：`.
- Preserve timestamps, speaker cues, and section headings.
- Keep the English source intact unless the user asked for cleanup.
- Translate faithfully, but compress obvious filler words when the spoken English is repetitive.
- Keep product, model, and tool names in their conventional forms.

If the note already uses a pattern like:

```md
**12:30** · English source paragraph
```

then produce:

```md
**12:30** · English source paragraph

对应中文译文段落
```

Read [references/bilingual-translation-style.md](references/bilingual-translation-style.md) for style rules and consistency checks.

## Upgrade Screenshots

Use this section only when the note has timestamp screenshots or the user explicitly wants visual inserts.

Default screenshot workflow:
1. Build a timestamp list from the note.
2. Use `yt-dlp` to download a short high-resolution local clip for each timestamp, or download the full video first when the source is short and local re-seeking is simpler.
3. Generate a contact sheet from the local clip.
4. Start parallel subagents to review candidate contact sheets and identify the best content frames.
5. Review the returned picks locally and confirm the frame that best represents each section topic.
6. Export the final image from that same local clip.
7. Replace the existing image file in place or create a stable new asset path.
8. Write or update a frame map JSON in `output/<topic>-<date>/`.

Preferred scripts:
- `scripts/extract_video_segments.sh`
- `scripts/build_contact_sheet.sh`
- `scripts/export_selected_frame.sh`
- `scripts/update_frame_map.py`

Selection policy:
- Prefer slide, diagram, workflow, code, title page, or clearly legible UI over speaker-only frames.
- If the narrow timestamp window contains only speaker shots, expand the search to the nearest content page.
- Optimize for semantic fit first and exact timestamp match second.
- If no clean content frame exists after widening the search, mark the section as a true boundary case and keep the nearest semantically relevant frame.
- Browser screenshots are a fallback only. They are more expensive, more fragile, and more likely to include player chrome.

Critical rules:
- Once a frame is chosen from a local clip, export the final PNG from that same clip.
- Do not re-seek the original stream by absolute time after selection, because that can drift to a different shot.
- Screenshot review is not optional for multi-section video notes: start parallel subagents to inspect timestamp windows or candidate sheets, then consolidate their picks.

## Handle Fast-Switching Visual Sections

Some videos flip through many informative slides while the transcript stays in one long spoken block.

When that happens:
- Do not force one screenshot per heading or one screenshot per timestamp.
- If one transcript block covers several materially different visuals, insert multiple screenshots within that section.
- Place each screenshot near the sentence or subtopic it best supports.
- Prefer 2 to 4 screenshots for a long, dense section instead of one blurry or semantically overloaded image.

Signals that a section needs multiple screenshots:
- the spoken block is long and spans multiple concepts
- the contact sheet shows several distinct content pages with real information
- one screenshot cannot represent the section without losing important visual context

Read [references/screenshot-selection-rules.md](references/screenshot-selection-rules.md) for the detailed heuristics.

## Update Note Metadata

If the vault or repository uses frontmatter timestamps such as `updated` or `processed_at`, refresh them when the note was materially changed.

Do not rewrite unrelated frontmatter fields.

## Validation Checklist

Before finishing, verify:
- The Chinese TL;DR is present near the top.
- No extra summary callout blocks were added for video notes unless the user asked for them.
- Every translated Chinese block sits directly under its English source block.
- No Chinese block starts with `译文：`.
- Image embeds still resolve.
- Replaced screenshots are readable at normal Obsidian note width.
- Fast-switching sections use multiple screenshots when one image is not enough.
- The frame map was created or updated if screenshots were modified.
- Screenshot verification used parallel subagents for screenshot-heavy or multi-section video notes.

## Resources

Use the bundled scripts when they fit the task. Adjust them rather than retyping the workflow from scratch.

Read these references only when needed:
- [references/obsidian-note-shape.md](references/obsidian-note-shape.md)
- [references/bilingual-translation-style.md](references/bilingual-translation-style.md)
- [references/screenshot-selection-rules.md](references/screenshot-selection-rules.md)
