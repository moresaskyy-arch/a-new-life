# Production status

## Most recent defensible playable state

On **2026-11-29 20:02 Toronto time**, a recorded PIE guard test in the GASP integration map passed with 0° pawn yaw and approximately 0.271 cm foot-socket drift during a roughly 92° orbit. Saved combat logs include the earlier same-day two-hit/held-W recovery checks and category route results. During this audit the test map remained in PIE with BP_ANLTitanGASPPlayer, CMC GASP driver and Male Base visual. This does not certify TitanMain, a clean save, enemy coverage, or a cooked build.

| Milestone | Status and limits |
| --- | --- |
| Production base and startup path | **PARTIALLY IMPLEMENTED**. TitanMain/config/menu/bridge on disk. Prior safe spawn and prompt proofs exist. Full current clean menu-to-town replay remains open. |
| Combat baseline | **VERIFIED FUNCTIONAL** within recorded integration tests. Two-hit grounded one-handed library, wind-up heavy, held-input movement lock, category selection and two-handed-looking sword guard. Broader weight/contact/turn/cancel behavior still needs content and normal-input verification. |
| Core progression and items | **PARTIALLY IMPLEMENTED**. Enemy XP, stats, gear, hotbar/book support, color-coded damage/healing and related saves have implementation or prior evidence. Full current parity not certified. |
| Guild | **PARTIALLY IMPLEMENTED**. CLERK1 verified cross-shift service with test proof; RANK1b saved and compiled H–SSS promotion tests, without promotion playthrough. |
| Dungeon | **PARTIALLY IMPLEMENTED**. Generated layout and encounter review, partly validated contact, loot/chest persistence in narrow test, no continuous clean-run proof. |
| NPC/gear pipelines | **PARTIALLY IMPLEMENTED**. Starter clothes, DevonLux pieces, Tripo/wardrobe pilots and appearance assets present. Release-quality fits and real placement/behavior need review. |
| Larger simulation | **PLANNED** or separate prototype. Broad person authority, independent parties, politics, professions, laws, economy and reputation maturity vary. No production-grade claim from parallel runtime files alone. |

## Current work and collisions

| Workstream | Ownership evidence and next action | Protected surfaces |
| --- | --- | --- |
| One-handed sword, categories and guard | Most recent task in this workstream landed and was logged. No implementation process from this audit. Next owner playtest is optional to reassess stance visibility and contact. | Source/Titan/Abilities/Stage5LightAttackAbility.*, Stage5HeavyAttackAbility.*, Stage5BlockAbility.*, ANLGASPMeleeAttackRow.*, ANLGASPAttackMovementLock.h, /Game/ANL/Combat/Melee, /Game/ANL/Combat/GAS/Character/CombatMotion. |
| Ruined Keep generation and encounter contact | Saved Nov 28 scripts/results and separate floor variants. Owner requests scaling and readable hits. Next blocker is choosing kept map, roster and integration route. | Saved/ANLRuinedKeepGeneration, Saved/ANLCombatContact, RuinedKeep maps and external actors, balance, Stage5EnemyComponent, chest/loot tables. |
| Appearance, armor and NPC pilots | Last-known work includes character appearance looks, DevonLux, segmented warrior and Elf Ranger fit pilot. Prior audit reported warrior pending shoulder/material/motion/world placement. Current editor visual is baseline Male Base; new preset hookup unverified. | /Game/ANL/Characters/PlayerAppearance, /Game/ANL/Characters/Tripo, GASP visual Blueprint, Armor/DevonLux, imports/rigs. |
| Guild and loot regression | RANK1b, CLERK1, LOOT1 have historical completion notes. Latest clean playthrough and correct rewards open. | ANLQuestComponent, TitanGuildRankDesk, TitanGameplayPlayerState, DT_ANL_Quests, rank, proof, loot, clock, maps and save fixtures. |
| Other active assignments | Recent task metadata and local CodexQueue checked. This thread was active, other sampled ANL threads did not establish concurrent implementation. An editor was already in PIE. No claim about private or disconnected work. Some STARTED markers lack matching final evidence and are not active assignments by themselves. | Keep shared map, save, primary pawn and tables reserved for their owners until coordinated. |

## Bugs, blockers and technical debt

1. **Build/package risk.** Startup reports missing MovieSceneAnimMixer script imports and unknown Animation Blueprint extension structures in GASP and MetaHuman assets. Invalid SmartObject.ObjectType.Player produced a StateTree editor ensure at 20:02 Toronto in crash metadata. PIE was observed working afterward at audit time. Root cause and runtime/cook impact need triage. There is no shipping build success receipt for this snapshot.
2. **Unproven combined loop.** Historical Slime Trouble, Keep and Guild milestones use different maps, tests, and sometimes forced HP changes or proof injection. Real integration and migration cannot be inferred. The saved Keep contract has zero gold and Rank XP placeholders, so approve a payout before treating a reward delta as an acceptance target.
3. **Combat trace fidelity.** Active player sweep uses a forward sphere at a contact time. It can disagree with the visible blade. Other weapon families still lack dedicated guard poses. Quality limits include authored wrist dips, foot posture, timing, clip/contact alignment, controller and dodge-cancel parity. Proposed numbers and timing rules remain editable.
4. **NPC and apparel fit.** Hair/height preview differs from active assembly. Confirm selected groom, eye color and body, safe starter clothes, accurate portrait, armor visibility, collars and actual clipping in idle/sprints/combat. Warrior logs report shader and ARKit rig diagnostics after assembly. Original editor outfit save stalled historically. Rendering-enabled saves succeeded in an isolated pilot, while town placement/daily routing remained unproven.
5. **Multiple authorities.** CMC GASP, legacy Titan Mover, S1 and Titan world/person/progression paths, native inventory plus enabled alternatives, multiple quest entry points, and overlapping item/gear variants complicate regression. Document the active authority per behavior before new integrations.
6. **Workspace recoverability/performance.** No usable Git checkout verified. Around 21.5 GiB free on H: during audit. Historical 236,750 registry records and current /Game live count 239,716 measure records, not RAM. Historical cold/warm editor load and external actors require updated profiling. Avoid concurrent cooks and large asset migration until storage and backup capacity are known. LNK1104 from a loaded editor module is an observed rebuild obstacle.
7. **Blocked by scope/inputs.** Final boss, routes, promotions thresholds and payouts, floor formulas, project checkout and unverified third-party rights require appropriate owner action or exports. Online/private assets and nonlocal source records cannot be proven from this machine. Direct fit of Mixamo/CC4 source onto a MetaHuman outfit pipeline remains unsuitable without conversion and testing.

## Critical path

1. **P0: make the base reproducible.** Record build revision/zip manifest and fresh named test slot. Run a small package smoke early. Lock current GASP/player authority and capture normal startup, interaction and current one-handed loop markers.
2. **P0: approve one real Keep contract.** Approve kept map/route, roster, numeric level spread and boss, physical desk location, valid proof and reward fields. Keep test dummies out of the production run. Connect through existing quest, inventory, currency and save authorities.
3. **P0: manually run the full slice.** Accept at desk, physically enter, fight using normal controls, loot/chests/boss, return to on-duty clerk, earn gold and Rank XP, shop, save, quit and load. Probe repeated save, duplicate proof, rejection cases and no double claim. Capture sanitized evidence.
4. **P1: grow scoped horizontal content.** Approve contact and animation profiles for each weapon family, a representative wearable pass, a first NPC production pilot and selected rooms/floors. Validate budgets and old saves as variants increase.
5. **P2: expand systemic breadth.** Prioritize identity/time/ownership for independent adventurers and worker storage before bigger politics, war, settlement, history or clan systems.

Evidence — [combat markers](Evidence/Combat_Log_Excerpts.txt), [live evidence](Evidence/Live_Editor_Snapshot.json), [contact proof](Evidence/EncounterContactResults.json), [loot](Evidence/LOOT1_final.md), [prior audit](Evidence/ANL_CURRENT_PROJECT_STATE.md). Item/actor affiliation and tool access evidence limits are in the companion sections.
