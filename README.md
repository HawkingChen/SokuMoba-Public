# SokuMoba

SokuMoba 是《东方非想天则》的 5 对 5 格斗 Mod。你可以带着自己的角色和卡组上场，用熟悉的招式打赢对手，再和队友一起推塔。

- **经典模式**：上路、中路、下路和野区同时开战。打赢一路后，可以留下拆塔，也可以赶去支援队友。
- **大乱斗模式**：双方十名角色在同一张地图交战。你也可以用自带的地图编辑器制作地图，直接试玩。

## 下载与开始

准备好《东方非想天则》1.10a 和《东方绯想天》联动数据，从 [Releases 下载 Windows 64 位分发包](https://github.com/HawkingChen/SokuMoba-Public/releases/latest)。完整解压 ZIP，双击 `SokuMoba.exe` 开始游戏。

想做地图就打开 `MapEditor.exe`。自带地图和自制地图都放在 `Maps` 文件夹，更多操作见包内《使用说明Readme.txt》。

## 第三方项目与致谢

感谢以下项目的作者和贡献者：

- [SokuModLoader](https://github.com/soku-launcher-modpacks/SokuModLoader/releases/tag/v0.4.2.2)（PinkySmile）负责在游戏启动时加载 Mod。
- [4PSoku](https://github.com/baclo-san/4PSoku/releases/tag/4p-rollback-test-8) 提供四人对战支持，经典模式的下路 2 对 2 使用了这个模块。
- [SokuLib](https://github.com/SokuDev/SokuLib) 整理了《东方非想天则》的引擎数据结构，SokuMoba 开发多人战场时参考了其中的角色和战斗管理器定义。
- [Touhou Toolkit（thtk）](https://github.com/thpatch/thtk) 提供了读取东方游戏资源包的实现。SokuMoba 读取本机游戏数据的部分代码改编自该项目。
