# Documentation and evidence index

## Authoritative and historical sources

| Source | Original location and use |
| --- | --- |
| Owner’s Final Vision & Design Decisions | Supplied in conversation. Current principles and inspiration hierarchy are summarized in [Canon](CANON_AND_DECISIONS.md). Spawn/clean-slate foundation language is superseded by later owner direction. The original external file/revision was not confirmed locally. |
| Owner’s later decisions | Direct conversation decisions on ProjectTitan, Male Base/GASP, safe start, hotbar/books, monster-only dungeon, numeric monster levels, generation rules, grounded combat, selected clips and movement. Consolidated in [Canon](CANON_AND_DECISIONS.md). |
| Dungeon & Adventurers’ Guild Job Rules | ProjectTitan/Docs/ANL_Dungeon_Guild_Jobs_Rules.md. Copied intact to [Canonical Sources](Canonical_Sources/ANL_Dungeon_Guild_Jobs_Rules.md). OWNER and IMPLEMENTED annotations have different authority. Later owner changes supersede older roster and enemy rank labels. |
| Master Blueprint / Design Decisions Record | Original paths cited in the Guild rules, including external workspace and bot workstream. No current revision in the inspected local project-doc roots. Obtain owner-approved versions when needed. |
| Previous Project State Audit | H:/Projects/ANL_CURRENT_PROJECT_STATE.md. [Bundled](Evidence/ANL_CURRENT_PROJECT_STATE.md). Useful 2026-11-26 context, with per-item melee, active assignment and dungeon status superseded or refined by newer evidence. |
| Local asset master | H:/Projects/ANL_GASP_Fresh/Docs/ANL_Asset_Master.md. [Bundled](Evidence/ANL_Asset_Master.md). Useful prior cross-project survey. Historical source/licensing and locations, not current integration. |
| Owner credits | ProjectTitan/Docs/CREDITS_DevonLux.md. [Bundled](Canonical_Sources/CREDITS_DevonLux.md). Source set URLs and recorded CC BY 4.0, original vs adaptations. |
| Local queue | H:/Projects/ANL_Sandbox/CodexQueue. Prompt, result, logs and markers. RANK1b, CLERK1 and LOOT1 finals copied under Evidence. A STARTED or DONE file alone does not establish work in progress or acceptance. |
| Titan prior proof reports | ProjectTitan/Docs/ProofReports/ProjectTitan and ANL_Sandbox. Historical reports for combat, progression, Guild, trade, NPC schedules, equipment, companions, world and profiling. Picked files copied to Evidence. PROOF_RESULTS duplicates older history and is not canon. |
| Lean conventions | H:/Projects/ANewLife_Lean/Docs/ContentRules.md and PerfBudget.md. [Content rules](Evidence/ContentRules.md) and [performance draft](Evidence/PerfBudget.md). Reference them without assuming hard budgets on current Titan. |
| Historical registry | H:/Projects/ANL_Sandbox/Inventory/Titan_20261114/All_Assets.csv and pack/class tables. Joined by package path for historic class and dependency hints. Current inventory differs. |

[Complete local document/task path index](Evidence/Documentation_File_Index.csv) lists scoped available Markdown, CSV, JSON and queue marker files with size and mtime. [Source path index](Evidence/Source_File_Index.txt) identifies source files without shipping source code. [Project descriptor inventory](Evidence/Project_Descriptor_Inventory.json) captures engine association, module and plugin declarations. Current logs, reports and original assets are on H:. Paths in copied older reports may be host-specific. The files included in this ZIP use relative navigation from this index and the master report.

## Bundled evidence to reuse

| Evidence | Claim it supports and limit |
| --- | --- |
| [Recent combat log excerpts](Evidence/Combat_Log_Excerpts.txt) | Bounded 29 Nov tests, including history of deprecated V2 three-hit path, current category selection, held-input commitment and guard orbit. UTC timestamps can roll over relative to the audit’s Toronto date. |
| [Live editor snapshot](Evidence/Live_Editor_Snapshot.json) | Already-running integration PIE map, UE 5.8.4, identified pawn and driver, registry count and map assets. A snapshot is a state observation. |
| [Weapon categories](Evidence/Weapon_Categories.json), [weapon attacks](Evidence/Weapon_Attacks.json), [Guild ranks](Evidence/Guild_Ranks.json) | Read-only editor table exports. Numbers are project data at audit time. Rank thresholds and many combat values are placeholders/tunable. |
| [RANK1b](Evidence/RANK1b_final.md), [CLERK1](Evidence/CLERK1_final.md), [LOOT1](Evidence/LOOT1_final.md) | Promotion build, synthetic-proof shift test and forced-death loot/save tests respectively. The methods qualify outcomes. |
| [Room layout](Evidence/Layout.json), [contact](Evidence/EncounterContactResults.json) | Rules-driven prototype and controlled encounter probes. Not the latest full production run. |
| [Asset inventory summary](Evidence/Asset_Inventory_Summary.csv) and [full listing](ASSET_INVENTORY.csv) | Scope and counts by collection. See [asset pipeline](ASSET_PIPELINE.md) for provenance and licensing limitations. |

See also the [current quest mechanics export](Evidence/Quest_Row_Mechanics.json) for row flags, objectives and reward differences. Values copied from the table are data evidence, with owner approval still needed for production placeholders. 

## Visual evidence and references

| Visual | Use |
| --- | --- |
| [Two-hand guard](Visual_References/TwoHandedSwordGuard.png) | Current guard pose preview at the grey-box test map. The still is not the moving-camera proof. |
| [Arming Sword grip](Visual_References/ArmingSword_ReferenceGrip_Side.png) | Historical right-hand side view. The comparable guard pose uses both hands. |
| [Male Base starter outfit](Visual_References/MaleBaseStarterOutfit.png) | Prior garment-fit preview and owner visual direction. |
| [Longer curls](Visual_References/MetaHuman_Loose_Ringlets.png) and [180 cm preview](Visual_References/MetaHuman_180cm.png) | Separate appearance previews. A screenshot does not establish the active player preset. |
| [Warrior fit](Visual_References/AssembledWarriorFit.png), [Elf Ranger pilot](Visual_References/TorsoPilot_Sword.png) | Fit/motion prototypes. Current readiness and rights require per-asset review. |
| [Keep plan](Visual_References/Floor01_Layout.png), [Crossroads](Visual_References/Floor01_Crossroads.png) | Prototype generation, environment and room clearance review. |
| [Guild shift](Visual_References/GuildClerkShifts_RowAN_080000000.png), [loot after Continue](Visual_References/AfterContinue00000.png) | Historical controlled proof, separate from the current full-game milestone. |
| [Inventory](Visual_References/ANL-CVR-017_Inventory_UI.png), [Skills](Visual_References/ANL-CVR-018_Skills_Tree_UI.png), [Character](Visual_References/ANL-CVR-020_Character_UI.png), [Journal](Visual_References/ANL-CVR-022_Journal_UI.png), [System](Visual_References/ANL-CVR-023_System_Overview_UI.png), [Map](Visual_References/ANL-CVR-024_Map_UI.png) | Owner-provided earlier UI layout references from ANL_GASP_Fresh/Saved/UIRef. Use panels, tabs, slots and hierarchy as references. Exact art/reuse rights were not verified. |

## Missing specifications

Current authoritative full vision snapshot, approved full Master Blueprint, common item/source/rig/license provenance ledger, target performance budget, weapon-family animation/trace acceptance spec, production first-floor route/roster/loot acceptance, gamepad/keyboard controls spec, rank and economy numbers, current save migration matrix, and runtime ownership across S1/Titan. Resolve contradictions through owner review. A copy labelled historical remains historical even if newer work references the same name.
