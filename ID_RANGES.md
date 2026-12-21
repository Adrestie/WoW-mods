# Identifier ranges

_Registry in force since 31/10/2026 (chosen by Maitre on 30/10/2026). The modules were renumbered from the old registry (81 000-99 999, kept in `_analyse_ids_coa/ID_RANGES_ancien.md`); the map of every old identifier to its new one is `_analyse_ids_coa/csv/mods_ancien_vers_nouveau.csv`._

Every WoW-mods module takes its identifiers from one window, **580 000-879 999**, cut into **30 blocks of 10 000**. A module gets one block (more if it ever needs them) and keeps all its identifiers in it, in every space at once: items, spells, creatures, quests, texts, reference loot, and every DBC file. The same number may therefore be an item and a spell of the same module.

The window sits just above the Conquest of Azeroth blocks: in every family, the game's numbers come first, then Conquest of Azeroth's block (consecutive, in the order of CoA's own numbers), then the modules.

**Items are the exception, read on 23/11/2026:** Conquest of Azeroth's item block of the frozen table (mod-coa-classes, `data/id_table/ids_Item`, frozen on 18/11/2026) runs from 72 000 to **594 886**, not to 579 690 as this page said: 14 887 of CoA's items have a number inside the window (580 000-589 999, the shared block 0, and 590 000-594 886, in block 1). The frozen table does not change. The modules' item window is to be reviewed when the renumbering of the mods is taken up again (its own thread); until then `--check-ids` on mod-coa-classes reports the numbers of its class files that fall in block 1 (2400 on 23/11/2026: preventive deletes of the evolving legendary items, not ported), known and left visible.

## Derived spaces

| Space | Numbers | Module in block k (start S = 580 000 + k × 10 000) |
|---|---|---|
| everything else (items, spells, creatures, quests, texts, loot, spell groups (see Spell groups), DBC rows…) | n | S to S + 9 999 |
| gameobject templates, gossip menus, pools | n × 10 (+ 0-9) | S × 10 to S × 10 + 99 999 |
| creature and gameobject spawns (guid) | 6 000 000 + k × 100 000 + rank | 6 000 000 + k × 100 000, 100 000 guids |
| waypoint_data paths | guid × 10 + point | the module's guids × 10 |
| limited spaces (see below) | base + k × 100 + (n − S), only for n − S < 100 | 100 numbers |
| TaxiPathNode rows | 50 000 + k × 1 000 + rank | 50 000 + k × 1 000, 1 000 rows |

The guids no longer take n × 100: from 580 000 up, n × 100 would pass the 24-bit guid counter (16 777 215). A module numbers its spawns by rank inside its own 100 000 guids.

### Limited spaces

Spaces the client or the database holds in 16 bits or less. A module uses only the first 100 numbers of its block there (n from S to S + 99), mapped as below. Talent, achievements, criteria, factions, faction templates and maps can be widened to 32 bits on the server side (Conquest of Azeroth already did it for talents and achievements); once widened, they take n like every other space.

| Space | Base | Range | Why limited |
|---|---|---|---|
| SkillLine | 2 000 | 2 000-4 999 | client (PLAYER_SKILL_INFO, 16 bits) |
| GlyphProperties | 1 000 | 1 000-3 999 | client (talent packet, uint16) |
| Talent | 4 000 | 4 000-6 999 | core type uint16 (widenable) |
| Achievement | 26 000 | 26 000-28 999 | character DB smallint (widenable) |
| Achievement_Criteria | 40 000 | 40 000-42 999 | character DB smallint (widenable) |
| Faction | 3 000 | 3 000-5 999 | DB smallint (widenable); the client lists 128 reputations, CoA uses 118 |
| FactionTemplate | 3 000 | 3 000-5 999 | DB smallint (widenable) |
| Map | 5 000 | 5 000-7 999 | DB smallint (widenable) |
| LFGDungeons | 14 000 | 14 000-16 999 | DB smallint (`instance_encounters.lastEncounterDungeon`) |
| AreaTable (ID) | 16 000 | 16 000-18 999 | DB smallint (zoneId, areaId; `quest_template.QuestSortID` is signed, so a zone stays ≤ 32 767) |
| wmoID (WMOAreaTable.WMOID, MOHD) | 30 000 | 30 000-32 999 | server key int16 (widenable: wmoID then takes n) |

Sources of the last three rows and of the three rules below: `_analyse_ids_coa/reponses_uniwow.md` (31/10/2026), points 1 (LFGDungeons), 7 (AreaTable), 2 (wmoID), 4 (TaxiPathNode) and 9 (WorldMapArea, WorldMapOverlay).

- LFGDungeons, AreaTable and wmoID follow the limited-space rule, base + k × 100. For wmoID, blocks 27 to 29 reach past 32 767 (32 768-32 999), the last value of a signed 16-bit key.
- TaxiPathNode: a row's ID does not encode its path (neither the client nor the server reads the path from it; the path is field 1, the order field 2). The rows are numbered 50 000 + k × 1 000 + rank, 1 000 rows per module (50 000-79 999). With path × 100 + index the index by ID would cost the client about 252 MB. The rows of one path stay contiguous and in order.
- WorldMapArea and WorldMapOverlay take n, like most spaces (32 bits on the client and on the server). `WorldMapArea.AreaID` names an AreaTable row, which follows the AreaTable rule above.

`game_event` (1-255, tinyint) stays outside the scheme: UniWoW's events take 246-255, from 255 down; widening it is possible on the server side. TaxiNodes (448), titles (bit < 192) and explored zones (bit < 4 096) are full or nearly full and have no module range.

Decision of Maitre (17/11/2026): the modules get no titles and no explorable zones (no title bit, no AreaBit); UniWoW alone may take some, case by case.

TaxiNodes: no block, the nodes are taken one by one among the free ones (1-448, 47 free beside Conquest of Azeroth's). UniWoW's nodes: 365-374 and 385-390 (moved on 31/10/2026 from 406-421, which Conquest of Azeroth uses: 406→365 … 415→374, 416→385 … 421→390) and 422-437 (unchanged). Still free: 345, 347, 349, 351, 356, 362, 391, 396, 400-403, 441, 446, 447.

A module's cleanup clauses (`DELETE ... BETWEEN`, the installer's `where`) stop at the end of its own block.

## Blocks

| Numbers | Block k | Owner | Old numbers |
|---|---|---|---|
| 580 000-589 999 | 0 | shared components | 81000-81099 |
| 590 000-599 999 | 1 | mod-attriboost | 82000-82099 |
| 600 000-609 999 | 2 | UniWoW editor | 82100-82199 |
| 610 000-619 999 | 3 | vfx-lab | 82700-82799 |
| 620 000-629 999 | 4 | UniWoW, prefabs PNJ | 82800-82999 |
| 630 000-639 999 | 5 | mod-item-upgrade | 83000-83099 |
| 640 000-649 999 | 6 | mod-artifact-weapons | 84000-84999 |
| 650 000-659 999 | 7 | mod-spheregrid | 85000-86999 |
| 660 000-669 999 | 8 | mod-stellar-tarot | 87000-89999 |
| 670 000-679 999 | 9 | mod-limit-break | 90000-90299 |
| 680 000-689 999 | 10 | mod-companion-mount | 91000-91099 |
| 690 000-699 999 | 11 | mod-guild-level | 92000-94599 |
| 700 000-709 999 | 12 | mod-dungeon-quests | 94600-94699 |
| 710 000-719 999 | 13 | mod-find-resources | 95000-95099 |
| 730 000-739 999 | 15 | mod-wow-fates | 96000-96399 |
| 740 000-749 999 | 16 | mod-transmog-retail | 97000-97099 |
| 750 000-759 999 | 17 | mod-arac | 98000-98299 |
| 760 000-769 999 | 18 | mod-coa-classes (ajouts propres) | outside the old window |
| 770 000-779 999 | 19 | mod-coa-classes (series installed before 23/11/2026) | outside the old window |
| 780 000-789 999 | 20 | mod-forever-ui | outside the old window |
| 720 000-729 999 | 14 | **left empty**: AzerothCore's npc_text 724001-724006 lie in it | |
| free | 21, 22, 23, 24, 25, 26, 27, 28, 29 | every other block | |

`id_ranges.json` also names, for each block, the modules entitled to it (`modules`, the `module` name of their `installer.json`: a module may be named in several blocks, as mod-uniwow-content and mod-uniwow-content-test in blocks 2 and 4), and marks block 0 `shared`: its numbers are open to every module; the installer's `--check-ids` reads both.

mod-forever-ui moves into its block: its statistics (achievements 6137-64300, criteria 64301-64321) collided with Conquest of Azeroth's achievement block (4 825-25 611); they take the limited-space rule (or n once widened).

mod-coa-classes keeps Conquest of Azeroth's numbers for CoA content (renumbered in CoA's blocks). What the module adds itself from 23/11/2026 on takes block 18 (760 000-769 999, game object templates 7 600 000-7 699 999, spawn guids 7 800 000-7 899 999). What it added before that date is installed and does not move (a frozen number is never changed, additions only): the registry reserves these series to it (23/11/2026).

## Spell groups

`spell_group.id`, `spell_group_stack_rules.group_id`, and a negative `spell_group.spell_id` (a group nested in another). Until 03/12/2026 neither this registry nor the frozen table of mod-coa-classes covered them (the table renumbers `spell_id` only), and the installer's `--check-ids` reads only the window and the old window: the Sun Cleric took CoA's 1131, just above AzerothCore's groups, unseen (audit of 03/12/2026, C C8). Section asked by Maitre on 03/12/2026 (relayed by the coordinator at 17:19:04Z, agreed at 17:19:40Z).

| Numbers | Whose | Rule |
|---|---|---|
| 1-99 999 | AzerothCore | its base dump reaches 1 126 (read on 03/12/2026) and its updates still add groups (1 114, 1 124-1 126 in 2026); the rest is a margin. A module never writes a group of its own there; it may write members or nested groups INTO a group of AzerothCore's, as Conquest of Azeroth does (1 083, Single Intellect Buffs) |
| S to S + 9 999 of the module's block (rule n) | the module | a group a module makes, or a group of Conquest of Azeroth's that lay in AzerothCore's range |
| 2 000 000 and above | Conquest of Azeroth (mod-coa-classes) | CoA's own groups keep CoA's numbers, as its game object templates: the core's code names some of them (2 000 180-2 000 184, core patch 0039, the raid auras) |

## Creature model rows

`CreatureModelData.dbc`, server and client. The frozen table of mod-coa-classes has no family for it: a row of Conquest of Azeroth's keeps CoA's number when that number is free in the stock game (10 808, FacelessOne2, 05/12/2026). A row a module makes ITSELF takes a number of the module's block (rule n). The case that makes one: a creature display of CoA's leans on a STOCK model row that CoA changed; the stock row is never changed, the display is carried at CoA's number on a new row holding CoA's content (Maitre's card of 05/12/2026 11:20:35, « Celle de CoA, ligne neuve »).

mod-coa-classes, block 18:
- **760 000**: the content of CoA's row 3003 (`Creature\FacelessOne\FacelessOne.mdx`, model scale 1.11), for CoA's creature display 280 071 (Faceless Monstrosity, the Cultist's Blessing of Yogg-Saron). Read free on 05/12/2026 in the installed server table (1 345 rows, largest 515 104), the stock table (largest 3 440) and CoA's own table (35 501 rows, largest 901 224, nothing in 760 000-769 999). Not installed yet on that date (relance 78 prepared).

## Spell groups, the module's numbers

mod-coa-classes, block 18:
- **760 000**: the Sun Cleric's group, CoA's 1131 (« one active Vow per caster »). Maitre's card of 03/12/2026 17:53:23 (« Oui, un numéro à nous »). Declared in `tools/coa_exceptions.json`, `27.spell_groups_moved`.
- **760 001**: the Necromancer's group, CoA's 1130 (« Local Necromancer: one active Ward per caster », rule 2), and
- **760 002**: the Necromancer's group, CoA's 1137 (« Necromancer: one active Undead Stance per caster », rule 2). 13/12/2026, the rule of the card of 03/12/2026 17:53:23 (annex D Z12; found by the trial's check, essai7 of class 23). Declared in `tools/coa_exceptions.json`, `23.spell_groups_moved`.
- **760 003-760 007**: the Witch Hunter's groups (class 15), CoA's 1039 (« Local CoA: Knight's Edict and Greater Knight's Edict », rule 1), 1040 (« … Inquisitor's Edict … », rule 1), 1041 (« … Witching Edict … », rule 1), 1134 (« Local CoA: one active Witch Hunter Tonic », rule 2) and 1139 (« Local CoA: one Witch Hunter Edict per caster on each recipient », rule 2), in that order. 15/12/2026, the same rule (annex D Z12); none of them is AzerothCore's (read in coa_world and AzerothCore's base on 15/12/2026). Declared in `tools/coa_exceptions.json`, `15.spell_groups_moved`.
- **760 008-760 010**: the Venomancer's groups (class 29), CoA's 1116 (« Local CoA: Toxic Pheromones and Greater Toxic Pheromones », rule 1), 1138 (« Local CoA: one Venomancer Pheromone per caster on each recipient », rule 2) and 1153 (no description, rule 1: the six shapeshift forms Venomwing, Spider, Vizier, Beetle, Sea Serpent and Weaver Form), in that order. 16/12/2026, the same rule (annex D Z12); none of them is AzerothCore's (read in coa_world and AzerothCore's base on 16/12/2026, etape29 R4/lire_r4.out section 8). Declared in `tools/coa_exceptions.json`, `29.spell_groups_moved`.
- **760 011**: the Bloodmage's group (class 20), CoA's 1129 (« Local Bloodmage: one active Shield per caster », rule 2: 504296, 504849, 504897). 17/12/2026, the same rule (annex D Z12, no new card: mod-coa-classes coa_exceptions.json 20.spell_groups_moved).
- **760 012**: the Tinker's group (class 28), CoA's 1136 (« Local CoA: one Tinker Module per caster on each recipient », rule 2: 680315, 706742, 803658, 803665). 18/12/2026, the same rule (annex D Z12, no new card: mod-coa-classes coa_exceptions.json 28.spell_groups_moved).
- **760 013**: the Primalist's group (class 31), CoA's 1132 (« Local Primalist: one active Boon per caster », rule 2: 500935, 500939, 500943, 504856, 800137). 20/12/2026, the same rule (annex D Z12, no new card; 31.spell_groups_moved of mod-coa-classes/tools/coa_exceptions.json)
- **760 014**: the Primalist's group (class 31), CoA's 103955 (« Primalist: one Instinct per caster on each recipient », rule 2: 572810, 572817, 680310, 800197). 20/12/2026, the same rule (annex D Z12, no new card; 31.spell_groups_moved)
- **760 015**: the Runemaster's group (class 32), CoA's 1042 (« Local CoA: Etching of the Dextrous and its Greater version », rule 1: 561237, 561241). 21/12/2026, the same rule (annex D Z12, no new card; 32.spell_groups_moved of mod-coa-classes/tools/coa_exceptions.json)
- **760 016**: the Runemaster's group (class 32), CoA's 1043 (« Local CoA: Etching of the Leylines and its Greater version », rule 1: 561236, 561242). 21/12/2026, the same rule (annex D Z12, no new card; 32.spell_groups_moved)
- **760 017**: the Runemaster's group (class 32), CoA's 1044 (« Local CoA: Etching of the Magi and its Greater version », rule 1: 560295, 561243). 21/12/2026, the same rule (annex D Z12, no new card; 32.spell_groups_moved)
- **760 018**: the Runemaster's group (class 32), CoA's 1140 (« Local CoA: one Runemaster Etching per caster on each recipient », rule 2: 560295, 561236, 561237, 561241, 561242, 561243). 21/12/2026, the same rule (annex D Z12, no new card; 32.spell_groups_moved)
- **760 019**: the Runemaster's group (class 32), CoA's 111001 (« Runemaster: one active Runic Tattoo », rule 1: 801094, 801106, 801107, 802630, 803748, 807834). 21/12/2026, the same rule (annex D Z12, no new card; 32.spell_groups_moved)
- **To move after the relance 74** (Maitre's card of 03/12/2026 18:17:23, « Oui, après la 74 »; in the same separate relance as the three stock rows of `spell_dbc`): the groups of CoA's that the installed classes write in AzerothCore's range, with their stacking rules: 1127, 1128, 1133, 1135, 1150, 1151, 1152, 1154, 1160, 1170, 1171, 1172 and 1210 of classes 12, 14, 16, 18, 19, 22 and 26 (read on 03/12/2026 in their SQL files: 13 distinct numbers, 1133 written by classes 12, 16 and 18; the card says 14), and 111010 of class 16 (found by the trial's check on 03/12/2026, between AzerothCore's margin and CoA's range; added by the coordinator at 17:22:40Z as the same card's application). Their new numbers are given then.

The trial of mod-coa-classes holds this rule (`tools/check_spell_groups.py`): every group a class file writes is AzerothCore's (in its base or its updates), in the module's block, or 2 000 000 and above; a group of the list above is listed until its move, any other one is a fault.

| Series kept by mod-coa-classes | Numbers | Installed on 23/11/2026 | Where in `id_ranges.json` |
|---|---|---|---|
| trainers the module adds (creature_template) | 2 362 000-2 362 999 | 2362000-2362010 | block 18, `series` |
| creature spawns (guid), 9 900 000 + (class − 12) × 1 000, classes 12 to 32 | 9 900 000-9 920 999 | 9900000-9914009 | block 18, `series` |
| SkillLineAbility rows | 770 000-779 999 | 770000-772722 | block 19 |
| game object spawns kept at Conquest of Azeroth's guids | 7 912 100-7 912 699 (in 7 900 000-7 999 999) | 7912102 | block 19 |

14/12/2026, the Reaper (class 30 of mod-coa-classes, relance 112): no new family, block or number outside what is above. Its trainers are 2 362 034-2 362 037 and its creature spawns 9 918 000-9 918 015 (the series of the table); the spell groups it writes are all CoA's own and keep CoA's numbers (2 000 181, 2 000 184, 2 000 185, 2 100 001, 2 100 005-2 100 007, 2 110 002: 2 000 000 and above, Spell groups); no group in AzerothCore's range, no new `CreatureModelData` row. Read on 14/12/2026 in `data/sql/db-world/mod_coa_classes_30_reaper.sql`.

Block 19 was mod-forever-ui's; that module used no number of it (read on 23/11/2026: its achievements and criteria are 6137-64321, its other numbers are texture file names) and takes block 20. A `series` is a range outside the window that a block keeps: `--check-ids` holds it as the block's own, and as another owner's for everyone else.

Conquest of Azeroth's game object templates have no family in the frozen table and keep CoA's own numbers (9000140-9000149, 9301101-9301352): above the window, free in the stock game.

CharacterAdvancement, ChrSpecs and CharacterAdvancementClassTypes keep Conquest of Azeroth's numbers (decision of Maitre, 17/11/2026): the game has no such tables, so nothing of Blizzard's lies in them.
