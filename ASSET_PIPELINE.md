# Asset inventory and production pipeline

The [CSV](ASSET_INVENTORY.csv) has **283,287 rows**, including 240,062 ProjectTitan Content packages, 144 physically present project plugin packages or descriptors and 23 local VaultCache catalog entries. Rows cover supported assets on disk plus separate reference projects and external staging. It is a package/file inventory, not a unique count of usable game objects. The live /Game Asset Registry count was 239,716 records. Counts use different scopes and units.

## Root coverage

| Root or group | Rows | Meaning |
| --- | ---: | --- |
| ProjectTitan Content | 240,062 | Active project asset and map files, including external actor/object packages |
| ProjectTitan Plugins | 144 | Local plugin descriptors and matching content package types. Engine plugin enablement uses descriptor inventory |
| GASP Fresh | 13,291 | Earlier playable slice and a major Combat Master source |
| ANewLife Lean | 883 | Reference baseline |
| Parent ANL Sandbox Content | 19,352 | Separate prototype/reference content |
| Dungeon Asset Test, Paragon GAS reference | 154 | Isolated test/reference content |
| ANL Sandbox Incoming and Imports | 6,585 | FBX, materials, art, models, archives, references and manifests |
| Titan staged sources | 170 | The scoped Saved/Incoming staging root |
| Unity export project Assets | 2,623 | Separate Unity raw/import data, with editor/cache directories excluded |
| Fab VaultCache | 23 | Top-level collection entries. Contents and download entitlement not inferred |

The November 14 registry was joined by package path for historically observed asset class and map dependency flags. Rows without registry matches use file extension and naming, with that distinction in classification_basis. Historical TitanMain reference flags do not establish runtime integration or memory residency. Current tests and explicit source/asset relationships are identified separately. Remaining rows say availability with unverified integration or other documented status. Absolute storage paths identify the file on the production host. Across-project copies are counted as distinct paths. Sidecars are omitted and asset archives are listed by archive path without unpacking. Engine-wide storage, backups, DDC, raw saves/cache materials, third-party accounts and private off-machine material are excluded. See the [per-collection and pack counts](Evidence/Asset_Inventory_Summary.csv).

## Representative collections

| Content | Provenance and compatibility | Production maturity |
| --- | --- | --- |
| GASP UEFN mannequins and core Motion Matching | Epic Game Animation Sample stock dependencies from GASP Fresh and local vault cache. UEFN Manny skeleton and CMC ABP observed. | Driver integrated and functional in current integration map. Full TitanMain startup/streaming parity open. |
| Male Base MetaHuman | /Game/MetaHumans/MaleBaseAssembly, attached visual Blueprint, GASP retarget chain and components. /Game/ANL/Characters/PlayerAppearance contains separate changed presets/grooms. | Runtime baseline verified. Longer curls and height previews are separate. Current hazel/slim preset and groom on the production pawn are unverified. |
| Starter clothes and equipment | /Game/ANL/Characters/StarterClothes, garment scripts and test renders; Armor/DevonLux and GASP equipment data; Native item/slot logic and per-item transform data. | Meshes and fit prototypes imported. Verify existing slots/materials, hide rules, head/helmet, coverage and clearance per motion. User specifically requested no default helmet on starter clothing. |
| DevonLux | Eight Sketchfab sets with [local CC BY 4.0 credits](Canonical_Sources/CREDITS_DevonLux.md): scalemail, platemail, heavy, cloth, leather, bandit, spellcaster and peasant. Prepared FBX and imported Unreal packages exist. | MetaHuman rigged source; check body variant, materials, rig and separate pieces. Credits record adaptations. Shop reachability, motion fit and shipped attribution require per-piece checks. |
| Weapons | Arming Sword from QMS fantasy swords, Shadow Oath/royal imports, GanzSe weapons and Combat Master meshes/materials, other authored/sourced assets. Check per-weapon handling and original listing. | Main-hand attach, category paths and test proof exist. XML/FBX/pack labels do not establish exact source rights. |
| Combat Master and Mixamo | Combat Master purchase owner-reported. Handsome Sword V1 and V2 stock source in GASP Fresh; selected UEFN-adapted clips in Titan. Imported Mixamo folders, tags and retarget sets remain for other weapon families, monsters and legacy work. Paragon assets also visible. | Selected one-handed clips verified. Most packs/candidates are available without current tests. Distinguish Manny, UEFN mannequin, MetaHuman, Mixamo/CC4 and custom animal rigs before reuse. |
| Enemies and creatures | Slime, goblin, Cyclops, DemonImp, Grimhound, Dragon, LizardKin, UnitySkeleton. Titan enemy folders and imported creature packs. Unity export must preserve mesh, animation clips, textures/material intent and permitted usage. | Slime/General contact probes and historical forced-death loot. Other species and old Cyclops test boss do not establish the approved first-floor roster. Exact rig/LOD/motion coverage unknown per candidate. |
| People and social assets | Townsfolk, old OliverBase/VRoid, Tripo Medieval Warrior, character lineup and associated animation rigs. Tripo Bridge folders exist. | Historical prototypes. Warrior segmented source, editable head/assembly, fitted outfit and gallery render are distinct milestones. Current source model, hair, face and garments can have separate pipeline needs. No verified living town role for the warrior. |
| Muse | Local Incoming/Muse contains an archive and extracted castle-guard/elf-ranger examples. Owner-supplied attribution distinguished Mixamo/CC4 and actual MetaHuman. An Elf Ranger torso fitting pilot exists. | Folder name metahuman_ready does not establish a MetaHuman garment skeleton. Separate apparel where feasible, then retarget/refit and test. Remote claims about all batches/403-item library were not verified. |
| Buildings, landscapes and props | Titan sample, Environment, Landscape, Levels, Water, foliage/houses, dungeon cache, props, FAB content and art kits. Navigation, HLOD, collision and material choices are level-dependent. | Current landscapes/some town areas have historical proofs. Warehouse of assets is much larger than checked gameplay map usage. |
| Materials, textures, VFX, audio | Materials, MS presets, Free_Spells, FreeModularMagicSFX, PortalFX, RPGEnvironmentVFX, creature and pack textures/audio; Niagara and other renderer tooling. | Mixed local availability. Exact runtime emitters, MetaSound or other audio wiring, combat cue timings, dungeon ambience, UX mix and voices are unverified on current slice. |
| UI and concept/layout | Native widgets and /Game/ANL/UI, screenshots and six owner-provided layout references in [Visual References](DOCUMENTATION_INDEX.md#visual-evidence-and-references). | Use structure and visual treatment as design inputs. Asset presence, earlier GASP Fresh UI and historical UI proofs do not establish current complete menu/controller integration. |

## Intake and acceptance

1. Identify exact listing/author, license, receipt/entitlement where relevant, source version, source project, supported skeleton and permissions. Folder name, “free,” promised library access and prior exports do not establish current license. No purchasing and no redistributing source asset packs without authority.
2. Stage newly approved imports on H: in an isolated intake area. Keep original skeletons/retargeters/clips untouched. Record canonical paths and dependencies. Convert Blender/Unity/Tripo assets to the appropriate Unreal path only after verifying target specs.
3. For wearable fit, identify the exact Male Base body, bind test on a duplicate, define slot/coverage and materials, then test clipping through required gait/combat phases. Consider Mutable for production variants only after pilot quality and performance proof. Keep source vs fitted vs in-world ownership separate.
4. For enemies and weapons, check bone count and naming, scale, LOD/collision, rest pose, animations and trace timing. Verify montage/library lookup and actual input, equip visual and guard fit, DPS/reach, recovery, contact/miss and runtime budget. A playable family needs its own category definition.
5. Promotion from “imported” to “integrated” requires explicit dependency or source linkage. Promotion to “verified” requires a dated run, named map, character and test method. Do not infer motion parity from stills. Source and membership of each asset pack must be established before production distribution.
