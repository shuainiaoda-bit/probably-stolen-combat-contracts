# 深空当铺：战斗委托 / Combat Contracts

作者是大帅鸟。战斗委托 0.4.25 适用于游戏 1.0.2.2（Build 27617545）。

《深空当铺：可能是偷的 / Probably Stolen》原生C#模组，包含七方悬赏、回合制战斗、装备、成长与店内自卫。

- [GitHub 版本下载](https://github.com/shuainiaoda-bit/probably-stolen-combat-contracts/releases)
- [Steam创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3834364038)
- QQ讨论群：1129395905。欢迎在小黑盒关注「是大帅鸟」。

## 0.4.25

战斗进度由游戏自动保存，模组无需申请文件读写权限。连续自动保存会更新最近的自动档。**想保留战前回退点，请在出发前手动保存。**

更新前请备份存档。若仍看到文件权限提示，请核对模组版本，并检查 Mods 目录里是否还有旧副本。

游戏 1.0.1.5、1.0.0.14 至 1.0.0.16 和 0.46D 请使用 [0.4.24](https://github.com/shuainiaoda-bit/probably-stolen-combat-contracts/releases/tag/v0.4.24)。旧版仍会请求文件权限。

## 0.4.23

- 旧档启用模组后，打开王哥的「恩赐」，在顶部「推荐」即可找到「战斗委托」。「服务」里也可以解锁，前置是「市场委托」。
- 补齐旧档缺失的战斗委托入口。已解锁的存档保留购买进度。
- 修复新增委托后战斗委托无法初始化的问题。

## 0.4.22

革命军声望达到 20 后，军需商「钢印」会来当铺。每达到一个新档位，钢印会在下一营业日来访。买下的图纸放进本体 3D 打印机即可重复使用。

| 革命军声望 | 图纸 | 单价（信用点） | 打印材料 | 打印模组 |
| --- | --- | ---: | --- | --- |
| 20 | 塑料弹 | 200 | 3D 打印耗材 | 基础打印机即可 |
| 50 | 非致命弹 | 300 | 废金属 | 金属打印模组 |
| 70 | 普通弹 | 450 | 金属锭 | 金属打印模组 |
| 120 | 穿甲弹 | 700 | 极高纯度金属锭 | 金属打印模组＋CNC 模组 |

- 塑料弹有 .22 SR、10 毫米、.45 AFP、12 号四种口径。每份在战斗中可攻击 5 次，命中和打空都会消耗一次。
- 每张图纸标明单批用料和产量。产物槽需要容纳整批弹药。如果打印进行中产物槽被占满，腾出空间后会在下一次机器运行时交付。
- 打印机也能制作部分枪械扩展的新弹药。对应扩展已启用时，钢印才会出售这些图纸。

## 0.4.21

- 杰克逊博士轮换出售小型、中型模块背包，以及注射器、医疗和通用三款挂袋。打开背包，把挂袋拖进侧槽即可使用。
- 从「模块背包与挂袋」0.1.0 换到本版，可沿用存档里的背包、挂袋和袋中物品。安装新版后，在游戏模组管理中停用原独立版即可。同开时由独立版登记和售卖这五件物品。

## 0.4.20

- 提供委托栏联用接口。支持该接口的 Pen 可以在自己的委托栏显示战斗委托，接取、详情和领奖走现有战斗委托流程。

## 0.4.19

- 补上 MBS 神经毒气的像素贴图。黑市声望达到 100 后，可完成一次性委托「封存失窃货物」获得一罐。
- 战斗中使用 MBS 消耗一罐和一次主行动。当前敌人接下来两个回合各损失 4 点生命，直接攻击伤害降低 20%。

## 0.4.18

- 已接战斗委托固定在夜间地图第一页。当晚不能出发时，委托卡仍会显示为不可前往。
- 在「设置 → 战斗委托」中，枪械战斗属性可选「始终显示」或「按住 Ctrl 显示」。默认始终显示，设置同时适用于原版物品提示和战斗里的枪械提示。
- 修复战斗随身列表横向错位导致道具卡片被裁切的问题。列表可纵向滚动，战利品列表也使用固定宽度的可视区域。

## 0.4.17 兼容更新

同一份安装包支持默认公开版 Build26525552 和 open_beta Build26772488（1.0.0.16）。已完成两个分支的后台静音实机回归。请在游戏原生 Mod 菜单确认本机授权，并在更新前备份存档。

English: The same package supports public Build26525552 and open_beta Build26772488 (1.0.0.16). Silent native runtime checks passed on both branches. Confirm permissions through the native Mod menu and back up saves before updating.

## 0.4.16更新

新增9件战斗改装配件，总数达到15件。解锁战斗委托并达到80改造体声望后，义体维修师铆钉会来当铺。120、170声望开放更多货品。原来的6件仍可在改造体委托交付时三选一。

## 下载和安装

1. 退出游戏并备份存档。打开要安装的版本对应的 **CombatContracts-0.4.25.zip** 文件。
2. 解压，将 **CombatContracts** 文件夹放入游戏的 **Mods** 文件夹。更新时替换旧的同名文件夹，保留其他模组。
3. 核对 **Mods/CombatContracts/manifest.xml** 与 **Mods/CombatContracts/CombatContracts.dll** 均存在，文件夹不要重复套一层。
4. 启动游戏，在原生模组菜单启用本模组，完整退出并重启。
5. 打开王哥的「恩赐」，先解锁「市场委托」，再从「推荐」或「服务」解锁「战斗委托」。已有存档可继续使用。

同一个模组只保留一种安装来源。从手动版切换工坊版时，先移出本地 **Mods/CombatContracts** 副本，以免旧文件优先加载。

**SHA256SUMS.txt** 提供安装包校验值。GitHub自动生成的Source code压缩包只包含仓库文档；安装请下载上述zip附件。

本版支持游戏 1.0.2.2 的全部 11 种官方语言。

停用前先返店结束战斗、处理待领物资及正在打印的批次，取出打印芯片，保存退出并备份。新增物品和模组进度随存档保留，重新启用可恢复。

## English

Combat Contracts 0.4.25 by 是大帅鸟 for Probably Stolen 1.0.2.2. Combat now uses the game's autosave and requires no Files permission. Each autosave replaces the previous one. **Save manually before departure to keep a pre-battle restore point.** For game versions 1.0.1.5, 1.0.0.14 through 1.0.0.16 and 0.46D, use [0.4.24](https://github.com/shuainiaoda-bit/probably-stolen-combat-contracts/releases/tag/v0.4.24), which requires Files permission.

Revolutionary quartermaster Steelstamp visits the shop starting at 20 Revolutionary reputation. He sells reusable 3D-printer blueprints for plastic, less-lethal, standard, and armor-piercing ammunition at 20/50/70/120 reputation and 200/300/450/700 credits per blueprint. Four plastic calibers are available. Each unit provides five attacks with a matching weapon. Optional expansion blueprints appear when their ammo definitions are available.

Dr. Jackson stocks two modular backpacks and three pouches. Saves from Modular Backpacks & Pouches 0.1.0 retain the same item IDs and container layout. Compatible versions of Pen's commission UI can display Combat Contracts in the same panel through the board API.

The MBS canister has a new inventory sprite. At 100 Black Market reputation, complete the one-time contract Seal the Stolen Cargo to earn one canister. In battle it costs one main action and causes the current enemy to lose 4 HP per turn and deal 20% less direct attack damage for two turns.

Accepted contracts appear on the first page of the night map. Combat inventory cards remain aligned in the scroll area. Under Settings → Combat Contracts, choose Always show or Show while holding Ctrl for firearm combat stats.

Nine new combat augments bring the total to 15. After unlocking Combat Contracts, reach 80 Augmented reputation to get a visit from Rivet. More stock unlocks at 120 and 170. The six classic augments remain available through Augmented contracts.

1. Exit the game and back up your saves. Open **CombatContracts-0.4.25.zip**. [GitHub releases](https://github.com/shuainiaoda-bit/probably-stolen-combat-contracts/releases)
2. Extract **CombatContracts** into the game's **Mods** folder. Replace the old folder when updating and keep other mods.
3. Check that **Mods/CombatContracts/manifest.xml** and **Mods/CombatContracts/CombatContracts.dll** exist without an extra nested folder.
4. Enable the mod through the native Mod menu, then fully exit and restart.
5. Open Wang's Network and unlock Marketplace Requests. Then select Combat Contracts under Recommended or Services. Existing saves are supported.

Use one installation source for this mod. Remove the local **Mods/CombatContracts** copy when switching to Workshop, so an older manual copy cannot take priority.

**SHA256SUMS.txt** contains the installer checksum. GitHub's automatic Source code archives contain repository documentation; use the zip asset above to install.

Tested on game version 1.0.2.2, Steam Build 27617545.

Before disabling, return to the shop, finish combat, collect supplies, finish active print batches, remove the printing chip, save, exit, and back up. Mod items and progress remain in the save and can be restored by re-enabling.
