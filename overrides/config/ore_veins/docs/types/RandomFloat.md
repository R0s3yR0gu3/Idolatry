# RandomFloat

Float generators work identically to their Int counterparts, but with decimal values.
Use them when you need finer control over radius, scale, or other continuous parameters.

Float generators for vein parameters. Used in:
- `placementHeight` — generation height (Y-coordinate)
- `shapeBuilder.baseRadius` — vein radius in `Cylinder` builder
- `shapeBuilder.verticalScale` — vein vertical radius factor in `Sphere` builder
- `shapeBuilder.surfaceNoise.amplitude` — noise strength in `Shpere` builder


| If you need...                      | Use                              | Example                                                        |
|-------------------------------------|----------------------------------|----------------------------------------------------------------|
| Equally probable values             | [Uniform](RandomInt/Uniform.md)  | `{ "type": "Uniform", "min": 2.5, "max": 11.0 }`               |
| A specific fixed value              | [Const](RandomInt/Const.md)      | `{ "type": "Const", "value": 1.5 }`                            |
| Smaller values more often than larger ones | [AreaBalanced](RandomInt/AreaBalanced.md) | `{ "type": "AreaBalanced", "min": 1.0, "max": 2.0 }`           |
| Predominantly small values          | [VolumeBalanced](RandomInt/VolumeBalanced.md) | `{ "type": "VolumeBalanced", "min": 2.0, "max": 48.0 }`        |
| Precise distribution tuning         | [PowerLaw](RandomInt/PowerLaw.md)      | `{ "type": "PowerLaw", "min": 2.5, "max": 3.0, "power": 0.7 }` |

## Selection Tips

1. **For height (`placementHeight`)** — use [Uniform](RandomFloat/Uniform.md)
2. **For vein radius (`shapeBuilder.baseRadius`)** — start with [AreaBalanced](RandomFloat/AreaBalanced.md)
3. **For precise tuning** — switch to [PowerLaw](RandomFloat/PowerLaw.md)
4. **For constants** — use [Const](RandomFloat/Const.md)

All distributions guarantee that the result will be between `min` and `max` inclusive.