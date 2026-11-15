# 家具: 調べられる物と扉（`dq7_furniture_data` / `_list` / `_param`）

[English](furniture.md)

壺・樽・引き出し・タンス・宝箱・本棚・扉は、ゲーム全体で1つの表をuidで引く。
マップは置いた物をノードと当たり判定の壁でその行に結び付ける（[マップのパック](../models/map_pack.ja.md):
GNOD `+0x80`・`+0x84`、`PLGN`の種類4の`+0x06`・`+0x08`）。

3つとも`ExcelBinaryData`の表: 0x14バイトのヘッダ（`+0x04`件数、`+0x08`レコードの大きさ）の後、`+0x14`からレコード。

## `dq7_furniture_data.dat`（0x14バイト、本編6105件）

| オフセット | 型 | 内容 |
| --- | --- | --- |
| `+0x00` | u32 | メッセージ番号（文を出すだけの物） |
| `+0x04` | u16 | uid（＝GNOD `+0x80`、種類4の壁の`+0x08`）。`LevelDataUtility::getUidToFurnitureRecord`が表を先頭から探す。本編のuidは1001〜25163 |
| `+0x06` | u16 | 見つかる道具 |
| `+0x08` | u16 | 見つかるゴールド |
| `+0x0a` | u16 | エンカウント（中の魔物）。0でなく家具フラグが立っていなければ読む |
| `+0x0c` | u16 | エリアの中の通し番号（エリアのフロアをまたいで1, 2, …） |
| `+0x0e` | u16 | 家具フラグ: `StageInfo +0x78`のビット（`isFurnFlag`・`setFurnFlag`）。道具・ゴールドを取ると立つ。本編は1〜895、すれちがいのダンジョンは`0x400`以降（`getUidToFurnitureFlagIndex`）。ビットは2303まで（`+0x198`から次の欄） |
| `+0x10` | u8 | `dq7_furniture_param.dat`の行（壺50、樽47、引き出し24） |
| `+0x11` | u8 | 壊れた印の番号: `StageInfo +0x198`のビット（`isFurnBreakFlag`）、フロアごとに1〜。`DQMapManager::setupPlacement`が壊れた樽・壺を隠す |
| `+0x12` | u16 | 印（ほぼ0） |

ヘッダの`+0x0c`はここだけ1（ほかの表では件数）。

## `dq7_furniture_list.dat`（4バイト、件数・並びは同じ）

`dq7_furniture_data`の各行のフロアID（`m01nm1f1`の物は402）。

## `dq7_furniture_param.dat`（0x1cバイト、80件）

物の種類ごと: `+0x00`〜`+0x10` メッセージ5つ（調べた・見つけた・何もない・魔物・戻す）、`+0x14` u16 音、
`+0x16` u16 種類（分類×100＋番号: 1700 引き出し、2800 樽、3100 壺、5400 宝箱…。
`LevelDataUtility::getCommonIdToFurnitureRecord`が、調べた壁の種類でこれを引く）、`+0x18` 印（ビット0: 壊れる物）。

## ゲームの使い方

- **調べる**（`TaskSearch::onStart`）: プレイヤーの前の種類4の壁から種類とuidを取り、uidでdataの行（道具`+0x06`・ゴールド`+0x08`・
  エンカウント`+0x0a`／フラグ`+0x0e`）、種類でparamの行を引く。`FlowSearchAction`は、そのuidのノードがあればプレイヤーをそちらへ向ける。
- **扉**（種類50xx）: `setupPlacement`→`setupDoor`がuidでノードを取り、種類4の壁の中心に合わせる
  （`CollisionSystem::getMapPlacementCenter`）。その壁に触れると開き（`PlayerManager::checkTouchDoor`・`FlowDoorOpen`）、
  エリアは開いた扉のuidを覚える（`AreaInfo::setOpenDoor`）。
- dataの行が無い物も番号付きの壁にはなる（uid 0: 椅子・机）。
