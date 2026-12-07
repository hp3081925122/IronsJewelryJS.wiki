[English](Home) | **简体中文**

# Iron's Jewelry JS (`irons_jewelry_js`)

**Iron's Jewelry JS** 是面向 **Iron's Gems 'n Jewelry** 的 **KubeJS** 附属模组，完整支持 **Minecraft 1.21.1（NeoForge / KubeJS 7）** 与 **Minecraft 26.1.2（NeoForge / KubeJS 8）**。

它不仅支持用声明式脚本快速编写材料、部件、图案、标签、自动调色板与多语言翻译，还突破了纯数据包的限制，提供自定义 `JewelryType` 饰品部位类型、可 `/reload` 热重载的 JS 自定义触发动作、珠宝工作台打造产出钩子、运行时饰品与图鉴工具以及完整的 ProbeJS / VS Code 智能补全支持。

---

## 支持版本与运行前置

| Minecraft | 加载器 | Java | KubeJS | Iron's Gems 'n Jewelry |
|---|---|---|---|---|
| `1.21.1` | `NeoForge` | `Java 21` | `KubeJS 7`（`2101.7.x`） | `1.21.1`（`2.x`） |
| `26.1.2` | `NeoForge` | `Java 25` | `KubeJS 8`（`26.1.2-8.x`） | `26.1.2`（`2.x`） |

> **26.1.2 提示**：Minecraft 26.1.2 的原版属性 ID 已去除 `generic.` 前缀（请写 `'minecraft:movement_speed'`、`'minecraft:max_health'` 等）。材料 `.item()` / `.tag()` 会按对应游戏版本自动输出兼容的 `ingredient` 格式。

---

## 核心功能一览

- **声明式数据包注册与覆写（`IronsJewelryEvents.register` 与 `IronsJewelryEvents.serverData`）**
  - 使用链式构建器声明或覆写材料、部件、图案及材料/图案标签池。
  - 挂载于 `LAST` 最高优先级虚拟数据包阶段，可直接覆盖本体定义，并支持通过 `/reload` 实时热调数值与标签。
  - 可开启 `event.exportGeneratedJson(true)` 将最终生成的 JSON 同步导出到 `kubejs/exported/irons_jewelry_js/` 方便调试。
- **免手绘自动 7×1 调色板与内联翻译**
  - 材料调用 `.color('#4fd1e8')` 或 `.paletteColors([...])` 即可在客户端自动生成色相偏移的 7×1 调色板贴图，无需单独作图。
  - 支持直接在材料、部件、图案和自定义脚本动作上通过 `.displayName('en_us', '...')` / `.displayName('zh_cn', '...')` 写入多语言译名。
- **自定义饰品部位类型（`StartupEvents.registry('item', ...)`）**
  - 突破纯数据包只能使用戒指/项链的限制：通过 `event.create('mypack:bracelet', 'irons_jewelry:jewelry')` 注册手镯、护符、腰带等任意 Curios 部位饰品。
  - 自动创建 `CurioBaseItem`、注册 `irons_jewelry:jewelry_type`、生成 `atlas_api:dynamic_model` 动态合图模型，并自动写入 `#curios:<slot>` 标签。
- **可热重载的自定义 JS 动作（`irons_jewelry_js:script` 与 `IronsJewelryEvents.action`）**
  - 将自定义 JS 逻辑挂接到攻击、受击、投射物命中、盾牌格挡等任意触发词条，支持品质缩放数值、任意 `.extra(key, value)` 附带参数与内联提示文本，修改后 `/reload` 即可生效。
- **珠宝工作台合成产出钩子（`IronsJewelryEvents.craftResult`）**
  - 在玩家打造饰品时读取玩家、图案与成品 `ItemStack`，可改写/替换产出，或调用 `event.cancel()` 拦截打造。
- **运行时全局工具（`IronsJewelry.*`）**
  - 按图案和部件材料直接构造饰品、示例饰品和蓝图卷轴；单部件换材且保留附魔/命名；解锁/查询/清空玩家已学蓝图并自动同步客户端；查询玩家佩戴饰品、生效词条与全部注册表。
- **ProbeJS 与 VS Code 智能提示**
  - 全量标注 KubeJS 7 / Rhino 的 `@Info`、`@Param`、`@ReturnsSelf`、`@HideFromJS` 与 `-parameters` 参数名元数据，同时内置 `probejs.documents.txt` 与 `docs/irons_jewelry_js.d.ts`。

---

## 文档目录

- [材料、部件与图案（Materials, Parts & Patterns）](Materials-Parts-Patterns-zh) — `IronsJewelryEvents.register`、`serverData`、构建器全量 API 与内置标签表
- [自定义饰品部位类型（Custom Jewelry Types）](Custom-Jewelry-Types-zh) — 新增 Curios 饰品物品、`JewelryType` 与动态模型
- [自定义动作与合成钩子（Scripted Actions & Hooks）](Scripted-Actions-and-Hooks-zh) — 8 种内置动作、`irons_jewelry_js:script`、`action` 与 `craftResult`
- [运行时 API 与 ProbeJS（Runtime API & ProbeJS）](Runtime-API-and-ProbeJS-zh) — `IronsJewelry.*` 全量方法、ProbeJS 补全与 JSON 导出调试

---

## 快速上手

### `kubejs/startup_scripts/irons_jewelry.js`

```js
// 1. 注册全新的饰品部位类型（可选）
StartupEvents.registry('item', event => {
  event.create('mypack:bracelet', 'irons_jewelry:jewelry')
    .curioSlot('bracelet')
    .thirdPersonScale(0.45)
    .displayName('Jewelry Bracelet')
})

// 2. 声明式注册材料、部件与图案
IronsJewelryEvents.register(event => {
  event.material('mypack:mythril', m => {
    m.tag('c:ingots/mythril')
      .quality(2.4)
      .color('#4fd1e8')
      .metal()
      .attribute('minecraft:generic.movement_speed', 0.06, 'add_multiplied_base')
      .positiveEffect('minecraft:haste')
      .negativeEffect('minecraft:slowness')
      .action(a => a
        .script('mypack:chain_lightning', 4.0, 2.0)
        .extra('radius', 4)
        .tooltipText('Deals %s Chain Lightning damage', '释放连锁闪电造成 %s 点伤害')
      )
      .displayName('en_us', 'Mythril')
      .displayName('zh_cn', '秘银')
  })

  event.pattern('mypack:thunder_signet', p => {
    p.ring()
      .partForQuality('irons_jewelry:band_gem')
      .qualityMultiplier(1.75)
      .lockedByDefault()
      .highQualityLoot()
      .traderSellable()
      .part('irons_jewelry:band_gem', 6)
      .part('irons_jewelry:gem_round', 2, b => {
        b.attributeBonus(1.2)
        b.onAttack(100, -10)
      })
      .displayName('en_us', 'Thunder Signet')
      .displayName('zh_cn', '雷霆印戒')
  })
})
```

### `kubejs/server_scripts/irons_jewelry.js`

```js
// 监听自定义 JS 触发动作（支持 /reload 热更新）
IronsJewelryEvents.action('mypack:chain_lightning', event => {
  const target = event.target
  if (!target) return
  target.hurt(event.level.damageSources().lightningBolt(), event.value)
})

// 拦截或修改珠宝工作台打造产出
IronsJewelryEvents.craftResult(event => {
  if (event.patternId == 'mypack:thunder_signet') {
    // 修改 event.result 或调用 event.cancel()
  }
})
```
