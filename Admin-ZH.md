# Healthy Diet · 服主配置与指令

[文档首页](/XioYim/Healthy_Diet/wiki/Wiki) · [玩家指南](/XioYim/Healthy_Diet/wiki/Guide-ZH) · [English](/XioYim/Healthy_Diet/wiki/Admin-EN)

> 本页介绍 Healthy Diet 的服务器配置与管理入口；功能与文件布局请以实际安装的公开文件为准，可在 [Modrinth 项目页](https://modrinth.com/mod/healthy_diet) 的文件列表核对版本、加载器与兼容性。正式服升级前先备份配置和世界，并核对 Minecraft 版本、加载器及客户端兼容性。

## 先做哪几件事

1. 为服务器与玩家选择**同一条 Minecraft／加载器线路**的兼容文件；不要混用不同 Minecraft 版本或加载器的构建。公开文件与兼容性见 [Modrinth 项目页](https://modrinth.com/mod/healthy_diet)。
2. 用 `/headiet` 和 `/hdinfo` 检查当前营养组及示例食物；默认提供六组营养和部分内置物品配置，实际规则可被配置包或服务器覆盖。
3. OP4 持食物执行 `/hdui` 打开物品配置中心；用 `/hdui create` 管理营养组、品质等级及品级，用 `/hdui stage` 管理阶段和联动加成。基础玩法也可通过数据包配置。
4. 若要调整保质期与温度联动，在物品编辑器及 `server.json` 的 `gameplay` 区分别核对项目设置；可选模组只有在实际安装并启用时才参与对应功能。
5. 游戏内修改与手改文件的生效路径并不完全相同；手改后可用 `/hdreload` 重新加载 Healthy Diet 配置。涉及启动期注册或加载期兼容的项目须按其要求重启，不能把 `/hdreload` 当作万能重启替代。

## 常用指令和权限

| 指令 | 权限 | 用途 |
| --- | --- | --- |
| `/hdhelp` | 所有人 | 游戏内完整命令索引，悬停看说明；点击只填入输入框。 |
| `/headiet` | 所有人 | 打开自己的营养面板；查看他人需 OP2，修改营养值需 OP4。 |
| `/hdinfo [物品]` | 所有人 | 查询主手命中变体或指定物品的默认堆叠，打开本机食物查询器。 |
| `/hdtemperature` | 所有人 | 诊断当前温度来源、方块贡献及可用联动。 |
| `/hdtrust` | 所有人 | 管理自己物品／容器的受信任玩家名单。 |
| `/hdui` | OP4 | 打开主手物品的配置中心。 |
| `/hdui create` | OP4 | 管理营养组、品质等级与品级定义。 |
| `/hdui stage` | OP4 | 管理阶段、进入指令和条件加成。 |
| `/hdui groups [玩家]` | OP4 | 管理玩家营养值与组状态。 |
| `/hdui tooltip` | OP4 | 打开物品 Tooltip 编辑入口；存在变体时先选中对应行。 |
| `/hdui registry` | OP4 | 管理启动期注册的品质物品；无需手持物品。 |
| `/hdset rarity` | OP2 | 给物品指定或清除品级；具体参数查看 `/hdhelp`。 |
| `/hdcloneitem` | OP4 | 将副手物品**已经配置的项目**局部覆盖主手物品，而不是清空后完整替换。 |
| `/hdreload` | OP4 | 重载本模组配置并重推在线玩家；不触发原版完整 `/reload`。 |
| `/hdconfig` | 客户端本地 OP4 | 打开客户端配置屏；专用服务器控制台不注册这条命令。 |
| `/titlepro` 等 | OP2 | TitlePro 标题、模板、表格、清除和屏幕颜色覆盖层。 |

`/headiet add`、`subtract`、`set` 修改值需要 OP4；`/headiet clearaversion` 解除指定物品的厌食记录需要 OP2。`/cleartoast` 清自己的成就弹窗无须权限，带其他玩家时需 OP2。具体参数和目标选择请使用游戏内 `/hdhelp`，不要照抄历史文档里的旧权限表。

## 营养组、阶段和物品规则

六个默认组是乳制品、水果、谷物、蛋白质、糖分、蔬菜；它们可被服务器自定义覆盖。默认蛋白质组的 ID 是 `healthy_diets_default_meat`，不是旧文档里简写的 `meat`。组的名称、图标、颜色、初始值、衰减等可配置；物品可以同时提供多个组的数值。

`/hdui stage` 配置营养组的阶段以及跨多个组的条件加成。阶段可以设置显示名称、说明及进入时的命令；加成可指定属性或药水效果。物品配置可设置营养、饱食度、效果、条件规则、进食指令、TitlePro、短期重复进食限制、长期厌食、保质期、品质、品级和 Tooltip。**条件生效的效果由实际物品、玩家与服务器配置决定**，不要把所有能力视为默认对每个食物开启。

配置中心区分物品通用条目与按物品数据匹配的变体；编辑前先确认当前选中的变体。`/hdcloneitem` 只复制副手来源实际配置过的组并局部覆盖主手，目标没有被覆盖的设置保留。

## 保质期与温度

物品可配置保质期时长、到期结果、食物温度和温度变化、储存环境、维度倍率、冷保以及自定义温区效果。服务器的 `server.json → gameplay` 管理保质期温度与外部温度联动开关。`/hdtemperature` 用于确认 HD、季节和其他可用温度来源；冷藏是否就绪要看实际联动与设备状态。

<details>
<summary>Forge 与 NeoForge 的一个联动差异</summary>

Forge 线路的冰箱／冷冻柜就绪诊断要求相应的 Refurbished Furniture 模组；NeoForge 线路还会检查其 `framework`。这是对应联动的就绪条件，不意味着不同加载器的文件可以混用，也不意味着未装家具时基础营养玩法不可用。

</details>

## 当前配置目录

```text
config/healthy_diet/
├── server.json              服务端 gameplay / privacy / shelfMerge
├── display.json             本地显示设置
├── colors/                  纯色与渐变等显示资源
├── shelf_life/              保质期相关方案与季节数据
├── fatigue/                 厌倦／厌食的显示和豁免配置
├── temperature/             方块、昼夜、天气等温度数据
├── datapack/                营养组、阶段、加成及物品等覆盖层
├── item_rarities.json       物品品级指定
├── tooltip_templates.json   Tooltip 模板
└── query_viewer.json        玩家客户端本机查询器入口（使用时生成）
```

这是**结构示意**，不是要求每个新世界立即生成每一个文件。玩法值以服务端为准，某些纯观感文件由各客户端本地读取；复制服务器文件不能代替客户端自己的显示设置。不要使用旧介绍里的 `shelf_env/`、`rarity_and_colors/` 或三个独立服务端配置文件作为当前通用路径。NeoForge 线不承诺自动读旧格式，Forge 线有各自的旧配置迁移逻辑；升级前务必备份并按对应版本核验。

自定义数据包内容按来源命名空间分层，例如：

```text
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_groups/<组>.json
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_stages/<组>.json
config/healthy_diet/datapack/data/healthy_diet/healthy_diet/nutrition_bonuses/<名称>.json
config/healthy_diet/datapack/data/<命名空间>/healthy_diet/items/<物品>.json
config/healthy_diet/datapack/data/<命名空间>/healthy_diet/tooltips/<物品>.json
config/healthy_diet/datapack/data/<命名空间>/healthy_diet/blocks/<方块>.json
```

方块右键规则仍可用数据包配置，但旧 `/hdblock` 指令**已经删除**；不要把数据包方块规则写成当前有完整方块 GUI 的功能。运行中的新增／修改若涉及其他模组自身的数据包重载，应另按该模组要求处理。

## 可选联动与查询器

| 可选模组 | 有什么用 |
| --- | --- |
| Jade | 对支持的掉落食物显示保质期信息。 |
| Legendary Survival Overhaul | 可提供环境温度、体感等可用数据来源。 |
| Ecliptic Seasons | 可提供季节、气候与相关温度／保鲜联动。 |
| Refurbished Furniture | 可接入冰箱／冷冻柜保鲜；NeoForge 还需其 `framework`。 |

这些是按功能使用的可选联动；请依据目标游戏版本确认第三方模组本身的可用性。`/hdinfo` 从服务端取食物快照，在**玩家自己的电脑**通过本机网页展示；本机网页既不是公网服务，也不允许浏览器直接编辑服务器配置。离线打开同一 HTML 可粘贴兼容的查询 JSON，但不会自动取得当前服务器数据。

<details>
<summary>什么时候需要重启，而不是只用 `/hdreload`？</summary>

例如启动期品质物品注册方案需要两端拥有匹配的定义并在启动时应用；修改启动期内容不能只靠登录后同步或 `/hdreload`。此外，客户端本地显示文件的刷新方式也不同于服务端玩法配置。具体以实际安装文件和游戏内反馈为准。

</details>
