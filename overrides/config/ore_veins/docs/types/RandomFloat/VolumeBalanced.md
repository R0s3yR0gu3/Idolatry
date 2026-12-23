### RandomFloat / VolumeBalanced

**Volume-balanced** — generates radius so that the **volume** (`4/3πr³`) is uniformly distributed.

This means:
- Small radius are **very common**
- Large radius are **rare**
- But the **total volume** contributed by small and large spheres is roughly equal

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ Yes | **`VolumeBalanced`** |
| `min` | int | ✅ Yes | Minimum value |
| `max` | int | ✅ Yes | Maximum value |

**Example:**
```json
{
  "type": "VolumeBalanced",
  "min": 1.5,
  "max": 48
}
// Frequent: 1.5-12, medium: 13-30, rare: 31-48