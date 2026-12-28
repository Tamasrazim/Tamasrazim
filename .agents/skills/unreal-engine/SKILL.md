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
- **Current learning mode: manual-first, no AI integration.** Do not enable Unreal MCP, Unreal Assistant, external agent protocols, AI code generation, or AI asset-generation workflows for the learning projects. Do not install or configure agent plugins as a shortcut. Teach the editor and core concepts through deliberate hands-on steps; explain what each setting, node, class, and system does. Only revisit this preference when Razim explicitly asks.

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

## 7. Current release status and UE6 direction

As checked against Epic's official news and documentation on **December 21, 2026**, **Unreal Engine 5.9.0 remains the latest released Unreal Engine version confirmed by Epic**. Epic's official release announcement is dated **December 10, 2026**. I found no official announcement or versioned release notes for a 5.9.1 release as of this check; do not treat a target-fix label in the issue tracker as proof that a hotfix has shipped. Epic announced it as available on **December 10, 2026** through the Epic Games Launcher, GitHub, and its Linux download page. Do not call a later version current without checking Epic's release feed again.

UE6 is in development, not a released replacement. Epic's June 22, 2026 roadmap targets UE6 Early Access for the end of 2027. Epic revised its transition plan on **November 20, 2026**: UE6, including Early Access, will not include Blueprints or the Actor Gameplay Framework; gameplay is planned around Verse and Scene Graph. This supersedes the June statement that Blueprints and Actors would coexist in early UE6. Continue building UE5.9 games with the existing Blueprint/C++ workflows; do not prematurely rewrite a UE5 project for an unreleased engine. Keep gameplay rules modular and document dependencies to make a future migration easier.

Official sources:
- [UE 5.9 is now available — December 10, 2026](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available)
- [The road to Unreal Engine 6 — June 22, 2026](https://www.unrealengine.com/news/the-road-to-ue-6)
- [An update on Blueprints and the path to UE6 — November 20, 2026](https://www.unrealengine.com/news/an-update-on-blueprints-and-the-path-to-ue6)

## 8. UE 5.9 capabilities and version-specific workflow

### Editor automation and agents

- **Expanded Python Editor APIs:** UE 5.9 exposes more editor tasks to Python across audio, MetaSounds, modeling, physics, Niagara, materials, PCG, networking, UI, Sequencer, and animation. Enable the Python Editor Script Plugin separately in each project and restart the editor. Python runs in the editor, not in PIE, Standalone Game, or a cooked runtime; do not use it as gameplay scripting.
- **Unreal MCP (Experimental):** the editor can expose tools for scene inspection, level building, rendering, profiling, debugging, and tests. The release adds performance and Unreal Insights toolsets, as well as additional production toolsets for source control, World Partition/Data Layers, Game Features, input, navigation, MetaSounds, texture graphs, and media. Tool availability depends on enabled plugins, editor configuration, and client support.
- **Unreal Assistant / external agents (Experimental):** UE 5.9 supports external agents through Agent Client Protocol. This mode is off by default, and Epic notes that capabilities differ by client/harness. Do not assume screenshot replay or every tool call works in every agent.
- **MCP protocol change:** when an MCP client accepts text/event-stream and sends a progress token on tools/call, the UE 5.9 MCP server responds with Server-Sent Events rather than one JSON body. Clients that do not accept text/event-stream are unaffected. Account for this in custom MCP clients.
- **Safety for automation:** keep agent actions inside the requested project and assets, inspect generated changes, preserve backups, and require explicit approval before destructive bulk edits or source-control mutations. Test automation on a duplicate map/project before production content.

Official references:
- [Scripting the Unreal Editor Using Python](https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python)
- [UE 5.9 Release Notes — MCP and editor automation](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)

### Canvas, animation, and imported scene data

- **Unreal Canvas (Experimental):** an AI-assisted workspace for generating and iterating images, videos, meshes, splats, and other content. Bring your own model/provider keys; provider access and generation costs are not supplied by Epic. Treat output as draft content and inspect topology, UVs, scale, materials, rigging, collision, provenance, licensing, and performance before production use.
- **Important Intel Arc caveat for Canvas:** Epic's current Canvas setup page still labels its engine requirement as UE 5.9 Preview and lists an NVIDIA GPU with at least 8 GB VRAM. That requirement page appears not fully updated for the final 5.9 release, but it does not document Intel Arc support. The B580 has 12 GB VRAM, yet the vendor requirement is not met on paper. Do not promise or depend on Canvas on this PC until Epic updates the requirement or the installed Canvas health check confirms it works.
- **GaiA Guided Animation (Experimental):** AI-assisted animation generation in Sequencer; NVIDIA Kimodo is the first pose generator listed by Epic. Treat it as optional tooling, not a required character-animation pipeline.
- **Unreal Animation Framework (Experimental):** a new node-based runtime with rebuilt Motion Matching, Choosers, State Tree, Montages, and Layer Stacks. Keep it in a contained test project until platform support, migration, and production readiness are clear.
- **Gaussian Splats (Experimental):** UE 5.9 imports PLY/SPZ captures and supports Niagara manipulation. They are suitable for visual scene reconstruction experiments; do not use splats as the only representation for collision, navigation, or essential gameplay interactions.
- **Skeletal mesh topology:** the Retain Polygons import option preserves quad/polygon authoring for selection and editing in the Skeletal Mesh Editor. Validate deformation, skinning, and FBX round-trips on a small asset first.

### Rendering and worldbuilding

- **Nanite culling:** UE 5.9 adds separate simple/complex instance culling paths and improved traversal. Epic says existing content can benefit without conversion, but actual gains depend on the scene. Profile the shipped scene; do not infer a project-wide FPS gain from release notes.
- **Dynamic Wind force simulation:** the 5.9 rendering notes describe a GPU spring-mass path for foliage reacting to wind drag and local forces. The force path is gated by DynamicWind.Force.Enable; DynamicWind.Mode selects parametric mode (0) or force-based mode (1). It uses two GPU compute dispatches per frame when active; only instances promoted to dedicated force tracks pay the per-instance path cost. Start with a few representative skeletal foliage assets and measure before applying it to a whole forest. The release notes state the dynamic-wind subsystem/compute shaders are disabled on ES31 platforms.
- **Lumen and MegaLights:** use the hardware requirements in Section 9. The fact that a GPU meets a feature-family requirement does not guarantee a target frame rate or bug-free driver behaviour.
- **Legacy ray-traced shadow passes:** UE 5.9 marks legacy RT shadows as deprecated in favour of MegaLights; some legacy ray-tracing passes are gated off by default and are slated for removal. Inspect the upgrade notes and project usage before changing rendering CVars.

### Web platform (Experimental): resolve the documentation conflict carefully

UE 5.9 browser builds use WebAssembly/WebGPU and the mobile renderer paths, not the full desktop deferred renderer. Epic's public launch announcement says the feature requires a source build and a C++ project, and the release-notes overview says only code-based projects are supported. However, the Platform SDK table in the same release notes says both code and content-only projects need emsdk and a Wasm-enabled engine. These official statements are inconsistent. Use the conservative launch requirement (source build + C++ project) for planning, and verify the exact installed build and project type before committing to web deployment.

The UE 5.9 Platform SDK table lists Emscripten SDK 6.0.10, WASM_EMSDK_ROOT, Chromium 133 and iOS 27 browser minimums, wasm64 output, and a default MEMORY64=2 configuration that lowers memory to 32-bit with a 4 GB heap cap. Nanite, Virtual Shadow Maps, and hardware ray tracing are not supported on the web target. The packaged launcher requires Python 3. Do not assume browser support is equivalent to a desktop packaged build.

## 9. Hardware, toolchain, and rendering requirements for this PC

Epic's current UE5 hardware page recommends Windows 11, **32 GB system RAM**, **8 GB or more graphics memory**, and a DirectX 12-compatible GPU with current drivers. This workstation has:

- AMD Ryzen 5 7500F — 6 cores / 12 threads.
- Intel Arc B580 — 12 GB VRAM.
- 16 GB system RAM.
- Windows 11 Pro.

Practical implications:
- The B580's 12 GB VRAM is above Epic's 8 GB recommendation. The 16 GB system RAM is below Epic's 32 GB recommendation, so editor + shader compilation + Blender + browser + game runtime can compete for memory. Keep maps and texture budgets modest at first, close memory-heavy applications during shader compilation, and avoid running multiple editor instances.
- Epic's hardware page says 12–16 CPU cores are a practical local-compile baseline without a distributed build solution. The 7500F has six physical cores; expect source builds and heavy local compilation to take longer than that baseline. This is not a claim that the CPU cannot run the editor or packaged games.
- Epic lists Intel Arc A-Series or newer for Lumen Global Illumination, Lumen Reflections, and MegaLights on Windows with DirectX 12 and SM6 enabled. The B580 is in the newer Arc family, so it meets the published GPU-family requirement on paper. Still test the actual driver, RHI, shaders, and stability.
- Nanite and Virtual Shadow Maps have separate requirements: Windows/DirectX 12 with Shader Model 6.6 atomics, or Vulkan with VK_KHR_shader_atomic_int64; SM6 and current graphics drivers are required. Check the active RHI and project settings rather than assuming the Lumen requirement automatically proves every Nanite/VSM requirement.
- Temporal Super Resolution has a broader Shader Model 5 baseline, but Epic notes that the 8-UAV-per-shader limit can affect performance. Measure image quality and cost on this GPU.

Toolchain for Windows development:
- Epic's current hardware/software page recommends Visual Studio 2026 for general development and says Unreal also supports VS Code and Rider.
- Epic's current hardware/software page recommends Visual Studio 2026 for general Windows development; use Visual Studio 2022 for Nintendo development and AGDE versions below 26.1.102. The UE 5.9 compatibility page lists VS 2022 17.14+ or VS 2026 18.0+. It specifies MSVC **14.44.35211 or later** minimum and **14.50.35723 or later** recommended; MSVC 14.51 is explicitly unsupported. VS 2026 18.10+ users must add the v14.50 LTSC toolset component (`Microsoft.VisualStudio.Component.VC.14.50.18.0.x86.x64`). Windows SDK 10.0.22621.0 is minimum and 10.0.26100+ recommended; LLVM 18.1.8 minimum / 20.1.8 recommended; .NET 10 is required for VS 2026. The UE 5.9 release-notes Platform SDK table lists MSVC 14.38 as its minimum, but the current IDE compatibility page gives the stricter 14.44.35211 floor; use that stricter floor for a new UE 5.9 Windows C++ setup. The current setup workflow also calls for Desktop development with C++, Game development with C++, .NET desktop development, C++ profiling tools, AddressSanitizer, and a Windows 10/11 SDK. A Launcher-installed binary engine does not require building the entire engine from source merely to use the editor.

Official references:
- [Hardware and Software Specifications](https://dev.epicgames.com/documentation/unreal-engine/hardware-and-software-specifications-for-unreal-engine)
- [Setting Up Visual Studio — UE 5.9 compatibility and compiler requirements](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- [Lumen Technical Details](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-technical-details-in-unreal-engine)
- [Nanite Technical Details](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-technical-details-in-unreal-engine)
- [UE 5.9 Release Notes — Platform SDK and Rendering](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)
- [Unreal Canvas setup and requirements](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-canvas-in-unreal-engine)

## 10. UE 5.9 known issues and watchlist

This is a dated watchlist, not a complete bug inventory. Re-check Epic's issue tracker and release forum before diagnosing a similar problem; issue status can change.

### Epic staff-posted release issues — December 10, 2026

- **UE-419831 — Web UI missing on iPhone with iOS 26.0.1:** 3D renders and input works, but UI elements such as menus, text and virtual joysticks do not render. Epic's release thread says iOS 26.3, 26.5 and 27 were confirmed working, versions between 26.0.1 and 26.3 were untested, and Android was unaffected. Workaround: update iOS or set the ue-min-apple-version metadata in index.html to 26.3 so older devices receive the compatibility card. Epic says a fix is planned for 5.9.1.
- **Older Epic Games Launcher installs:** with launcher versions before 0.132.0, updating/installing UE 5.8 or 5.9 could install only Core Components. Epic says new 5.9.0 installs receive normal defaults. For an affected existing install, use the Launcher's three-dot menu > Manage modules and plugins, then enable Engine Source and Templates & Feature Packs.

### Public Epic issue-tracker entries — check only when using the affected subsystem

- **UE-419727 — Blueprint native UPROPERTY Getter/Setter paths:** still marked unresolved for UE 5.9 on Epic's issue tracker as checked December 21, 2026. The issue's December 14 update describes an engine-side fix in review (CL 61292095), validated by Epic with 33 editor automation cases, but that is not evidence of a shipped fix. Implicit float/double casts and native by-reference parameters can still bypass the accessor in the shipped 5.9.0 path. The documented workaround remains exposing a `BlueprintPure` UFUNCTION getter and calling that function from Blueprint. The proposed fix also changes write-back behaviour for non-const references, so recompile and verify affected Blueprints when a version containing the fix is officially available. [Issue UE-419727](https://issues.unrealengine.com/issue/UE-419727)
- **UE-420470 — FastGeo cooked-build crash:** unresolved entry affecting 5.8, 5.9, and 6.0. A World Partition/FastGeo cooked build can crash if a hard material reference fails to load (for example, an editor-only plugin material remains in an override slot). Validate cooked material references and avoid editor-only assets in runtime content. [Issue UE-420470](https://issues.unrealengine.com/issue/UE-420470)
- **UE-402176 — Iris token-store crash:** unresolved entry affecting 5.9. Reading token data after its data store has been unregistered can dereference a null pointer. Relevant only when implementing/debugging Iris networking. [Issue UE-402176](https://issues.unrealengine.com/issue/UE-402176)

The UE 5.9 release forum also contains a user report about the Niagara FX System Toggle Track / AutoActivate=false in Sequencer. Treat it as a report to reproduce, not a confirmed general defect, unless a matching issue or local repro is found.

Official sources:
- [UE 5.9 release announcement and staff-posted known issues — December 10, 2026](https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274)
- [Epic Unreal Engine Issues and Bug Tracker](https://issues.unrealengine.com/)

## 11. UE 5.9 upgrade and API notes

Before migrating an existing project, scan the full versioned release notes for the exact plugins and modules it uses. Notable documented changes include:

- MCP clients that opt into progress tokens and accept text/event-stream now receive Server-Sent Events for tools/call.
- To restore previous reference-pose vertex snapping behaviour, set Editor.VertexSnapping.UseSkinnedPositions to 0.
- Core file-system cache paths migrated toward Unreal Zen Storage Server or Unreal Cloud DDC; file-system cache redirection was removed. Review custom DDC/cache configuration rather than deleting cache folders blindly.
- For Pak cache graphs, Epic recommends a ReadPak node before read/write caches so the read-only Pak cache is queried first.
- FActiveGameplayEffectsContainer::HasReceivedEffectWithPredictedKey is deprecated; use HasReceivedEffectOfClassWithPredictedKey, which also matches the GameplayEffect class.
- The Process EXR panel and ImgMedia.ProcessEXR.ProgressTimeoutSeconds setting were removed. Use Transcode to EXR from the media source context menu or the TMV Transcoder.
- Legacy ray-traced shadow support is deprecated in favour of MegaLights. Some older RT passes are off by default and slated for removal; inspect actual project use before adopting compatibility CVars.

Do not apply these changes mechanically to unrelated projects. Use them only when upgrading or touching the affected API/system.

## 12. Licensing changes effective December 10, 2026

The UE 5.9 EULA took effect on **December 10, 2026**. Epic's announcement says:
- Unreal Engine source code, including modified forks, can now be distributed publicly if the EULA is included, recipients are clearly told the code is under that EULA, outside restrictions are not added, and modified forks are clearly labelled as independently maintained Unreal Engine forks.
- Seat threshold is less than **US$10 million gross revenue over the previous 12 months** for the company and corporate group; advances and funds raised count under Epic's explanation.
- Users working solely on rendered video and image files (Linear Products) do not need seats at any company size. Interactive/live uses can still require seats above the threshold.
- Seats are per human user; agents working for a seated user do not need separate seats, while the human user remains responsible for their agents.
- Standard royalties are unchanged: 5% after the product's first US$1 million in lifetime gross revenue, or 3.5% for eligible Launch Everywhere with Epic releases.

This is a short research summary, not legal advice. For commercial use, distribution of engine source, modified forks, hosted platforms, seats, or royalties, read the complete EULA and any custom agreement applicable to the project.

Official reference:
- [What’s changing in the Unreal Engine EULA with 5.9 — effective December 10, 2026](https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9)

## 13. Update discipline

For every future Unreal task, research the relevant current Epic documentation, release/upgrade notes, known issues, and API references before using version-sensitive workflows. Prefer Epic sources for engine behaviour; use community reports only as leads and corroborate them before adding them as facts. Compare the date a source was published with the date a change took effect. Correct stale guidance instead of stacking contradictions, add dated notes and source links for material changes, and never claim continuous background learning between active work sessions.


## 14. Dated maintenance update — December 21, 2026

- Rechecked Epic's official release announcement, versioned UE 5.9 release notes, current hardware/software requirements, Visual Studio compatibility documentation, and Epic's public issue tracker. UE 5.9.0 remains the latest officially announced release found; no official 5.9.1 release announcement or release notes were found in this check. A bug's target-fix version is not a release announcement.
- Corrected the Windows C++ toolchain floor: use MSVC 14.44.35211+ from Epic's current Visual Studio compatibility page, rather than the looser 14.38 minimum shown in the UE 5.9 Platform SDK release-notes table. The same compatibility page identifies VS 2022 17.14+ / VS 2026 18.0+, and explicitly excludes MSVC 14.51.
- Updated UE-419727's watchlist status: Epic still labels it unresolved, while documenting an in-review fix validated by 33 editor automation cases. Keep the BlueprintPure UFUNCTION workaround until a shipped engine version contains the fix; do not describe the in-review change as released or independently tested here.
- The existing hardware assessment remains unchanged: the Arc B580's 12 GB exceeds Epic's 8 GB VRAM recommendation and falls within the published Intel Arc family for Lumen/MegaLights, while 16 GB system RAM remains below the 32 GB recommendation. No new compatibility guarantee is inferred.

Sources checked on December 21, 2026:
- [UE 5.9 release announcement — published December 10, 2026](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available)
- [UE 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)
- [Hardware and Software Specifications](https://dev.epicgames.com/documentation/unreal-engine/hardware-and-software-specifications-for-unreal-engine)
- [Setting Up Visual Studio](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- [UE-419727 — Blueprint getter/setter issue](https://issues.unrealengine.com/issue/UE-419727)
- [UE-420470 — FastGeo cooked-build crash](https://issues.unrealengine.com/issue/UE-420470)
- [UE-402176 — Iris token-store crash](https://issues.unrealengine.com/issue/UE-402176)


## 15. Dated maintenance update — December 28, 2026

- Rechecked Epic's release announcement/news feed, UE 5.9 versioned release and upgrade notes, the 5.9 C++ API reference, current hardware/software and rendering requirements, Visual Studio compatibility/setup workflow, packaging workflow, and the public issue tracker. UE 5.9.0 remains the latest official released version I could verify on this date. Epic's 5.9 announcement is dated **December 10, 2026**; no official 5.9.1 or 5.10 release announcement or versioned release notes were found in this check. UE6 remains unreleased; its Early Access target remains end of 2027 in Epic's roadmap.
- Updated the toolchain workflow to reflect the current hardware/software page: Visual Studio 2026 is now the general recommendation; VS 2022 remains specified for Nintendo development and AGDE below 26.1.102. The UE 5.9 compatibility table still supports VS 2022 17.14+ and VS 2026 18.0+, with the explicit extra v14.50 LTSC component requirement for VS 2026 18.10+. Preserved the stricter MSVC 14.44.35211 minimum from the compatibility page over the 14.38 minimum printed in the 5.9 release-notes SDK table. Added Epic's documented workload/component setup steps so a fresh C++ environment can be configured from the official workflow rather than guessed.
- Added the version-matched UE 5.9 C++ API reference as the source of truth for symbols/modules/plugins, and linked the official Blueprint-vs-C++ and packaging workflows. The API reference is generated from engine source; use it alongside the actual project's headers and exact engine build, not as proof that a symbol exists in a different version.
- Known-issue status recheck: UE-419727 remains marked **Unresolved**, affects 5.9, and the tracker still describes CL 61292095 as a fix in review, with 33 editor automation cases passing in Epic's validation. That is Epic-reported validation of a proposed change, not a shipped fix or a local test. The BlueprintPure UFUNCTION workaround remains appropriate. UE-420470 remains **Unresolved** and affects 5.8/5.9/6.0; UE-402176 remains **Unresolved** and affects 5.9. Their issue details and affected subsystem cautions remain applicable. No new confirmed community-only defect was promoted into the watchlist.
- Hardware/rendering assessment remains materially unchanged. Epic's current page still recommends 32 GB system RAM and 8 GB+ graphics memory; the PC has 16 GB RAM and 12 GB VRAM. Epic still lists Intel Arc A-Series or newer for Lumen GI/reflections and MegaLights with DX12 + SM6; Nanite/VSM have their separate SM6.6 atomics or Vulkan extension requirements. This is published eligibility, not verified driver stability or measured performance on the B580.
- No local engine, editor, build, rendering, or packaged-game tests were run in this maintenance task. No compatibility or performance result is claimed.

Official sources checked December 28, 2026:
- [UE 5.9 is now available — published December 10, 2026](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available)
- [UE 5.9 Release Notes and Upgrade Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)
- [UE 5.9 C++ API Reference](https://dev.epicgames.com/documentation/unreal-engine/API?application_version=5.9)
- [Hardware and Software Specifications](https://dev.epicgames.com/documentation/unreal-engine/hardware-and-software-specifications-for-unreal-engine)
- [Setting Up Visual Studio — version compatibility and setup components](https://dev.epicgames.com/documentation/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)
- [Coding in Unreal Engine: Blueprint vs. C++](https://dev.epicgames.com/documentation/unreal-engine/coding-in-unreal-engine-blueprint-vs-cplusplus)
- [Packaging Your Project](https://dev.epicgames.com/documentation/unreal-engine/packaging-your-project?application_version=5.9)
- [UE-419727 — Blueprint native getter/setter issue](https://issues.unrealengine.com/issue/UE-419727)
- [UE-420470 — FastGeo cooked-build crash](https://issues.unrealengine.com/issue/UE-420470)
- [UE-402176 — Iris token-store crash](https://issues.unrealengine.com/issue/UE-402176)
