**English** | [简体中文](Materials-Parts-Patterns-zh)

# Materials, Parts & Patterns

Use `IronsJewelryEvents.register` in `kubejs/startup_scripts/` to register materials, parts, patterns, dynamic palettes, and translations on both client and server.

Use `IronsJewelryEvents.serverData` in `kubejs/server_scripts/` to override values or append tags that take effect immediately on `/reload` (note: client-side palettes and lang entries must be declared in `startup_scripts`).

---

## Event Methods (`IronsJewelryRegisterEventJS`)

| Method | Description |
|---|---|
| `event.material(id, builder => ...)` | Register or override a jewelry material (default namespace `kubejs`) |
| `event.disableMaterial(id)` | Override an existing material and omit its `ingredient` field to disable it in-game |
| `event.part(id, builder => ...)` | Register or override a jewelry part |
| `event.pattern(id, builder => ...)` | Register or override a jewelry pattern (blueprint) |
| `event.addMaterialToTag(tagId, ...materialIds)` | Append materials to a material tag (`replace: false`, merged with base mod) |
| `event.addPatternToTag(tagId, ...patternIds)` | Append patterns to a pattern tag (`replace: false`, merged with base mod) |
| `event.blacklistMaterialLoot(...materialIds)` | Shortcut for `addMaterialToTag('irons_jewelry:jewelry_loot_blacklist', ...)` |
| `event.exportGeneratedJson(true)` | Also write generated datapack JSON files to `kubejs/exported/irons_jewelry_js/` |

---

## `MaterialBuilder`

```js
IronsJewelryEvents.register(event => {
  event.material('mypack:mythril', m => {
    m.tag('c:ingots/mythril')        // or m.item('minecraft:echo_shard')
      .quality(2.4)
      .color('#4fd1e8')              // auto-generates 7x1 hue-shifted palette PNG
      .metal()                       // adds to #irons_jewelry:metal
      .attribute('minecraft:generic.movement_speed', 0.06, 'add_multiplied_base')
      .positiveEffect('minecraft:haste')
      .negativeEffect('minecraft:slowness')
      .action(a => a.ignite(80, 20))
      .displayName('en_us', 'Mythril')
      .displayName('zh_cn', '秘银')
  })

  // Disable a built-in material
  event.disableMaterial('irons_jewelry:copper')
})
```

### Key Methods

- **Ingredient**:
  - `.item(itemOrTag)` — Item ID (e.g. `'minecraft:echo_shard'`) or `#tag` (e.g. `'#c:ingots/mythril'`). Automatically emits `{"item"/"tag"}` JSON on 1.21.1 and native string Ingredient format on 26.1.2. Empty string disables the material.
  - `.tag(itemTag)` — Item tag without leading `#` (e.g. `'c:ingots/mythril'`).
  - `.ingredient(rawJson)` — Raw Minecraft/NeoForge Ingredient JSON (on 26.1.2, legacy single-key `{ item: '...' }` / `{ tag: '...' }` objects are automatically converted to native strings).
  - `.disable()` — Omit `ingredient` so the material is disabled.
- **Quality & Palette**:
  - `.quality(double)` — Base quality multiplier (default `1.0`).
  - `.palette(location)` — Reuse an existing 7×1 palette texture, e.g. `'irons_jewelry:palettes/diamond'`.
  - `.color(hexOrInt)` — Automatically generate a 7×1 hue-shifted palette PNG from a single base color (`'#4fd1e8'`, `'0x4fd1e8'`, color name, or RGB integer).
  - `.paletteColors([c0, c1, ...])` — Generate a 7×1 palette PNG interpolated across your own dark-to-light color stops.
- **Bonus Parameters**:
  - `.attribute(attributeId, amount, operation?)` — Sets `irons_jewelry:attribute`. Operations: `'add_value'` (default, alias `'addition'`), `'add_multiplied_base'` (alias `'multiply_base'`), `'add_multiplied_total'` (alias `'multiply_total'`).
  - `.positiveEffect(effectId)` — Sets `irons_jewelry:positive_effect`.
  - `.negativeEffect(effectId)` — Sets `irons_jewelry:negative_effect`.
  - `.action(a => ...)` — Sets `irons_jewelry:action` (see [Scripted Actions & Hooks](Scripted-Actions-and-Hooks)).
  - `.parameter(parameterTypeId, jsonLike)` — Generic escape hatch for third-party `IBonusParameterType` entries.
- **Tags, Localization & Raw Patching**:
  - `.metal()` / `.gem()` / `.blacklistLoot()` / `.materialTag(tagId)`
  - `.descriptionId(key)` / `.displayName(enUs)` / `.displayName(langCode, text)` / `.lang(langCode, text)`
  - `.mergeJson(patchObject)` — Deep-merge arbitrary raw JSON fields into the final material JSON.

---

## `PartBuilder`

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

### Key Methods

- `.metalOnly()` / `.gemOnly()` / `.metalOrGem()` — Preset allowed material pools.
- `.allowedMaterials(spec)` — Accepts a `#tag` string (e.g. `'#irons_jewelry:gem'`), single material ID, or array of material IDs (`['irons_jewelry:ruby', 'mypack:mythril']`).
- `.baseTexture(location)` — Texture path under `assets/<ns>/textures/<path>.png` (without `textures/` or `.png`).
- `.paletteKey(location)` — Reference palette used for pixel recoloring (default `'irons_jewelry:palettes/gold'`).
- `.descriptionId(key)` / `.displayName(...)` / `.lang(...)` / `.mergeJson(...)`.

---

## `PatternBuilder`, `PatternPartBuilder` & `BonusSpecBuilder`

```js
IronsJewelryEvents.register(event => {
  event.pattern('mypack:thunder_signet', p => {
    p.ring() // or p.necklace() or p.type('mypack:bracelet')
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

### `PatternBuilder` Methods

- **Type & Quality**: `.ring()`, `.necklace()`, `.type(jewelryTypeId)`, `.partForQuality(partId)`, `.qualityMultiplier(double)`.
- **Unlocking**: `.unlockedByDefault(boolean)`, `.lockedByDefault()`.
- **Parts**: `.part(partId, materialCost, configurator?)`, `.addPart(partId, materialCost)`.
- **Loot & Villager Pools**:
  - `.defaultPattern()` -> `#irons_jewelry:default_patterns`
  - `.genericLoot()` -> `#irons_jewelry:generic_lootable`
  - `.highQualityLoot()` -> `#irons_jewelry:high_quality_lootable`
  - `.netherLoot()` -> `#irons_jewelry:nether_lootable`
  - `.traderSellable()` -> `#irons_jewelry:trader_sellable`
  - `.wanderingTraderSellable()` -> `#irons_jewelry:wandering_trader_sellable_patterns`
  - `.patternTag(tagId)`
- **Localization & Raw Patching**: `.descriptionId(...)`, `.displayName(...)` (automatically falls back to `<descriptionId>.item` for crafted item names), `.itemDisplayName(enUs)` / `.itemDisplayName(langCode, format)` (custom crafted item format string with `%s` material placeholder, e.g. `'%s Thunder Signet'`), `.lang(...)`, `.mergeJson(...)`.

### `PatternPartBuilder` Bonus Shortcuts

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
- `.bonus(bonusTypeId, bonus => ...)` — Generic bonus entry for any built-in or addon `BonusType`.

### `BonusSpecBuilder` Methods

- `.qualityMultiplier(double)`
- `.cooldown(baseTicks, scalarTicks?, minTicks?, maxTicks?)`
- `.overrideAttribute(attributeId, amount, operation)` — Fixed attribute override independent of chosen material.
- `.overridePositiveEffect(effectId)` / `.overrideNegativeEffect(effectId)`
- `.overrideAction(a => ...)` — Fixed action override (supports both built-in actions and `irons_jewelry_js:script`).
- `.overrideParameter(parameterTypeId, jsonLike)`

---

## Live `/reload` Overrides (`IronsJewelryEvents.serverData`)

In `kubejs/server_scripts/`:

```js
IronsJewelryEvents.serverData(event => {
  event.blacklistMaterialLoot('irons_jewelry:allthemodium', 'irons_jewelry:unobtainium')
  event.addPatternToTag('irons_jewelry:high_quality_lootable', 'mypack:thunder_signet')
})
```

Changes in `serverData` apply immediately when running `/reload`.
