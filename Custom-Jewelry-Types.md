**English** | [简体中文](Custom-Jewelry-Types-zh)

# Custom Jewelry Types

Pure datapacks for **Iron's Gems 'n Jewelry** are limited to the two built-in `JewelryType` registrations (`irons_jewelry:ring` and `irons_jewelry:necklace`).

**Iron's Jewelry JS** registers a custom KubeJS item builder type (`irons_jewelry:jewelry`) so you can create entirely new wearable jewelry categories—such as bracelets, charms, belts, or crowns—using any Curios slot.

---

## 1. Registering a New Jewelry Item & Type

In `kubejs/startup_scripts/irons_jewelry.js`:

```js
StartupEvents.registry('item', event => {
  event.create('mypack:bracelet', 'irons_jewelry:jewelry')
    .curioSlot('bracelet')       // Equip in Curios 'bracelet' slot
    .thirdPersonScale(0.45)      // Optional third-person right-hand display scale
    .displayName('Jewelry Bracelet')
})
```

### What happens automatically?

1. **Item Registration**: Registers a `CurioBaseItem` (max stack size `1`) bound to your specified `curioSlot`.
2. **`JewelryType` Registration**: Registers a matching `irons_jewelry:jewelry_type` entry during NeoForge `RegisterEvent` (default ID equals the item ID, e.g. `mypack:bracelet`).
3. **Dynamic Model**: Automatically generates the Atlas API dynamic jewelry model assets without manually creating JSONs (`models/item/<path>.json` on 1.21.1; both `items/<path>.json` with `type: "atlas_api:dynamic_model"` and `models/item/<path>.json` inheriting `irons_jewelry:item/builtin` on 26.1.2).
4. **Curios Slot Tag**: Automatically emits `data/curios/tags/item/<curioSlot>.json` (`replace: false`) so the item is immediately equippable in that Curios slot.

---

## 2. `JewelryItemBuilder` Methods

`JewelryItemBuilder` extends KubeJS's standard `ItemBuilder`, so all standard item builder methods (`.displayName(...)`, `.rarity(...)`, `.fireResistant(true)`, etc.) remain available alongside:

| Method | Default | Description |
|---|---|---|
| `.curioSlot(slotIdentifier)` | `'ring'` | Target Curios slot ID (e.g. `'bracelet'`, `'charm'`, `'belt'`, `'head'`, `'back'`) |
| `.jewelryTypeId(typeId)` | Item ID | Override the `irons_jewelry:jewelry_type` registry ID if you want it to differ from the item ID |
| `.autoCurioTag(boolean)` | `true` | Whether to automatically add this item to `#curios:<curioSlot>` |
| `.thirdPersonScale(double)` | *unset* | Adds a `thirdperson_righthand` display transform with uniform scale |

> **Tip**: Make sure the chosen Curios slot (`bracelet`, `charm`, etc.) is enabled in your pack's Curios configuration or datapack so players have that slot available in the Curios UI.

---

## 3. Using Your Custom Type in a Pattern

Reference your new `JewelryType` ID via `.type('mypack:bracelet')` inside `IronsJewelryEvents.register`:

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
