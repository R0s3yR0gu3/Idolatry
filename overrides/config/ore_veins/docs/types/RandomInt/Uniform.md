### RandomInt / Uniform

**Uniform distribution** — all values from `min` to `max` are equally probable.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ Yes | **`Uniform`** |
| `min` | int | ✅ Yes | Minimum value (inclusive) |
| `max` | int | ✅ Yes | Maximum value (inclusive) |

**Example:**
```json
{
  "type": "Uniform",
  "min": 20,
  "max": 100
}
// Generates: 20, 21, 22, ..., 100 with equal probability