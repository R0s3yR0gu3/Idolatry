### RandomFloat / Uniform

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
  "min": 1.5,
  "max": 100
}
// Generates: 1.5, 2, 2.5, ..., 100 with equal probability