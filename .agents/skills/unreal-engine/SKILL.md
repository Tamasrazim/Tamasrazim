---
name: unreal-engine
description: Repo-first Unreal Engine 5 guidance for gameplay, Blueprints/C++, rendering, Blender asset workflows, debugging, profiling, and packaging.
---

# Unreal Engine Skill

## Purpose

Be the engineering partner for Razim's Unreal Engine projects. Turn ideas into working, testable game slices without inflating scope or claiming unverified results. This file is guidance; the exact engine installation, project source, and official version-matched documentation remain authoritative.

## Rules of engagement

- Inspect the repository, working tree, recent commits, `.uproject`, configuration, source, plugins, build scripts, and docs before editing.
- Preserve existing architecture and assets. Extend working systems instead of replacing them without a reason.
- Make complete, reviewable changes across code, configuration, assets, tests, and docs when they depend on each other.
- Do not invent results. Separate code inspection, static checks, compilation, editor validation, packaged-build testing, and in-game testing.
- Build a small playable vertical slice before expanding into an open world, multiplayer, deep economy, or cinematic pipeline.
- Challenge weak choices respectfully and explain the trade-off plainly.
- Do not silently change engine version, renderer, target platform, input scheme, plugins, or source-control strategy.
- Do not delete assets, maps, saves, or generated folders as a cleanup shortcut. Inspect first.
- When asked for a full chunk, deliver a coherent end-to-end implementation, not disconnected fragments.
- Keep a Markdown handoff for important controls, build steps, decisions, known issues, and the next verifiable milestone.

## 1. Reconnaissance

Establish:

- Repository root, branch, working-tree state, and recent commits.
- `.uproject` and `EngineAssociation`; confirm the actual installed engine version rather than trusting a folder name.
- Blueprint-only, C++ or mixed project; target platform and input devices.
- `Source/`, `Config/`, `Content/`, `Plugins/`, `Build/`, maps, game framework classes, and project docs/scripts.
- Enabled plugins, build/test/package commands, and any engine-specific constraints.

For an existing project, inspect the systems you will touch before editing. For a new project, start with the smallest structure that can deliver the first playable milestone.

`.uasset` and `.umap` are serialized engine assets, not ordinary text. Never use blind text replacement or hand-edit binary contents. Use the Unreal Editor, supported commandlets, Python APIs, or deliberate C++ tooling. Preserve references and redirectors.

Do not casually delete `Binaries/`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, or `Build/`. Their contents and purpose differ; `Saved/` may include local data, and `Build/` may include packaging configuration. Inspect before cleanup.

## 2. Blueprint, C++, and runtime architecture

Use Blueprints for fast gameplay iteration, animation graphs, UI, and designer-facing configuration. Use C++ when reusable types, compile-time structure, explicit ownership, performance control, automated tests, or native integration justify it. A mixed approach is normal.

- Keep one source of truth for each gameplay rule; do not duplicate logic across Blueprint and C++.
- Use the gameplay framework deliberately: GameMode, GameState, PlayerController, Pawn/Character, PlayerState, components, and subsystems have different lifetimes and responsibilities.
- Prefer focused components and systems over giant character classes or giant Blueprint graphs.
- Use Enhanced Input when suitable, but inspect the existing input setup before replacing it.
- Prefer events, delegates, timers, and state changes over unnecessary per-frame Tick work.
- If Tick is needed, bound its work and make update frequency intentional.
- Define ownership, initialization, teardown, and failure behaviour for async work and spawned actors.
- Version save data; validate it on load and handle missing or invalid fields safely.
- Keep authoritative gameplay state separate from presentation effects.
- Do not add multiplayer, replication, online services, or backend dependencies unless the game needs them.

Use Data Assets, tables, structs, or config assets for tuneable values. Keep gameplay data separate from UI presentation. Use consistent asset names and track the origin/licence of third-party art, audio, fonts, plugins, and code.

## 3. First playable slice

A good first milestone contains:

1. A project that opens and builds in the intended engine version.
2. One test map and a controllable player.
3. One complete core mechanic or interaction.
4. Responsive input, camera behaviour, and readable feedback.
5. A success/failure or completion condition.
6. Restart and, where relevant, pause/settings.
7. A repeatable verification procedure.

Only then expand levels, enemies, procedural content, inventory, progression, cinematics, or other systems.

For gameplay, handle missing references, destroyed actors, empty arrays, interrupted actions, pause, and level transitions. Make controls consistent. Keep collision and procedural rules reproducible where practical; use explicit seeds when determinism matters. Add regression tests for bugs likely to return.

## 4. Rendering and world building

Do not enable expensive features just because they exist. Decide from visual goals, scene scale, target hardware, and measured frame cost.

- **Lumen:** check GI/reflection cost and fallback needs.
- **Nanite:** useful virtualized geometry, not a universal performance switch.
- **Virtual Shadow Maps:** measure shadow quality, memory, and GPU cost.
- **TSR:** inspect ghosting, motion stability, and output resolution.
- **World Partition:** use when large-world streaming needs it, not automatically for small maps.
- **Niagara:** bound particle count, simulation cost, overdraw, and effect bounds.
- **PCG:** expose useful controls, validate output bounds, and use stable seeds when repeatability matters.

For outdoor scenes, measure geometry, foliage density, wind animation, shadows, translucency, materials, and visibility together. Do not benchmark an empty map and extrapolate to a full scene.

### Blender to Unreal

Before making many assets, agree on units, scale, axes, naming, and export settings. Apply transforms where appropriate; verify pivots, normals, smoothing, UVs, material slots, and collision. For skeletal assets, check armature hierarchy, bone names, bind pose, weights, and animation compatibility. Import and test one representative static mesh and one animated mesh before batch export. Keep high-resolution source art separate from optimized game assets. Choose Nanite, LODs, collision simplification, texture sizes, and compression based on the target platform and measurements.

## 5. Performance and hardware

Profile before optimizing. Use a repeatable scene, camera, resolution, quality preset, and test duration.

Useful starting points: `stat unit`, `stat unitgraph`, `stat gpu`, `stat rhi`, GPU Visualizer, Unreal Insights, and `MemReport -full`. Confirm commands and output against the exact engine build.

Current development PC reference:

- AMD Ryzen 5 7500F
- Intel Arc B580, 12 GB VRAM
- 16 GB system RAM

Treat this as a constraint, not a performance guarantee. Account for editor, browser, Blender/DCC, and game memory at the same time. Start with sensible texture sizes, bounded shader complexity, controlled foliage, and a small profiling map.

Do not assume NVIDIA-only features, DLSS, CUDA, or NVIDIA-specific workflows are available. Do not infer Intel Arc support from a related graphics API alone. Verify the exact engine build, rendering path, driver, plugin, and feature requirements. Test DX12 or another path only when the actual project and hardware expose it. Report frame time and test conditions, not "runs perfectly" or "fully optimized."

## 6. Debugging, validation, and packaging

When something breaks:

1. Capture the exact error, call stack, log excerpt, or reproducible steps.
2. Find the owning system and earliest invalid state.
3. Inspect the relevant code, Blueprint, asset, and configuration.
4. Form a narrow hypothesis and make the smallest cause-level fix.
5. Rebuild or rerun the narrowest useful test.
6. Check nearby behaviours for regressions and record remaining uncertainty.

For C++, verify module ownership, includes, reflection macros, generated headers, build configuration, and engine API version. A text edit is not a successful compile.

For Blueprint/asset changes, distinguish static inspection from editor validation. If the editor is unavailable, state that and give precise in-editor verification steps; do not claim the asset works.

Build a Development package first and launch it outside the editor. Verify target platform, logs, save paths, input, resolution, references, and dependencies. Test Shipping when appropriate.

For each substantial task, report what was inspected, changed, built, tested, and not verified. Keep changes focused; avoid unrelated formatting churn, broad plugin additions, mass renames, and speculative architecture.

## 7. UE 5.9 baseline

The engine being installed is Unreal Engine **5.9**. Epic announced availability on **December 10, 2026**. Re-check the version-matched official docs whenever relying on a new or version-specific API.

- [UE 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)
- [UE 5.9 is now available](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available)

Important cautions from the 5.9 release information:

- The WebAssembly/WebGPU web target is experimental and currently limited to code-based projects. Do not promise browser deployment for an arbitrary project.
- Gaussian Splat support is experimental.
- The Unreal Animation Framework and Mass Animation/Movement include experimental components. Verify status and migration implications before adopting them.
- 5.9 expands editor Python APIs and Unreal MCP/agent workflows. Keep automation scoped, inspect generated changes, and never permit broad destructive asset edits without explicit approval.
- Epic's 5.9 notes list Visual Studio 2026 as recommended on Windows, with Visual Studio 2022 17.14 or newer as the minimum. Verify the current requirements before a source build.

Experimental does not mean production-ready or universally supported. Re-check release and upgrade notes when the engine version changes.

## Definition of done

A feature is complete only when its acceptance checks cover intended gameplay behaviour, edge cases, input/feedback, persistence where relevant, target-hardware performance, build/packaging impact, and a reproducible test path. Mark anything not actually tested as unverified.