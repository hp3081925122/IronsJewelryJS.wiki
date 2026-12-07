[English](Materials-Parts-Patterns) | **简体中文**

# 材料、部件与图案（Materials, Parts & Patterns）

在 `kubejs/startup_scripts/` 中使用 `IronsJewelryEvents.register` 声明材料、部件、图案、自动调色板与多语言译名（客户端与服务端双端一致）。

在 `kubejs/server_scripts/` 中使用 `IronsJewelryEvents.serverData` 进行热重载数值覆写与标签追加，修改后直接执行 `/reload` 即可生效（注意：客户端调色板贴图与翻译仍需放在 `startup_scripts` 中）。

---

## 事件方法（`IronsJewelryRegisterEventJS`）

| 方法 | 说明 |
|---|---|
| `event.material(id, builder => ...)` | 注册或覆写珠宝材料（省略命名空间默认归属 `kubejs`） |
| `event.disableMaterial(id)` | 快捷禁用已有材料（覆写其 JSON 并省略 `ingredient` 字段） |
| `event.part(id, builder => ...)` | 注册或覆写饰品部件 |
| `event.pattern(id, builder => ...)` | 注册或覆写饰品图案（蓝图） |
| `event.addMaterialToTag(tagId, ...materialIds)` | 向指定材料标签追加条目（`replace: false`，与本体合并） |
| `event.addPatternToTag(tagId, ...patternIds)` | 向指定图案标签追加条目（`replace: false`，与本体合并） |
| `event.blacklistMaterialLoot(...materialIds)` | 快捷将材料加入随机战利品黑名单 `#irons_jewelry:jewelry_loot_blacklist` |
| `event.exportGeneratedJson(true)` | 同步将生成的 JSON 导出至 `kubejs/exported/irons_jewelry_js/` 方便调试核对 |

---

## 材料构建器（`MaterialBuilder`）

```js
IronsJewelryEvents.register(event => {
  event.material('mypack:mythril', m => {
    m.tag('c:ingots/mythril')        // 或 m.item('minecraft:echo_shard')
      .quality(2.4)
      .color('#4fd1e8')              // 自动生成 7×1 色相偏移调色板 PNG
      .metal()                       // 自动加入 #irons_jewelry:metal
      .attribute('minecraft:generic.movement_speed', 0.06, 'add_multiplied_base')
      .positiveEffect('minecraft:haste')
      .negativeEffect('minecraft:slowness')
      .action(a => a.ignite(80, 20))
      .displayName('en_us', 'Mythril')
      .displayName('zh_cn', '秘银')
  })

  // 一行禁用本体材料
  event.disableMaterial('irons_jewelry:copper')
})
```

### 常用方法

- **原料绑定**：
  - `.item(itemOrTag)` — 物品 ID（如 `'minecraft:echo_shard'`）或 `#标签`（如 `'#c:ingots/mythril'`）；1.21.1 输出 `{"item"/"tag"}`、26.1.2 自动输出原生字符串格式；传空字符串将禁用材料。
  - `.tag(itemTag)` — 物品标签（无需手写 `#`，如 `'c:ingots/mythril'`）。
  - `.ingredient(rawJson)` — 传入原版/NeoForge 自定义 Ingredient JSON（26.1.2 下同时自动兼容旧脚本传入的单键 `{ item: '...' }` / `{ tag: '...' }` 写法）。
  - `.disable()` — 省略 `ingredient` 字段以禁用该材料。
- **品质与调色板**：
  - `.quality(double)` — 基础品质系数（默认 `1.0`）。
  - `.palette(location)` — 复用已有的 7×1 调色板路径（如 `'irons_jewelry:palettes/diamond'`）。
  - `.color(hexOrInt)` — 根据单个主色（`' #4fd1e8'`、颜色名或整数 RGB）自动生成客户端 7×1 动态调色板 PNG。
  - `.paletteColors([c0, c1, ...])` — 按自定义由暗到亮色阶数组插值生成 7×1 调色板 PNG。
- **加成参数**：
  - `.attribute(attributeId, amount, operation?)` — 写入 `irons_jewelry:attribute`。支持 `'add_value'`（默认，别名 `'addition'`）、`'add_multiplied_base'`（别名 `'multiply_base'`）、`'add_multiplied_total'`（别名 `'multiply_total'`）。
  - `.positiveEffect(effectId)` — 写入 `irons_jewelry:positive_effect`。
  - `.negativeEffect(effectId)` — 写入 `irons_jewelry:negative_effect`。
  - `.action(a => ...)` — 写入 `irons_jewelry:action`（详见 [自定义动作与合成钩子](Scripted-Actions-and-Hooks-zh)）。
  - `.parameter(parameterTypeId, jsonLike)` — 第三方自定义参数类型兜底接口。
- **标签、译名与 JSON 补丁**：
  - `.metal()` / `.gem()` / `.blacklistLoot()` / `.materialTag(tagId)`
  - `.descriptionId(key)` / `.displayName(enUs)` / `.displayName(langCode, text)` / `.lang(langCode, text)`
  - `.mergeJson(patchObject)` — 深度合并原始 JSON 补丁。

---

## 部件构建器（`PartBuilder`）

```js
IronsJewelryEvents.register(event => {
  event.part('mypack:royal_gem', p => {
    p.gemOnly()
      .baseTexture('irons_jewelry:item/base/gem_round')
      .paletteKey('irons_jewelry:palettes/gold')
      .displayName('en_us', 'Royal Gem')
      .displayName('zh_cn', '皇家主石')
  })
})
```

### 常用方法

- `.metalOnly()` / `.gemOnly()` / `.metalOrGem()` — 常用材料池快捷方法。
- `.allowedMaterials(spec)` — 支持 `#标签` 字符串、单个材料 ID 或材料 ID 数组（如 `['irons_jewelry:ruby', 'mypack:mythril']`）。
- `.baseTexture(location)` — 基础贴图路径（对应 `assets/<ns>/textures/<path>.png`，无需 `textures/` 与 `.png`）。
- `.paletteKey(location)` — 换色映射基准调色板键（默认 `'irons_jewelry:palettes/gold'`）。
- `.descriptionId(key)` / `.displayName(...)` / `.lang(...)` / `.mergeJson(...)`。

---

## 图案构建器（`PatternBuilder`、`PatternPartBuilder`、`BonusSpecBuilder`）

```js
IronsJewelryEvents.register(event => {
  event.pattern('mypack:thunder_signet', p => {
    p.ring() // 或 p.necklace() 或 p.type('mypack:bracelet')
      .partForQuality('irons_jewelry:band_gem')
      .qualityMultiplier(1.75)
      .lockedByDefault()
      .highQualityLoot()
      .traderSellable()
      .part('irons_jewelry:band_gem', 6)
      .part('mypack:royal_gem', 2, b => {
        b.drawOrder(1)
        b.attributeBonus(1.2)
        b.onAttack(bonus => {
          bonus.cooldown(100, -10, 20, null)
            .qualityMultiplier(1.5)
        })
      })
      .displayName('en_us', 'Thunder Signet')
      .displayName('zh_cn', '雷霆印戒')
  })
})
```

### `PatternBuilder` 方法

- **类型与品质**：`.ring()`、`.necklace()`、`.type(jewelryTypeId)`、`.partForQuality(partId)`、`.qualityMultiplier(double)`。
- **解锁设置**：`.unlockedByDefault(boolean)`、`.lockedByDefault()`。
- **部件配置**：`.part(partId, materialCost, configurator?)`、`.addPart(partId, materialCost)`。
- **战利品与交易池快捷方法**：
  - `.defaultPattern()` -> `#irons_jewelry:default_patterns`
  - `.genericLoot()` -> `#irons_jewelry:generic_lootable`
  - `.highQualityLoot()` -> `#irons_jewelry:high_quality_lootable`
  - `.netherLoot()` -> `#irons_jewelry:nether_lootable`
  - `.traderSellable()` -> `#irons_jewelry:trader_sellable`
  - `.wanderingTraderSellable()` -> `#irons_jewelry:wandering_trader_sellable_patterns`
  - `.patternTag(tagId)`
- **译名与 JSON 补丁**：`.descriptionId(...)`、`.displayName(...)`（自动同步兜底生成 `<descriptionId>.item` 成品名称键）、`.itemDisplayName(enUs)` / `.itemDisplayName(langCode, format)`（自定义带 `%s` 材质占位符的成品命名格式，如 `'%s雷霆印戒'`）、`.lang(...)`、`.mergeJson(...)`。

### `PatternPartBuilder` 词条快捷方法

- `.cost(int)` / `.drawOrder(int)`
- `.attributeBonus(qualityMultiplier?)`
- `.effectImmunity()`
- `.effectOnHit(cooldownBase, cooldownScalar)`
- `.onAttack(cooldownBase, cooldownScalar)` / `.onAttack(bonus => ...)`
- `.onTakeDamage(cooldownBase, cooldownScalar)` / `.onTakeDamage(bonus => ...)`
- `.onProjectileHit(cooldownBase, cooldownScalar)` / `.onProjectileHit(bonus => ...)`
- `.onShieldBlock(cooldownBase, cooldownScalar)` / `.onShieldBlock(bonus => ...)`
- `.piglinNeutral()`
- `.tradeDiscount()`
- `.bonus(bonusTypeId, bonus => ...)` — 挂载任意内置或第三方附属 `BonusType`。

### `BonusSpecBuilder` 方法

- `.qualityMultiplier(double)`
- `.cooldown(baseTicks, scalarTicks?, minTicks?, maxTicks?)`
- `.overrideAttribute(attributeId, amount, operation)` — 固定属性覆盖（不随材料变化）。
- `.overridePositiveEffect(effectId)` / `.overrideNegativeEffect(effectId)`
- `.overrideAction(a => ...)` — 固定动作覆盖（支持内置动作与 `irons_jewelry_js:script`）。
- `.overrideParameter(parameterTypeId, jsonLike)`

---

## 服务端 `/reload` 热重载覆写（`IronsJewelryEvents.serverData`）

在 `kubejs/server_scripts/` 中编写：

```js
IronsJewelryEvents.serverData(event => {
  event.blacklistMaterialLoot('irons_jewelry:allthemodium', 'irons_jewelry:unobtainium')
  event.addPatternToTag('irons_jewelry:high_quality_lootable', 'mypack:thunder_signet')
})
```

修改保存后直接在游戏内执行 `/reload` 即可实时生效。
