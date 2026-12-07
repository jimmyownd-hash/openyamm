# OpenYAMM 3.11: gamepad fix build + save editor + Chinese encyclopedia

[中文说明在下面 / 中文 below](#中文说明)

The game itself is [pjasicek/openyamm](https://github.com/pjasicek/openyamm); get it from the author's repository first. Official 3.11 already ships gamepad support (the author merged our PR #87). This page holds three extras made by the Chinese-speaking community.

## 1. Gamepad fix build (Windows, based on official 3.11)
Fixes one gamepad problem in official 3.11: in the potion popup (D-pad down) and the scroll popup (D-pad left) the right stick could not move the pointer. With the fix, in those popups and in the quick item ring:
- the right stick moves the pointer, A clicks, X right-clicks, B closes
- the D-pad jumps between the entries, Close and the Upkeep switch

Install: download `OpenYAMM-3.11-gamepad-fix-windows.zip`, unzip it, and copy only `OpenYAMM\app\3.11\openyamm.exe` over `app\3.11\openyamm.exe` in your game folder. **Back up your original openyamm.exe first.** The fix has been sent to the author; once it is in an official release, use the official build. Buttons are assigned on the game's Keyboard settings tab.

## 2. Save editor
`OpenYAMM-save-editor-3.11-zh.html`: open it in a browser (Chinese interface, runs offline, nothing is uploaded). Works with saves from 3.0 to 3.11, including the Lizardfolk race and a stats overview table. **Back up your saves before editing.** Do not add MM9 or Xeen artifacts and items to a save that has not visited those worlds: the save may then fail to load. The "artifacts to the whole party" tool only adds MM6-8 artifacts.

## 3. Chinese encyclopedia (1.0)
`OpenYAMM-encyclopedia-zh-1_0.zip` (about 100 MB): unzip and open the html in a browser. A Chinese guide with interactive maps for Might and Magic 4-9 on OpenYAMM (it has a language toggle).

---

<a id="中文说明"></a>

# OpenYAMM 3.11：手柄修复版 + 存档修改器 + 中文百科全书

游戏本体是 [pjasicek/openyamm](https://github.com/pjasicek/openyamm)，请先到原作者仓库获取游戏。官方 3.11 已经自带手柄支持（作者合并了我们的 PR #87）。

## 1. 手柄修复版（Windows，基于官方 3.11）
修复官方 3.11 的一个手柄问题：十字键下（药水）、左（卷轴）打开的弹窗里右摇杆移不动光标。修复后在这两个弹窗和快捷物品轮盘里：
- 右摇杆移动光标，A 点击，X 右键，B 关闭
- 十字键在药水 / 卷轴之间跳格

安装：下载 `OpenYAMM-3.11-gamepad-fix-windows.zip`，解压后只需要里面的 `OpenYAMM\app\3.11\openyamm.exe`，覆盖到游戏目录的 `app\3.11\openyamm.exe`。**覆盖前请先备份原来的 openyamm.exe。** 修复已提交给作者，官方更新后用官方版即可。

手柄按键请在游戏的 Keyboard（按键）设置页里查看和修改。

## 2. 存档修改器
`OpenYAMM-save-editor-3.11-zh.html`：用浏览器打开即可，适配 3.0–3.11 的存档（含蜥蜴人种族、属性总览）。**修改前请务必备份存档。** 注意：九代、Xeen 的神器和物品，存档里没去过对应世界就不要加，加了读档可能读不出来；“神器分给全队”只会加六七八代的神器。

## 3. 魔法门 OpenYAMM 百科全书（1.0）
`OpenYAMM-encyclopedia-zh-1_0.zip`：解压后用浏览器打开里面的 html（体积较大，加载需要几秒）。
