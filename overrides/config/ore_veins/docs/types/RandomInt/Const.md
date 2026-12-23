### RandomInt / Const

**Constant value** — always returns the same number.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | ✅ Yes | **`Const`** |
| `value` | int | ✅ Yes | Single value |

**Example:**
```json
{
  "type": "Const",
  "value": 64
}
// Always: 64