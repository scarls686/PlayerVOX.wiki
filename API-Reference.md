# API Reference

PlayerVOX exposes a small server-side API for third-party mods and integration scripts.

All methods in `PlayerVoxAPI` are server-side only. Do not call them from client threads.

---

## `PlayerVoxAPI`

```java
import com.playervox.api.PlayerVoxAPI;
```

### `getSelectedPackId(ServerPlayer player)`

Returns the voice pack ID currently selected by the player, or `null` if no pack is selected.

```java
String packId = PlayerVoxAPI.getSelectedPackId(player);
if (packId != null) {
    // player has a voice pack selected
}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `player` | `ServerPlayer` | The target player (server-side). |

**Returns:** `String` — the pack ID (e.g. `"takina"`), or `null`.

---

### `getAvailablePacks()`

Returns an unmodifiable collection of all voice packs currently loaded on the server.

```java
Collection<VoxPackMeta> packs = PlayerVoxAPI.getAvailablePacks();
for (VoxPackMeta meta : packs) {
    String id   = meta.id();
    String name = meta.name();  // translation key
}
```

**Returns:** `Collection<VoxPackMeta>` — unmodifiable, never null. Empty if no packs are loaded.

`VoxPackMeta` fields:

| Field | Type | Description |
|-------|------|-------------|
| `id` | String | Pack ID, e.g. `"takina"`. |
| `name` | String | Display name translation key. |
| `description` | String | Description translation key. |
| `icon` | String | Icon filename declared in `pack_meta.json`. |

---

### `fireTrigger(ServerPlayer player, String triggerName)`

Manually fires a trigger for the player using their currently selected voice pack. Respects the normal cooldown — if the trigger is on cooldown, it is silently skipped.

```java
PlayerVoxAPI.fireTrigger(player, "custom_taunt");
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `player` | `ServerPlayer` | The target player (server-side). |
| `triggerName` | `String` | Trigger name. Built-in names (`hurt`, `death`, `kill`, etc.) and `tacz_*` names are all valid. Custom triggers are recommended to use a `custom_` prefix. |

This method does not require operator permission — suitable for direct calls from mods. Equivalent to running `/vox trigger <player> <triggerName>` but without the permission check.

---

## `VoxRadialSelectEvent`

Fired on the Forge event bus (server-side) after a player activates a radial wheel slot and the sound has been broadcast. Not fired when the slot is on cooldown.

```java
import com.playervox.common.event.VoxRadialSelectEvent;

@SubscribeEvent
public void onRadialSelect(VoxRadialSelectEvent event) {
    ServerPlayer player = event.getPlayer();
    String slotId = event.getSlotId();   // e.g. "takina:agree"
    String packId = event.getPackId();   // e.g. "takina"
}
```

Register the listener on the Forge event bus:

```java
// In your mod's main class or setup:
MinecraftForge.EVENT_BUS.register(MyListener.class);
```

| Method | Return type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `ServerPlayer` | The player who activated the slot. |
| `getSlotId()` | `String` | Full slot ResourceLocation string (e.g. `"takina:agree"`). |
| `getPackId()` | `String` | Voice pack ID of the player at the time of activation. |

---

## KubeJS Integration

KubeJS server scripts can call `/vox trigger` via `runCommandSilent`. See [Command Reference](Command-Reference) for examples.

For radial events, KubeJS can listen via Forge event forwarding if supported by your KubeJS version. Otherwise, use a Java-side listener in a companion mod.

---

---

# API 参考

PlayerVOX 为第三方模组和集成脚本提供了一个小型服务端 API。

`PlayerVoxAPI` 中的所有方法均为服务端调用，请勿在客户端线程中使用。

---

## `PlayerVoxAPI`

```java
import com.playervox.api.PlayerVoxAPI;
```

### `getSelectedPackId(ServerPlayer player)`

返回玩家当前选择的语音包 ID，未选择时返回 `null`。

```java
String packId = PlayerVoxAPI.getSelectedPackId(player);
if (packId != null) {
    // 玩家已选择语音包
}
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `player` | `ServerPlayer` | 目标玩家（服务端）。 |

**返回值：** `String` — 语音包 ID（如 `"takina"`），未选择时为 `null`。

---

### `getAvailablePacks()`

返回当前服务器上所有已加载语音包的元信息集合，不可修改。

```java
Collection<VoxPackMeta> packs = PlayerVoxAPI.getAvailablePacks();
for (VoxPackMeta meta : packs) {
    String id   = meta.id();
    String name = meta.name();  // 翻译键
}
```

**返回值：** `Collection<VoxPackMeta>` — 不可修改，永不为 null，无语音包时返回空集合。

`VoxPackMeta` 字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | String | 语音包 ID，如 `"takina"`。 |
| `name` | String | 显示名称翻译键。 |
| `description` | String | 描述翻译键。 |
| `icon` | String | `pack_meta.json` 中声明的图标文件名。 |

---

### `fireTrigger(ServerPlayer player, String triggerName)`

为玩家手动触发一个 trigger，使用其当前选择的语音包。遵循正常的冷却机制，冷却期内静默跳过。

```java
PlayerVoxAPI.fireTrigger(player, "custom_taunt");
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `player` | `ServerPlayer` | 目标玩家（服务端）。 |
| `triggerName` | `String` | 触发器名称。内置名称（`hurt`、`death`、`kill` 等）及 `tacz_*` 系列均有效。自定义触发器建议使用 `custom_` 前缀。 |

此方法**不需要 OP 权限**，适合从模组直接调用。与 `/vox trigger <player> <triggerName>` 命令效果相同，但无权限检查。

---

## `VoxRadialSelectEvent`

玩家激活轮盘扇区且音效广播完成后，服务端在 Forge 事件总线上发布此事件。扇区冷却期间不触发。

```java
import com.playervox.common.event.VoxRadialSelectEvent;

@SubscribeEvent
public void onRadialSelect(VoxRadialSelectEvent event) {
    ServerPlayer player = event.getPlayer();
    String slotId = event.getSlotId();   // 如 "takina:agree"
    String packId = event.getPackId();   // 如 "takina"
}
```

在 Forge 事件总线上注册监听器：

```java
// 在你的模组主类或初始化阶段：
MinecraftForge.EVENT_BUS.register(MyListener.class);
```

| 方法 | 返回类型 | 说明 |
|------|----------|------|
| `getPlayer()` | `ServerPlayer` | 激活扇区的玩家。 |
| `getSlotId()` | `String` | 扇区完整 ResourceLocation 字符串（如 `"takina:agree"`）。 |
| `getPackId()` | `String` | 激活时玩家使用的语音包 ID。 |

---

## KubeJS 集成

KubeJS 服务端脚本可通过 `runCommandSilent` 调用 `/vox trigger`，见 [命令参考](Command-Reference)。

对于轮盘事件，若你的 KubeJS 版本支持 Forge 事件转发，可直接在脚本中监听；否则建议通过伴生模组编写 Java 端监听器。
