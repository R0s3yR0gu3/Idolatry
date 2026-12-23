### NoiseConfig

Adds noise-based deformation to shapes. Used in `ShapeBuilder` to create natural, organic variation.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `amplitude` | float | ❌ No | Maximum deformation strength. Default: `0.5` |
| `scale` | float | ❌ No | Noise frequency (lower = smoother, higher = more detailed). Default: `0.05` |
| `offset` | float | ❌ No | Shifts the noise threshold. Default: `0.0` |

**How it works:**

- **`amplitude`** — controls how far the shape deviates from the original. Higher values = more distortion.
- **`scale`** — controls the "roughness". Low scale = smooth waves, high scale = noisy detail.
- **`offset`** — shifts the noise center. Can be used to bias the deformation.

**Example (Surface Noise):**
```json
{
  "surfaceNoise": {
    "amplitude": 0.2,
    "scale": 0.1,
    "offset": 0.0
  }
}
// Adds 20% surface deformation with medium frequency