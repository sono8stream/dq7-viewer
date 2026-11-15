# Furniture: searchable things and doors (`dq7_furniture_data` / `_list` / `_param`)

[日本語](furniture.ja.md)

Pots, barrels, drawers, wardrobes, chests, bookshelves and doors are one game-wide
table keyed by a uid; the map links each placed thing to its row through the node
and its collision walls ([map pack](../models/map_pack.md): GNOD `+0x80` / `+0x84`,
`PLGN` kind 4 `+0x06` / `+0x08`).

All three files are `ExcelBinaryData` tables: a 0x14-byte header (`+0x04` record
count, `+0x08` record size), records from `+0x14`.

## `dq7_furniture_data.dat` (0x14-byte records, 6105 in the game)

| Offset | Type | Contents |
| --- | --- | --- |
| `+0x00` | u32 | message id (things that only show a line) |
| `+0x04` | u16 | uid (= GNOD `+0x80`, kind-4 wall `+0x08`). `LevelDataUtility::getUidToFurnitureRecord` searches the table linearly; the game's uids are 1001–25163 |
| `+0x06` | u16 | item found |
| `+0x08` | u16 | gold found |
| `+0x0a` | u16 | encounter (a monster in the thing): read when non-zero and the furniture flag is clear |
| `+0x0c` | u16 | a running number within the area (1, 2, … over the area's floors) |
| `+0x0e` | u16 | furniture flag: a bit of `StageInfo +0x78` (`isFurnFlag` / `setFurnFlag`), set when the item / gold is taken; the game uses 1–895, the passing dungeons `0x400` and up (`getUidToFurnitureFlagIndex`); the bits end at 2303 (`+0x198` is the next field) |
| `+0x10` | u8 | row of `dq7_furniture_param.dat` (pots 50, barrels 47, drawers 24) |
| `+0x11` | u8 | break index: a bit of `StageInfo +0x198` (`isFurnBreakFlag`), 1… per floor; `DQMapManager::setupPlacement` hides a broken barrel / pot |
| `+0x12` | u16 | flags (mostly 0) |

The header's `+0x0c` is 1 here (the count elsewhere).

## `dq7_furniture_list.dat` (4-byte records, same count and order)

The floor id of each `dq7_furniture_data` record (`m01nm1f1`'s things: 402).

## `dq7_furniture_param.dat` (0x1c-byte records, 80)

Per kind of thing: `+0x00`–`+0x10` five message ids (search, found, nothing,
monster, back), `+0x14` u16 sound, `+0x16` u16 the kind (class × 100 + n:
1700 drawer, 2800 barrel, 3100 pot, 5400 chest …;
`LevelDataUtility::getCommonIdToFurnitureRecord` looks it up by the kind of the
searched wall), `+0x18` flags (bit 0: the thing breaks).

## How the game uses them

- **Search** (`TaskSearch::onStart`): the kind-4 wall in front of the player
  gives the kind and uid; the uid finds the data record (item `+0x06`, gold
  `+0x08`, encounter `+0x0a` / flag `+0x0e`), the kind the param record.
  `FlowSearchAction` turns the player to the node of that uid when there is one.
- **Doors** (kind 50xx): `setupPlacement` → `setupDoor` takes the node by its
  uid, centres it on its kind-4 walls (`CollisionSystem::getMapPlacementCenter`);
  touching such a wall opens it (`PlayerManager::checkTouchDoor`,
  `FlowDoorOpen`), and the area keeps the open doors' uids
  (`AreaInfo::setOpenDoor`).
- A thing without a data record can still be a numbered wall (uid 0: chairs,
  tables).
