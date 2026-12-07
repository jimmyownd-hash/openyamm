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
