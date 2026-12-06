[English](Runtime-API-and-ProbeJS) | **简体中文**

# 运行时 API（`IronsJewelry.*`）与 ProbeJS

## 1. 全局运行时工具（`IronsJewelry`）

脚本中可直接通过全局对象 `IronsJewelry` 调用以下全部方法。凡参数名为 `accessProvider` 的位置均支持直接传入 `Level`、`MinecraftServer`、`Player` 或 `RegistryAccess`。

### 饰品构造与读写

| 方法 | 返回值 | 说明 |
|---|---|---|
| `IronsJewelry.create(accessProvider, patternId, partMaterials?)` | `ItemStack` | 按指定图案和 `部件ID -> 材料ID` 映射创建成品饰品；未指定的部件自动填充首个合法启用材料。 |
| `IronsJewelry.createExample(accessProvider, patternId)` | `ItemStack` | 生成指定图案的官方默认示例成品饰品。 |
| `IronsJewelry.createPatternScroll(accessProvider, patternId)` | `ItemStack` | 生成指定图案的蓝图学习卷轴（`irons_jewelry:recipe`）。 |
| `IronsJewelry.replacePartMaterial(accessProvider, stack, partId, materialId)` | `ItemStack` | 替换已有成品饰品中单个部件的材料，返回保留附魔、命名等组件的副本（部件或材料非法时返回空物品）。 |
| `IronsJewelry.isJewelry(stack)` | `boolean` | 检测物品是否为有效 Iron's Jewelry 饰品。 |
| `IronsJewelry.getData(stack)` | `JewelryData` | 读取物品上的 `JewelryData` 数据组件（无则返回 `JewelryData.NONE`）。 |
| `IronsJewelry.getPatternId(stack)` | `string \| null` | 获取饰品使用的图案 ID 字符串。 |
| `IronsJewelry.getPartMaterials(stack)` | `Map<string, string>` | 获取饰品全部 `部件ID -> 材料ID` 映射。 |
| `IronsJewelry.getMaterialForItem(accessProvider, stack)` | `string \| null` | 反查原料物品对应的已启用珠宝材料 ID。 |

### 玩家蓝图解锁与佩戴查询

| 方法 | 返回值 | 说明 |
|---|---|---|
| `IronsJewelry.unlockPattern(player, patternId)` | `boolean` | 为玩家解锁指定蓝图并自动同步客户端（返回是否本次新解锁）。 |
| `IronsJewelry.unlockAllPatterns(player)` | `number` | 一键解锁全部已注册蓝图并同步客户端（返回本次新解锁数量）。 |
| `IronsJewelry.hasUnlockedPattern(player, patternId)` | `boolean` | 检查玩家是否已解锁指定蓝图。 |
| `IronsJewelry.getUnlockedPatterns(player)` | `List<string>` | 获取玩家已解锁的全部蓝图 ID 列表。 |
| `IronsJewelry.clearUnlockedPatterns(player)` | `void` | 清空玩家已解锁的全部蓝图并同步客户端。 |
| `IronsJewelry.getEquippedJewelry(player)` | `List<ItemStack>` | 获取玩家当前在 Curios 栏位佩戴的全部有效饰品。 |
| `IronsJewelry.getEquippedBonuses(player)` | `List<BonusInstance>` | 获取玩家当前佩戴饰品汇总生效的全部词条实例。 |

### 注册表查询

| 方法 | 返回值 | 说明 |
|---|---|---|
| `IronsJewelry.getMaterialIds(accessProvider)` | `List<string>` | 全部已注册材料 ID（字典序） |
| `IronsJewelry.getEnabledMaterialIds(accessProvider)` | `List<string>` | 当前已启用的材料 ID（字典序） |
| `IronsJewelry.getPartIds(accessProvider)` | `List<string>` | 全部已注册部件 ID（字典序） |
| `IronsJewelry.getPatternIds(accessProvider)` | `List<string>` | 全部已注册图案 ID（字典序） |
| `IronsJewelry.getJewelryTypeIds()` | `List<string>` | 全部已注册 `JewelryType` ID |
| `IronsJewelry.getActionIds()` | `List<string>` | 全部已注册 `IAction` 动作类型 ID |
| `IronsJewelry.getBonusTypeIds()` | `List<string>` | 全部已注册 `BonusType` 词条类型 ID |

### 使用示例

```js
PlayerEvents.loggedIn(event => {
  IronsJewelry.unlockPattern(event.player, 'mypack:thunder_signet')

  const ring = IronsJewelry.create(event.level, 'irons_jewelry:gemset_ring', {
    'irons_jewelry:band_gem': 'irons_jewelry:gold',
    'irons_jewelry:gem_round': 'irons_jewelry:ruby'
  })

  // 仅替换宝石部件，保留原饰品附魔与命名
  const upgraded = IronsJewelry.replacePartMaterial(
    event.level,
    ring,
    'irons_jewelry:gem_round',
    'irons_jewelry:diamond'
  )

  const scroll = IronsJewelry.createPatternScroll(event.level, 'mypack:thunder_signet')
})
```

---

## 2. ProbeJS 与 VS Code 智能提示

**Iron's Jewelry JS** 无需硬依赖 ProbeJS，内置双层类型提示支持：

1. **KubeJS 7 / ProbeJS 7 & 8 动态扫描**：
   - 编译开启 `-parameters`，字节码完整保留真实参数名。
   - 全量标注 `@Info`、`@Param`、`@ReturnsSelf` 与 `@HideFromJS`，在游戏内运行 `/probejs dump` 即可自动生成带中文文档与链式返回类型的声明。
2. **内置静态声明文档**：
   - JAR 内置 `probejs.documents.txt` 与 `docs/irons_jewelry_js.d.ts`，提供本体全部内置材料、部件、图案、调色板、基础贴图、加成类型、标签与属性运算的字面量补全。

---

## 3. 导出生成数据包便于调试

在 `IronsJewelryEvents.register` 或 `IronsJewelryEvents.serverData` 中开启导出开关：

```js
IronsJewelryEvents.register(event => {
  event.exportGeneratedJson(true)
  // ...
})
```

所有生成的材料、部件、图案与标签 JSON 会同步格式化输出至：

```text
kubejs/exported/irons_jewelry_js/data/<namespace>/...
```
