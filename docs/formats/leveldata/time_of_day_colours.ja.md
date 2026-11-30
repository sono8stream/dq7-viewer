# 時間帯とマップの色（`dq7_color_correct.dat`と関連表）

DQ7の時間帯は1バイト、`StageInfo`+0x2e5（ステージ情報と一緒にセーブされる）。
スクリプトは`0x2f CmdSetTimezone [時間帯, フレーム]`で変え、`0x4a cmdIsTimezone [時間帯]`で調べる。
`0x80 CmdMapChangeTimezone [時間帯, フレーム]`は値を残さずに別の時間帯の色だけを出す
（`../script/script_opcodes.ja.md`の「イベント用の命令」）。

## 5つの時間帯（実機での見え方）

0＝昼、1＝深夜、2＝夜、3＝夕方、4＝朝（下の町の行を持つ移植した町で、その場で即時に切り替えて確認）。
エンカウントは1・2で別の欄を使う。

## その場の変化を見せるには: `dq7_command_cache.dat`

`DQMapManager::setupTownMap`は、`dq7_command_cache.dat`（u16 フロア、0xffff。`LevelDataUtility::isCommandCacheDisableFloor`）
に載っているフロアだけコマンドキャッシュを切る。それ以外では、NRMLの行のフラグが全部0（`FldModelFile::isNoChange`、
`(flags & 0x6e) == 0`）か0x10の部品は入ったときに一度だけ作る命令列で描かれ（`TownPart::onExecutePart` →
`RenderSystemCtr::makeCommandCache`）、あとの色の変化が出ない。DQ7はスクリプトがその場で時間帯や色を変える81フロアを載せている。
フレーム>0の`CmdSetTimezone`はフェードが終わるまで待つ（`isEnd`: `DQMapManager`+0x6b31cが0に戻るまで）。

## 時間帯で変わるもの

変わるたびに`DQMapManager::setupMapColorCorrect(フレーム)`（ベース版VA 0x2918a4）が動く:

1. `LevelDataUtility::getMapIdToColorCorrectRecord(フロア)`が`dq7_color_correct.dat`のそのフロアの
   最初の行を探し（線形、無ければ−1）、時間帯を足す。行が無ければ0〜4行目（フロア0の既定）、
   ある大域値が0x5a〜0x81か0x140〜399のときは5〜9行目を使う。
2. 行の+4（0でなければ）で`dq7_fog_data.dat`の行を引く: フォグの色・near・far
   （`FogObjectCtr::setColor / setNear / setFar`）。
3. 行の+5で`dq7_rgb_code.dat`の行を引き、`MapManager::setRgbScale`に渡す
   （マップ全体の色の倍率。フレーム数をかけて変わる）。
4. 行の+2で`dq7_back_color.dat`の行を引く: RGB 4組を`CanvasSystem::SetUpperBackColor`へ
   （マップの後ろの背景色＝空）。

+0x2e5を読むほかの箇所: `TriggerEncount::onStart`は時間帯1・2のとき別のエンカウント欄を使う
（夜の魔物と推定）。`ChurchMenuMain::start`は2かどうかを見る。

## `dq7_color_correct.dat`（2509行×8byte、レコードは+0x14から）

| オフセット | 型 | 意味 |
| --- | --- | --- |
| +0 | u16 | フロア番号（0＝既定、0〜9行目） |
| +2 | u8 | `dq7_back_color`の行 |
| +3 | u8 | 時間帯0〜4（1フロアの5行がこの順に並ぶ） |
| +4 | u8 | `dq7_fog_data`の行。0＝フォグなし |
| +5 | u8 | `dq7_rgb_code`の行 |
| +6 | u16 | 0xffff |

ほとんどのフロアは2つの型のどちらか（時間帯0〜4の+2・+4・+5）:

| 時間帯 | 町（257フロア） | ワールドマップ（112フロア） |
| --- | --- | --- |
| 0 | 背景2 (18,154,255)、rgb 1 (1, 1, 1) | 背景9、フォグ1、rgb 1 |
| 1 | 背景3 (24,24,56)、rgb 2 | 背景10、フォグ2 (0, 0, 0.2、far 80)、rgb 1 |
| 2 | 背景4 (8,80,104)、rgb 3 | 背景19、フォグ28 (0, 0.18, 0.5、far 1750)、rgb 3 |
| 3 | 背景5 (160,128,144)、rgb 4 | 背景5、フォグ1、rgb 4 |
| 4 | 背景6 (152,192,208)、rgb 5 | 背景6、フォグ1、rgb 5 |

ダンジョン・屋内は5つとも同じ値のものが多い（42フロアは全部`1, 0, 1`）。

## `dq7_rgb_code.dat`（21行×16byte）

f32が3つと番号1byte。`setupMapColorCorrect`は(+4, +8, +0)の順に格納する。
1〜5行目: (1, 1, 1)、(0.95, 0.49, 0.6)、(0.95, 0.49, 0.6)、(0.75, 1.25, 0.65)、(1.5, 0.85, 0.85)。残りは1。
`ModelCtr::setRgbScale`は倍率×0.25（0〜1に収める）を材質の定数色5に入れ、最後のコンバイナ段を「前段×定数」・scale ×4にする。
倍率1.0で元の色のまま（最大×4）。格納した3つのどれが赤かは未確定だが、(+4, +8, +0)＝R, G, Bと読むと時間帯1・2は暗い青、
3は赤、4は青白い倍率で、実機の見え方（深夜・夜、夕方、朝）と合う。

## `dq7_back_color.dat`（30行×16byte）

RGBのbyte 3つ組が4つ、番号1byte。

## `dq7_fog_data.dat`（41行×24byte）

RGB f32、near f32（+0x0c）、far f32（+0x10）、フラグ1byte（+0x14、1）、番号1byte（+0x15）。
