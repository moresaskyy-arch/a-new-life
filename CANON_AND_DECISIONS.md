# Canon and decisions

## Authority

The latest explicit owner decision wins, then the owner-supplied Final Vision and the detailed Guild/dungeon notes as applicable, then approved specifications. Current code and historical proofs establish what was built. Inferences and suggestions cannot resolve a design fork. The full Final Vision was provided in conversation. This file carries forward its applicable decisions and identifies the foundation sections the owner corrected. The local [Guild/dungeon rules copy](Canonical_Sources/ANL_Dungeon_Guild_Jobs_Rules.md) retains earlier language for traceability.

## Identity and world

- **LOCKED** — Original single-player systemic fantasy LitRPG ARPG. HELL MODE is the primary influence on the literal System, progression, classes/Talents, specializations, dungeon culture and hierarchy. Exclude its protagonist and the original overpowered Summoner class. Retain only transferable systems and principles. The player is an ordinary inhabitant whose prominence is earned.
- **LOCKED** — All sentient peoples participate in the System. Humans, Elves, Dwarves, Beastmen, Fishmen, Demons and hybrids are the named design direction. Race affects expression of the System and can affect growth, culture and life stages. Exact demographic, mechanical and creation rules require approval. Professions can eventually use the same broad Talent architecture as combat.
- **LOCKED** — One physically continuous world. Walk, run and eventually ride between places. Fast travel is discovered and layered on top. Physical guild desks, jobs, services and political decisions matter. Immersion takes priority over convenience. Distant simulation can simplify execution, preserving persistent identity and plausible arrival.
- **LOCKED** — People have their own goals, careers, schedules, resources and relationships. They can eventually use the same underlying rules as the player and act independently. Full fidelity near the player, reduced fidelity nearby, abstract simulation at distance. Simulate consequences the player can see or feel.
- **LOCKED DIRECTION** — Believable fantasy landscapes and architecture, more expressive or lightly stylized characters, visibly LitRPG System UI. Visual clues and conversations should carry world information alongside the UI. Actual playtest graphics remain mixed and provisional. Male Base remains the player visual baseline. Keep pale skin, dark brown/almost black longer curls, hazel eyes, slimmer build and 180 cm as owner appearance targets. Preset/body preview and gameplay integration are separate milestones. Starter clothing for a male character uses MetaHuman garments without a helmet.
- **LOCKED DIRECTION** — Physical drops and persistent world state, shared RPG rules for close-up person/player combat, multidimensional progress (power, adventuring, social, economic, military and political), meaningful ability use and discoverable branches. Exact implementation formulas and presentation need an approved spec.

| Inspiration | Intended influence |
| --- | --- |
| HELL MODE | Core System, dungeon culture and progression, adapted without its protagonist |
| Gothic and modded Skyrim/Nolvus/Living Skyrim | Schedules, people, dense physical settlements and believable consequences |
| Light No Fire | Scale, exploration, physical continuity and environmental feel |
| Dragon’s Dogma and more recent Soulslike direction | Weight and feedback, readable enemy tells, timing, commitment and player skill |
| BDO | Fluidity where compatible with grounded commitment |
| The Exiled Heavy Knight | Classes as foundations, mastery through meaningful use, books, experimentation and synergies |
| SAO and KonoSuba | Dungeon/floor and party culture, party personality |
| Mount & Blade | Factions, territory, politics, war and logistics |
| RuneScape and anime/LitRPG | Variety of professions and skills, System presentation |

## Technical and combat decisions

- **LOCKED** — Extend ProjectTitan and reuse its current quest, XP, inventory, shop, GAS, schedule and save pathways. GASP drives the playable pawn’s locomotion. Use the stock-animated evasive step where stock lacks a dodge roll. Combat abilities layer above it. Legacy Titan Mover paths and separate S1 foundations are reference/alternate code until explicitly merged.
- **LOCKED** — Grounded player-skill-driven melee. Attacks communicate startup, contact, follow-through and recovery. Keep basic moves compact and readable. Light, heavy, block and dodge are the core. Use natural footwork, visible hit timing, movement commitment and meaningful defensive choices. Avoid inputs sliding the player while committed. Exact cancellation, poise, stamina, aim-assist, damage and invulnerability frames remain open. Bash is deferred.
- **LOCKED** — Equip an item by choosing its hotbar slot. Empty slot means bare hands. Prepared spell remains readied until changed. LMB attacks or casts, RMB blocks in melee or aims for ranged. Weapons inherit light/heavy animations from their assigned category. One-handed basic sword uses two hits, chosen Slash 2 → Slash 1, and a distinct heavy wind-up. Block with one-handed sword should show both hands on a diagonal guard in front. Current implementation keeps facing planted while the camera orbits. Actual stepped guard turning was not explicitly approved.
- **LOCKED** — Skill books require the appropriate ability-specific stats. Magic often uses Intelligence, melee can use Strength, Defense, Dexterity or a suitable combination. Books may require a previously learned ability. A successful read consumes the book. Exact requirements and tree/mastery thresholds remain open.
- **LOCKED** — Start New Game in a safe place and show the interaction key when a reachable interaction is targeted. Show damage as red floating numbers, healing in green with no plus sign. Exact UI theme, settings/rebind coverage and platform polish remain implementation work.

## Guild, dungeon and economy

- **LOCKED** — Neutral Adventurers’ Guild separate from craft guilds. Jobs taken and returned at the main capital Guild, through the clerk. No village boards/outposts as contract sources. Rowan 08:00–20:00 and Ellis 20:00–08:00 share institution-owned contracts and promotion service. Independent adventurers can use the same institution eventually.
- **LOCKED** — H/G/F/E/D/C/B/A/S/SS/SSS. Start and floor H. Rank gates harder jobs and adds no character stat or skill points. Rank XP is separate from character XP. At the next threshold, the desk offers a promotion test. Success moves exactly one rank. Failure can deduct Rank XP, clamped at zero, and demotion goes one rank at a desk visit when below threshold. Character tab presents current rank and Rank XP, with next threshold hidden. Existing numeric thresholds are placeholders.
- **LOCKED** — Successful Guild jobs grant Rank XP and gold. Failed jobs may deduct Rank XP only. Kill jobs require post-acceptance kills and matching quest-bound proof, consumed at clerk turn-in. Proof cannot be traded, sold, stockpiled or reused, and each job needs distinct objective/proof identity. Eligibility rank may gate contracts. Use warning for danger mismatch where applicable.
- **LOCKED** — First dungeon is a ruined forest keep. Dungeons are for monsters. Bandits use camps, roads and settlements, with raids planned later. Animals can appear in both and are primarily wilderness content. Use persistent multi-level, multi-room near-labyrinths, room and corridor size matched to enemy size, multiple boss rooms as direction, increased depth danger and chance variation around a depth-dependent monster level average. **Enemy labels use numeric level. Guild letters describe contract eligibility.**
- **LOCKED DIRECTION** — Rules-driven generation with authored landmark/boss areas, material/prop palette by room function, logical routes and distinct chest tables by access. Minimum monster level per drop entry and better odds at stronger levels. Dungeon floor teleport requires prior discovery if used. Permanent geometry and persistent meaningful state. Owner favors a generated foundation with hand tuning.
- **LOCKED** — One currency, gold. Value fixed by scarcity and rarity. Default shops sell at value and buy back at about 25%. Max-reputation policy is 75% sale price and 50% buyback. Hidden standing influences services. Workers and resources can change availability without dynamic regional price swings. People’s possessions come from their actual gear and inventory.
- **LOCKED DIRECTION** — Craft professions follow the smith pattern with hidden XP, levels, gated material tiers, recipes, discovery and differentiated services. Herbs, ore and trees can respawn at their fixed spots after a couple of in-game days. The owner wants physical storage, workers paid daily from chest gold and work grounded in real places. These are future specs with dependencies. The earlier profession plan explicitly excludes a trapper job in that roster.

## Conflicts and unresolved owner choices

| Issue | Current reading or approval required |
| --- | --- |
| Spawn clean slate and earlier GASP Fresh rule | Owner later explicitly reaffirmed ProjectTitan. Earlier notes and older Oliver/VRoid player prototypes are superseded as the active player base. |
| Lodge and village demonstrations vs Guild location | A frontier village can demonstrate living routines. Guild contract acceptance belongs at a capital institution. Exact capital and route in the playable slice require owner confirmation. |
| Old bandit/wolf/bandit-lord Keep roster | Superseded by monster-only dungeon direction and wilderness-first animals. Slime, goblin, candidate Goblin General and old Cyclops proof are test content. Boss identity and final encounter roster remain open. |
| November floor-letter bands vs later numeric enemy instruction | Retain old floor-band tables as history. Exact translation into floor level bands and reward gates, mixed-floor boss progression, level spread and numbers need approval. Owner proposed level 1–2 goblins on the first floor. That range was saved on EncounterReview, and is not a global formula. |
| Guild XP visibility, Party Rank and risk gating | September hidden numerical XP/SS ceiling and earlier F–S ladder are superseded for current individual rank by November decisions. Party Rank, Party Rank gating and mixed risk/rank interactions explicitly open. |
| Clerk and board | Clerk authority and no village Guild are locked. Converting older boards to browse-only has not been approved as a concrete migration everywhere. Verify present map placements and quest row semantics first. |
| Regional pricing and war examples | Fixed rarity value is the locked current pricing policy. Later dynamic price examples and E6 regional pricing proposals conflict. Stock/demand simulation can be designed separately. |
| Other open choices | Guild thresholds, per-job rewards/penalties, entry fee/ownership/discounts, 100-floor maze, first playable floor count, entrance and retreat, non-Guild quests, court trigger, appraisal/starting class/race rules, neutral-system presentation, growth/mastery numbers, rent/wages/respawn specifics, fauna/settlement naming, art budgets, voices, gamepad certification, phased multiplayer if ever in scope. |

## Planned breadth

Independent parties, larger economies, deeper gathering and production, estate and settlement founding, factions and diplomacy, military careers and war, law and crime, religion, relationships/family and inheritance, life stages, Living Chronicle and rumor/renown propagation remain long-term work. Their exact rules and dependencies need individual specifications. See [gameplay coverage](GAMEPLAY_SYSTEMS_AUDIT.md) for current partial or prototype implementations.
