# A New Life: Of Sword and Magic

Private development and AI inspection hub. A New Life is a single-player, third-person fantasy action RPG built on ProjectTitan. The goal is to live in a world governed by RPG rules without being its chosen one. Other people use the same System and can work, form parties, gain standing, and pursue their own ambitions. This repository is not a runnable Unreal checkout or a public application showcase.

**Status as of 2026-12-06:** The latest inspected project snapshot was 2026-11-29, supplemented by the December design discussion and Codex's read-only professions/equipment reports. A dated test demonstrates only its own setup and result. No new live Editor run was performed for this update.

## What we use

- **ProjectTitan, Windows, Unreal Engine 5.8.4** in the November snapshot. Titan is the production world and base; TitanMain and the GASP integration map are separate. Spawn and older stand-alone prototypes are not current production.
- **GASP locomotion, UEFN Manny animation skeleton, Male Base visual** on the sampled integration pawn. Existing Titan gameplay, inventory, quest, shop and save pathways are the starting point for extensions. Do not assume that every enabled plugin or parallel implementation owns live state.
- **Codex + Nwiro in the running Unreal Editor.** This is not a headless-only workflow. Codex can examine loaded maps, actors, assets, tables, and Play in Editor (PIE) state when authorized on the Windows host. Use source checks to identify the live implementation, then compare against actual Editor observations. A packaged build is a separate check. GitHub access alone does not convey Nwiro or local drive access.
- **Design and content pipeline:** owner approves canon and scope; design chats capture decisions; Muse inventories existing assets; Codex examines live integration and records proof. Reuse Titan assets and material instances before sourcing or generating more. The private GitHub repo holds review material, not Unreal maps or gameplay saves.

## Working and verified, within these limits

| Area | Observed | What that does not prove |
| --- | --- | --- |
| Player pawn | Bounded PIE observation of the GASP pawn driving Manny with a separate Male Base visual. | TitanMain parity or a packaged release. |
| One-handed sword | Recorded two-hit light chain and distinct heavy wind-up; held movement was locked during sampled attacks and restored on recovery. Two one-handed items resolved to the same category. | All weapons, input devices, enemy types or maps. |
| Guard | Recorded planted sword guard while orbiting camera, with zero pawn yaw change and minimal foot socket drift. | All weapon guard poses, angles or damage cases. |
| Guild clerk | Historical controlled proof of shared service across Rowan and Ellis shifts; older Slime Trouble integration also has separate evidence. | A fresh-save, normal-input Ruined Keep contract with correct production reward. |
| Loot and saves | Historical forced-death loot and chest tests verified bounded eligibility/loot behavior and persistence of opened chest state through Continue. | Normal combat-to-clerk loop or NPC squad loot credit. |
| Shops and forge | Historical recorded Ada trade and player-triggered Iron Dagger crafting with Mara, plus bounded shop/reputation persistence. | Autonomous procurement, independent inventories or the bronze recipe. |

## In place, partial, or not verified end to end

- **Combat:** light/heavy, block and evade paths, melee contact, enemy timing and weapon-category foundations exist. Current kept-map feel, encounter tuning, hit readability and broader animation coverage need live checks. Grounded, readable action is the goal; Dragon's Dogma is chiefly a squad and role reference.
- **Player systems:** inventory/equipment, character/progression stats, health/mana/stamina, skill books/abilities, quest/journal UI, companion presets and selected persistence paths exist. Exact save/restore and interaction parity on the current production pawn remain to be proven.
- **Guild and dungeon:** desk, rank/promotion data and job/proof support exist; Ruined Keep candidate floors and encounters are under test. The archive records placeholder rewards for the Keep row and differing historical rank/data schemes. Read the current tables before asserting thresholds, route, roster, reward or proof ID. The keep chest and monster drops are separate; a chest reward is not automatically contract proof.
- **Social simulation:** schedules, trading, work-like activities, resource nodes, shops and a separate persistent person foundation exist in some form. Links between NPC identity/ownership and production, independent party work, profession XP and contract settlement are not verified. Current systems are not a complete economy.
- **Asset reuse:** slime Blueprint/mesh/animation/materials, copper ore icon and an Iron Dagger mesh are historical inventory leads. The equipment readback reported a preferred merged item table and a single iron material slot with no exposed recolor controls found. A bronze recolor, distinct icon, recipe and inherited melee category are candidates, not established assets. Distinctive boss loot and recolored craftables are design direction, not finalized drop tables.

## Current work and next acceptance checks

1. **First playable dungeon expedition.** On the current build, identify the live map, clerk contract, accepted proof item, encounter supplying it, physical route and configured rewards. With ordinary controls from a disposable fresh save: accept, travel, fight, loot proof, turn in, save, quit and reload. Compare contract status, proof count, gold and Guild Rank XP. Confirm a repeated turn-in cannot pay twice. If an early stage fails, record the first blocker and keep later stages unverified. No normal-input pass for the entire loop is established here.
2. **Independent copper-contract proof.** Separate from the dungeon milestone. Ada checks supply first; a real shortage can generate a Guild contract; an independent squad delivers copper; Mara crafts a bronze dagger; the correct party is paid once. The player observes. Trace actor, item and contract IDs, inventory transfer, gold and skill XP across assignment, settlement and reload. Mining XP is for actual extraction, not a delivery. Validate no player credit and no closed-game catch-up.
3. **Progression pacing.** The owner wants slow, hard-earned long-term leveling. Measure live XP per action and per active hour with normal overhead before proposing a curve. Keep character, profession and Guild Rank XP separate. Reference numbers and proposed thresholds are not approved production balance.
4. **Content spot checks.** Start with one creature family and one copper/bronze item family. Resolve exact package, rig/animation, icon, active data row, material and runtime references. Inspect existing asset candidates before importing; do not confuse library holdings with assets integrated into Titan.

## Future plans, not current implementation claims

- Social world with independent people, squads, routines, reputation and professional specialization. Jobs emerge from real supply needs and risk. Separate skilled workers can cooperate at a forge; commercial boat/net fishing with multiple workers is confirmed in direction, with crew/economy details still open. Hunting as a standalone skill is not locked.
- Broader equipment, consumables, professions, quest variety, region and dungeon progression, and recognizable boss-specific loot. Common crafted tiers should reuse geometry where practical. People have real inventories; monsters can follow System loot tables.
- More developed factions, families, civic roles, economy and logistics after the playable loop is proven. Travel is physical in one continuous world; future expansion does not imply a detached strategy layer.
- **Always true:** offscreen work may progress while the game runs. While closed, no world simulation, elapsed-time catch-up, XP, production, transactions, or resource regeneration.

## Review and handoff conventions

Label claims **Verified**, **Implemented, not verified**, **Partially implemented**, **Planned**, or **Unknown**. Report build/date/map, actor and asset IDs, method, preconditions, before/after values, evidence path, and untested cases. Do not rewrite canon from a prototype or mark a screenshot, injected proof, or forced test as a normal-input pass. Do not edit active production files, shared maps, owner saves, or balance without authorization. Keep the application showcase separate from this private review hub.
