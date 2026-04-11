# Weight & Cooldown

## Weighted Random Selection

Each `entry` in a trigger file has a `weight` field. When multiple entries share the same `conditions` object, they form a **condition group**. When that group matches, one entry is selected at random, proportional to weight.

**Example:** three entries with weights 1, 1, 2 give probabilities of 25%, 25%, and 50%.

```json
{
  "trigger": "hurt",
  "cooldown": 60,
  "entries": [
    { "conditions": {}, "sound": "my_pack:hurt_1", "weight": 1 },
    { "conditions": {}, "sound": "my_pack:hurt_2", "weight": 1 },
    { "conditions": {}, "sound": "my_pack:hurt_3", "weight": 2 }
  ]
}
```

Entries that do **not** share the same `conditions` object belong to different groups and are evaluated independently — the first group whose conditions match wins.

## Condition Group Evaluation Order

Groups are evaluated in the order they appear in the `entries` array (top to bottom). The first matching group fires. Remaining groups are skipped — unless a group has `"once": true` and has already been triggered, in which case evaluation falls through to the next group. See [Once Mechanism](Once-Mechanism).

**Tip:** Put more specific conditions (e.g. `"damage_type": "minecraft:is_fall"`) before general ones (e.g. empty `{}`), so they take priority.

## Cooldown

The `cooldown` field sets how many ticks must pass before the same trigger can fire again for the same player.

- Unit: game ticks (20 ticks = 1 second)
- Minimum: **3 ticks** (enforced even if `cooldown` is set lower)
- Scope: per-player, per-trigger-type (e.g. `hurt` cooldown does not block `kill`)
- Cooldown resets on player logout

**Recommended values:**

| Trigger | Suggested cooldown |
|---------|--------------------|
| `hurt` | 40–80 ticks (2–4 s) |
| `death` | 100–200 ticks |
| `kill` | 20–60 ticks |
| `low_health` | 100–200 ticks |
| `login` / `respawn` / `sleep` | 20 ticks |
| `advancement` | 20 ticks |

---

# 权重与冷却

## 权重随机选择

触发器文件中每条 `entry` 都有 `weight` 字段。共享相同 `conditions` 对象的多条 entry 构成一个**条件组**。当该组条件匹配时，按权重比例随机选择其中一条播放。

**示例：** 权重为 1、1、2 的三条 entry，触发概率分别为 25%、25%、50%。

```json
{
  "trigger": "hurt",
  "cooldown": 60,
  "entries": [
    { "conditions": {}, "sound": "my_pack:hurt_1", "weight": 1 },
    { "conditions": {}, "sound": "my_pack:hurt_2", "weight": 1 },
    { "conditions": {}, "sound": "my_pack:hurt_3", "weight": 2 }
  ]
}
```

`conditions` 不同的 entry 属于不同条件组，独立评估——第一个匹配的条件组胜出。

## 条件组评估顺序

条件组按 `entries` 数组中的顺序从上到下依次评估，第一个匹配的组触发，其余跳过。例外：若某组设有 `"once": true` 且已被触发，则跳过该组继续匹配下一组。详见 [once 机制](Once-Mechanism)。

**建议：** 将更具体的条件（如 `"damage_type": "minecraft:is_fall"`）放在通用条件（如空 `{}`）之前，确保优先级正确。

## 冷却

`cooldown` 字段设置同一触发器再次触发前需等待的 tick 数。

- 单位：游戏刻（20 tick = 1 秒）
- 最小值：**3 tick**（即使设置更低也会强制为 3）
- 作用域：每个玩家、每种触发器类型独立（`hurt` 冷却不影响 `kill`）
- 玩家下线时冷却清除

**建议值：**

| 触发器 | 建议冷却 |
|--------|---------|
| `hurt` | 40–80 tick（2–4 秒） |
| `death` | 100–200 tick |
| `kill` | 20–60 tick |
| `low_health` | 100–200 tick |
| `login` / `respawn` / `sleep` | 20 tick |
| `advancement` | 20 tick |
