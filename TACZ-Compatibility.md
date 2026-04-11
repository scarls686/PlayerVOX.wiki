# TACZ Compatibility

PlayerVOX optionally integrates with [TACZ (Timeless and Classics Zero)](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero). If TACZ is not installed, these triggers are simply unavailable — no errors occur.

## TACZ Triggers

### `tacz_shoot`
Fires when the player shoots a gun.

| Condition | Type | Description |
|-----------|------|-------------|
| `gun_id` | string | Gun item ID (e.g. `"tacz:ak47"`). Omit to match any gun. |

### `tacz_reload`
Fires when the player reloads a gun.

| Condition | Type | Description |
|-----------|------|-------------|
| `gun_id` | string | Gun item ID. |

### `tacz_draw`
Fires when the player draws (equips) a gun.

| Condition | Type | Description |
|-----------|------|-------------|
| `gun_id` | string | Gun item ID. |

### `tacz_melee`
Fires when the player performs a melee attack with a gun.

| Condition | Type | Description |
|-----------|------|-------------|
| `gun_id` | string | Gun item ID. |

### `tacz_kill`
Fires when the player kills an entity with a gun.

| Condition | Type | Description |
|-----------|------|-------------|
| `gun_id` | string | Gun item ID. |
| `target_type` | string | Entity type ID (e.g. `"minecraft:zombie"`). |
| `target_is_player` | boolean | `true` to match only player kills. |

## gun_id Format

Gun IDs follow the standard `namespace:path` format. You can find the ID of a gun by checking the TACZ gun pack or using the `/tacz` command in-game.

**Example:** `"tacz:ak47"`, `"tacz:m4a1"`

## Example

```json
{
  "trigger": "tacz_kill",
  "cooldown": 40,
  "entries": [
    { "conditions": { "target_is_player": true }, "sound": "my_pack:kill_player", "weight": 1 },
    { "conditions": { "gun_id": "tacz:ak47" },    "sound": "my_pack:kill_ak47",   "weight": 1 },
    { "conditions": {},                            "sound": "my_pack:kill_1", "weight": 1 }
  ]
}
```

---

# TACZ 兼容

PlayerVOX 可选接入 [TACZ（Timeless and Classics Zero）](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero)。若未安装 TACZ，这些触发器不可用，不会报错。

## TACZ 触发器

### `tacz_shoot`
玩家开枪时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `gun_id` | string | 枪械物品 ID（如 `"tacz:ak47"`）。省略则匹配所有枪械。 |

### `tacz_reload`
玩家换弹时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `gun_id` | string | 枪械物品 ID。 |

### `tacz_draw`
玩家拔枪（装备枪械）时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `gun_id` | string | 枪械物品 ID。 |

### `tacz_melee`
玩家用枪进行近战攻击时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `gun_id` | string | 枪械物品 ID。 |

### `tacz_kill`
玩家用枪击杀实体时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `gun_id` | string | 枪械物品 ID。 |
| `target_type` | string | 实体类型 ID（如 `"minecraft:zombie"`）。 |
| `target_is_player` | boolean | `true` 仅匹配玩家击杀。 |

## gun_id 格式

枪械 ID 遵循标准 `命名空间:路径` 格式，可在 TACZ 枪械包中查找，或在游戏内通过 `/tacz` 命令确认。

**示例：** `"tacz:ak47"`、`"tacz:m4a1"`

## 示例

```json
{
  "trigger": "tacz_kill",
  "cooldown": 40,
  "entries": [
    { "conditions": { "target_is_player": true }, "sound": "my_pack:kill_player", "weight": 1 },
    { "conditions": { "gun_id": "tacz:ak47" },    "sound": "my_pack:kill_ak47",   "weight": 1 },
    { "conditions": {},                            "sound": "my_pack:kill_1", "weight": 1 }
  ]
}
```
