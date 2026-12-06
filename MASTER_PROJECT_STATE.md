# A New Life: Of Sword and Magic
## Project state and AI collaboration handoff

**Snapshot date** 2026-11-29, America/Toronto  
**Production base** ProjectTitan on Windows, UE 5.8.4  
**Phase** Vertical-slice integration and first-dungeon encounter iteration

A New Life is an original single-player, third-person systemic LitRPG action RPG. People of every sentient race live under the same System. The player begins as an ordinary inhabitant and earns a place in a continuous world through combat, work, relationships, and choices. Grounded melee is a major pillar, and physical travel, lived-in places, and persistent consequences connect the systems.

The working project is **H:/Projects/ANL_Sandbox/ProjectTitan/ProjectTitan.uproject**. TitanMain and Titan’s existing gameplay systems remain the production base. Keep earlier prototypes available as references. All project work stays on H:. D: is outside scope.

### What can be treated as working

- **VERIFIED FUNCTIONAL, bounded PIE** — The GASP player Blueprint drives the UEFN Manny animation skeleton and renders Male Base as a separate visual. The audit observed an already-running session in Lvl_ANLGASPIntegration. This is the integration map, separate from TitanMain.
- **VERIFIED FUNCTIONAL, recorded PIE** — One-handed swords play Combat Master Handsome Sword V1 Slash 2 → Slash 1. The heavy attack has its own wind-up. Held W produced 0 cm measured pawn translation during both light hits and the heavy, with movement restored after recovery.
- **VERIFIED FUNCTIONAL, recorded PIE** — Shadow Oath and Iron Sword selected the same category library. Dagger, axe, sickle and the two-handed sword selected distinct light montages. Dagger heavy was also sampled. One-handed sword block uses a two-hand pose. A recorded camera orbit changed pawn yaw by 0° and displaced the measured foot sockets by under 0.3 cm.
- **VERIFIED FUNCTIONAL, narrow historical proofs** — TitanMain Slime Trouble integration, separate Guild shift coverage, forced-death loot, chest persistence and settlement routes have supporting historical evidence. The specific methods and limits govern each claim.
- **PARTIALLY IMPLEMENTED** — Ruined Keep floor layouts, encounter contact tuning, modular apparel, broader weapon libraries, Guild promotion and the full game loop. The current complete normal-input run from a fresh save through the Keep, valid proof turn-in and reload remains unverified.

### What to read and what to build first

| Document | Use |
| --- | --- |
| [Canon and decisions](CANON_AND_DECISIONS.md) | Owner locks, conflicts and approval gates |
| [Gameplay systems](GAMEPLAY_SYSTEMS_AUDIT.md) | Current authorities, support status, evidence and next checks |
| [Technical architecture](TECHNICAL_ARCHITECTURE.md) | Project paths, source boundaries and tooling constraints |
| [World and levels](WORLD_AND_LEVELS.md) | Production geography, test maps, PCG and Keep rules |
| [Asset inventory](ASSET_INVENTORY.csv) and [asset pipeline](ASSET_PIPELINE.md) | 283,287 scoped asset/file records, provenance, and integration evidence |
| [Tools and capabilities](TOOLS_AND_CAPABILITIES.md) | Actual access and limits by collaborator |
| [Production status](PRODUCTION_STATUS.md) | Milestones, defects, current work and critical path |
| [Parallel work](PARALLEL_WORK_OPPORTUNITIES.md) | Owner approval and file-ownership boundaries |
| [Documentation index](DOCUMENTATION_INDEX.md) | Authority and bundled evidence |

The next milestone is a repeatable normal-input run with one supported loadout. Start fresh, leave the safe spawn, talk to the clerk, travel physically to the first dungeon, fight and loot, return with valid proof, turn in the contract, and reload without losing progress or duplicating rewards. The dungeon route and roster must be approved where canon remains open.

### Evidence protocol

| Status | Meaning |
| --- | --- |
| VERIFIED FUNCTIONAL | A bounded behavior has direct observed or recorded functional evidence. The date, build or map and test method qualify the claim. |
| IMPLEMENTED — NOT VERIFIED | Current code, configuration or assets establish an implementation. Current behavior has no sufficient proof. |
| PARTIALLY IMPLEMENTED | A component or narrow prototype exists and the requested system remains incomplete. |
| AVAILABLE — NOT INTEGRATED | A resource is present or reported available. Integration has not been established. |
| PLANNED | Documented direction or proposal. |
| BLOCKED | A named prerequisite prevented the specific work or proof. |
| UNKNOWN | Evidence is missing, ambiguous, inaccessible or contradictory. |
| SUPERSEDED | A later approved decision or implementation replaces the referenced behavior or plan. |

This audit read source, config, current disk paths, historical task records, selected logs and screenshots, and a read-only live Nwiro snapshot. It did not start or stop PIE, drive gameplay, inspect save-slot contents, build, cook, modify project assets, or send the archive to a third party. Reports, sanitized extracts and copied references were written only in the separate handoff. Descriptions and classifications are observations made at snapshot time. The report is safe to use as context, while production changes still require the owner’s normal approvals.
