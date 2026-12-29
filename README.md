# NFSHP2 PS2 AI Mod

**Rivals and police close to the PlayStation 2 version** in *Need for Speed: Hot Pursuit 2* (PC).

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `ps2ai.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (included) | PCs that need DXVK to run the game. Needs Vulkan 1.3 |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who already use ASI mods |

Already using another of my mods ([Weather](https://github.com/m002017jp/NFSHP2-Weather-Mod), [Car Slots](https://github.com/m002017jp/NFSHP2-CarSlots-Mod), [Track Slots](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod), [PS2 Physics](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod))? Take the package with the same name. If yours is Weather 0.9.4.0, Car Slots 1.0.0.0, or older, copy this package last, so that the newer mod host stays.

---

## English

The rivals and the police of the PC and the PlayStation 2 version behave differently. This mod changes how they race and chase, so that the PC game comes close to the experience of the PS2 version.

- **Different drivers:** rivals range from slow to fast, and the difficulty decides whom you meet.
- **Closer races:** rivals react to the gap, to the places, and to how fast you drive.
- **Rivals make mistakes:** some brake too early, some too late.
- **Police with a plan:** they follow you, pull out, come alongside, ram or overtake, and then block the road.
- **Quicker arrests:** do not stop next to a police car.
- Settings can be changed while you play.

The mod aims to come close to the PS2 version, not to copy it: the lines of the rivals, traffic, pursuit levels, road blocks, and the helicopter are still those of the PC game, so some things will play differently.

How the cars drive is not changed. For that there is a separate mod, [PS2 Physics](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod). Each works without the other. Nothing outside the `Mod` folder is changed.

### Requirements

- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY**. On any other version the mod stays off.
- Windows 10 / 11

You do not need the PS2 game.

> [!IMPORTANT]
> **Do not combine this mod with mods that change rivals or police**, for example mods that replace `racetune.ini` or `AIChaseDefs.ini` in the game's `AI` folder, such as *HOT PURSUIT 2 Gameplay+*. Some of their settings stop working and others still count, so you get neither mod's balance.
> Those mods overwrite files of the game. Put the original files back first (from your backup, or by installing the game again).

### Install

1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** if there is a `d3d8.dll` from another wrapper (dgVoodoo, DXVK), rename it to `d3d8.dll.bak`. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Standard or DXVK package of one of my mods). Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game and race. There is no new menu.

`readme.txt` in each zip has the full guide, including how to uninstall.

### Settings — `Mod\ps2ai\NFSHP2-ps2ai.ini`

Every setting is explained in English, Japanese, and Chinese. Save the file while the game is running, and the change takes effect within two seconds.

| Setting | Default | |
|---|---|---|
| `Enabled` | 1 | 0 = the mod is off |
| `Rivals` | 1 | 0 = the PC game's rivals |
| `RivalSpeed` | 1.0 | speed of all rivals, 0.5 to 1.5 |
| `RivalDriver` | -1 | -1 = the difficulty decides; 0 (slowest) to 9 (fastest) = all rivals are this driver |
| `RivalRubberBand` | 1.0 | how strongly rivals react to the gap, 0 = not at all, 2.0 = twice |
| `RivalPace` | 1 | 0 = rivals ignore how fast you drive |
| `RivalBrakeError` | 0.35 | braking mistakes, 0 = none, 1.0 = many |
| `RivalMaxSpeed` | 1.10 | the most a rival may exceed the usual speed for the road |
| `Police` | 1 | 0 = the PC game's police |
| `PoliceRam` | 1 | 0 = they only overtake and block |
| `PoliceRamAfter` | -1 | seconds of pursuit before they may ram you, -1 = automatic |
| `PoliceRoadSpeed` | 1 | 0 = no extra speed when catching up |
| `PoliceArrest` | 1 | 0 = the PC game's arrest |
| `SlipperySlowdown` | 1.0 | how much they slow down on a slippery road (with the Weather mod), 0 = not at all |

### Good to know

- Rivals too fast or too slow for you? Change `RivalSpeed` first.
- With my [Weather mod](https://github.com/m002017jp/NFSHP2-Weather-Mod), rivals and police take bends slower on a slippery road.
- Online races are not changed.

### Bug reports

The mod writes no log to your disk while you play. If the game crashes with an error window, a log is saved at that moment. For any other problem, set `Log=1` in `Mod\NFSHP2-host.ini`, play until it happens again, and set it back to 0 afterwards. Then open an [Issue](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod/issues), attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`), and say which track and which difficulty. The log can contain folder names of your PC, so look through it before you post it.

---

## 日本語

PC 版と PlayStation 2 版では、ライバルと警察の動きが違います。この MOD は競り合い方と追いかけ方を変えて、PC 版を **PS2 版に近い体験**にします。

- **個性のあるドライバー：** 遅い人から速い人までいて、誰に当たるかは難易度で決まります。
- **接戦になりやすい：** 差、順位、こちらのペースに合わせてライバルの速さが変わります。
- **ライバルもミスをする：** ブレーキが早すぎたり、遅すぎたりします。
- **手順を踏む警察：** 後ろにつき、横に出て、並び、体当たりするか追い抜き、最後に前をふさぎます。
- **早めの逮捕：** 警察車両のそばで止まらないでください。
- 設定はプレイ中に変更できます。

目指しているのは PS2 版に近い体験で、完全な再現ではありません。ライバルの走行ライン、一般車、追跡レベル、検問、ヘリコプターは PC 版のままなので、違いを感じる部分もあります。

車の走りは変えません。そちらは別の MOD、[PS2 Physics](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod) です。どちらも単独で動きます。`Mod` フォルダーの外のファイルは変更しません。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**、Windows 10 / 11。PS2 版のゲームは必要ありません。

**パッケージ：** 標準版（Standard）はほとんどの方向け、DXVK 版は Vulkan 1.3 が必要、ASI 版は Ultimate ASI Loader 用です。**1 つだけ**選び、混ぜないでください。私のほかの MOD を使っている場合は、同じ名前のパッケージを選んでください。Weather 0.9.4.0 以前、Car Slots 1.0.0.0 以前の場合は、このパッケージを最後にコピーしてください。

> [!IMPORTANT]
> **ライバルや警察を変える MODとは、一緒に使わないでください。** ゲームの `AI` フォルダーにある `racetune.ini` や `AIChaseDefs.ini` を置き換える MODのことで、たとえば *HOT PURSUIT 2 Gameplay+* です。効かなくなる設定と効いたままの設定が混ざり、どちらの MOD のバランスにもなりません。
> こうした MOD はゲームのファイルを上書きします。先に元のファイルへ戻してください（バックアップから戻すか、ゲームを入れ直します）。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピーします。新しいメニューはありません。そのままレースを始めてください。詳細は zip 内の `readme.txt` にあります。

**設定：** `Mod\ps2ai\NFSHP2-ps2ai.ini` に日本語の説明があり、保存して 2 秒以内に反映されます。速さは `RivalSpeed`、体当たりの有無は `PoliceRam` で変えられます（[一覧](#settings--modps2ainfshp2-ps2aiini)）。

**知っておいてほしいこと：**

- ライバルが速すぎる、遅すぎるときは、まず `RivalSpeed` を変えてください。
- 私の [Weather MOD](https://github.com/m002017jp/NFSHP2-Weather-Mod) と一緒に使うと、滑りやすい路面でライバルと警察がカーブを遅く走ります。
- オンライン対戦では何も変えません。

**不具合の報告：** プレイ中、ログはディスクに書き込みません。エラーのウィンドウが出て落ちたときは、その時点でログが保存されます。それ以外の場合は `Mod\NFSHP2-host.ini` を `Log=1` にし、もう一度起きるまで遊んでください（終わったら 0 に戻します）。`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を [Issue](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod/issues) に添付し、コースと難易度も書いてください。ログには PC のフォルダー名が含まれることがあるので、公開する前に中身を確認してください。

---

## 繁體中文

PC 版和 PlayStation 2 版的對手與警車，行為並不相同。這個 mod 調整他們競速和追捕的方式，讓 PC 版帶來**近似 PS2 版的對戰體驗**。

- **各有特色的車手：** 從慢到快都有，會遇到誰由難度決定。
- **更膠著的比賽：** 對手會看差距、名次和你的速度來調整快慢。
- **對手也會失誤：** 有人太早煞車，有人太晚。
- **有步驟的警車：** 跟在後面、拉到旁邊、並排、側撞或超車，最後擋在你前面。
- **更快的逮捕：** 別在警車旁邊停下來。
- 遊玩中就能改設定。

目標是接近 PS2 版的體驗，不是完全重現。對手的路線、一般車、追捕等級、路障和直升機仍是 PC 版的，所以有些地方玩起來會不一樣。

車子的行駛手感不變，那部分是另一個 mod：[PS2 Physics](https://github.com/m002017jp/NFSHP2-PS2-Physics-Mod)。兩個 mod 都能單獨使用。不修改 `Mod` 資料夾以外的檔案。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**、Windows 10 / 11。不需要 PS2 版遊戲。

**套件：** 標準版（Standard）適合大多數玩家，DXVK 版需要 Vulkan 1.3，ASI 版給 Ultimate ASI Loader 使用。**只選一種**，不要混用。已經在用我的其他 mod 的話，請選同名套件。如果是 Weather 0.9.4.0、Car Slots 1.0.0.0 或更舊的版本，請最後才複製本套件。

> [!IMPORTANT]
> **請不要和改變對手或警車的 mod一起使用**，也就是會替換遊戲 `AI` 資料夾裡 `racetune.ini` 或 `AIChaseDefs.ini` 的 mod，例如 *HOT PURSUIT 2 Gameplay+*。它們的設定有些會失效、有些仍然有效，結果兩邊的平衡都不對。
> 這類 mod 會覆蓋遊戲檔案，請先還原成原版檔案（用備份還原，或重新安裝遊戲）。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。沒有新的選單，直接開始比賽就行。詳細說明見 zip 內的 `readme.txt`。

**設定：** `Mod\ps2ai\NFSHP2-ps2ai.ini` 裡有中文說明，存檔兩秒內生效。快慢調 `RivalSpeed`，側撞用 `PoliceRam` 開關（[設定一覽](#settings--modps2ainfshp2-ps2aiini)）。

**使用前先知道：**

- 覺得對手太快或太慢，先調 `RivalSpeed`。
- 搭配我的 [Weather mod](https://github.com/m002017jp/NFSHP2-Weather-Mod) 時，對手與警車在濕滑路面過彎會放慢。
- 連線比賽不會改變。

**回報問題：** 遊玩時不會把 log 寫進硬碟。遊戲跳出錯誤視窗當掉時，當下會存一份 log。其他問題請把 `Mod\NFSHP2-host.ini` 的 `Log` 設成 1，玩到問題再次出現（之後請改回 0），再到 [Issue](https://github.com/m002017jp/NFSHP2-PS2-AI-Mod/issues) 附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`），並寫明賽道和難度。log 可能含有你電腦的資料夾名稱，公開之前請先看過內容。

---

Fan-made mod by Mori. Freeware; the source code is not published. See [LICENSE.txt](LICENSE.txt). Not affiliated with or endorsed by Electronic Arts or Sony Interactive Entertainment. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc. *PlayStation* and *PS2* are trademarks of Sony Interactive Entertainment Inc.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
