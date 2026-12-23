### RandomFloat / AreaBalanced

**Area-balanced** — strong predominance of small values.  
Ideal for cylinder radius — mostly small, rarely large.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ Yes | **`AreaBalanced`** |
| `min` | int | ✅ Yes | Minimum value |
| `max` | int | ✅ Yes | Maximum value |

**Example:**
```json
{
  "type": "AreaBalanced",
  "min": 1.5,
  "max": 48
}
// Frequent: 1.5-8, rare: 9-48