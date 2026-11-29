# Time of day and map colours (`dq7_color_correct.dat` and its tables)

DQ7 keeps one byte for the time of day, `StageInfo` +0x2e5 (saved with the stage info).
Scripts set it with `0x2f CmdSetTimezone [time, frames]`, test it with `0x4a cmdIsTimezone [time]`,
and `0x80 CmdMapChangeTimezone [time, frames]` shows another time's colours without keeping the value
(see `../script/script_opcodes.md`, "Event commands").

## What the time of day changes

`DQMapManager::setupMapColorCorrect(frames)` (base VA 0x2918a4) runs on every change:

1. `LevelDataUtility::getMapIdToColorCorrectRecord(floor)` finds the floor's first row in
   `dq7_color_correct.dat` (linear search, -1 if none) and adds the time of day to it.
   With no row it uses rows 0-4 (the floor-0 defaults), or rows 5-9 when a global value is in
   0x5a..0x81 or 0x140..399.
2. The row's +4 (when not 0) picks a `dq7_fog_data.dat` row: fog colour, near, far
   (`FogObjectCtr::setColor / setNear / setFar`).
3. The row's +5 picks a `dq7_rgb_code.dat` row, passed to `MapManager::setRgbScale`
   (a colour scale on the whole map, faded over the frames).
4. The row's +2 picks a `dq7_back_color.dat` row: four RGB triples for
   `CanvasSystem::SetUpperBackColor` (the clear colour behind the map, i.e. the sky).

Other readers of +0x2e5: `TriggerEncount::onStart` uses another encounter entry when the time is
1 or 2 (presumably night monsters); `ChurchMenuMain::start` checks for 2.

## `dq7_color_correct.dat` (2509 rows × 8 bytes, records at +0x14)

| offset | type | meaning |
| --- | --- | --- |
| +0 | u16 | floor id (0 = the defaults, rows 0-9) |
| +2 | u8 | `dq7_back_color` row |
| +3 | u8 | time of day 0-4 (the floor's five rows are consecutive, in this order) |
| +4 | u8 | `dq7_fog_data` row, 0 = no fog |
| +5 | u8 | `dq7_rgb_code` row |
| +6 | u16 | 0xffff |

Most floors use one of two patterns (+2 / +4 / +5 for time 0..4):

| time | towns (257 floors) | world map (112 floors) |
| --- | --- | --- |
| 0 | back 2 (18,154,255), rgb 1 (1, 1, 1) | back 9, fog 1, rgb 1 |
| 1 | back 3 (24,24,56), rgb 2 | back 10, fog 2 (0, 0, 0.2; far 80), rgb 1 |
| 2 | back 4 (8,80,104), rgb 3 | back 19, fog 28 (0, 0.18, 0.5; far 1750), rgb 3 |
| 3 | back 5 (160,128,144), rgb 4 | back 5, fog 1, rgb 4 |
| 4 | back 6 (152,192,208), rgb 5 | back 6, fog 1, rgb 5 |

Dungeons and interiors mostly have the same values for all five times (42 floors all `1, 0, 1`).

## `dq7_rgb_code.dat` (21 rows × 16 bytes)

Three f32 and an index byte. `setupMapColorCorrect` stores them as (+4, +8, +0).
Rows 1-5: (1, 1, 1), (0.95, 0.49, 0.6), (0.95, 0.49, 0.6), (0.75, 1.25, 0.65), (1.5, 0.85, 0.85); the rest are 1.
Which of the stored three is red is not confirmed (`setRgbScale` not read yet); read as
(+4, +8, +0) = R, G, B, time 1 / 2 are a dark blue scale, 3 a red one and 4 a blue-white one.

## `dq7_back_color.dat` (30 rows × 16 bytes)

Four RGB byte triples, then an index byte.

## `dq7_fog_data.dat` (41 rows × 24 bytes)

RGB f32, near f32 (+0x0c), far f32 (+0x10), a flag byte (+0x14, 1), an index byte (+0x15).
