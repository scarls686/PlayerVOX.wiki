# Voice Pack Structure

A PlayerVOX voice pack is a folder (or `.zip`) placed inside the `vox_packs/` directory at the root of your Minecraft instance.

## Directory Layout

```
vox_packs/
└── my_pack/                        # or my_pack.zip
    ├── pack_meta.json              # pack metadata (required)
    ├── assets/
    │   └── <pack_id>/
    │       └── vox_sounds/
    │           ├── hurt_1.ogg      # audio files
    │           ├── hurt_2.ogg
    │           └── ...
    └── data/
        └── <pack_id>/
            └── vox/
                └── triggers/
                    ├── hurt.json   # trigger definitions
                    ├── death.json
                    └── ...
```

`<pack_id>` must match the `id` field in `pack_meta.json`.

## pack_meta.json

```json
{
  "id": "my_pack",
  "name": "My Voice Pack",
  "description": "A short description shown in the selection UI"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier. Used as the namespace for sounds and data. Must be lowercase, no spaces. |
| `name` | string | Display name shown in the in-game selection list. |
| `description` | string | Short description shown below the name. |

## Audio Files

- Format: **OGG Vorbis** (`.ogg`)
- Stereo files are automatically down-mixed to mono on load.
- Place files under `assets/<pack_id>/vox_sounds/`.
- Reference them in trigger JSON as `"<pack_id>:<filename_without_extension>"`.

**Example:** `assets/my_pack/vox_sounds/hurt_1.ogg` → `"my_pack:hurt_1"`

## Trigger JSON Files

Each file under `data/<pack_id>/vox/triggers/` defines one trigger type.  
See [Trigger Reference](Trigger-Reference) for the full format.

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
    │       └── vox_sounds/
    │           ├── hurt_1.ogg      # 音频文件
    │           ├── hurt_2.ogg
    │           └── ...
    └── data/
        └── <pack_id>/
            └── vox/
                └── triggers/
                    ├── hurt.json   # 触发器定义
                    ├── death.json
                    └── ...
```

`<pack_id>` 必须与 `pack_meta.json` 中的 `id` 字段一致。

## pack_meta.json

```json
{
  "id": "my_pack",
  "name": "我的语音包",
  "description": "在选择界面显示的简短描述"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识符，作为音效和数据的命名空间。必须小写，不含空格。 |
| `name` | string | 在游戏内选择列表中显示的名称。 |
| `description` | string | 显示在名称下方的简短描述。 |

## 音频文件

- 格式：**OGG Vorbis**（`.ogg`）
- 立体声文件在加载时自动合并为单声道。
- 文件放在 `assets/<pack_id>/vox_sounds/` 下。
- 在触发器 JSON 中以 `"<pack_id>:<文件名（不含扩展名）>"` 引用。

**示例：** `assets/my_pack/vox_sounds/hurt_1.ogg` → `"my_pack:hurt_1"`

## 触发器 JSON 文件

`data/<pack_id>/vox/triggers/` 下的每个文件定义一种触发器类型。  
完整格式请参阅 [触发器参考](Trigger-Reference)。
