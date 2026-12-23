# Removals

**Removals** указывает какие руды удалить из ванильной генерации.  


## Описание

| имя                | тип      | обязательно |  описание                                          |
|--------------------|----------|-------------|----------------------------------------------------|
| **dimensionId**    | string  | ✅ Да        | размерность игры                                   |
| **blocksToRemove** | string[]| ✅ Да        | список блоков, для удаления из ванильной генерации |
| **biomeWhiteList** | string[]   | ❌ Нет       | Белый список биомов (пусто = все биомы)            |





**Пример:**
```json
{
  "dimensionId": "minecraft:overworld",
  "blocksToRemove": ["minecraft:iron_ore", "minecraft:gold_ore"]
}
// Ванильный генератор больше не создает железо и золото
```

**Пример:**
```json
{
  "dimensionId": "minecraft:overworld",
  "blocksToRemove": ["minecraft:copper_ore"],
  "biomeWhiteList": ["minecraft:birch_forest", "minecraft:dark_forest"]
}
// Ванильный генератор больше не создает медь в конкретных биомах
```