---
name: studio-harness
description: Studio harness for Claude Code, Codex and OpenCode on this machine. Whenever a task involves UI/UX design, video production, documents/data, or development work, use this skill first to pick the right pipeline (which skills in which order, which parts to reuse) before starting.
---

# Studio Harness

This machine keeps a shared work harness at `~/workspace/parts-library/HARNESS.md`.
That file is the source of truth for how design, video, document and
development tasks are done here. This skill is the pointer that makes every
agent follow it.

## How to use it

1. When a task arrives, read `~/workspace/parts-library/HARNESS.md` and
   classify it into one main pipeline:
   - A: UI/UX design (screens, pages, components, landing pages)
   - B: Video production (videos, reels, motion graphics, promos)
   - C: Documents and data (docx/pdf/pptx/xlsx, Google Workspace, extraction)
   - D: Development and research (APIs, MCP/skill building, testing)
   Composite tasks take one main pipeline plus a supporting one; the main
   pipeline's quality gates always apply.
2. Follow the pipeline's stages in order, using the skills named for each
   stage. Do not skip the quality-check stage (slop removal, accessibility,
   tests) — it is a required gate, not an option.
3. When a part is needed (UI components, motion/3D libraries, icons, video
   rendering, image tools), check the parts library first via the
   `parts-library` skill and `~/workspace/parts-library/INDEX.md` before
   researching or installing anything new.
4. Verify finished work against the real artifact (open the file, play the
   video, run the test) before handing it over.
5. If a needed skill or part is missing, say so explicitly instead of
   silently substituting something else.
