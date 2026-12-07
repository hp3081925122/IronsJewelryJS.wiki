**English** | [简体中文](Scripted-Actions-and-Hooks-zh)

# Scripted Actions & Crafting Hooks

## 1. Built-in Actions (`ActionSpecBuilder`)

Both `material.action(a => ...)` and `bonus.overrideAction(a => ...)` expose all 8 built-in `irons_jewelry` actions plus the custom `irons_jewelry_js:script` action:

| Method | Action Type | Notes |
|---|---|---|
| `.ignite(baseTicks, scalarTicks?)` | `irons_jewelry:ignite` | Ignites target for `base + scalar * quality` ticks |
| `.knockback(baseStrength, scalarStrength?)` | `irons_jewelry:knockback` | Knocks back target |
| `.heal(baseAmount, scalarAmount?)` | `irons_jewelry:heal` | Heals entity (automatically sets `targetSelf = true`) |
| `.applyFreeze(baseTicks, scalarTicks?)` | `irons_jewelry:apply_freeze` | Applies powder-snow freeze ticks |
| `.applyDamage(base, scalar, damageType?)` | `irons_jewelry:apply_damage` | Deals damage (default `'minecraft:thorns'`) |
| `.applyEffect(effectId, durBase, durScalar, ampBase, ampScalar, maxAmp?)` | `irons_jewelry:apply_effect` | Applies mob effect with optional max amplifier |
| `.explode(radiusBase, radiusScalar, affectSelf?, blockInteraction?, knockbackMult?)` | `irons_jewelry:explode` | Triggers explosion (`blockInteraction`: `'none'` / `'block'` / `'mob'` / `'tnt'` / `'trigger'`) |
| `.createItems(itemId, minCount, maxCount, chanceBase, chanceScalar, soundId?)` | `irons_jewelry:create_items` | Spawns items with quality-scaled chance (`0.01`–`1.0`) |
| `.rawAction(jsonLike)` | *any* | Escape hatch for third-party `IAction` codecs |

Target selection helpers: `.targetSelf()`, `.targetSelf(boolean)`, `.targetOther()`.

---

## 2. Reloadable Custom JS Actions (`irons_jewelry_js:script`)

### Step 1: Bind a script action in `startup_scripts`

Attach `.script(...)` inside a material's `.action(...)` or a pattern bonus's `.overrideAction(...)`:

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
- `.extra(key, value)` — Attaches arbitrary key-value metadata passed into the server event.
- `.tooltipText(enUs)` / `.tooltipText(enUs, zhCn)` — Inline localization for the action tooltip (supports `%s` placeholder formatted from the sampled value).

### Step 2: Handle execution in `server_scripts` (hot-reloadable via `/reload`)

```js
// Targeted listener by action ID
IronsJewelryEvents.action('mypack:chain_lightning', event => {
  const target = event.target
  if (!target) return

  const damage = event.value
  const radius = event.getExtraDouble('radius', 3.0)
  const maxTargets = event.getExtraInt('maxTargets', 2)

  target.hurt(event.level.damageSources().lightningBolt(), damage)
  event.player.tell(`Chain Lightning: ${damage.toFixed(1)} dmg, radius ${radius}, max ${maxTargets}`)
})

// Optional global catch-all listener (omits actionId)
IronsJewelryEvents.action(event => {
  console.log(`Triggered custom jewelry action: ${event.actionId}`)
})
```

### `JewelryActionEventJS` Properties & Methods

| Member | Type | Description |
|---|---|---|
| `event.actionId` | `ResourceLocation` | Triggered custom action ID |
| `event.level` | `ServerLevel` | Server level where the action fired |
| `event.quality` | `number` | Effective quality multiplier |
| `event.value` | `number` | Quality-sampled value (`base + scalar * quality`) |
| `event.targetSelf` | `boolean` | Whether `targetSelf` was configured |
| `event.wearer` / `event.player` | `ServerPlayer` | Player wearing the jewelry |
| `event.other` | `Entity \| null` | The other entity involved in the trigger |
| `event.target` | `Entity \| null` | Resolved target (`wearer` if `targetSelf`, else `other`) |
| `event.extra` | `Map<string, string>` | Read-only map of all `.extra(...)` parameters |
| `event.getExtra(key, fallback)` | `string` | Read string parameter with default |
| `event.getExtraDouble(key, fallback)` | `number` | Parse double parameter with default |
| `event.getExtraInt(key, fallback)` | `number` | Parse integer parameter with default |

---

## 3. Jewelcrafting Output Hook (`IronsJewelryEvents.craftResult`)

Bridges NeoForge's `SetupJewelcraftingResultEvent` directly into `server_scripts` (server-side only, fires for non-empty outputs, cancellable):

```js
IronsJewelryEvents.craftResult(event => {
  if (event.patternId == 'mypack:thunder_signet') {
    // Gate crafting by player condition
    if (!event.player.stages.has('tier_2')) {
      event.cancel()
      return
    }

    // Or modify / replace the crafted jewelry ItemStack
    const out = event.result.copy()
    out.setHoverName(Text.aqua('Awakened Thunder Signet'))
    event.setResult(out)
  }
})
```

### `JewelryCraftResultEventJS` Members

| Member | Type | Description |
|---|---|---|
| `event.patternId` | `ResourceLocation \| null` | Crafted pattern resource ID |
| `event.patternHolder` | `Holder<PatternDefinition>` | Backing pattern registry holder |
| `event.player` | `Player` | Player crafting at the Jewelcrafting Station |
| `event.result` | `ItemStack` | Current output stack |
| `event.originalResult` | `ItemStack` | Original unmodified output stack |
| `event.setResult(stack)` | `void` | Replace the crafted output stack |
| `event.jewelryData` | `JewelryData` | `JewelryData` component of the current result |
| `event.cancel()` | `void` | Cancel crafting (clears output) |
