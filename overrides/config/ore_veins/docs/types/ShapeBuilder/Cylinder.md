## ShapeBuilder / Cylinder

**Cylindrical vein** — forms a vertical cylinder that can taper/widen upward.

| Field | Type | Required | Description                                                                                                                                                     |
|-------|------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | string | ✅ Yes | **`Cylinder`**                                                                                                                                                  |
| `baseRadius` | [RandomFloat](../RandomInt.md) | ✅ Yes | Sets the primary horizontal radius of the cylinder at its midpoint; defines how wide the ore vein appears when viewed from above.                               |
| `bottomScale` | [RandomFloat](../RandomInt.md) | ❌ No | Scales the radius at the bottom of the cylinder relative to the baseRadius; useful for creating asymmetric, inverted, or irregular tube shapes.       |
| `topScale` | [RandomFloat](../RandomInt.md) | ❌ No | Scales the radius at the top of the cylinder relative to the baseRadius; values >1 create a funnel shape, <1 create a narrowing upward taper.                   |
| `depth` | [RandomInt](../RandomInt.md) | ✅ Yes | Defines the cylinder's vertical height (Y‑axis extent)                         |
| `radialNoise` | [NoiseConfig](../NoiseConfig.md) | ❌ No | Creates wavy, irregular edges along the cylinder's horizontal cross-section, making the outline look naturally eroded or organic rather than perfectly circular. |
| `heightNoise` | [NoiseConfig](../NoiseConfig.md) | ❌ No | Adds vertical undulations to the cylinder's top and bottom surfaces, simulating layered deposition, erosion, or uneven growth along the height.                 |
| `bendNoise` | [NoiseConfig](../NoiseConfig.md) | ❌ No | Gradually curves and bends the cylinder's central axis in 3D space, creating winding, meandering veins instead of straight vertical tunnels.          |
| `filters` | [VoxelFilter](../VoxelFilter.md) | ❌ No |                                                                                                                                                                 |

**Example:**
```json
{
    "type": "Cylinder",
    "baseRadius": {
        "type": "AreaBalanced",
        "min": 10.0,
        "max": 12.0
    },
    "bottomScale": {
        "type": "Const",
        "value": 0.1
    },
    "depth": {
        "type": "Const",
        "value": 192
    },
    "bendNoise": {
        "amplitude": 5.0,
        "scale": 0.01
    }
}
// Cylinder with radius 10-12 at top, and about 1 at bottom (bottomScale=0.1)
// Height always 192
// Cylinder bends strongly along the vertical 