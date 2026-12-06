# Tools and collaborator access

## Verified on the production host

| Tool | Evidence and allowed uses |
| --- | --- |
| Unreal Editor 5.8.4 | Running local ProjectTitan, packages visible via Nwiro. Unreal Editor, commandlet, UBT/UHT, Live Coding, the embedded Python runtime, editor Slate, PIE, Asset Registry and profiling are available. |
| Nwiro MCP | Current Codex session executed read-only live queries and wrote handoff-only JSON outside the project. Historical commands add/inspect assets, data tables, animation montage, screenshots, Python and inject input for tests. Use a dedicated data-table command when available. An editor or session can be busy or disconnected. Nwiro is an editor capability, not an entitlement for every collaborator. |
| Unreal toolsets | Stock ModelContextProtocol and AllToolsets and project VibeUE are present. Historical montage, animation pose/IK, PIE actor/input, asset registry, viewport capture and blueprint utilities used. Graph traversal support differs by asset type and version. Enabled surfaces may expose additional functions that were not exercised here. |
| C++ build and source inspection | UBT installed. Current code read via PowerShell and rg. Git executable is present. Current ProjectTitan folder lacks usable Git metadata in this audit. |
| Unity | H:/Tools/UnityHub-installs has 2022.3.22f1 and 6000.6.9f1. H:/Projects/ANL_UnityAnimExport holds a separate extraction/authoring project. Unity packages, animations and prefabs need export, compatibility and licensing review before Unreal use. |
| Blender | Historical scripts and fit results demonstrate Blender use. Exact currently runnable executable location/version was not confirmed in the checked locations. Treat current install discovery as open before assigning a headless job. |
| Media and fitting | Local project-staged FFmpeg encoder used for PIE clips. Tripo sources, prepared FBX, screenshots and MetaHuman conform/assembly records on H:. MetaHuman Creator, fitting/groom, Mutable and VRM workflows have local assets and prior pilot evidence. No authorization/account action performed. |
| Fab and external sources | VaultCache directory and incoming archives available locally. Actual Fab/Unity/Sketchfab/Tripo/Muse account sessions, exports, quotas, ownership and rights outside curated records are unverified. No purchases or bulk redistribution. |

## Evidence tooling

- Live observation of map, pawn, driver, asset registry and saved category data. Reading tables and metadata in a running editor does not replace gameplay proof.
- Historical runtime methods include simulated keyboard/mouse via InputService, direct Gameplay Ability entry when validating a routing seam, staged fixture spawning, bone/socket samples, rendered SceneCapture2D and MP4 encoding. Test results should label which method was used.
- Historical headless scans use null RHI for asset inventory. Headless execution has generated Asset Registry caches and could not complete a texture-bake stage in the warrior pilot. Use an isolated approved working location and rendered mode for texture/appearance proof.
- Native validators, test scripts and Unreal Insights are available. Review old logs when diagnosing, and remeasure cold/warm startup, HLOD/streaming, frame-time percentiles, GPU/CPU and memory under a repeatable scenario before performance sign-off.

## Actual access by collaborator

| Collaborator | Confirmed capability for this handoff |
| --- | --- |
| Codex on the Windows host | H: filesystem and ProjectTitan source, local build tools, connected live Nwiro read access confirmed. This audit restricts all game write operations. |
| ChatGPT / Design Game Studio | Owner can share the ZIP and approved exports. Current device, memory, Unreal bridge or filesystem access for that separate chat is **UNKNOWN**. Deliverable-first work can start from this archive. |
| Muse | Owner has previously supplied asset batches and a browser library page exists in context. The local incoming archive and downstream pilots are evidence. Current account entitlement, private chat content, exact library inventory and direct editor/filesystem access are **UNKNOWN**. |
| DeepSeek | Can consume owner-provided documents, CSVs and sanitized code excerpts if shared. No verified direct Windows/editor access or private task visibility. |
| Other collaborators | Ask for a concrete access proof and authorized workspace before assigning any implementation. A user can share exports only. No external tool has automatically inherited the local drive, source control, account keys, or Unreal editor. |

Reserve the running editor and any named shared write path before tests. A connected tool can still expose the wrong project or older binary. Verify active project, world, pawn and test slot at the start of each job. Leave raw credentials, save slots, tokens, machine-specific account config and third-party source archives out of shared handoffs.
