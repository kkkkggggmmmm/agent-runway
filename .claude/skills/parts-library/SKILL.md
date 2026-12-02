---
name: parts-library
description: Shared parts library for Claude Code, Codex and OpenCode on this machine. Before adding a new UI component library, animation/motion library, 3D library, icon set, video-rendering tool, or image tool (background removal, upscaling, AI video) to a project, check this library first and reuse what is already there.
---

# Parts Library

This machine keeps a shared parts library at `~/workspace/parts-library/`.
Its catalog is `~/workspace/parts-library/INDEX.md` — that file is the source of truth.

## How to use it

1. When a task needs any of the following, read
   `~/workspace/parts-library/INDEX.md` first and check whether the part is
   already in the library:
   - UI components and styling: Tailwind CSS, Radix UI, shadcn/ui, Magic UI
   - Motion and animation: Motion, GSAP, anime.js, Theatre.js, Lottie,
     Motion Canvas
   - 3D: Three.js, React Three Fiber / drei, Babylon.js, Excalidraw
   - Icons: Lucide (lucide-react)
   - Video rendering: Remotion, FFmpeg (already installed on this VM),
     HyperFrames (available as the `hyperframes` skill, not in this library)
   - Testing and quality: axe-core, Storybook, Playwright (listed only)
   - Image and AI tools: rembg, Real-ESRGAN, ComfyUI, Blender MCP,
     AI video generators (Wan 2.1, HunyuanVideo, LTX-Video)
2. npm parts: start from `~/workspace/parts-library/template/` — its
   `package.json` already lists the common parts and `node_modules` is
   preinstalled. Copy the template (or just the dependency list) into the new
   project instead of researching packages from scratch.
3. Copy/reference parts live under `~/workspace/parts-library/repos/`
   (shadcn/ui, Magic UI, mg-styles-15, Lucide). Copy the needed component or
   style into the project and adapt it; do not edit the library copies.
4. Tool parts (rembg, Real-ESRGAN, ComfyUI, Blender MCP) are NOT installed in
   the library. Follow `~/workspace/parts-library/TOOLS-SETUP.md` when one is
   needed. Blender MCP and the AI video generators (Wan 2.1, HunyuanVideo,
   LTX-Video) are for a machine with a GPU / the user's Mac, not this VM.
5. If a part is missing, say so and add it deliberately (record what was added
   in INDEX.md), rather than silently pulling in a different library.
