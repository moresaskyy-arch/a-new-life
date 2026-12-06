# Codex + Nwiro: work in the running Unreal Editor

Nwiro is the bridge used by the local Codex session to inspect and, when authorized, work in Unreal Editor. This is **live editor work**, not a headless-only pipeline. A build, static analysis, a package index, and an editor observation are distinct forms of evidence. GitHub access alone does not provide a running editor, local project files, or Nwiro access.

## Start with read-only reconnaissance

1. Use a Codex session authorized for the Windows host and verify that its Nwiro tools are present. Check the actual project, engine/build, active editor world and PIE status. TitanMain and the GASP integration map are separate. Do not infer current state from a November snapshot.
2. Inspect the relevant exact object and package paths. Use the Asset Registry for existence/class and inspect actual references and resolved runtime data separately. If multiple tables or systems can serve a feature, identify which loader picks the active one before proposing a change.
3. Note what the session is already doing. Do not stop someone else's PIE session, recompile, save assets, overwrite a save slot, or take ownership of a shared map merely because a tool can do it. If the editor or tool bridge is inaccessible, report the specific missing evidence and continue the source/docs portion independently.

## Match the kind of proof to the claim

| Claim | Minimum useful evidence |
| --- | --- |
| An asset is available | Resolved package and class in the current project; license/provenance separately. |
| A visual is integrated | Actual item or actor reference, material/animation path, and screenshot in the correct map or UI. |
| An interaction works | Observed PIE route using normal inputs; record map, actor, precondition and result. |
| Progress persists | Disposable slot; explicit before/after and reload observations with relevant IDs and counts. |
| A build works | Actual build configuration and receipt; do not infer packaged or shipping behavior from PIE. |

For combat, record the equipped item, motion/attack setup, timing and the observed result. For quests, record the clerk, contract and proof IDs, accepted and rejected inputs, and reward deltas. For a living-world test, separate the acting NPC's XP, inventory and gold from the player's. Report whether the player intervened and distinguish background simulation while playing from the mandatory no-offline-progression rule.

## Close the loop

Return the date, build, map, slot, method, steps, evidence path, result, and exact blocker or untested case. Screenshots or clips should show the correct project state without exposing credentials, personal information, or unrelated desktop content. Preserve source observations in the project proof report before summarizing them in GitHub. Do not report live success without having observed it.
