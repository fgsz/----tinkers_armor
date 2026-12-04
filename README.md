[README.md](https://github.com/user-attachments/files/35869877/README.md)
# Tinkers' Armor / 工匠盔甲

> 基于 **Tinkers' Defense（作者：Sir Lance）** 的 GPLv3 修改移植版，**非原作者发布**。
> 面向 GTNH（GregTech: New Horizons）1.7.10 环境，把原模组的盔甲、纹章、工具与配套系统独立成一个新模组。

模组 id：`tinkers_armor` ｜ 版本：`0.13.7-P4` ｜ 适用：Minecraft 1.7.10 / Forge

---

## 这是什么

原版匠魂的盔甲体系只服务"布甲"，重甲与锁甲基本是半成品。本移植把 Tinkers' Defense 里那套
**"用零件在装配台/锻造台拼出盔甲、并按材质决定属性"** 的设计完整复原，并接到 GTNH 的匠魂上：

- 13 件盔甲，全部由匠魂零件组装，材质决定护甲值、耐久与配色
- 五类盔甲专属零件，支持**任意有熔液的匠魂材质**（含第三方注册的永旺钢、女王合金、犬熊钢、红/绿薄荷）
- 完整浇筑链：零件 → 铸模 → 金属零件
- 16 种强化、9 种纹章、3 种工具 + 1 个 WIP 钩爪
- 罩袍四件套带神秘时代灵气减免（合计 18%）

## 前置

| 必需 | 说明 |
|---|---|
| Minecraft Forge 1.7.10 | |
| Tinkers' Construct（GTNH 版） | 提供 ToolCore / 零件 / 浇筑 / 装配台 |

可选（缺装时相关接口自动剥离，不会崩）：

- **Thaumcraft** —— 罩袍灵气减免、头盔揭示节点、符文护盾
- **Botania** —— 布料法力减免
- **Blood Magic** —— 部分材料
- **Battlegear2** —— 副手相关（钩爪 WIP 会用到）
- **NEI** —— 可选隐藏重复方块

## 安装

1. 把 `tinkers_armor-x.y.z-P4.jar` 放进 `mods/`；
2. 确保匠魂（GTNH 版）已在；
3. 启动游戏，创造模式页签「工匠盔甲」内可查看全部内容。

配置文件：`config/tinkers_armor.cfg`（首次启动生成）。

## 内容概览

### 盔甲（13 件）

| 类别 | 件数 | 组装位置 | 部件数 |
|---|---|---|---|
| 重甲（头盔/胸甲/护腿/战靴） | 4 | 工具锻造台 | 4 |
| 锁甲（头巾/锁甲/锁裤/软靴） | 4 | 工具装配台 | 3 |
| 布甲（兜帽/罩袍/披肩/软鞋） | 4 | 工具装配台 | 3 |
| 护手 | 1 | 工具锻造台 | 3 |

### 零件（5 种）

护甲板 / 链网 / 铆钉 / 搭扣 / 布料（16 色）。
工作台可做铁制基础件；正式流程是「零件 → 铸模 → 浇任意金属」。

### 强化（16 条盔甲向 + 武器向若干）

防护五系（防护/火焰/爆炸/弹射/羽落）、呼吸器、夜视、抗失明、跨越、加速、跳跃提升、脚蹼、
光芒路径、岩浆行走、寒冰行走、眩晕、经验提升、彩虹、灵魂绑定、幸运、青金石、远古。

### 纹章（9 种）

羽、镜、传说、暴食、荆棘、血蛭、风、光、纸——贴在盔甲上，提供对应被动。

### 工具

剪刀、扳手、双手剑（处决 150% / 溅射 50% / 真伤 2 点 / 右键格挡 / 挥砍冷却可配）、
钩爪（**WIP**，不上装配台）。

### 方块

纹章展示架、精加工铁砧、珠宝台（模型向）。

### 薄荷（材质 204/205）

红薄荷 / 绿薄荷，自带熔液与工具材质，可浇铸盔甲零件。

### 手册与指令

订单手册（8 页图文）、`/tinkersarmor`（reloadRenderers / toggleTransparency / toggleDebugMode）。

## 从源码构建

```bash
# 需要 JDK 17 或 21（GTNH 构建脚本要求）
export JAVA_HOME=/path/to/jdk21
./gradlew build
# 产物：build/libs/tinkers_armor-*.jar
```

Notes:

- 依赖来自 GTNH Maven。若 `maven.gtnewhorizons.com` 的 HTTPS 在本机不可用，
  可在 `gradle-home/init.d/` 放一个把仓库改成 HTTP 的 init 脚本（本工程开发时即如此）。
- 版本号在 `build.gradle` 的 `ext.modVersion` 与 `src/main/resources/mcmod.info` 两处同步修改。

## 目录结构

```
src/main/java/lance5057/tinkersarmor/
  armor/          盔甲核心、13 件甲、渲染、事件、强化、零件、方块
  core/           工具、强化系统、纹章、薄荷、手册、指令
  client/         客户端渲染、HUD、tooltip 替换
  proxy/          客户端/服务端代理
src/main/resources/
  assets/tinkers_armor/   本模组资源
  assets/tinker/          覆盖匠魂同名资源的贴图（盔甲层、图标表）
```

## 授权

- 本移植：**GPLv3**（见 [LICENSE](LICENSE)）
- 上游 Tinkers' Defense：Sir Lance，GPLv3
- 贴图来源 Tinkers' Construct：mDiyo / SlimeKnights，MIT
- GTNH 分支匠魂：LGPLv3 或更新

详见 [NOTICE.txt](NOTICE.txt)。本工程是**修改版**，问题请反馈到本仓库，不要打扰原作者。

## 已知限制

| 项 | 状态 |
|---|---|
| 双手剑攻击距离 +1 | 未实现（1.7.10 无 `IExtendedReach`，需 ASM） |
| 双手剑攻速 | 用"挥砍冷却"模拟（`zweihanderSwingTicks`，默认 20 tick） |
| 副手硬锁 | 未实现（需 Backhand Mixin） |
| 刀鞘 | WIP，渲染仍用 Tabard 模型 |
| 钩爪 | WIP，未上装配台 |
| 护手"神秘"能力 | 未实现（上游也没有） |

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。
