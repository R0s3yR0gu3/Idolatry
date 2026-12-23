#### Specs

Specs are used for fine-tuning.
It's recommended to start with ready-made specs by copying them from the `default` profile to your own. 
Then, configure only the `placers`.

| Field              | Type                                 | Required | Description                              |
|--------------------|--------------------------------------|----------|------------------------------------------|
| `id`               | string                               | ✅ Yes   | Unique identifier                        |
| `dimensionId`      | string                               | ✅ Yes   | Dimension ID                             |
| `biomeWhiteList`   | string[]                             | ❌ No    | Biome whitelist (empty = all biomes)     |
| `spawnChance`      | number                               | ✅ Yes   | Probability (0-1) that a vein center spawns in this chunk.        |
| `placementHeight`  | [RandomInt](RandomInt.md)            | ✅ Yes   | Height distribution                      |
| `shapeBuilder`     | [ShapeBuilder](ShapeBuilder.md)      | ✅ Yes   | Shape generator                          |
| `composition`      | [ChanceMapping[]](ChanceMapping.md)  | ✅ Yes   | Vein composition                         |
| `variables`        | object                               | ❌ No    | Variables are substituted directly into `chance` (numeric values) and `mapping` (block IDs) by name.               |

Example:

<sub>JSON doesn't support comments. They are used in the documentation for convenience.</sub>
```json
{
  // Unique ID
  "id": "nether-ore",
  // Game dimension
  "dimensionId": "minecraft:nether",
  // Biome list (optional)
  // Absence of the field or an empty array = all biomes
  "biomeWhiteList": [
    "minecraft:birch_forest"
  ],
  // Frequency per chunk
  // 0.5 => On average, 0.5 veins will be generated per chunk (excluding vein size)
  // Uses Poisson distribution
  "spawnChance": 0.5,
  // Vein height generator (see RandomInt)
  "placementHeight": {
    // In this case, a "uniform" distribution from 20 to 100 is used
    "type": "Uniform",
    "min": 20,
    "max": 110
  },
  // Vein shape generator (see ShapeBuilder)
  "shapeBuilder": {
    // In this case, a sphere shape is used
    "type": "Sphere",
    // Vein radius generator (see RandomInt)
    "baseRadius": {
      // In this case, a "volume-balanced" distribution from 2 to 48 is used (see RandomInt)
      "type": "VolumeBalanced",
      "min": 4.0,
      "max": 40.0
    },
    "surfaceNoise": {
      "amplitude": 0.2,
      "scale": 0.1
    }
  },
  // Vein composition
  // The vein consists of components (see ChanceMapping)
  // The higher the component's chance, the more often it is used when building the vein
  // For example, with two components having chances 2 and 4, out of 6 vein blocks, 2 will be from the first component and 4 from the second
  "composition": [
    {
      // Chance for this component
      // Currently use 30%, because primaryChance=30
      "chance": "primaryChance",
      "mapping": {
        // Stone is replaced with gold, becase "primaryOre"="minecraft:gold_ore"
        "minecraft:stone": "primaryOre"
      }
    },
    {
      // Chance for this component
      // Currently use 70%, because secondaryChance=70
      "chance": "secondaryChance",
      "mapping": {
        // Stone is replaced with "minecraft:gravel", becase "secondaryOre"="minecraft:gravel"
        "minecraft:stone": "secondaryOre",
        // Deepslate is replaced with "minecraft:deepslate_gold_ore" (directly set, no variable)
        "minecraft:deepslate": "minecraft:deepslate_gold_ore"
      }
    }
  ],
  "variables": {
    // You can now specify variable values
    "primaryChance": 30, // used in composition[0].chance
    "secondaryChance": 70,// used in composition[1].chance
    "primaryOre": "minecraft:gold_ore",// used in composition[0].mapping value
    "secondaryOre": "minecraft:gravel"
  }
}
```