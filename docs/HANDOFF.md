# Compbuild Studio Tools — Session Handoff / Kickoff Brief

Prepared in a prior (website-scoped) session that could not push to the mod repo.
Drop this into `C0mputerrr/CompbuildTools` as `docs/HANDOFF.md` and start there.

Target: **Minecraft Java 1.21.11 · Fabric**. Working name: **Compbuild Studio Tools**.
Original work only — no Axiom (or other closed-source mod) code, assets, branding,
terminology, or UI layouts.

---

## 1. Repository audit (findings)

- The Compbuild GitHub presence audited was `Compbuild/website` — a **static GitHub
  Pages site** (HTML + `/assets`, `CNAME → compbuild.net`). **No Fabric/Java project
  exists yet.** `CompbuildTools` is a brand-new empty repo → greenfield.
- Toolchain present in the hosted sandbox: **JDK 21.0.10**, **Gradle 8.14.3** (system).
  We will pin our own Gradle via the wrapper regardless.
- Fabric modding for 1.21.x requires **JDK 21** (Minecraft 1.20.5+ moved to Java 21). ✓ available.

## 2. Environment / network reality (READ FIRST)

Claude-Code-on-the-web sandboxes enforce an **org egress allowlist**. In the session
that produced this brief, ALL of these were **blocked (403 / connect-refused)**:

```
meta.fabricmc.net  maven.fabricmc.net  piston-meta.mojang.com
piston-data.mojang.com  libraries.minecraft.net  resources.download.minecraft.net
```

Open: `services.gradle.org`, Maven Central (`repo.maven.apache.org`).

Implications:
- **Loom cannot download Minecraft/Fabric** with the default policy → `build`,
  `runClient`, `runServer` fail at dependency resolution.
- `runClient` also needs a **display/GPU** the container lacks — it cannot launch on
  the web even with open network. A **dedicated `runServer` is headless-capable**.
- To build on the web: create the environment with a network policy that allows the
  six hosts above. Otherwise **build & verify locally** (recommended for `runClient`).

## 3. Version verification procedure (do NOT invent versions)

We could not reach `meta.fabricmc.net`, so exact 1.21.11 versions are UNVERIFIED here.
Before writing `gradle.properties`, resolve each value from official metadata:

```bash
# Confirm 1.21.11 exists and is stable:
curl -s https://meta.fabricmc.net/v2/versions/game | jq '.[] | select(.version=="1.21.11")'
# Latest Loader:
curl -s https://meta.fabricmc.net/v2/versions/loader | jq '.[0].version'
# Yarn mappings build for 1.21.11:
curl -s https://meta.fabricmc.net/v2/versions/yarn/1.21.11 | jq '.[0].version'
```
- **Fabric API** version for 1.21.11: take the newest file tagged for 1.21.11 from
  the Fabric API Modrinth/CurseForge listing (or the `fabric.mod.json` of the matching
  `net.fabricmc.fabric-api:fabric-api` on Maven).
- **Loom**: newest `1.x` plugin from `plugins.gradle.org` / `maven.fabricmc.net`.
- Pin everything (no ranges, no `latest.*`). Store in `gradle.properties`.
- Record the resolved values + the date you resolved them in `docs/versions.md`.

## 4. Proposed architecture

### Gradle layout — single project, split source sets (Loom-friendly)
Use Loom's split client/common source sets rather than a multi-project monorepo for
the MVP (simpler; upgrade to Jarptit/multi-loader later only if needed).

```
CompbuildTools/
├── gradle/ (wrapper committed)  build.gradle  settings.gradle  gradle.properties
├── src/main/java        → COMMON: runs on both physical sides
├── src/client/java      → CLIENT-ONLY: UI, input, rendering, previews, clipboard
├── src/main/resources   → fabric.mod.json, mixins, lang, data
└── src/test/java         → JUnit 5 (pure algorithms, serialization, transforms)
```

`fabric.mod.json` declares `"environment": "*"` with a `client` entrypoint and a
`main` entrypoint. Mod id: `compbuildtools`. Package root: `net.compbuild.studiotools`.

### Module packages (map to spec §6)
```
net.compbuild.studiotools
├── core           tool framework, ToolContext, registries, math (BlockRegion, vectors)
├── selection      Selection, SelectionShape (Box first), SelectionManager
├── operation      EditOperation, EditResult, EditPreview, EditExecutor, EditBatch
├── history        EditHistory, UndoRecord (compressed block deltas)
├── pattern        BlockPattern, BlockPalette (Solid pattern first)
├── clipboard      ClipboardData, Schematic (later phase)
├── net            packets, codecs, ServerEditRequest, validation
├── permission     PermissionProvider (+ Fabric Permissions API adapter, soft dep)
├── config         versioned JSON config + migration
├── client.ui      tool rail, inspector, status bar, command palette
├── client.input   keybinds, drag/handle state
├── client.render  PreviewRenderer (selection box, handles, fill preview)
└── api            public extension surface (registerTool/Brush/Pattern/…), @since-versioned
```

### Client/server split & trust model
- **Client** owns intent: selection, tool state, previews, local config. It sends a
  compact **`ServerEditRequest`** (region + operation descriptor + palette), never raw
  block arrays for volumetric ops.
- **Server** is authoritative: validates permission, world allowlist, region bounds,
  size vs. configured limits, rate limit, block-state legality → then executes.
- **Singleplayer** runs the same server path via the integrated server (logical server
  thread). No divergent "client-only edit" code path for world mutation.
- **World mutation only on the server thread** (`server.execute(...)`). Heavy geometry
  (shape voxelization, palette sampling) may run off-thread; block `setBlockState`
  calls are marshalled back to the tick loop and **batched with a per-tick budget**.

### Edit / history invariants (the contract that defines "done")
1. Every destructive op is an `EditOperation` producing an inverse `UndoRecord`.
2. `UndoRecord` captures pre-state: BlockState + NBT for block entities + biome (when
   edited). Stored as **palette-indexed, run/section-compressed** deltas, not full arrays.
3. `undo` then `redo` must return **byte-identical** world state (round-trip tested).
4. Undo that overlaps later edits is **detected** and warns/aborts rather than silently
   clobbering newer changes (server keeps an ordered per-region edit log).
5. Directional/waterlogged/multipart states survive transforms (rotate/mirror) exactly.

## 5. Phase 0 boundary (foundation — target for first working session)

Buildable project + these skeletons, compiling and unit-tested where pure:
- Gradle + Loom + wrapper; `fabric.mod.json`; both entrypoints load; **`build` green**;
  **`runServer` boots** (web-ok if network policy allows); `runClient` boots (local).
- `core`: `BlockRegion` (min/max, dims, volume, iterate), `ToolContext`, `ToolRegistry`,
  `Tool` interface, one registered no-op-safe tool.
- `selection`: `BoxSelection` + `SelectionManager` (client state) + numeric dims.
- `operation`: `EditOperation`, `EditResult`, `EditExecutor` (batched, budgeted) —
  wired but exercised only by Fill in Phase 1.
- `history`: `EditHistory` + `UndoRecord` prototype with compression + round-trip test.
- `net`: registered payload types for a ping + a stub edit request (codec + server
  validation entrypoint that rejects malformed/oversized).
- `permission`: `PermissionProvider` interface + default (op-level) impl.
- `config`: versioned JSON load/save + no-op migration + backup-on-fail.
- `client.render`: draw the box selection + handles; `client.ui`: minimal tool rail +
  selection inspector (dims/volume/est. blocks); `client.input`: two-corner picking.

## 6. Phase 1 boundary (functional MVP — the vertical slice)

**Box Select → dimensions/volume → Fill → preview → validated request → batched apply
→ history entry → accurate undo → accurate redo**, working in singleplayer AND on a
dedicated Fabric server with the companion mod. Plus: delete, replace, copy/cut/paste,
move, block picker (eyedropper), basic surface painter, history panel, size-threshold
safety + progress feedback. `BlockPalette`/`BlockPattern` present but only Solid +
weighted-random needed here.

## 7. Highest-risk engineering problems (rank-ordered)

1. **1.21.11 API churn** — Mojang remaps/renames across 1.21.x; Yarn names drift. Isolate
   version-specific calls behind thin adapters; keep mixins minimal.
2. **Undo correctness at scale** — memory-safe compression vs. exact round-trip incl.
   block entities & waterlogging. This is the make-or-break invariant. Test first.
3. **Main-thread budgeting** — applying 10⁴–10⁶ blocks without freezing the tick loop
   or blowing lighting/neighbor-update costs. Needs staged, budgeted executor + config
   to suppress neighbor/light updates during bulk, then a single relight pass.
4. **Chunk loading** — large regions spanning unloaded chunks: define deterministic
   behavior (skip vs. force-load with a cap), never silently partial without reporting.
5. **Network sizing** — never ship million-block arrays; send operation descriptors +
   authoritative server execution. Chunked progress/ack protocol.
6. **Rendering with Sodium/Iris** — previews must survive shaders; use a restrained
   line/translucent pass that doesn't assume vanilla render pipeline internals.
7. **Rotate/mirror block-state maps** — per-family correctness (stairs, doors, rails,
   glazed terracotta, signs). Data-driven transform tables + exhaustive unit tests.

## 8. First vertical slice — build order
1. Green Gradle build + entrypoints + `runServer` boot.
2. `BlockRegion` + unit tests (dims/volume/iteration/clipping).
3. Box select client state + render + inspector (no world writes yet).
4. `EditExecutor` batched fill on server thread + size limit + progress.
5. `UndoRecord` capture/restore + round-trip test → undo/redo.
6. Wire client Fill button → `ServerEditRequest` → validate → execute → history.
7. Verify: singleplayer, then dedicated server. Record block counts at 1k/10k/50k.

## 9. Ready-to-paste kickoff prompt for the new session

> Continue building **Compbuild Studio Tools**, a Fabric mod for **Minecraft Java 1.21.11**,
> in this repo. Read `docs/HANDOFF.md` first. Do the FIRST TASK: (1) verify exact
> Loader/Yarn/Fabric-API/Loom versions from `meta.fabricmc.net` and pin them in
> `gradle.properties` + record in `docs/versions.md`; (2) scaffold the split
> client/common Loom project with committed wrapper, `fabric.mod.json`, both entrypoints,
> and the Phase 0 package skeleton from §4; (3) run `./gradlew build` and report the real
> result (if Fabric/Mojang hosts are blocked, say so and note it must build locally);
> (4) implement `BlockRegion` + JUnit tests. Work incrementally, keep it compiling, don't
> fabricate build/test results, and mark stubs clearly. Original code only — no Axiom.

## 10. Docs to create in the repo
`README.md`, `ROADMAP.md` (phases from spec §32), `ARCHITECTURE.md` (§4 here, expanded),
`CONTRIBUTING.md`, `THIRD_PARTY_NOTICES`, `docs/versions.md`, `docs/permissions.md`,
`docs/config.md`, `docs/controls.md`. Add an SPDX/original-Compbuild source header to
every `.java` file.
