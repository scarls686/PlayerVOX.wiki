# Voice Pack Structure

A PlayerVOX voice pack is a folder (or `.zip`) placed inside the `vox_packs/` directory at the root of your Minecraft instance.

## Directory Layout

```
vox_packs/
└── my_pack/                        # or my_pack.zip
    ├── pack_meta.json              # pack metadata (required)
    ├── assets/
    │   └── <pack_id>/
    │       ├── textures/
    │       │   └── icon.png        # pack icon (optional, square)
    │       ├── lang/
    │       │   ├── en_us.json      # translations (optional)
    │       │   └── zh_cn.json
    │       └── vox_sounds/
    │           ├── hurt_1.ogg      # audio files
    │           ├── hurt_2.ogg
    │           └── ...
    └── data/
        └── <pack_id>/
            └── vox/
                ├── triggers/
                │   ├── hurt.json   # trigger definitions
                │   ├── death.json
                │   └── ...
                └── radial/
                    ├── agree.json  # radial wheel slots (optional)
                    └── ...
```

`<pack_id>` must match the `id` field in `pack_meta.json`.

---

## pack_meta.json

```json
{
  "id": "my_pack",
  "name": "voxpack.my_pack.name",
  "description": "voxpack.my_pack.description",
  "icon": "icon.png"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier. Used as the namespace for sounds and data. Must match `[a-z0-9_.-]`. |
| `name` | string | Translation key for the display name shown in the selection list. |
| `description` | string | Translation key for the short description shown below the name. |
| `icon` | string | Icon filename. The file must be placed at `assets/<pack_id>/textures/<icon>`. Square images recommended. |

The `name` and `description` fields use Minecraft's translation key system (see [Localization](#localization) below). If no translation is found for the key, the key string itself is displayed — so you can also write plain text directly if you only support one language.

---

## Localization

Place language files at `assets/<pack_id>/lang/<language_code>.json`:

```json
// assets/my_pack/lang/en_us.json
{
  "voxpack.my_pack.name": "My Voice Pack",
  "voxpack.my_pack.description": "A great voice pack",
  "subtitles.my_pack.hurt_1": "Ouch!",
  "subtitles.my_pack.death_1": "I'm done..."
}
```

```json
// assets/my_pack/lang/zh_cn.json
{
  "voxpack.my_pack.name": "我的语音包",
  "voxpack.my_pack.description": "一个很棒的语音包",
  "subtitles.my_pack.hurt_1": "好痛！",
  "subtitles.my_pack.death_1": "我完了……"
}
```

These files are automatically loaded by PlayerVOX and integrated into Minecraft's standard i18n system. The client selects the translation matching its current language setting.

> **Recommended key convention:**
> - Pack name: `voxpack.<pack_id>.name`
> - Pack description: `voxpack.<pack_id>.description`
> - Subtitles: `subtitles.<pack_id>.<sound_name>`

---

## Pack Icon

- Place your icon at `assets/<pack_id>/textures/icon.png`
- Set `"icon": "icon.png"` in `pack_meta.json`
- **Must be square.** Non-square images will be stretched to fit 20×20.
- Any resolution works (32×32 or higher recommended for sharpness).
- If the file is missing or cannot be loaded, no icon is shown — no error occurs.

---

## Audio Files

- Format: **OGG Vorbis** (`.ogg`)
- Stereo files are automatically down-mixed to mono on load.
- Place files under `assets/<pack_id>/vox_sounds/`.
- Reference them in trigger JSON as `"<pack_id>:<filename_without_extension>"`.

**Example:** `assets/my_pack/vox_sounds/hurt_1.ogg` → `"my_pack:hurt_1"`

---

## Trigger JSON Files

Each file under `data/<pack_id>/vox/triggers/` defines one trigger type.  
See [Trigger Reference](Trigger-Reference) for the full format.

---

## Radial Wheel JSON Files

Each file under `data/<pack_id>/vox/radial/` defines one slot on the radial wheel. This directory is optional — omit it if you do not need a radial wheel.  
See [Radial Wheel](Radial-Wheel) for the full format.

---

---

# 语音包结构

PlayerVOX 语音包是放在 Minecraft 实例根目录 `vox_packs/` 下的文件夹（或 `.zip`）。

## 目录结构

```
vox_packs/
└── my_pack/                        # 或 my_pack.zip
    ├── pack_meta.json              # 包元数据（必需）
    ├── assets/
    │   └── <pack_id>/
    │       ├── textures/
    │       │   └── icon.png        # 语音包图标（可选，方形）
    │       ├── lang/
    │       │   ├── en_us.json      # 翻译文件（可选）
    │       │   └── zh_cn.json
    │       └── vox_sounds/
    │           ├── hurt_1.ogg      # 音频文件
    │           ├── hurt_2.ogg
    │           └── ...
    └── data/
        └── <pack_id>/
            └── vox/
                ├── triggers/
                │   ├── hurt.json   # 触发器定义
                │   ├── death.json
                │   └── ...
                └── radial/
                    ├── agree.json  # 轮盘扇区定义（可选）
                    └── ...
```

`<pack_id>` 必须与 `pack_meta.json` 中的 `id` 字段一致。

---

## pack_meta.json

```json
{
  "id": "my_pack",
  "name": "voxpack.my_pack.name",
  "description": "voxpack.my_pack.description",
  "icon": "icon.png"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识符，作为音效和数据的命名空间。必须符合 `[a-z0-9_.-]`。 |
| `name` | string | 在游戏内选择列表中显示的名称翻译键。 |
| `description` | string | 显示在名称下方的简短描述翻译键。 |
| `icon` | string | 图标文件名，文件需放在 `assets/<pack_id>/textures/<图标文件名>` 处。推荐方形图片。 |

`name` 和 `description` 字段使用 Minecraft 翻译键系统（详见下方 [本地化](#本地化)）。若找不到对应翻译，将直接显示键名本身——因此如果只需要支持一种语言，也可以直接填写文本。

---

## 本地化

将语言文件放在 `assets/<pack_id>/lang/<语言代码>.json`：

```json
// assets/my_pack/lang/zh_cn.json
{
  "voxpack.my_pack.name": "我的语音包",
  "voxpack.my_pack.description": "一个很棒的语音包",
  "subtitles.my_pack.hurt_1": "好痛！",
  "subtitles.my_pack.death_1": "我完了……"
}
```

```json
// assets/my_pack/lang/en_us.json
{
  "voxpack.my_pack.name": "My Voice Pack",
  "voxpack.my_pack.description": "A great voice pack",
  "subtitles.my_pack.hurt_1": "Ouch!",
  "subtitles.my_pack.death_1": "I'm done..."
}
```

这些文件由 PlayerVOX 自动加载并注入 Minecraft 标准 i18n 系统，客户端将根据当前语言设置选择对应翻译。

> **推荐键名约定：**
> - 语音包名称：`voxpack.<pack_id>.name`
> - 语音包描述：`voxpack.<pack_id>.description`
> - 字幕文本：`subtitles.<pack_id>.<音效名>`

---

## 语音包图标

- 图标文件放在 `assets/<pack_id>/textures/icon.png`
- 在 `pack_meta.json` 中填写 `"icon": "icon.png"`
- **必须为方形。** 非方形图片将被拉伸以适配 20×20 的显示区域。
- 分辨率不限（推荐 32×32 或更高以保证清晰度）。
- 文件缺失或加载失败时不显示图标，不会报错。

---

## 音频文件

- 格式：**OGG Vorbis**（`.ogg`）
- 立体声文件在加载时自动合并为单声道。
- 文件放在 `assets/<pack_id>/vox_sounds/` 下。
- 在触发器 JSON 中以 `"<pack_id>:<文件名（不含扩展名）>"` 引用。

**示例：** `assets/my_pack/vox_sounds/hurt_1.ogg` → `"my_pack:hurt_1"`

---

## 触发器 JSON 文件

`data/<pack_id>/vox/triggers/` 下的每个文件定义一种触发器类型。  
完整格式请参阅 [触发器参考](Trigger-Reference)。

---

## 轮盘 JSON 文件

`data/<pack_id>/vox/radial/` 下的每个文件定义轮盘上的一个扇区，此目录为可选项，不需要轮盘功能时可省略。  
完整格式请参阅 [轮盘菜单](Radial-Wheel)。
