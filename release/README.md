# OpenYAMM 3.11: gamepad build + save editor + Chinese encyclopedia

[中文说明在下面 / 中文 below](#中文说明)

The game itself is [pjasicek/openyamm](https://github.com/pjasicek/openyamm); get it from the author's repository first. Official 3.11 already ships gamepad support (the author merged our PR #87). This page holds three extras made by the Chinese-speaking community.

## 1. Gamepad build (Windows, based on official 3.11)
On every screen the D-pad now jumps straight to things, no stick-steering needed: items on the paperdoll and in the pack, bags and pouches, shop shelves, chests, skills, spells, Town Portal / Lloyd's Beacon, house residents, MM9 talk choices and all buttons. With an item in hand the D-pad jumps cell by cell.
- **LT** on a pack item: equip / drink / read it (the old item goes back to the pack). **LT** on a worn item: take it off into the pack.
- A click, X right-click (item info), B back, RB next character, left stick scrolls lists.
- Bank: left stick ±100 gold, X = all, A = confirm.
- The potion (D-pad down) and scroll (D-pad left) popups: right stick moves the pointer, A uses, B closes.
- Typed answers (a few riddles) still need a keyboard, or Steam's on-screen keyboard.

Install: download `OpenYAMM-3.11-gamepad-dpad-windows.zip`, unzip it, and copy only `OpenYAMM\app\3.11\openyamm.exe` over `app\3.11\openyamm.exe` in your game folder. **Back up your original openyamm.exe first.** These changes go to the author as a pull request; once they are in an official release, use the official build. Buttons are assigned on the game's Keyboard settings tab.

## 2. Save editor
`OpenYAMM-save-editor-3.11-zh.html`: open it in a browser (Chinese interface, runs offline, nothing is uploaded). Works with saves from 3.0 to 3.11, including the Lizardfolk race and a stats overview table. **Back up your saves before editing.** Do not add MM9 or Xeen artifacts and items to a save that has not visited those worlds: the save may then fail to load. The "artifacts to the whole party" tool only adds MM6-8 artifacts.

## 3. Chinese encyclopedia (1.0)
`OpenYAMM-encyclopedia-zh-1_0.zip` (about 100 MB): unzip and open the html in a browser. A Chinese guide with interactive maps for Might and Magic 4-9 on OpenYAMM (it has a language toggle).

---

<a id="中文说明"></a>

# OpenYAMM 3.11：手柄增强版 + 存档修改器 + 中文百科全书

游戏本体是 [pjasicek/openyamm](https://github.com/pjasicek/openyamm)，请先到原作者仓库获取游戏。官方 3.11 已经自带手柄支持（作者合并了我们的 PR #87）。

## 1. 手柄增强版（Windows，基于官方 3.11）
所有界面里十字键都能直接跳到要点的东西，不用再推摇杆移光标：身上的装备、背包物品、多背包和口袋、商店货架、宝箱、技能、法术书、城镇传送和时空道标、房子里的住户、九代对话选项，以及所有按钮。手上拿着物品时，十字键一格一格地跳。
- **LT** 对着背包里的物品：直接穿上 / 喝下 / 阅读（换下的装备自动回背包）。**LT** 对着身上的装备：脱下放回背包。
- A 点击，X 右键（看物品说明），B 返回，RB 换下一个角色，左摇杆滚动列表。
- 银行存取钱：左摇杆每次 ±100 金币，X 全部，A 确认。
- 药水（十字键下）、卷轴（十字键左）弹窗：右摇杆移动光标，A 使用，B 关闭。
- 需要打字回答的谜题仍要用键盘，或者用 Steam 的屏幕键盘。

安装：下载 `OpenYAMM-3.11-gamepad-dpad-windows.zip`，解压后只需要里面的 `OpenYAMM\app\3.11\openyamm.exe`，覆盖到游戏目录的 `app\3.11\openyamm.exe`。**覆盖前请先备份原来的 openyamm.exe。** 这些改动会提交给作者，官方更新后用官方版即可。手柄按键在游戏的 Keyboard（按键）设置页里查看和修改。

## 2. 存档修改器
`OpenYAMM-save-editor-3.11-zh.html`：用浏览器打开即可，适配 3.0–3.11 的存档（含蜥蜴人种族、属性总览）。**修改前请务必备份存档。** 注意：九代、Xeen 的神器和物品，存档里没去过对应世界就不要加，加了读档可能读不出来；“神器分给全队”只会加六七八代的神器。

## 3. 魔法门 OpenYAMM 百科全书（1.0）
`OpenYAMM-encyclopedia-zh-1_0.zip`：解压后用浏览器打开里面的 html（体积较大，加载需要几秒）。
