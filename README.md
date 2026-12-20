# toNeko (Minecraft 1.21.11 Fabric 适配版)

> **来源与版权声明（GPL-3.0）**
> - **原项目仓库**：[CSneko/toNeko](https://github.com/CSneko/toNeko)（[Modrinth](https://modrinth.com/mod/tonekomod/)）
> - **原作者**：CrystalNeko（@CSneko）及原项目贡献者
> - **开源协议**：本项目沿用原项目的 **GNU General Public License v3.0 (GPL-3.0)** 协议，完整协议文本见根目录 [LICENSE](LICENSE)。
> - **修改说明（2026-12-20）**：本仓库为非官方 **Minecraft 1.21.11（Fabric / Java 21）** 向下回溯适配分支，基于上游 `main` 分支（`2.0.4`，原目标版本 MC 26.1.2）进行兼容性修改，保留全部核心玩法与内容。如有侵权或原项目维护者要求，将第一时间配合处理。

---

## 模组介绍

喵喵喵~

**toNeko** 是一个将你变成猫娘的 Minecraft 模组喵！除了变成猫娘，还有 AI 聊天、遗传学、特质系统、猫薄荷种植、Boss 战斗等丰富的内容等你来探索喵~

同时本模组也是 [JustARod（只是根棍子）](https://github.com/Airliny-Open-source-warehouse/JustARod-1.21.11) 的**必装前置模组**。

### 特色功能
- 🧬 **遗传学系统** — 孟德尔遗传机制，猫娘拥有可遗传的基因（速度、体型、攻击、抗性等 11 个基因位点以及 15 种萌属性），可通过基因编辑器修改并在交配时遗传给后代。
- 🤖 **AI 猫娘** — 支持多家 AI 服务商（Google、OpenAI、DeepSeek、Groq、SiliconFlow、本地 Ollama 等），支持主动发言、猫娘互聊、写日记、执行 29 种游戏内动作与 TTS 语音（详见 [docs/AI.md](docs/AI.md)）。
- 🎀 **LoliHead** — 体型变小时自动调整头部比例。
- ⚔️ **战斗系统** — 哈气能量爆发（AoE 伤害 + 连击 HUD）、火箭筒（爆炸弹/闪电弹）、御剑飞行、九命护符、Boss 战（Mouflet 等）。
- 🐾 **猫爪攀墙 / 扑击 / 丝袜工坊 / 气味与茶会系统** — 丰富的猫娘专属交互、装备染色与生活玩法。
- 🌿 **猫薄荷与野生咖啡** — 可种植收获的猫薄荷作物与世界生成植物。
- 🎭 **特质系统** — 摸摸、水晶猫娘、杂鱼等特质，通过 `/quirk` 命令设置。
- 🏆 **成就系统 & 猫猫聚合台** — 专属合成工作台与完整进度线。

### 如何变猫娘
制作一个**猫猫收集器**并与猫猫互动，能量充满后会掉落**猫娘药水**，饮用即可变成猫娘。执行 `/toneko player <玩家名称>` 可与猫娘建立主人关系。

---

## Minecraft 1.21.11（Fabric）运行环境与前置依赖

| 依赖项 | 推荐版本 | 说明 |
| :--- | :--- | :--- |
| **Minecraft** | `1.21.11` | 必装 |
| **Java** | `Java 21` | 必装 |
| **Fabric Loader** | `>= 0.18.1`（如 `0.18.4` / `0.20.1`） | 必装 |
| **Fabric API** | `0.141.7+1.21.11` | 必装 |
| **GeckoLib** | `5.4.5` ~ `5.4.7`（Fabric 1.21.11） | 必装 |
| **ModMenu** | `17.0.1` | 可选（游戏内配置界面） |
| **JEI** | `27.55.0.122` | 可选（配方查询） |

> 成品 JAR 已内置 `NekoAI` 与 `jlayer` 依赖，无需单独安装。直接前往本仓库 [Releases](https://github.com/Airliny-Open-source-warehouse/toNeko-1.21.11/releases) 下载即可。

---

## 本次 1.21.11 适配主要修改
1. 构建环境由 MC 26.1.2（Java 25、无混淆）切换为 MC 1.21.11（Java 21、`dev.architectury.loom` + Mojang 官方映射重映射至 Intermediary）。
2. 回退 26.1 API 变更至 1.21.11：`GuiGraphicsExtractor` → `GuiGraphics`、`ClientCommands` → `ClientCommandManager`、`KeyMappingHelper` → `KeyBindingHelper`、`PayloadTypeRegistry.playS2C/playC2S`、`FabricItemGroup`/`ItemGroupEvents`、`ServerWorldEvents`、`software.bernie.geckolib`、`ItemStack` 配方序列化、`SavedDataType`、`ServerBossEvent` 等。
3. 修复 1.21.11 Mixin 目标方法签名（`PlayerEntityMixin#interactOn`、`Camera#setup`、`ChatScreen#render`、`ServerLevel#setWeatherParameters` 等）与世界生成数据包（`patch_wild_coffee.json` 中 `trapezoid` 替换为 `uniform`）。
4. 清理 `fabric.mod.json` 中残留的无效嵌套 JAR 声明。

## 从源码构建

需要 **Java 21**：

```bash
./gradlew :common:remapJar :fabric:remapJar
```

构建产物位于 `fabric/build/libs/toneko-fabric-2.0.4+1.21.11.jar`。

---

## 开源协议

本项目严格遵循 **GNU General Public License v3.0 (GPL-3.0)** 开源协议，与原项目 [CSneko/toNeko](https://github.com/CSneko/toNeko) 保持一致。详见 [LICENSE](LICENSE)。
