# Technical architecture

## Runtime and build identity

- Production root **H:/Projects/ANL_Sandbox/ProjectTitan**. ProjectTitan.uproject declares 5.8. The installed and live runtime reports **5.8.4-58902052+++UE5+Release-5.8**. Engine root H:/UE_5.8.
- Default playable startup is /Game/Maps/L_MainMenu with TitanMainMenuGameMode. Native menu flow travels into TitanMain. Configured editor startup is /Game/ANL/Dev/Lvl_Empty. The audit observed PIE in /Game/ANL/Integration/GASP/Lvl_ANLGASPIntegration. These are three distinct routes. The saved TitanMain references the ANL Titan GameMode by prior package inspection. Full current New Game boot was not rerun.
- GameInstance is the engine base per DefaultEngine.ini. The project combines native authorities, Blueprint wrappers and editor data assets. Config enables broad renderer, editor and gameplay functionality. Enabled plugins alone do not demonstrate runtime use.

| Location | Purpose and relevant code |
| --- | --- |
| Source/Titan | Runtime assembly. Framework/TitanGameplayPlayerState.* binds progression, equipped spell/hotbar, GASP tick, regeneration, book operations, save and quest plumbing. Character/TitanGameplayCharacter.* retains legacy character and alternate paths. Abilities/ contains the NinjaGAS light/heavy/block/dodge and spells. |
| Source/TitanEditor | Editor-only asset validators and the historical ANLP2f7MeleeNotifyCommandlet. Validation output is scope-sensitive. |
| Source/ANewLifeRuntime | Shared ANLGASAttributes and ANLCharacterStatsComponent plus S1 foundation classes. Separate experiments cover persistent person authority, profiles, daily planner, work and knowledge, ecological population, activities/roles/professions, physicalization, world loot/time and UI proofs. Class presence does not establish TitanMain authority. |
| Content/Blueprint and Content/Blueprints | Original Titan and imported GASP namespaces coexist. Preserve original package paths when dependent assets require them. |
| Content/Characters, MetaHumans, Input | GASP UEFN mannequin skeleton/mesh and ABPs, MetaHuman assemblies and original input dependencies. |
| Content/ANL | Production additions and separate test packages. Integration/GASP includes BP_ANLTitanGASPPlayer and visual bridge. Combat/Melee holds current category tables, vendor-derived montages and packaging label. Combat/GAS/Character holds Male Base visual, grip and pose assets. Dungeons/RuinedKeep holds first-floor variants. |
| Content/Data and Content/ANL/Data | Existing item/recipe/shop, Guild rank, enemy balance/progression, reputation/dialogue, companion, quest and loot tables. Item identity stays in DT_ANL_Items. Mapping and attack definition live separately. |
| Content/Maps, __ExternalActors__, __ExternalObjects__ | Root map and external world packages. Map file date alone is an incomplete change record. |
| Plugins | Locally visible TitanMovement, TitanCamera, TitanRaft, SampleFramework, InventorySystem, QuestSystem, PlayerInteraction, StateTreeDialogue, DayNightCycle, VibeUE, InputWidgets, EasyImpostor, LandscapeDesigner and PhotoAlbum. Engine and engine-marketplace plugins supply additional dependencies. |
| Config | DefaultEngine.ini, DefaultGame.ini, GameplayTags and input/editor/plugin settings. Do not embed secrets or share .mcp.json raw. |
| Docs, PROOF_RESULTS, Saved | Saved rules, proof reports, captures and logs, staged imports, backups, saves, test scripts and transient editor state. |
| Reference projects | Parent ANL_Sandbox/ANewLife.uproject, ANLDungeonAssetTest, ParagonGAS reference, earlier ANL_GASP_Fresh and ANewLife_Lean. Keep game and sample namespaces distinct. |

## Integration seams

- **Observed in running PIE.** BP_ANLTitanGASPPlayer_C → hidden UEFN driver using /Game/Blueprints/SandboxCharacter_CMC_ABP → attached BP_ANLMaleBaseVisual_C. This is a CharacterMovement (CMC) GASP path. Mover plugin and old Titan Mover characters exist separately.
- **GAS.** Titan player state supplies an ability system and grants the NinjaGAS melee ability classes. Titan HP/mana/currency AttributeSets coexist with shared ANL stamina/progression structures. Current attacks use GAS effects for damage and additive stamina spending where coded. Existing inventory, quest and shop transitions continue through Titan. Narrative Inventory and Narrative Interaction are enabled, with full production ownership migration unproven.
- **Current melee data.** DT_ANLWeaponCategories maps equipped item IDs to animation families. DT_ANLGASPWeaponAttacks maps family plus action to montage, optional guard, contact times, play rate, damage/stamina/reach/sweep. Combo sections use Attack1, Attack2 with buffered continuation. Named starter sword damage CVars are the established overrides. DT_ANLGASPMeleeAttacks is the previous per-item table. Preserve it as history.
- **Movement/guard.** Attack ability owns one entry in the controller movement-ignore stack and stops carried movement. Releases its entry at ability end. Guard uses OnCharacterMovementUpdated to keep the pawn facing planted through camera orbit and releases the callback and movement lock at end. Stock locomotion and camera assets remain the source. Published source packages, GASP clips and existing retarget rigs are not projects for broad edits.
- **World and runtime tooling.** World Partition, PCG, Smart Objects, StateTree, PoseSearch, Landmass, Water and MetaHuman are enabled. StateTree shows activity in specific procedural/interaction areas, while Stage5EnemyComponent implements the audited attack/death paths. Do not assume all monsters share a StateTree asset. Mutable and VRM4U exist, with multiple alternate fitting pipelines.
- **Shipping risk.** Log reports missing MovieSceneAnimMixer expected by MetaHuman/GASP Animation Blueprint extension and unknown structure deserialization. Existing test PIE can still run. Cook, shipping startup, related feature use and whether the diagnostics need migration remain open. The /Game/ANL/Combat/Melee PrimaryAssetLabel uses directory AlwaysCook per package evidence. Full dependency cook has not been exercised in this audit.

## Build and change control

- Established full build syntax is H:/UE_5.8/Engine/Build/BatchFiles/Build.bat TitanEditor Win64 Development with the explicit ProjectTitan.uproject path. Recent passed builds used WaitMutex and NoHotReloadFromIDE after clean closure. Installed build detects MSVC 14.44 and Windows 10 SDK 10.0.22621 in prior logs. Build diagnostics are evidence, and an editor DLL in use can produce LNK1104.
- Live Coding is available as a workflow and has historical successes. Recent work used full relinks for reproducible restarts. Check active task/editor ownership before building. Isolated commandlets have limited access to live state and may write caches even for an intended read-only operation.
- Git status failed from ProjectTitan. The visible .git directory held only HEAD at inspection. Treat branch, remote, tracked state, commit diffs and rollback through Git as **UNKNOWN** until the owner supplies a valid checkout. Do not initialize or repair it during an audit.
- Existing point-in-time backups are saved in Saved/ANLBackups, Saved/Backups, older Saved/ANL_Backups and authorized per-task folders. Recent named backups include BaseSwordCombo, WeaponAnimationCategories and TwoHandedGuard. Back up the exact existing asset or source before an authorized edit, save only changed assets, never Save All, and keep project operations on H:. Do not touch D:.
- Reserve shared C++, table and Blueprint paths, map external actors and save fixtures before edits. Build/PIE/packaging receipts must state map, pawn, control path, fixture, save handling, tested revision and exact limits. Do not circulate saves, signing-in traces, machine configuration dumps or credentials.

### Evidence

[Live snapshot](Evidence/Live_Editor_Snapshot.json) · [Combat logs](Evidence/Combat_Log_Excerpts.txt) · [Weapon categories](Evidence/Weapon_Categories.json) · [Weapon attacks](Evidence/Weapon_Attacks.json) · [Prior project audit](Evidence/ANL_CURRENT_PROJECT_STATE.md).
