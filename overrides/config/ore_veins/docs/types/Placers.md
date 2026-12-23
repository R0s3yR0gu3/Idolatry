#### Placers

**Placers** instantiate a `spec` (template) into an actual ore vein.

In practice, you almost never need to redefine the entire structure. **The typical use case is just two overrides:**

1. `spawnChance` — how often the vein appears
2. `variables.primaryOre` (and sometimes `secondaryOre`) — which ore to generate

Everything else (shape, height, composition) comes from the spec.

**Note:** Specs are usually tied to a specific dimension (e.g., overworld vs nether have different height ranges), so make sure your placer uses a spec appropriate for its dimension.


| Field             | Type                                 | Required | Description                                      |
|-------------------|--------------------------------------|----------|--------------------------------------------------|
| `id`              | string                               | ❌ No    | Unique identifier                                |
| `spec`            | string                               | ✅ Yes   | Reference to a `spec`                              |
| `dimensionId`     | string                               | ❌ No    | Dimension ID                                     |
| `biomeWhiteList`  | string[]                             | ❌ No    | Biome whitelist (empty = all biomes)             |
| `spawnChance`     | number                               | ❌ No    | Probability (0-1) that a vein center spawns in this chunk.                |
| `placementHeight` | [RandomInt](RandomInt.md)            | ❌ No    | Height generator for the vein center             |
| `shapeBuilder`    | [ShapeBuilder](ShapeBuilder.md)      | ❌ No    | Shape generator                                  |
| `composition`     | [ChanceMapping[]](ChanceMapping.md)  | ❌ No    | Vein composition                                 |
| `variables`       | object                               | ❌ No    | Overrides and extends variables from the spec    |

**Typical example (what you'll actually write):**

```json
[
  {
    "spec": "overworld-lens",
    "spawnChance": 0.4,
    "variables": {
      "primaryOre": "minecraft:coal_ore",
      "secondaryOre": "minecraft:deepslate_coal_ore",
      "primaryChance": "40"
    }
  }
]
```