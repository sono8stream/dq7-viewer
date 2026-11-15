# Map Model Pack (`MAP/MAPDATA/*.pack.lz`) Specification

Field/town/dungeon maps are stored as one LZ11-compressed "map pack" per map
code (`MAP/MAPDATA/<mapcode>.pack.lz`, 2222 files, plus `MAP/z01n2f7.pack.lz`).
A pack holds every 3D part of the map, the placement of those parts, the
collision mesh, a few scene parameters and the shared textures. This
document records only structure confirmed against the actual files;
unconfirmed points are marked as such. The webapp's `mappack.py` implements
this layout and the "Map 3D" page renders it.

## Generic chunk container

Every chunk in a pack uses the same container header (all little-endian):

| Offset | Type | Contents |
| --- | --- | --- |
| `+0x00` | char[16] | tag, NUL-padded (`MODEL`, `FldData`, `FILE`, `COLL`, `PARM`, `WNOD`) |
| `+0x10` | u32 | entry count |
| `+0x14` | u32 | data base: entry offsets are relative to *container start + this* |
| `+0x18` | u32 | size of the table area = data base − `0x20` |
| `+0x20` | `{u32 offset, u32 size}[count]` | entry table |

An entry with size 0 is empty. For the top-level container the last entry
ends exactly at the end of the (decompressed) file.

## Top level (`MODEL`, 6 entries)

| # | Tag | Contents |
| --- | --- | --- |
| 0 | `WNOD` | placement nodes (one `GNOD` record per entry) |
| 1 | `MODEL` | nested container: one `FldData` per part |
| 2 | `FILE` | part name tables (`NRML` / `CMMN` / `LODM`) |
| 3 | `COLL` | collision (container of sections, see below) |
| 4 | `PARM` | scene parameters (`BACK` / `CAMR` / `FOG `) |
| 5 | `CGFX` | a CGFX file holding only a `Textures` dict, shared by every part |

Entry 3 is empty (size 0) for packs with no collision (e.g. single animated
objects such as `a_*.pack.lz`).

## `FldData` (one part)

A container with 3 entries:

| # | Contents |
| --- | --- |
| 0 | CGFX with a `Models` dict holding one model, named after the part |
| 1 | CGFX with `Models` + `SkeletalAnims` (may be a tiny placeholder) |
| 2 | CGFX with `MaterialAnims` (e.g. scrolling water), or empty |

### Texture references

The part CGFX normally has no `Textures` dict of its own (the one exception
is `MAP/z01n2f7.pack.lz`, whose part carries its single texture itself).
Each material's texture
mapper points at an inline `GfxTextureReference` object (`TXOB` with type
word `0x20000004`): after the 0x18-byte `GfxObject` header, `+0x18` is a
self-relative pointer to the `Path` string, which is the name of a texture
in the pack's shared `CGFX` (top-level entry 5) or, for the exception above,
in the part's own dict. Across all 2223 packs (78970 shapes) every texture
reference resolves inside its own pack.

### Vertex format and material combiner

Part shapes carry `position`, `color` and `uv0` (float32), no normals; the
lighting is baked into the vertex color (RGBA, 0..1). Every map material
sampled (648 materials in two large maps) has TexEnv stage 0 =
`Modulate(PrimaryColor, Texture0)` with the remaining stages
`Replace(Previous)`, i.e. *texel × vertex color*. Alpha test and face
culling are per material as for any CGFX model.

## `WNOD` / `GNOD` (placement)

`WNOD` is a container; each entry is one `GNOD` record. The word at `+0x08`
is a version that sets the length of the name field:

| Version (`+0x08`) | Name length | Record size | Where |
| --- | --- | --- | --- |
| `0x00010500` | 32 | 0xB0 | all 71213 nodes of `MAP/MAPDATA/*.pack.lz` |
| `0x00010400` | 16 | 0xA0 | only `MAP/z01n2f7.pack.lz` (2 nodes) |

Layout for version `0x00010500` (for `0x00010400` every field after the
name is 0x10 earlier):

| Offset | Type | Contents |
| --- | --- | --- |
| `+0x00` | char[4] | `GNOD` |
| `+0x04` | u32 | node type: `0` = root, `1` = part instance |
| `+0x08` | u32 | version (see above) |
| `+0x0C` | i32 | part index (= `FldData` index in the nested `MODEL`), `-1` for the root |
| `+0x10` | char[32] | name (equals the part's model name and its `NRML` name) |
| `+0x30` | vec4 | translation (w = 1) |
| `+0x40` | vec4 | rotation in radians (x, y, z; only y rotations observed) |
| `+0x50` | vec4 | scale |
| `+0x60` | vec4 | bounding box min, part-local |
| `+0x70` | vec4 | bounding box max, part-local |
| `+0x80` | u32 | object number: the uid of the thing in `LEVELDATA/dq7_furniture_data.dat` (see [furniture](../leveldata/furniture.md)); `DQMapManager::setupDoor` finds a door by it, `MapManager::getRemoteObject` returns the node for it; `FldModel2::isCommandCacheObject` treats a NoChange part (see `NRML`) as static only when this is 0 |
| `+0x84` | u32 | placement class × 100 + n: `DQMapManager::setupPlacement` switches on `/100` (37 well, 17 / 28 / 31 / 54 items and furniture, 50 door, 51 steps; other classes are not handled there: 28 barrels / 31 pots are hidden once their break flag is set, 54 chests are shown open once their furniture flag is set — through the node, with no null check, so such a thing needs its node); the same number is the kind of the thing's kind-4 walls and keys `dq7_furniture_param.dat`; map trees use 48xx, the same number as their kind-4 collision walls (`COLL`) |
| `+0x88` | 0x28 bytes | mostly not decoded. Trees: `+0x90` u32 1, `+0x94` f32 (5.0 `wlwd08`/`08b`, 3.0 `wlwd03b`, 0 `wlwd02b`/`08c`), `+0x98` f32 (10 / 8 / 5), `+0x9c` f32 1.0, `+0xa0` f32 80 or 120 (probably the sway); `+0xa4` bit 0 and `+0xa8` f32 are read by `FldModel2::setupModelOne` |

Part geometry is in part-local coordinates: for unskinned parts the node's
bounding box is exactly the part's vertex extent. The world placement is
`translation · rotation · scale · vertex`. The Euler composition order is
unconfirmed because only y rotations occur. Nodes are flat (all directly
under the root); no parent field has been found.

The root node's bounding box spans the whole map including backdrop parts.

## `FILE` (part name tables)

A container of 3 sections, each starting with a 4-character tag and a u32
record count at `+0x08`:

- `NRML`: 0x30-byte records from `+0x10`, name at `+0x00`. `NRML[i]` is
  `FldData` *i*. GNOD nodes reference only these parts (part index < NRML
  count). `+0x20` u32 is the part's draw flags (`FldModelFile`):
  `isDistanceErace` = `& 0x08`, `isCommandCache` = `& 0x10`,
  `isNoChange` = `(& 0x6e) == 0`. `FldModel2::build` draws a NoChange part
  whose node has `+0x80` == 0 from a command list built once
  (`FldModel2::isCommandCacheObject`), so bone billboards (tree leaf cards)
  in such a part keep their first direction. DQ7's trees are `0x28`, its sky
  and sea parts `0x02`, its terrain and backdrop parts `0`.
- `CMMN`: the animated copies a door, pot, barrel or chest is swapped for
  while it moves. After the 0x10 head, one 0x200-byte record per part:
  `+0x00` the part name (0x10, the NRML name), `+0x10` u32 BG common number
  (the node's GNOD `+0x84`; 0 = looked up by the node name), `+0x14` count,
  `+0x18` u32 (the uid of one of the map's nodes of that part), then
  count x 0x30-byte instances from `+0x20`: name (0x10, `a_<part>_<n>`),
  `+0x10` u32 its `MODEL` index (the instance models follow the NRML ones),
  `+0x18` the BG common number, `+0x1c` n - 1. The `+0x08` count in the
  section head is the number of part records. `FldModel2::startPlaceNumberAnimation`
  finds the record by the node's `+0x84` (`FldModelFile::getResourceIndex`) or
  name (`getResourceIndexByBaseModelName`) and draws a free instance with its
  animation; a part with no record never moves. Example `m01nm1f1`: `hiki01`
  1700 x 4, `door01` 5000 x 7, `tubo01` 3100 x 3, `taru01` 2800 x 2.
- `LODM`: present, empty in the files checked.

## `COLL` (collision)

A container of sections. Present in 1795 of the 2223 packs. Every `COLL`
has `PLGN`, `GRDS` and `NULL`; most also have `TINF`, `ROOT` and `CELL`;
`AREA` and `PATD` occur in one pack each. Only `PLGN` is decoded:

| Offset | Type | Contents |
| --- | --- | --- |
| `+0x00` | char[4] | `PLGN` |
| `+0x04` | u32 | `0x40` |
| `+0x10` | u32 | polygon count *n* |
| `+0x20` | record[*n*] | 0x80 bytes each |

Polygon record:

| Offset | Type | Contents |
| --- | --- | --- |
| `+0x00` | u32 | `1` = quad, `0` = triangle (4th vertex zero-filled) |
| `+0x04` | u32[3] | attributes: `+0x04` u16 kind (0 wall, 1/2 floor, 3 event floor, 4 numbered wall: map objects, number at `+0x06`), `+0x0a` u16 exit id, `+0x0c` u16 flags: `1` = exit (`DQMapManager::setupExitInfo` takes exactly 1), `0x10` = counter (`PlayerManager::selectSpeekChara` casts a ray from the player to the NPC and lets it pass a polygon whose `+0x0c` is exactly 0x10, with `+0x0e & 0x2000` clear, if the crossing is within 1.6 of the player; e.g. `c04pf2`'s inn counter: kind 0, `+0x0a` 1, `+0x0c` 0x10). Numbered walls (kind 4): `+0x06` the kind (the node's `+0x84`), `+0x08` the uid (the node's `+0x80`, 0 for things that cannot be searched), `+0x0e` 0x100; the search (`TaskSearch::onStart` through `TouchColl::getSearchMapObjectBgCommon` / `getSearchMapObjectPlaceID`, which read `+0x26` / `+0x28` of the runtime copy = the record shifted by 0x20) and the doors (`PlayerManager::checkTouchDoor`) take the touched wall's two numbers. Map trees have a ring of 4-8 of them round the trunk (the same shape for every tree of a kind, in the node's rotation and scale; height part-local −1 to 1.5), numbered as the tree node's `+0x84`, `+0x0e` = 0x100. The ray may pass number 800 (church lectern) and some 7xx / 15xx. Other words not decoded |
| `+0x10` | vec4[4] | vertices in perimeter order (w = 0) |
| `+0x50` | vec4 | face normal |
| `+0x60` | vec4 | bounding box min (w = 1) |
| `+0x70` | vec4 | bounding box max (w = 1) |

The bounding box equals the min/max of the 3 or 4 vertices for every record
checked (9970 records in 60 randomly chosen packs). Collision is in world
coordinates (no node transform).

## `PARM` (scene parameters)

A container of 3 sections, each a 16-byte tag followed by data:

| Tag | Data |
| --- | --- |
| `BACK` | vec4 RGBA clear color (0..1) |
| `CAMR` | 4 floats (meaning not decoded) |
| `FOG ` | not decoded (all zero in the files checked) |

## Viewer: parts mode

The "Map 3D" page has a **Maps / Parts** switch above the file list. "Parts"
lists every part name placed by a WNOD node in any RomFS pack (FILE/NRML name
of the node's part), with its total placement count; tapping one shows that
part alone (`/api/map?file=<pack>&part=<name>`: a single node at the origin
with no rotation, keeping the scale of the part's first placement in that
pack). The info pane lists every pack placing it; a pack name shows that pack's
copy (the same name is normally the same model, but nothing guarantees it),
"map" opens the whole map. The index (`/api/map_parts`) needs the GNOD and
NRML tables of all ~2200 packs, which takes minutes on a slow machine, so it
is built once in a background thread and saved to
`<rom>/viewer_cache/map_parts_index.json` (`/api/map_parts?rebuild=1` remakes
it). Animated common parts (CMMN, e.g. doors) are not placed by WNOD and are
not listed.

## Unresolved points

- Most of the `GNOD` `+0x88` parameters; what reads CMMN `+0x18`.
- `COLL` sections other than `PLGN`, and the `PLGN` attribute words.
- `PARM` `CAMR` and `FOG ` fields.
- Skinned parts (bone-animated objects) whose bind-pose vertices exceed the
  node's bounding box.
