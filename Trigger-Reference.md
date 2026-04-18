# Trigger Reference

Each trigger is defined in a separate JSON file under `data/<pack_id>/vox/triggers/`.

## File Format

```json
{
  "trigger": "<trigger_name>",
  "cooldown": 100,
  "entries": [
    {
      "conditions": { },
      "sound": "<pack_id>:<sound_name>",
      "weight": 1,
      "once": false,
      "text": "subtitles.<pack_id>.<sound_name>"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `trigger` | string | The trigger type this file responds to. Must match the filename (by convention). |
| `cooldown` | int | Cooldown in ticks after this trigger fires. Minimum enforced: 3 ticks. |
| `entries` | array | List of candidate sounds with their conditions and weights. |
| `conditions` | object | Optional. Omit or leave empty to match any situation. |
| `sound` | string | Sound to play, as `<pack_id>:<filename_without_extension>`. |
| `weight` | int | Relative weight for random selection among entries with the same conditions. |
| `once` | boolean | Optional. If `true`, this condition group fires only once until conditions are no longer met. Default: `false`. |
| `text` | string | Optional. Translation key for the subtitle shown on screen when this sound plays (e.g. `"subtitles.my_pack.hurt_1"`). Omit or leave empty to show no subtitle. If the key has no translation, the key itself is displayed — so plain text also works. |

---

## Built-in Triggers

### `hurt`
Fires when the player takes damage and survives.

| Condition | Type | Description |
|-----------|------|-------------|
| `damage_type` | string | Vanilla damage type tag ID (e.g. `"minecraft:is_fall"`, `"minecraft:is_fire"`). |
| `min_damage` | float | Minimum damage amount (inclusive). |
| `max_damage` | float | Maximum damage amount (inclusive). |
| `min_health_percent` | float | Minimum post-damage health percentage (0.0–1.0, inclusive). Evaluated after subtracting the hit's damage. |
| `max_health_percent` | float | Maximum post-damage health percentage (0.0–1.0, inclusive). |

`min_health_percent`/`max_health_percent` and `min_damage`/`max_damage` are independent and can be combined (e.g. "took at least 6 damage **and** health dropped below 30%"). Place health-conditioned entries before generic ones — the evaluator picks the first matching group.

```json
{
  "trigger": "hurt",
  "cooldown": 60,
  "entries": [
    { "conditions": { "max_health_percent": 0.3 },           "sound": "my_pack:hurt_critical", "weight": 1 },
    { "conditions": { "damage_type": "minecraft:is_fall" },  "sound": "my_pack:hurt_fall",     "weight": 1 },
    { "conditions": { "min_damage": 10 },                    "sound": "my_pack:hurt_heavy",    "weight": 1 },
    { "conditions": {},                                       "sound": "my_pack:hurt_1", "weight": 2 },
    { "conditions": {},                                       "sound": "my_pack:hurt_2", "weight": 2 }
  ]
}
```

---

### `death`
Fires when the player dies.

| Condition | Type | Description |
|-----------|------|-------------|
| `damage_type` | string | Vanilla damage type tag ID. |

```json
{
  "trigger": "death",
  "cooldown": 200,
  "entries": [
    { "conditions": { "damage_type": "minecraft:is_fall" }, "sound": "my_pack:death_fall", "weight": 1 },
    { "conditions": {},                                      "sound": "my_pack:death_1", "weight": 1 },
    { "conditions": {},                                      "sound": "my_pack:death_2", "weight": 1 }
  ]
}
```

---

### `kill`
Fires when the player kills an entity.

| Condition | Type | Description |
|-----------|------|-------------|
| `target_type` | string | Entity type ID (e.g. `"minecraft:zombie"`, `"minecraft:player"`). |
| `target_is_player` | boolean | `true` to match only player kills, `false` for non-player kills. |
| `kill_method` | string | `"melee"`, `"projectile"`, or `"any"`. |

```json
{
  "trigger": "kill",
  "cooldown": 40,
  "entries": [
    { "conditions": { "target_is_player": true }, "sound": "my_pack:kill_player", "weight": 1 },
    { "conditions": { "kill_method": "melee" },   "sound": "my_pack:kill_melee",  "weight": 1 },
    { "conditions": {},                            "sound": "my_pack:kill_1", "weight": 1 }
  ]
}
```

---

### `advancement`
Fires when the player earns an advancement.

| Condition | Type | Description |
|-----------|------|-------------|
| `advancement` | string | Full advancement ID (e.g. `"minecraft:story/mine_diamond"`). |

```json
{
  "trigger": "advancement",
  "cooldown": 20,
  "entries": [
    { "conditions": { "advancement": "minecraft:end/kill_dragon" }, "sound": "my_pack:adv_dragon",  "weight": 1 },
    { "conditions": {},                                              "sound": "my_pack:adv_generic", "weight": 1 }
  ]
}
```

---

### `login`
Fires when the player joins the server. No conditions.

```json
{
  "trigger": "login",
  "cooldown": 20,
  "entries": [
    { "conditions": {}, "sound": "my_pack:login", "weight": 1 }
  ]
}
```

---

### `respawn`
Fires when the player respawns (after death, or when returning from The End). No conditions.

```json
{
  "trigger": "respawn",
  "cooldown": 20,
  "entries": [
    { "conditions": {}, "sound": "my_pack:respawn", "weight": 1 }
  ]
}
```

---

### `sleep`
Fires when the player sleeps in a bed. No conditions.

```json
{
  "trigger": "sleep",
  "cooldown": 20,
  "entries": [
    { "conditions": {}, "sound": "my_pack:sleep", "weight": 1 }
  ]
}
```

---

### `pickup`
Fires when the player picks up an item.

| Condition | Type | Description |
|-----------|------|-------------|
| `item` | string | Item ID (e.g. `"minecraft:diamond"`) or item tag with `#` prefix (e.g. `"#minecraft:logs"`). Omit to match any item. |

Use `cooldown` to throttle frequency when no `item` condition is set — without a cooldown, every picked-up item would trigger the voice.

```json
{
  "trigger": "pickup",
  "cooldown": 60,
  "entries": [
    { "conditions": { "item": "minecraft:diamond" },   "sound": "my_pack:pickup_diamond", "weight": 1 },
    { "conditions": { "item": "#minecraft:logs" },     "sound": "my_pack:pickup_wood",    "weight": 1 },
    { "conditions": {},                                 "sound": "my_pack:pickup_generic", "weight": 1 }
  ]
}
```

---

### `low_health`
Polled every tick. Fires when the player health is within the specified range and no `hurt`/`death` cooldown is active. Does not fire at 0 HP (reserved for death voice).

| Condition | Type | Description |
|-----------|------|-------------|
| `min_health_percent` | float | Minimum health percentage (0.0–1.0, inclusive). |
| `max_health_percent` | float | Maximum health percentage (0.0–1.0, inclusive). |

See [Once Mechanism](Once-Mechanism) for the recommended pattern combining a one-shot warning with a looping breathing sound.

---

### `fall`
Polled every tick while the player is in free fall. Fires when all of the following are true: the player has fallen more than 0 blocks, is not on the ground, is moving downward, is not climbing (ladder/vine/scaffold), and is not in water or lava. Suppressed while a `hurt` or `death` cooldown is active.

| Condition | Type | Description |
|-----------|------|-------------|
| `min_fall_distance` | float | Minimum distance already fallen (in blocks, inclusive). |
| `max_fall_distance` | float | Maximum distance already fallen (in blocks, inclusive). |

Use `min_fall_distance` to avoid triggering on small hops. `once: true` is recommended for a one-shot scream at the start of a long fall; omit `once` for a looping sound.

```json
{
  "trigger": "fall",
  "cooldown": 400,
  "entries": [
    { "conditions": { "min_fall_distance": 22 }, "sound": "my_pack:fall_scream", "weight": 1 }
  ]
}
```

---

### Custom Triggers
Any trigger name not listed above is a custom trigger, fired only via the `/vox trigger` command.
See [Command Reference](Command-Reference).

**Reserved names:** `hurt`, `death`, `kill`, `advancement`, `login`, `respawn`, `sleep`, `pickup`, `low_health`, `fall`, `tacz_*`

**Recommended naming:** use a `custom_` prefix or a dot (e.g. `custom_taunt`, `my_pack.victory`) to avoid future conflicts.

---

# 触发器参考

每个触发器定义在 `data/<pack_id>/vox/triggers/` 下的独立 JSON 文件中。

## 文件格式

```json
{
  "trigger": "<触发器名称>",
  "cooldown": 100,
  "entries": [
    {
      "conditions": { },
      "sound": "<pack_id>:<音效名称>",
      "weight": 1,
      "once": false,
      "text": "subtitles.<pack_id>.<音效名称>"
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `trigger` | string | 此文件响应的触发器类型，按惯例与文件名一致。 |
| `cooldown` | int | 触发后的冷却时间（tick），最小强制为 3 tick。 |
| `entries` | array | 候选音效列表，每项含条件和权重。 |
| `conditions` | object | 可选。省略或留空表示匹配任意情况。 |
| `sound` | string | 播放的音效，格式为 `<pack_id>:<文件名（不含扩展名）>`。 |
| `weight` | int | 同条件组内随机选择的相对权重。 |
| `once` | boolean | 可选。为 `true` 时该条件组只触发一次，直到条件不再满足后重置。默认 `false`。 |
| `text` | string | 可选。此音效播放时在屏幕上显示的字幕翻译键（如 `"subtitles.my_pack.hurt_1"`）。省略或留空则不显示字幕。若找不到对应翻译，将直接显示键名本身，因此也可以直接填写文本。 |

---

## 内置触发器

### `hurt`
玩家受伤且存活时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `damage_type` | string | 原版伤害类型 Tag ID（如 `"minecraft:is_fall"`、`"minecraft:is_fire"`）。 |
| `min_damage` | float | 最小伤害量（含）。 |
| `max_damage` | float | 最大伤害量（含）。 |
| `min_health_percent` | float | 受伤后最低血量百分比（0.0～1.0，含）。取值时已减去本次伤害。 |
| `max_health_percent` | float | 受伤后最高血量百分比（0.0～1.0，含）。 |

`min_health_percent`/`max_health_percent` 与 `min_damage`/`max_damage` 相互独立，可同时使用（如"受伤 6 点以上**且**受伤后血量低于 30%"）。含血量条件的 entry 应写在普通 entry 前面——评估器按顺序匹配第一个满足条件的组。

```json
{
  "trigger": "hurt",
  "cooldown": 60,
  "entries": [
    { "conditions": { "max_health_percent": 0.3 },           "sound": "my_pack:hurt_critical", "weight": 1 },
    { "conditions": { "damage_type": "minecraft:is_fall" },  "sound": "my_pack:hurt_fall",     "weight": 1 },
    { "conditions": { "min_damage": 10 },                    "sound": "my_pack:hurt_heavy",    "weight": 1 },
    { "conditions": {},                                       "sound": "my_pack:hurt_1", "weight": 2 },
    { "conditions": {},                                       "sound": "my_pack:hurt_2", "weight": 2 }
  ]
}
```

---

### `death`
玩家死亡时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `damage_type` | string | 原版伤害类型 Tag ID。 |

---

### `kill`
玩家击杀实体时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `target_type` | string | 实体类型 ID（如 `"minecraft:zombie"`、`"minecraft:player"`）。 |
| `target_is_player` | boolean | `true` 仅匹配玩家击杀，`false` 仅匹配非玩家击杀。 |
| `kill_method` | string | `"melee"`（近战）、`"projectile"`（远程）或 `"any"`（任意）。 |

---

### `advancement`
玩家获得进度时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `advancement` | string | 完整进度 ID（如 `"minecraft:story/mine_diamond"`）。 |

---

### `login`
玩家加入服务器时触发。无条件字段。

---

### `respawn`
玩家重生时触发（死亡后重生或从末地返回均触发，不区分）。无条件字段。

---

### `sleep`
玩家睡觉时触发。无条件字段。

---

### `pickup`
玩家捡起物品时触发。

| 条件 | 类型 | 说明 |
|------|------|------|
| `item` | string | 物品 ID（如 `"minecraft:diamond"`）或以 `#` 开头的物品 Tag（如 `"#minecraft:logs"`）。省略则匹配任意物品。 |

不填 `item` 条件时，每次捡取任意物品都会尝试触发——请务必配合 `cooldown` 限频。

```json
{
  "trigger": "pickup",
  "cooldown": 60,
  "entries": [
    { "conditions": { "item": "minecraft:diamond" },   "sound": "my_pack:pickup_diamond", "weight": 1 },
    { "conditions": { "item": "#minecraft:logs" },     "sound": "my_pack:pickup_wood",    "weight": 1 },
    { "conditions": {},                                 "sound": "my_pack:pickup_generic", "weight": 1 }
  ]
}
```

---

### `low_health`
每 tick 轮询。玩家血量在指定范围内、且当前无 `hurt`/`death` 冷却时触发。血量为 0 时不触发（留给死亡语音）。

| 条件 | 类型 | 说明 |
|------|------|------|
| `min_health_percent` | float | 最低血量百分比（0.0～1.0，含）。 |
| `max_health_percent` | float | 最高血量百分比（0.0～1.0，含）。 |

推荐配合 `once` 机制使用，见 [once 机制](Once-Mechanism)。

---

### `fall`
每 tick 轮询。玩家自由下落时触发。满足以下所有条件时触发：已下落距离 > 0、不在地面、Y 方向速度向下、不在攀爬（梯子/藤蔓/脚手架）、不在水中或岩浆中。`hurt` 或 `death` 冷却期间被压制。

| 条件 | 类型 | 说明 |
|------|------|------|
| `min_fall_distance` | float | 最小已下落距离（方块数，含）。 |
| `max_fall_distance` | float | 最大已下落距离（方块数，含）。 |

建议用 `min_fall_distance` 过滤小跳。长距离坠落的惊叫推荐加 `once: true`，循环音效则不加。

```json
{
  "trigger": "fall",
  "cooldown": 400,
  "entries": [
    { "conditions": { "min_fall_distance": 22 }, "sound": "my_pack:fall_scream", "weight": 1 }
  ]
}
```

---

### 自定义触发器
不在上述列表中的触发器名均为自定义触发器，只能通过 `/vox trigger` 命令触发。见 [命令参考](Command-Reference)。

**保留名称：** `hurt`、`death`、`kill`、`advancement`、`login`、`respawn`、`sleep`、`pickup`、`low_health`、`fall`、`tacz_*`

**命名建议：** 使用 `custom_` 前缀或含 `.` 的名称（如 `custom_taunt`、`my_pack.victory`），避免与未来内置触发器冲突。
