# SokuMoba 与幻想棋宴

| 想玩什么 | 下载 |
| --- | --- |
| 自己操作角色，和队友一起打团推塔 | [SokuMoba 本体 · Windows](https://github.com/HawkingChen/SokuMoba-Public/releases/latest) |
| 招募角色、搭配羁绊，观看队伍自动对战 | [幻想棋宴 · SokuLauncher 插件](https://github.com/HawkingChen/SokuMoba-Public/releases/tag/fantasychess-v0.1.57-cn) |

## 幻想棋宴 · 国内服插件

在《东方非想天则》里组一支自己的队伍。你负责招募和布阵，棋子在游戏本体里自动战斗，攒够能量就会释放各自的符卡。每轮对战失利会扣除棋手生命，最后留在场上的棋手获胜。

- **招募与升星**　双击商店里的棋子，或直接把它拖到棋盘或候场席。集齐三枚同星级的相同棋子就能升星。金币也可以用来刷新商店、研修增加上阵人数，或留到下回合赚利息。
- **布阵与羁绊**　把能扛伤害的棋子放到前排，让射手在后方输出。上阵有共同羁绊的角色可以解锁额外效果。开战前记得看天气预报，有些角色会在特定天气下变强。
- **每局都有变化**　20 名角色各有普通版和五费版，合计 40 枚棋子。每局先随机开放 5 种五费棋子，首位棋手升到 9 级后再开放 3 种。野怪回合还有机会挑战大鲇鱼。
- **单人或联机**　可以独自挑战 CPU，也可以自动匹配或输入房间码和朋友一起玩。每桌最多 8 名棋手，空位由 CPU 补齐。联机请使用相同版本的国内服插件。

### 下载与安装

[Gitee 发行页](https://gitee.com/whzstsl/soku-moba-public/releases/tag/fantasychess-v0.1.57-cn) · [GitHub 下载](https://github.com/HawkingChen/SokuMoba-Public/releases/tag/fantasychess-v0.1.57-cn)

准备好《东方非想天则》1.10a 和 SokuLauncher，下载 **`FantasyChess-0.1.57-cn.zip`**，任选一种方式安装。

- **通过 SokuLauncher 安装**　打开「插件」→「安装」，直接选择下载的 ZIP 文件，无需解压。
- **手动解压**　退出游戏，将 ZIP 内的 `modules` 文件夹解压到 `th123.exe` 所在目录。解压后应能找到 `modules/FantasyChess/FantasyChess.dll`。

在 SokuLauncher 中启用 FantasyChess，启动游戏后进入「幻想棋宴」。国内服地址已内置，无需另装 SokuMoba 本体。

---

## SokuMoba · 5 对 5 格斗本体

SokuMoba 是《东方非想天则》的 5 对 5 格斗 Mod。你可以带着自己的角色和卡组上场，用熟悉的招式打赢对手，再和队友一起推塔。

- **经典模式**：上路、中路、下路和野区同时开战。打赢一路后，可以留下拆塔，也可以赶去支援队友。
- **大乱斗模式**：双方十名角色在同一张地图交战。你也可以用自带的地图编辑器制作地图，直接试玩。

### 下载与开始

准备好《东方非想天则》1.10a 和《东方绯想天》联动数据，从 [Releases 下载 Windows 64 位分发包](https://github.com/HawkingChen/SokuMoba-Public/releases/latest)。完整解压 ZIP，双击 `SokuMoba.exe` 开始游戏。

想做地图就打开 `MapEditor.exe`。自带地图和自制地图都放在 `Maps` 文件夹，更多操作见包内《使用说明Readme.txt》。

## 第三方项目与致谢

感谢以下项目的作者和贡献者：

- [SokuModLoader](https://github.com/soku-launcher-modpacks/SokuModLoader/releases/tag/v0.4.2.2)（PinkySmile）负责在游戏启动时加载 Mod。
- [4PSoku](https://github.com/baclo-san/4PSoku/releases/tag/4p-rollback-test-8) 提供四人对战支持，经典模式的下路 2 对 2 使用了这个模块。
- [SokuLib](https://github.com/SokuDev/SokuLib) 整理了《东方非想天则》的引擎数据结构，SokuMoba 开发多人战场时参考了其中的角色和战斗管理器定义。
- [Touhou Toolkit（thtk）](https://github.com/thpatch/thtk) 提供了读取东方游戏资源包的实现。SokuMoba 读取本机游戏数据的部分代码改编自该项目。
