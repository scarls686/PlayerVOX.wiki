# Once Mechanism

## What is `once`?

Adding `"once": true` to any entry in a condition group makes that group a **single-fire group**: it fires at most once while the player remains within the matching conditions. When the conditions are no longer met (e.g. health recovers), the state resets automatically and the group can fire again next time.

The `once` flag applies at the **condition group** level. If any entry in a group has `"once": true`, the entire group is treated as single-fire.

## How it works

1. Player enters conditions (e.g. HP drops below 25%)
2. Group fires once, state is marked as triggered
3. While conditions remain true → group is skipped on subsequent ticks
4. Conditions become false (e.g. HP recovers above 25%) → state resets
5. Next time conditions are met → group fires again

## Fallthrough behavior

When a `once` group is skipped (already triggered), evaluation **falls through** to the next condition group in the same file. This allows combining a one-shot alert with a looping sound.

## Typical pattern: `low_health`

```json
{
  "trigger": "low_health",
  "cooldown": 100,
  "entries": [
    { "conditions": { "max_health_percent": 0.25 }, "sound": "my_pack:critical_warning", "weight": 1, "once": true },
    { "conditions": { "max_health_percent": 0.5 },  "sound": "my_pack:breathing_1", "weight": 1 },
    { "conditions": { "max_health_percent": 0.5 },  "sound": "my_pack:breathing_2", "weight": 1 }
  ]
}
```

**Behavior walkthrough:**

| HP | Group 1 (`once`, ≤25%) | Group 2+3 (loop, ≤50%) | Result |
|----|------------------------|------------------------|--------|
| 40% | no match | matches | breathing plays (looping) |
| 20% | matches, not yet triggered | — | critical warning plays once |
| 20% (next cooldown) | matches, already triggered → skip | matches | breathing plays (looping) |
| 60% | no match | no match | silence |
| 20% again | state reset → matches | — | critical warning plays again |

## State lifetime

- Once state is tracked per player, per trigger, per condition group.
- State is cleared when the player logs out.
- State is **not** cleared on death/respawn — it resets only when the conditions themselves become false.

---

# once 机制

## 什么是 `once`？

在条件组的任意 entry 中添加 `"once": true`，该条件组即变为**单次触发组**：在玩家持续满足条件期间最多触发一次。条件不再满足时（如血量恢复）状态自动重置，下次条件再次满足时可以重新触发。

`once` 标记作用于整个**条件组**。若组内任意 entry 带有 `"once": true`，整组都视为单次触发。

## 工作原理

1. 玩家进入条件范围（如血量降至 25% 以下）
2. 条件组触发一次，标记为已触发
3. 条件仍满足 → 后续 tick 跳过该组
4. 条件不再满足（如血量恢复至 25% 以上）→ 状态重置
5. 下次条件再次满足 → 重新触发

## Fallthrough（跳过后继续匹配）

当 `once` 组被跳过（已触发）时，评估会**继续向下**匹配同文件的下一个条件组。这使得单次警告与循环语音可以共存于同一文件。

## 典型用法：`low_health`

```json
{
  "trigger": "low_health",
  "cooldown": 100,
  "entries": [
    { "conditions": { "max_health_percent": 0.25 }, "sound": "my_pack:critical_warning", "weight": 1, "once": true },
    { "conditions": { "max_health_percent": 0.5 },  "sound": "my_pack:breathing_1", "weight": 1 },
    { "conditions": { "max_health_percent": 0.5 },  "sound": "my_pack:breathing_2", "weight": 1 }
  ]
}
```

**行为说明：**

| 血量 | 第1组（once，≤25%） | 第2+3组（循环，≤50%） | 结果 |
|------|--------------------|-----------------------|------|
| 40% | 不匹配 | 匹配 | 呼吸声循环播放 |
| 20% | 匹配，未触发过 | — | 危急警告播放一次 |
| 20%（下次冷却后） | 匹配，已触发 → 跳过 | 匹配 | 呼吸声循环播放 |
| 60% | 不匹配 | 不匹配 | 静默 |
| 再次降至 20% | 状态已重置 → 匹配 | — | 危急警告再次播放 |

## 状态生命周期

- 状态按（玩家、触发器类型、条件组）独立追踪。
- 玩家下线时状态清除。
- 死亡/重生**不**清除状态——仅当条件本身不再满足时重置。
