# World and levels

## Production geography

**TitanMain** at /Game/Maps/TitanMain is the active production world. The Titan sample supplies a broad landscape, forests, water, terrain, landscape detail, settler architecture, use of Level Instances, HLOD/World Partition and PCG. Root World asset and external actor/object packages are present. Large map package count does not measure the current loaded set or gameplay density. Prior world and mining-town proofs support physical home/work paths, shops, inn and guard activity. Current location names, which existing town is the first capital, capital Guild placement, route to the forest keep, and every actor’s saved navigation state require owner approval or current in-editor inspection.

| Map or collection | Status |
| --- | --- |
| /Game/Maps/L_MainMenu | **IMPLEMENTED — NOT VERIFIED** on current packaged build. Configured game startup. |
| /Game/Maps/TitanMain | **PARTIALLY IMPLEMENTED** as game world. Production level, historical town and integration proofs. Full current slice from clean save is unverified. |
| /Game/ANL/Integration/GASP/Lvl_ANLGASPIntegration | **VERIFIED FUNCTIONAL** for bounded combat. Grey-box test area observed in live PIE, used for animation/weapon/guard proofs. |
| /Game/ANL/Dev/Lvl_Empty | **AVAILABLE — NOT INTEGRATED** with production play. Editor startup configured for light boot. |
| /Game/ANL/Maps/Lvl_CharPreview and /Game/ANL/Dev/CharacterLineup, EquipTest, ArmorPieceTest | **AVAILABLE — NOT INTEGRATED** preview maps/collections. Exact latest fit tests vary. |
| /Game/ANL/Dungeons/RuinedKeep/Lvl_ANLRuinedKeepTest | **PARTIALLY IMPLEMENTED** older test floor. Historical slime, goblin and Cyclops with proximity chest. |
| /Game/ANL/Dungeons/RuinedKeep/Lvl_ANLRuinedKeepFloor01 | **PARTIALLY IMPLEMENTED** authored/proof first floor with encounters, chest and loot/balance data. Prior death/restore test refers to the Keep and does not validate a continuous route. |
| /Game/ANL/Dungeons/RuinedKeep/Lvl_ANLRuinedKeepFloor01_Generated | **PARTIALLY IMPLEMENTED** rules-driven prototype. Saved seed/layout/captures are evidence of generation. |
| /Game/ANL/Dungeons/RuinedKeep/Lvl_ANLRuinedKeepFloor01_EncounterReview | **PARTIALLY IMPLEMENTED** contact and roster iteration. Level 1–2 goblin actors saved there. Slime and candidate General tests are map/fixture-specific. |
| /Game/Maps/TestMap, LandscapeAngleTest, IgnoredMaps and vendor/sample worlds | **AVAILABLE — NOT INTEGRATED** unless specifically referenced and verified. Inventory includes them. |
| H:/Projects/ANL_Sandbox/ANLDungeonAssetTest | Separate kit/layout environment, useful for trials. Prototype evidence cannot certify TitanMain. |

## World generation and runtime infrastructure

- **AVAILABLE — NOT INTEGRATED everywhere** — PCG, PCG interop, Landmass, Water, LandscapePatch, HLOD/World Partition/FastGeo tooling enabled or present. Historical source includes ANewLifeRuntime/Private/ANLProceduralRoadNetwork.cpp. Exact production streaming policy and procedural road role remain unverified.
- **PARTIALLY IMPLEMENTED** — Keep seed 417 in [layout evidence](Evidence/Layout.json) generated Threshold, Crossroads, Den, LowerHall, SentinelHall, Vault and other branches. See [plan image](Visual_References/Floor01_Layout.png) and [crossroads](Visual_References/Floor01_Crossroads.png). Layout evidence is a snapshot. Current runtime re-generation, stable IDs under rule changes, multiplayer use and whole-depth persistence are unverified.
- **PARTIALLY IMPLEMENTED** — Existing town NavMesh, routes, Smart Object roles, action/time systems and historical navigation evidence. Generated floor corridors need width, height, turn radius, navmesh, dynamic blockers, visibility/aggro and accessible return checks using each actual enemy size. The owner requested larger rooms for larger enemies.
- **AVAILABLE — NOT INTEGRATED** — Local VaultCache shows a Dungeon Kit-like entry. Owner named five generator candidates, Dungeon Generator, DungeonArchitectBasic, Maze Dungeon Generator Plugin, Maze Generator and Destructible Cave Generator Lite, and several art kits such as Druid Mechanics Dungeon Kit, Medieval Dungeon, FANTASTIC Dungeon Pack, Soul: Cave and castle/ruin kits. User mentions these as library candidates. Specific UE 5.8 builds, cache contents, exact seats and live imports are unverified except entries individually inventoried. Do not treat engine PCG, the saved prototype generator and an owned marketplace generator as interchangeable.
- **PLANNED** — Authored entrance integrated in physical wilderness, continuous transitions, visible depth progression, distinct chest access, persistence by stable floor/room/chest/boss IDs, multiple floor types, other adventurers, retreat and return. A 100-floor maze, exact fee and boss architecture are open.

## First-floor implementation brief

1. Confirm location, physical capital Guild-to-Keep route, enemy roster, expected first-floor levels and boss choice with the owner. Keep bandit content in camps/roads/settlements. Favor animals in wilderness.
2. Lock a small set of room roles with authored door sockets/clearance, materials and prop palette. Reachable main route and return route, branch or shortcut, easy chest and more demanding chest, room size appropriate to encounters. Mark exceptional authored landmarks and boss rooms.
3. Generate a layout from a seed, then tune it. Preserve stable placement identities under revisions. Document walkability and return path, door states, boss telegraphs and reward source.
4. Verify normal controls and physical travel, ability contact and defensive reads, loot and gold/Rank XP, and save/reload on the actual kept floor. Treat prior force-kill and synthetic contact evidence as targeted fixtures. Expand depth only after the loop is repeatable.

## Evidence pointers

[Engine/map snapshot](Evidence/Live_Editor_Snapshot.json) · [layout](Evidence/Layout.json) · [encounter sample](Evidence/EncounterContactResults.json) · [Guild/dungeon rules](Canonical_Sources/ANL_Dungeon_Guild_Jobs_Rules.md). Original generation and contact scripts/logs are under ProjectTitan/Saved/ANLRuinedKeepGeneration and Saved/ANLCombatContact. Maps and raw package paths are indexed in ASSET_INVENTORY.csv.
