**English** | [简体中文](Home-zh)

# Iron's Jewelry JS (`irons_jewelry_js`)

**Iron's Jewelry JS** is a **KubeJS** addon for **Iron's Gems 'n Jewelry** supporting **Minecraft 1.21.1 (NeoForge / KubeJS 7)** and **Minecraft 26.1.2 (NeoForge / KubeJS 8)**.

It lets modpack developers declare materials, parts, patterns, tags, palettes, and translations directly in KubeJS scripts—and goes beyond pure datapacks by adding custom `JewelryType` items (new Curios slots), `/reload`-able JavaScript trigger actions, jewelcrafting output hooks, runtime item/unlock helpers, and full ProbeJS / VS Code IntelliSense support.

---

## Requirements & Supported Versions

| Minecraft | Loader | Java | KubeJS | Iron's Gems 'n Jewelry |
|---|---|---|---|---|
| `1.21.1` | `NeoForge` | `Java 21` | `KubeJS 7` (`2101.7.x`) | `1.21.1` (`2.x`) |
| `26.1.2` | `NeoForge` | `Java 25` | `KubeJS 8` (`26.1.2-8.x`) | `26.1.2` (`2.x`) |

> **26.1.2 Note**: Vanilla attribute IDs in Minecraft 26.1.2 drop the `generic.` prefix (e.g. use `'minecraft:movement_speed'` and `'minecraft:max_health'` instead of `'minecraft:generic.movement_speed'`). Material `.item()` / `.tag()` automatically output the matching format for each Minecraft version.

---

## Feature Overview

- **Declarative Data Registration (`IronsJewelryEvents.register` & `IronsJewelryEvents.serverData`)**
  - Define or override materials, parts, patterns, and material/pattern tags with fluent JavaScript builders.
  - High-priority `LAST` virtual datapack generation lets you override built-in `irons_jewelry` definitions and tweak balance live via `/reload`.
  - Optional `event.exportGeneratedJson(true)` writes generated JSONs into `kubejs/exported/irons_jewelry_js/` for easy inspection.
- **Zero-Art Automatic 7×1 Palettes & Inline Localization**
  - Call `.color('#4fd1e8')` or `.paletteColors([...])` on a material to automatically generate a hue-shifted 7×1 palette PNG on the client—no manual image editing required.
  - Call `.displayName('en_us', '...')` / `.displayName('zh_cn', '...')` directly on materials, parts, patterns, and custom script actions.
- **Custom Jewelry Types (`StartupEvents.registry('item', ...)`)**
  - Register new wearable jewelry item types beyond Rings and Necklaces (e.g., Bracelets, Charms, Belts) using `event.create('mypack:bracelet', 'irons_jewelry:jewelry')`.
  - Automatically creates the `CurioBaseItem`, registers `irons_jewelry:jewelry_type`, emits an `atlas_api:dynamic_model` item model, and adds the item to `#curios:<slot>`.
- **Reloadable Scripted Actions (`irons_jewelry_js:script` & `IronsJewelryEvents.action`)**
  - Bind custom KubeJS logic to any trigger bonus (`on_attack`, `on_take_damage`, `on_projectile_hit`, `on_shield_block`) with quality-scaled values, arbitrary `.extra(key, value)` parameters, and inline tooltips—and hot-reload action code via `/reload`.
- **Jewelcrafting Result Hook (`IronsJewelryEvents.craftResult`)**
  - Inspect the player, pattern, and resulting `ItemStack`, modify or replace the output, or call `event.cancel()` to block crafting.
- **Runtime Helper Binding (`IronsJewelry.*`)**
  - Construct finished jewelry items, example items, and pattern scrolls; replace individual part materials while keeping enchantments/components; unlock, check, or clear player patterns with client sync; query equipped jewelry, bonuses, and all registries.
- **ProbeJS & VS Code IntelliSense**
  - Annotated with KubeJS 7 / Rhino `@Info`, `@Param`, `@ReturnsSelf`, `@HideFromJS`, compiled with `-parameters`, and bundled with `probejs.documents.txt` + `docs/irons_jewelry_js.d.ts`.

---

## Documentation Pages

- [Materials, Parts & Patterns](Materials-Parts-Patterns) — Full builder reference (`IronsJewelryEvents.register`, `serverData`, tags, palettes, overrides)
- [Custom Jewelry Types](Custom-Jewelry-Types) — Registering new Curios jewelry types and dynamic models
- [Scripted Actions & Crafting Hooks](Scripted-Actions-and-Hooks) — Built-in actions, `irons_jewelry_js:script`, `IronsJewelryEvents.action`, and `craftResult`
- [Runtime API & ProbeJS](Runtime-API-and-ProbeJS) — All `IronsJewelry.*` runtime helpers, ProbeJS setup, and JSON export debugging

---

## Quick Start

### `kubejs/startup_scripts/irons_jewelry.js`

```js
// 1. Register a custom jewelry type (optional)
StartupEvents.registry('item', event => {
  event.create('mypack:bracelet', 'irons_jewelry:jewelry')
    .curioSlot('bracelet')
    .thirdPersonScale(0.45)
    .displayName('Jewelry Bracelet')
})

// 2. Register materials, parts, and patterns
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
// Handle the custom action (supports /reload)
IronsJewelryEvents.action('mypack:chain_lightning', event => {
  const target = event.target
  if (!target) return
  target.hurt(event.level.damageSources().lightningBolt(), event.value)
})

// Hook jewelcrafting table results
IronsJewelryEvents.craftResult(event => {
  if (event.patternId == 'mypack:thunder_signet') {
    // Modify event.result or call event.cancel()
  }
})
```
