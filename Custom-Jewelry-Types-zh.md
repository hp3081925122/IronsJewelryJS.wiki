[English](Custom-Jewelry-Types) | **简体中文**

# 自定义饰品部位类型（Custom Jewelry Types）

**Iron's Gems 'n Jewelry** 的纯数据包仅支持本体预注册的两种 `JewelryType`（`irons_jewelry:ring` 戒指与 `irons_jewelry:necklace` 项链）。

**Iron's Jewelry JS** 扩展了 KubeJS 的物品构建器类型 `irons_jewelry:jewelry`，允许整合包直接用脚本新增手镯、护符、腰带、头冠等任意 Curios 栏位的全新饰品类型。

---

## 1. 注册新饰品物品与 `JewelryType`

在 `kubejs/startup_scripts/irons_jewelry.js` 中：

```js
StartupEvents.registry('item', event => {
  event.create('mypack:bracelet', 'irons_jewelry:jewelry')
    .curioSlot('bracelet')       // 绑定到 Curios 的 bracelet 栏位
    .thirdPersonScale(0.45)      // 可选：设置第三人称手持缩放比例
    .displayName('Jewelry Bracelet')
})
```

### 自动完成的工作

1. **物品注册**：自动注册最大堆叠为 `1`、绑定指定 `curioSlot` 的 `CurioBaseItem`。
2. **`JewelryType` 注册**：在 NeoForge `RegisterEvent` 阶段自动向 `irons_jewelry:jewelry_type` 注册对应类型（默认 ID 与物品 ID 相同，如 `mypack:bracelet`）。
3. **动态珠宝模型**：自动生成基于 Atlas API 的动态合图模型资产，开箱支持按部件与材料调色板实时渲染（1.21.1 生成 `models/item/<path>.json`；26.1.2 自动同时生成客户端物品定义 `items/<path>.json` 与继承 `irons_jewelry:item/builtin` 的 `models/item/<path>.json`）。
4. **Curios 栏位标签**：自动输出 `data/curios/tags/item/<curioSlot>.json`（`replace: false`），使新饰品可直接佩戴到对应 Curios 槽位。

---

## 2. `JewelryItemBuilder` 专有方法

`JewelryItemBuilder` 继承自 KubeJS 的 `ItemBuilder`，保留全部常规物品方法（如 `.displayName(...)`、`.rarity(...)`、`.fireResistant(true)`），同时提供：

| 方法 | 默认值 | 说明 |
|---|---|---|
| `.curioSlot(slotIdentifier)` | `'ring'` | 目标 Curios 槽位标识（如 `'bracelet'`、`'charm'`、`'belt'`、`'head'`、`'back'`） |
| `.jewelryTypeId(typeId)` | 与物品 ID 相同 | 自定义注册到 `irons_jewelry:jewelry_type` 的资源 ID |
| `.autoCurioTag(boolean)` | `true` | 是否自动将物品写入 `#curios:<curioSlot>` 标签 |
| `.thirdPersonScale(double)` | 未设置 | 为自动生成的物品模型添加 `thirdperson_righthand` 缩放变换 |

> **提示**：请确保你指定的 Curios 栏位（例如 `bracelet`）已在整合包的 Curios 配置或数据包中开启，否则玩家界面中不会显示该槽位。

---

## 3. 在图案中引用新饰品类型

在 `IronsJewelryEvents.register` 中通过 `.type('mypack:bracelet')` 即可打造你的全新部位饰品：

```js
IronsJewelryEvents.register(event => {
  event.pattern('mypack:astral_bracelet', p => {
    p.type('mypack:bracelet')
      .partForQuality('irons_jewelry:chain_simple')
      .qualityMultiplier(1.4)
      .part('irons_jewelry:chain_simple', 4)
      .part('irons_jewelry:gem_round', 2, b => {
        b.attributeBonus(1.25)
      })
      .displayName('en_us', 'Astral Bracelet')
      .displayName('zh_cn', '星辉手镯')
  })
})
```
