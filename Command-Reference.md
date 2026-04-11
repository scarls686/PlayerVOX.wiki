# Command Reference

## `/vox trigger`

Manually fires a trigger for one or more players. Requires operator permission (level 2).

```
/vox trigger <targets> <trigger_name>
```

| Parameter | Description |
|-----------|-------------|
| `targets` | Player selector: `@s`, `@a`, `@p`, or a player name. |
| `trigger_name` | Any trigger name, including custom ones. |

**Examples:**

```
/vox trigger @s custom_taunt
/vox trigger @a login
/vox trigger Steve my_pack.victory
```

The command fires `trigger_name` for each matched player using their currently selected voice pack. If a player has no voice pack selected, or the trigger has no matching entries, nothing happens.

## KubeJS Integration

KubeJS server scripts can call `/vox trigger` via `runCommandSilent`:

```js
// server_scripts/my_script.js
ServerEvents.customAdvancements(event => {
  event.listen('my_pack:secret_achievement', data => {
    data.player.server.runCommandSilent(`vox trigger ${data.player.username} custom_secret`);
  });
});
```

Or from an entity event:

```js
EntityEvents.death(event => {
  const killer = event.entity.killerPlayer;
  if (killer) {
    killer.server.runCommandSilent(`vox trigger ${killer.username} custom_taunt`);
  }
});
```

**Note:** Use `runCommandSilent` (no slash prefix) to suppress command output in chat.

---

# 命令参考

## `/vox trigger`

手动为一个或多个玩家触发指定触发器。需要 OP 权限（等级 2）。

```
/vox trigger <目标> <触发器名称>
```

| 参数 | 说明 |
|------|------|
| `目标` | 玩家选择器：`@s`、`@a`、`@p` 或玩家名。 |
| `触发器名称` | 任意触发器名，包括自定义触发器。 |

**示例：**

```
/vox trigger @s custom_taunt
/vox trigger @a login
/vox trigger Steve my_pack.victory
```

命令会使用每位玩家当前选择的语音包触发指定触发器。若玩家未选择语音包，或触发器无匹配条目，则静默跳过。

## KubeJS 集成

KubeJS 服务端脚本可通过 `runCommandSilent` 调用 `/vox trigger`：

```js
// server_scripts/my_script.js
ServerEvents.customAdvancements(event => {
  event.listen('my_pack:secret_achievement', data => {
    data.player.server.runCommandSilent(`vox trigger ${data.player.username} custom_secret`);
  });
});
```

或在实体事件中使用：

```js
EntityEvents.death(event => {
  const killer = event.entity.killerPlayer;
  if (killer) {
    killer.server.runCommandSilent(`vox trigger ${killer.username} custom_taunt`);
  }
});
```

**注意：** 使用 `runCommandSilent`（不带斜杠前缀）以避免命令输出显示在聊天栏中。
