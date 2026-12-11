# Hook Inventory — Endgame Descent

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Endgame Descent |
| Plugin ID | endgame-descent |
| Release version | 1.2.7 |
| Inventory updated | 2026-12-11 |
| Source revision | Release 1.2.7; clean source rebuilt to the validated normal binary |
| D2R build(s) audited | 3.4.95032 / D2RLoader 1.4.1; map and monster-drop paths validated in game |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, revision 8d6bf3633554800f0f870d9ae84fc1935ce223a3 / Plugin ABI 5 |
| Audit status | Complete |

## Scope and method

Inspected src/plugin.cpp, src/boss_room.cpp, src/dungeon_layout.cpp, src/dungeon_modifiers.cpp, src/dungeon_loot.cpp, src/dungeon_entrance.cpp and the loaded game's native automap, maze generation, preset initialization, monster population, pack modifiers, monster drops, item property, player relocation, client selection, and scene lighting paths. The sidecar read and write routines index a 400-byte table by layer ID without a bounds check. The game's layer switch clears four trees on the outgoing layer and its teardown frees the full list of layers.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | Inline | Native automap sidecar read | RVA 0xD5710 | Skip disk reads for layer IDs outside 0–99 | Exact entry bytes including current-layer RIP-relative reference and exact index instruction bytes | src/plugin.cpp / ReadSidecar | In-game automap layer selection uses the game's normal path. |
| H-02 | Inline | Native automap sidecar write | RVA 0xD5FE0 | Skip disk writes for layer IDs outside 0–99 | Exact entry bytes and exact header-layer index instruction bytes | src/plugin.cpp / WriteSidecar | The layer-transition caller cleans up its trees and temporary buffers. |
| H-03 | Inline | Native automap tree clear | RVA 0xD4D60 | Retain outgoing dungeon layer trees across an area change | Exact entry, outgoing layer switch and layer teardown bytes. Matches the four switch return addresses and the mod's installed Descent layer range | src/plugin.cpp / ClearTree | Game teardown retains ownership and frees all layers. |
| H-04 | Inline | Native DRLG static room initialization | RVA 0x3F38D0 | Append a checkpoint boss encounter and its accompanying packs to each section's far stair preset | Exact entry, caller, allocator and layout witness bytes. Validated RotW monster rows, Hell, checkpoint area ID, matching map preset and room bounds | src/boss_room.cpp / InitializeRoom | The Council uses six distinct boss descriptors and one pack. The game's room and unit lifecycles own the descriptors. |
| H-05 | Inline | Native DRLG maze positioning | RVA 0x327880 | Place a Crypt down stair, remove the unused ice side branch, and select the lava stair presets | Exact positioning entry and maze return address, special room setter and Crypt rule bytes, validated LevelDefs and LvlPrest rows, Hell and dungeon area/type | src/dungeon_layout.cpp / PositionMaze | Runs before the game fixes room coordinates and allocates preset maps. |
| H-06 | Inline | Native DRLG maze generation | RVA 0x3E69E0 | Initialize the floor's RNG with a seed derived from the current offline game and floor | Exact generator entry, caller-layout witness, seed initialization, difficulty store and native single-player predicate bytes. The immediate return address is no longer an eligibility condition. Validated LevelDefs and LvlPrest rows, offline gameplay lifecycle, RotW bank, Hell and dungeon area/type | src/dungeon_layout.cpp / GenerateMaze | Client and local server receive the same floor seed. The campaign DRLG seed is outside the write. |
| H-07 | Inline | Native treasure-class drop dispatch | RVA 0x441300 | Run the native drop, then roll a chance at one extra pick on eligible Descent kills | Exact dispatch and enclosing monster-loot entries, pre-bridge argument setup, bank, difficulty, room, seed and treasure row bytes. Validated RotW level and treasure rows, offline Hell, monster source and dungeon area. Optional items also require validated treasure-entry bytes and an item-table match. | src/dungeon_loot.cpp / Drop | Requires the game/source pair in H-17; claims the eligible dispatch before call-through to prevent nested duplicate bonuses. The downstream drop routine remains available to Random Treasure Drop. Checkpoint boss IDs use their configured boss rewards. |
| H-08 | Inline | Native item property application | RVA 0x3D3670 | Bias the minimum in a copy of the selected superior item property row | Exact entry, superior caller, row stride, property offsets and item seed bytes. Validated QualityItems row size and scoped Descent monster drop | src/dungeon_loot.cpp / ApplyProperties | The original property application owns the item's stat writes. |
| H-09 | Inline | Native room monster population | RVA 0x50ACF0 | Apply the floor's 100–150% density roll to its server monster region before population | Exact entry, caller, region lookup, room and area layout, density read and threshold, difficulty and bank bytes. Validated RotW Levels and LevelDefs rows, offline Hell, Descent area and matching region | src/dungeon_layout.cpp / PopulateMonsters | Uses the per-game Descent seed and the configured floor density. Hell Density hooks the earlier initializer at RVA 0x508750 and excludes custom areas. |
| H-10 | Inline | Native server unit relocation | RVA 0x491CA0 | Require offline RotW Hell and the player's Baal quest reward flag when entering a Descent area | Exact entry, stair caller, room level, level definition, player data, quest record, game difficulty and bank, and single-player predicate bytes. Destination must have the Descent layer and quest flag. | src/dungeon_entrance.cpp / Relocate | The native mover owns the area transition. Floor 1's up stair returns to Harrogath. |
| H-11 | Inline | Native client unit selection | RVA 0xF2B40 | Hide the locked Harrogath Descent warp from hover selection and publish the unlocked door's selection state | Exact entry, warp branch, room accessor, data bank, client DRLG difficulty, and quest-record bytes. Requires Harrogath and the configured Descent warp. | src/dungeon_entrance.cpp / SetSelection | The client uses its synchronized quest record. Game exit clears the hover state. |
| H-12 | Inline | Native scene light preparation | RVA 0xE17F00 | Apply the door light color and power for the lighting pass when the unlocked door is selected | Exact entry, render registry, point-light storage and stride, and color writer bytes. Requires one dormant light matching the town preset's radius and attenuation. | src/dungeon_entrance.cpp / PrepareLights | The light comes from the HD town preset. The hook restores its dormant values after native light preparation. |
| H-13 | Inline | Native ordinary pack spawn | RVA 0x50B7E0 | Roll for reinforcements and a leader modifier after spawning the ordinary pack | Exact entry, pack size, population caller, native seed update, member placement, and modifier helper bytes. Requires validated Descent tables, offline RotW Hell, and an ordinary population call with a valid pack size. | src/dungeon_layout.cpp / SpawnPack | Uses native follower placement, affix initialization, and aura skill selection. |
| H-14 | Inline | Native unit display-name lookup | RVA 0x9A1B0 | Supply localized display names for checkpoint bosses | Exact entry, HUD caller, monster type and class reads, unit bank, room and level paths, and offline predicate bytes. Requires a Descent session seed and a checkpoint class ID resolved from MonStats for that floor. | src/boss_room.cpp / UnitName | All other name lookups use the original function. |
| H-15 | Inline | Native preset monster spawn | RVA 0x50A050 | Assign the checkpoint encounter's level 5 aura after native monster creation | Exact entry, preset caller, room and level layout, difficulty and bank reads, and native aura helper bytes. Requires offline RotW Hell and a matching checkpoint aura bearer class ID for the floor. | src/dungeon_layout.cpp / SpawnPresetMonster | Includes preset stair rooms that suppress ordinary monster population. The game uses the selected skill's native radius. One Council member is eligible. |
| H-16 | Inline | Native server room activation | RVA 0x4042A0 | Restore a checkpoint monster's rolled level 5 aura after room activation if it lost the skill | Exact entry, preset and inactive unit calls, room unit links, and the checkpoint aura guards above. Requires a living aura bearer on its Descent floor. | src/dungeon_layout.cpp / ActivateServerRoom | Uses the same aura and modifier slot as the initial spawn. |
| H-17 | Inline | Native enclosing monster-loot operation | RVA 0x447B80 | Establish a thread-local game/source scope around the original death-drop operation | Exact 30-byte entry and validated dispatch argument/layout witnesses; H-07 additionally gates offline RotW Hell, monster source, dungeon floor, output arguments and checkpoint IDs | src/dungeon_loot.cpp / MonsterLoot | Avoids dependence on the return address changed by the loader 1.4.1 bridge. Restores the previous scope after nested calls. |

## Known collision overlaps

None identified in the current inventory; this is not a compatibility guarantee.

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|
| None | N/A | N/A | Random Treasure Drop installs at the downstream RVA 0x4404F0. MapSense research references native automap and room initialization. Its active source installs hooks at other entry points. |

## Audit notes

This is a complete source inventory of 17 native interception sites. H-01 through H-06 and H-08 through H-16 retain their existing hook targets. H-07 remains at RVA 0x441300 and recognizes the enclosing death-drop operation through H-17 at RVA 0x447B80. The loader's forwarding bridge at RVA 0x447E17 is not patched by this plugin. All required expected-byte, structure, data-bank and mode checks remain in place; unknown layouts fail closed.

The retained 1.4.1 audit of revised loot/maze contracts recorded 36 raw matches and one already-detoured generator entry, with no unexpected mismatches. Runtime startup logs admitted map, population, checkpoint and scoped-loot paths on the user-launched host. In-game results confirmed native bonus creation and different maze layouts in two games, with matching client/server floor layouts. These checks do not claim exhaustive gameplay coverage of every encounter or mod combination.

The release source contains no private test branch, forced-bonus command, temporary dispatch/map trace or room-geometry reader. Rebuilding the cleaned source produces exactly the same normal 1.2.7 DLL as the validated testing installation. 141 loot checks and 79 map checks pass. Read-only validation through the real installer also accepts both existing mod data sets.

Normal bonus probabilities, loot pools, checkpoint rewards and superior-property bias are unchanged. `descent-loot status` is an intended read-only diagnostic: bonus attempts are counters, not proof of ground placement. Native game code still owns item creation and all item/stat writes.

The runtime resolves installed area, layer, lava preset and town warp IDs from the active mod. Existing dungeon data, save formats and completion tokens are preserved. No additional data installation is required when updating a complete installation. SDK version alone does not establish compatibility with unvalidated game builds.
