**English** | [简体中文](Runtime-API-and-ProbeJS-zh)

# Runtime API (`IronsJewelry.*`) & ProbeJS

## 1. Global Runtime Helper (`IronsJewelry`)

The global binding `IronsJewelry` is available across KubeJS scripts. Any method expecting `accessProvider` accepts a `Level`, `MinecraftServer`, `Player`, or `RegistryAccess`.

### Creating & Modifying Jewelry Items

| Method | Return | Description |
|---|---|---|
| `IronsJewelry.create(accessProvider, patternId, partMaterials?)` | `ItemStack` | Create a real jewelry item for `patternId`. Unspecified parts automatically pick the first valid enabled material. |
| `IronsJewelry.createExample(accessProvider, patternId)` | `ItemStack` | Create the mod's default example jewelry item for `patternId`. |
| `IronsJewelry.createPatternScroll(accessProvider, patternId)` | `ItemStack` | Create a learnable pattern scroll (`irons_jewelry:recipe`) for `patternId`. |
| `IronsJewelry.replacePartMaterial(accessProvider, stack, partId, materialId)` | `ItemStack` | Return a 1-count copy with one part replaced, preserving custom name, enchantments, and other components (returns empty if invalid). |
| `IronsJewelry.isJewelry(stack)` | `boolean` | Check whether `stack` has valid `JewelryData`. |
| `IronsJewelry.getData(stack)` | `JewelryData` | Read the `JewelryData` component (`JewelryData.NONE` if absent). |
| `IronsJewelry.getPatternId(stack)` | `string \| null` | Get the pattern ID string of a jewelry item. |
| `IronsJewelry.getPartMaterials(stack)` | `Map<string, string>` | Map of `partId -> materialId` on a jewelry item. |
| `IronsJewelry.getMaterialForItem(accessProvider, stack)` | `string \| null` | Look up which enabled jewelry material matches a raw ingredient `ItemStack`. |

### Player Pattern Unlocks & Equipped Inspection

| Method | Return | Description |
|---|---|---|
| `IronsJewelry.unlockPattern(player, patternId)` | `boolean` | Unlock a pattern for `player` and sync to client (returns `true` if newly unlocked). |
| `IronsJewelry.unlockAllPatterns(player)` | `number` | Unlock all registered patterns and sync to client (returns count newly unlocked). |
| `IronsJewelry.hasUnlockedPattern(player, patternId)` | `boolean` | Check whether `player` has learned `patternId`. |
| `IronsJewelry.getUnlockedPatterns(player)` | `List<string>` | List all learned pattern IDs for `player`. |
| `IronsJewelry.clearUnlockedPatterns(player)` | `void` | Clear all learned patterns and sync to client. |
| `IronsJewelry.getEquippedJewelry(player)` | `List<ItemStack>` | List all valid jewelry stacks currently equipped in Curios slots. |
| `IronsJewelry.getEquippedBonuses(player)` | `List<BonusInstance>` | List all active `BonusInstance` entries across equipped jewelry. |

### Registry Queries

| Method | Return | Description |
|---|---|---|
| `IronsJewelry.getMaterialIds(accessProvider)` | `List<string>` | All registered material IDs (sorted) |
| `IronsJewelry.getEnabledMaterialIds(accessProvider)` | `List<string>` | Enabled material IDs with valid ingredients (sorted) |
| `IronsJewelry.getPartIds(accessProvider)` | `List<string>` | All registered part IDs (sorted) |
| `IronsJewelry.getPatternIds(accessProvider)` | `List<string>` | All registered pattern IDs (sorted) |
| `IronsJewelry.getJewelryTypeIds()` | `List<string>` | All registered `JewelryType` IDs |
| `IronsJewelry.getActionIds()` | `List<string>` | All registered `IAction` codec IDs |
| `IronsJewelry.getBonusTypeIds()` | `List<string>` | All registered `BonusType` IDs |

### Example Usage

```js
PlayerEvents.loggedIn(event => {
  IronsJewelry.unlockPattern(event.player, 'mypack:thunder_signet')

  const ring = IronsJewelry.create(event.level, 'irons_jewelry:gemset_ring', {
    'irons_jewelry:band_gem': 'irons_jewelry:gold',
    'irons_jewelry:gem_round': 'irons_jewelry:ruby'
  })

  // Upgrade just the gem part while keeping enchantments & custom name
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

## 2. ProbeJS & VS Code IntelliSense

**Iron's Jewelry JS** requires no hard dependency on ProbeJS while shipping full two-layer typings support:

1. **KubeJS 7 / ProbeJS 7 & 8 Dynamic Scanning**:
   - Compiled with `-parameters` so real Java parameter names are preserved in bytecode.
   - Annotated with `@Info`, `@Param`, `@ReturnsSelf`, and `@HideFromJS` across all events, builders, and `IronsJewelry` helpers.
   - Run `/probejs dump` in-game to generate full documented completions automatically.
2. **Bundled Static Declarations**:
   - Ships `probejs.documents.txt` pointing to `docs/irons_jewelry_js.d.ts` inside the mod JAR, including string-literal autocomplete unions for all built-in materials, parts, patterns, palettes, base textures, bonus types, tags, and attribute operations.

---

## 3. Debugging Generated Datapacks

Enable JSON export inside `IronsJewelryEvents.register` or `IronsJewelryEvents.serverData`:

```js
IronsJewelryEvents.register(event => {
  event.exportGeneratedJson(true)
  // ...
})
```

Every emitted material, part, pattern, and tag JSON is mirrored neatly into:

```text
kubejs/exported/irons_jewelry_js/data/<namespace>/...
```
