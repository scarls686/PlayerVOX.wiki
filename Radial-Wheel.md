# Radial Wheel

The radial wheel is an in-game voice shortcut menu. Hold the configured key (default: `C`) to open it, move your mouse to highlight a slot, then release the key to activate it and play the voice line.

- The game does **not** pause while the wheel is open.
- Nearby players hear the voice line as a positional sound.
- Each slot has its own independent cooldown, separate from trigger cooldowns.

---

## File Format

Each slot is defined in a separate JSON file under `data/<pack_id>/vox/radial/`.

```json
{
  "label": "my_pack.callout.agree",
  "icon": "my_pack:icons/agree",
  "page": [1, 3],
  "slot": 1,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:agree_1", "weight": 2, "text": "subtitles.my_pack.agree_1" },
    { "sound": "my_pack:agree_2", "weight": 1 }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `label` | string | Translation key shown as the slot label. If no translation exists, the key itself is displayed — so plain text also works. |
| `icon` | string | Optional. ResourceLocation of the icon texture (e.g. `my_pack:icons/agree` → `assets/my_pack/textures/icons/agree.png`). Omit to show no icon. |
| `page` | [int, int] | `[page_number, total_slots_on_this_page]`. Page numbers start at 1. |
| `slot` | int | Position of this slot on its page. Starts at 1. |
| `cooldown` | int | Cooldown in ticks after this slot fires. Minimum enforced: 3 ticks. |
| `entries` | array | Candidate sounds with weights. `conditions` and `once` are not supported here. |

**Entry fields:**

| Field | Type | Description |
|-------|------|-------------|
| `sound` | string | Sound to play, as `<pack_id>:<filename_without_extension>`. |
| `weight` | int | Relative weight for random selection. Default: 1. |
| `text` | string | Optional. Translation key for the subtitle shown when this sound plays. |

---

## Page and Slot Layout

Slots on the same page are arranged as a ring, equally divided by `total_slots_on_this_page`. Slots are numbered clockwise starting from the upper-right.

**Example — page 1 with 4 slots:**

```
slot 1  →  upper-right
slot 2  →  lower-right
slot 3  →  lower-left
slot 4  →  upper-left
```

> All files sharing a page must declare the same `total_slots_on_this_page`. If they differ, behavior is undefined.

**Conflict detection:** if two files within the same voice pack claim the same `page` + `slot`, the first one loaded wins and a warning is logged on the server.

Use the **scroll wheel** to switch pages while the radial wheel is open. The last visited page per voice pack is remembered until you close the game.

---

## Dead Zone

The center 25% of the wheel radius is a dead zone — no slot is highlighted when the cursor is inside it. Releasing the key inside the dead zone plays nothing.

---

## Labels and Icons

**Labels** use Minecraft's translation key system. Recommended convention:

```
<pack_id>.callout.<id>
```

Add translations in `assets/<pack_id>/lang/en_us.json`:

```json
{
  "my_pack.callout.agree":    "Affirmative",
  "my_pack.callout.disagree": "Negative",
  "my_pack.callout.go":       "Move out"
}
```

**Icons** are optional. Point `icon` to any texture in your pack:

```
"icon": "my_pack:icons/agree"
→  assets/my_pack/textures/icons/agree.png
```

If `icon` is omitted or the file is missing, only the label text is shown — no error occurs.

---

## Listening to Radial Events (Forge API)

The server fires `VoxRadialSelectEvent` on the Forge event bus after a slot is successfully activated (cooldown passed, sound broadcast sent). Third-party mods can listen to it:

```java
@SubscribeEvent
public void onRadialSelect(VoxRadialSelectEvent event) {
    ServerPlayer player = event.getPlayer();
    String slotId = event.getSlotId();   // e.g. "my_pack:agree"
    String packId = event.getPackId();   // e.g. "my_pack"
    // your logic here
}
```

The event is server-side only and is **not** fired when the slot is on cooldown.

---

## Full Example — 3 Slots

```
data/my_pack/vox/radial/
├── agree.json
├── disagree.json
└── go.json
```

`agree.json`
```json
{
  "label": "my_pack.callout.agree",
  "page": [1, 3],
  "slot": 1,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:agree_1", "weight": 1 },
    { "sound": "my_pack:agree_2", "weight": 1 }
  ]
}
```

`disagree.json`
```json
{
  "label": "my_pack.callout.disagree",
  "page": [1, 3],
  "slot": 2,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:disagree_1", "weight": 1 }
  ]
}
```

`go.json`
```json
{
  "label": "my_pack.callout.go",
  "page": [1, 3],
  "slot": 3,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:go_1", "weight": 1 },
    { "sound": "my_pack:go_2", "weight": 1 }
  ]
}
```

---

---

# 轮盘菜单

轮盘菜单是游戏内的语音快捷菜单。按住绑定的按键（默认：`C`）打开轮盘，将鼠标移向目标扇区以高亮选中，松开按键后触发该扇区的语音。

- 轮盘打开时游戏**不暂停**。
- 附近的其他玩家会以空间音效听到该语音。
- 每个扇区拥有独立冷却时间，与触发器冷却互不影响。

---

## 文件格式

每个扇区定义在 `data/<pack_id>/vox/radial/` 下的独立 JSON 文件中。

```json
{
  "label": "my_pack.callout.agree",
  "icon": "my_pack:icons/agree",
  "page": [1, 3],
  "slot": 1,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:agree_1", "weight": 2, "text": "subtitles.my_pack.agree_1" },
    { "sound": "my_pack:agree_2", "weight": 1 }
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `label` | string | 显示在扇区上的翻译键。若找不到对应翻译，直接显示键名本身，因此也可以直接填写文本。 |
| `icon` | string | 可选。图标纹理的 ResourceLocation（如 `my_pack:icons/agree` → `assets/my_pack/textures/icons/agree.png`）。省略则不显示图标。 |
| `page` | [int, int] | `[页码, 本页扇区总数]`，页码从 1 起。 |
| `slot` | int | 该扇区在本页的位置编号，从 1 起。 |
| `cooldown` | int | 触发后的冷却时间（tick），最小强制为 3 tick。 |
| `entries` | array | 候选音效与权重，不支持 `conditions` 和 `once` 字段。 |

**entries 字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `sound` | string | 播放的音效，格式为 `<pack_id>:<文件名（不含扩展名）>`。 |
| `weight` | int | 随机选择的相对权重，默认 1。 |
| `text` | string | 可选。此音效播放时显示的字幕翻译键。 |

---

## 页码与位置布局

同一页的扇区按 `本页扇区总数` 等分为一圈，从右上方开始，顺时针排列。

**示例 — 第 1 页共 4 个扇区：**

```
slot 1  →  右上
slot 2  →  右下
slot 3  →  左下
slot 4  →  左上
```

> 同一页的所有文件必须声明相同的扇区总数，否则行为未定义。

**冲突检测：** 若同一语音包内两个文件的 `page` + `slot` 组合相同，先加载的保留，后加载的跳过并在服务端日志记录警告。

轮盘打开时可通过**滚轮**切换页码。每个语音包的上次浏览页码会被记住，直到关闭游戏。

---

## 死区

轮盘中心 25% 半径范围为死区——光标在死区内时无扇区高亮，在死区内松开按键不触发任何语音。

---

## 扇区标签与图标

**标签**使用 Minecraft 翻译键系统。推荐命名约定：

```
<pack_id>.callout.<id>
```

在 `assets/<pack_id>/lang/zh_cn.json` 中添加翻译：

```json
{
  "my_pack.callout.agree":    "同意",
  "my_pack.callout.disagree": "不同意",
  "my_pack.callout.go":       "出发"
}
```

**图标**为可选项，指向语音包内的任意纹理：

```
"icon": "my_pack:icons/agree"
→  assets/my_pack/textures/icons/agree.png
```

省略 `icon` 或文件不存在时，仅显示标签文本，不报错。

---

## 监听轮盘事件（Forge API）

扇区成功激活后（冷却通过、音效广播完成），服务端会在 Forge 事件总线上发布 `VoxRadialSelectEvent`，第三方模组可以监听：

```java
@SubscribeEvent
public void onRadialSelect(VoxRadialSelectEvent event) {
    ServerPlayer player = event.getPlayer();
    String slotId = event.getSlotId();   // 如 "my_pack:agree"
    String packId = event.getPackId();   // 如 "my_pack"
    // 你的逻辑
}
```

该事件仅在服务端触发，扇区冷却期间**不会**触发。

---

## 完整示例 — 3 个扇区

```
data/my_pack/vox/radial/
├── agree.json
├── disagree.json
└── go.json
```

`agree.json`
```json
{
  "label": "my_pack.callout.agree",
  "page": [1, 3],
  "slot": 1,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:agree_1", "weight": 1 },
    { "sound": "my_pack:agree_2", "weight": 1 }
  ]
}
```

`disagree.json`
```json
{
  "label": "my_pack.callout.disagree",
  "page": [1, 3],
  "slot": 2,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:disagree_1", "weight": 1 }
  ]
}
```

`go.json`
```json
{
  "label": "my_pack.callout.go",
  "page": [1, 3],
  "slot": 3,
  "cooldown": 200,
  "entries": [
    { "sound": "my_pack:go_1", "weight": 1 },
    { "sound": "my_pack:go_2", "weight": 1 }
  ]
}
```
