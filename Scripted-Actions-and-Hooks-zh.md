[English](Scripted-Actions-and-Hooks) | **简体中文**

# 自定义动作与合成钩子（Scripted Actions & Hooks）

## 1. 本体 8 种内置动作（`ActionSpecBuilder`）

在 `material.action(a => ...)` 与 `bonus.overrideAction(a => ...)` 中均可调用全部 8 种本体内置动作与 `irons_jewelry_js:script` 自定义动作：

| 方法 | 对应动作类型 | 说明 |
|---|---|---|
| `.ignite(baseTicks, scalarTicks?)` | `irons_jewelry:ignite` | 点燃目标（`base + scalar * quality` ticks） |
| `.knockback(baseStrength, scalarStrength?)` | `irons_jewelry:knockback` | 击退目标 |
| `.heal(baseAmount, scalarAmount?)` | `irons_jewelry:heal` | 治疗目标（自动设置 `targetSelf = true`） |
| `.applyFreeze(baseTicks, scalarTicks?)` | `irons_jewelry:apply_freeze` | 施加细雪冻结 ticks |
| `.applyDamage(base, scalar, damageType?)` | `irons_jewelry:apply_damage` | 造成指定伤害类型伤害（默认 `'minecraft:thorns'`） |
| `.applyEffect(effectId, durBase, durScalar, ampBase, ampScalar, maxAmp?)` | `irons_jewelry:apply_effect` | 施加药水效果，可选等级上限 |
| `.explode(radiusBase, radiusScalar, affectSelf?, blockInteraction?, knockbackMult?)` | `irons_jewelry:explode` | 触发爆炸（`blockInteraction` 支持 `'none'` / `'block'` / `'mob'` / `'tnt'` / `'trigger'`） |
| `.createItems(itemId, minCount, maxCount, chanceBase, chanceScalar, soundId?)` | `irons_jewelry:create_items` | 按品质缩放概率（`0.01`~`1.0`）生成物品 |
| `.rawAction(jsonLike)` | 任意 | 兜底传入第三方附属自定义 `IAction` JSON |

目标指向辅助方法：`.targetSelf()`、`.targetSelf(boolean)`、`.targetOther()`。

---

## 2. 可热重载的自定义 JS 动作（`irons_jewelry_js:script`）

### 第一步：在 `startup_scripts` 中绑定脚本动作

在材料的 `.action(...)` 或图案词条的 `.overrideAction(...)` 中调用 `.script(...)`：

```js
IronsJewelryEvents.register(event => {
  event.material('mypack:mythril', m => {
    m.tag('c:ingots/mythril')
      .quality(2.4)
      .color('#4fd1e8')
      .metal()
      .action(a => a
        .targetOther()
        .script('mypack:chain_lightning', 4.0, 2.0) // event.value = 4.0 + 2.0 * quality
        .extra('radius', 4)
        .extra('maxTargets', 3)
        .tooltipText('Deals %s Chain Lightning damage', '释放连锁闪电造成 %s 点伤害')
      )
      .displayName('en_us', 'Mythril')
      .displayName('zh_cn', '秘银')
  })
})
```

- `.script(actionId)` / `.script(actionId, baseValue, scalarValue)` / `.script(actionId, baseValue, scalarValue, tooltipKey)`
- `.extra(key, value)` — 附带任意自定义键值参数，供服务端监听读取。
- `.tooltipText(enUs)` / `.tooltipText(enUs, zhCn)` — 内联写入饰品提示栏文案（支持 `%s` 数值占位符）。

### 第二步：在 `server_scripts` 中编写执行逻辑（支持 `/reload` 热更新）

```js
// 按动作 ID 精确监听
IronsJewelryEvents.action('mypack:chain_lightning', event => {
  const target = event.target
  if (!target) return

  const damage = event.value
  const radius = event.getExtraDouble('radius', 3.0)
  const maxTargets = event.getExtraInt('maxTargets', 2)

  target.hurt(event.level.damageSources().lightningBolt(), damage)
  event.player.tell(`触发连锁闪电：伤害 ${damage.toFixed(1)}，范围 ${radius}，最大目标 ${maxTargets}`)
})

// 可选：不传 ID 监听全部脚本动作
IronsJewelryEvents.action(event => {
  console.log(`触发自定义珠宝动作：${event.actionId}`)
})
```

### `JewelryActionEventJS` 成员说明

| 成员 | 类型 | 说明 |
|---|---|---|
| `event.actionId` | `ResourceLocation` | 当前触发的自定义动作 ID |
| `event.level` | `ServerLevel` | 触发所在服务端世界 |
| `event.quality` | `number` | 词条生效品质倍率 |
| `event.value` | `number` | 品质采样数值（`base + scalar * quality`） |
| `event.targetSelf` | `boolean` | 是否指向佩戴者自身 |
| `event.wearer` / `event.player` | `ServerPlayer` | 佩戴饰品的玩家 |
| `event.other` | `Entity \| null` | 交互中的另一方实体 |
| `event.target` | `Entity \| null` | 按 `targetSelf` 自动解析的最终目标实体 |
| `event.extra` | `Map<string, string>` | 全部 `.extra(...)` 只读键值表 |
| `event.getExtra(key, fallback)` | `string` | 读取字符串参数 |
| `event.getExtraDouble(key, fallback)` | `number` | 读取浮点数参数 |
| `event.getExtraInt(key, fallback)` | `number` | 读取整数参数 |

---

## 3. 珠宝工作台合成产出钩子（`IronsJewelryEvents.craftResult`）

桥接本体的 `SetupJewelcraftingResultEvent` 到 `server_scripts`（仅服务端有效非空产出触发，支持修改产出或调用 `event.cancel()` 阻止打造）：

```js
IronsJewelryEvents.craftResult(event => {
  if (event.patternId == 'mypack:thunder_signet') {
    // 按阶段或条件阻止打造
    if (!event.player.stages.has('tier_2')) {
      event.cancel()
      return
    }

    // 或改写成品饰品 ItemStack
    const out = event.result.copy()
    out.setHoverName(Text.aqua('觉醒·雷霆印戒'))
    event.setResult(out)
  }
})
```

### `JewelryCraftResultEventJS` 成员说明

| 成员 | 类型 | 说明 |
|---|---|---|
| `event.patternId` | `ResourceLocation \| null` | 本次打造使用的图案 ID |
| `event.patternHolder` | `Holder<PatternDefinition>` | 图案注册表 Holder |
| `event.player` | `Player` | 操作珠宝工作台的玩家 |
| `event.result` | `ItemStack` | 当前待产出的饰品物品 |
| `event.originalResult` | `ItemStack` | 未被修改前的原始产出物品 |
| `event.setResult(stack)` | `void` | 替换本次打造的成品产出 |
| `event.jewelryData` | `JewelryData` | 当前成品的 `JewelryData` 组件 |
| `event.cancel()` | `void` | 取消本次打造 |
