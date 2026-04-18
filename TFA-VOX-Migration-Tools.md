# TFA-VOX Migration Tools

> **English** | [中文](#中文)

---

## English

These two Python scripts help creators migrate existing [TFA-VOX](https://steamcommunity.com/sharedfiles/filedetails/?id=2840033698) voice packs (Garry's Mod) to PlayerVOX format.

### Requirements

- Python 3.8 or later
- [ffmpeg](https://ffmpeg.org/download.html) (required only for `audio_convert.py`)
  - Must be available in your system `PATH`, or placed in the same directory as the script

Both scripts are located in the [`tools/`](https://github.com/scarls686/PlayerVOX/tree/master/tools) directory of the repository.

---

### `audio_convert.py` — Batch Audio Converter

Converts audio files (WAV / MP3 / OGG / FLAC / M4A / AAC) to **mono OGG Vorbis**, which is the format required by PlayerVOX.

**Usage:**
```
python audio_convert.py <input_directory> [output_directory]
```

- `input_directory`: folder containing your audio files (subdirectories are scanned recursively)
- `output_directory`: optional; defaults to `<input_directory>_converted`

**Example:**
```
python audio_convert.py "sound/player/takina" "output/takina_ogg"
```

**Output:**
- Original directory structure is preserved
- All file extensions are changed to `.ogg`
- Stereo audio is automatically mixed down to mono

---

### `tfa_to_playervox.py` — Trigger JSON Generator

Parses a TFA-VOX `.lua` pack file and generates the corresponding PlayerVOX trigger JSON files.

**Usage:**
```
python tfa_to_playervox.py <lua_file_path>
```

The script will interactively ask for:
- **Pack ID** — used as the ResourceLocation namespace and output directory name (e.g. `takina`)
- **Display name** — shown in the pack selection screen
- **Output directory** — defaults to `./output`

**Example:**
```
python tfa_to_playervox.py "takina_vox/lua/tfa_vox/packs/takina.lua"

Pack ID: takina
Display name: Takina
Output directory [default: ./output]: ./takina_pack
```

**Output structure:**
```
takina_pack/
├── pack_meta.json
├── data/takina/vox/triggers/
│   ├── death.json
│   ├── login.json
│   ├── respawn.json
│   ├── hurt.json
│   ├── kill.json
│   ├── low_health.json
│   ├── pickup.json          ← omitted if main.pickup has no sounds
│   ├── tacz_reload.json
│   ├── tacz_shoot.json      ← empty skeleton
│   ├── tacz_kill.json       ← empty skeleton
│   └── tacz_melee.json      ← empty skeleton
└── data/takina/vox/radial/
    └── <id>.json            ← one per callout, up to 8 slots per page
```

---

### Event Mapping

| TFA-VOX event | PlayerVOX trigger | Notes |
|---|---|---|
| `main.death` | `death` | |
| `main.spawn` | `login` + `respawn` | Two separate JSONs with the same sounds |
| `main.crithit` | `hurt` | Placed before generic entries with `max_health_percent: ≤35%` — fires on hit while low on health |
| `main.crithealth` | `low_health` | Condition: HP ≤ 35%, loops every cooldown while low |
| `main.healmax` | `low_health` | Condition: HP = 100%, `once: true` |
| `main.pickup` | `pickup` | No item condition — any pickup triggers it; relies on cooldown for throttling |
| `main.reload` | `tacz_reload` | |
| `damage[*]` | `hurt` | All hitgroups merged; placed after `crithit` entries |
| `murder[*]` | `kill` | NPC categories ignored, all merged |
| `callouts[*]` | radial `<id>` | One radial slot per callout, up to 8 per page |
| `tacz_shoot` / `tacz_kill` / `tacz_melee` | (empty skeletons) | No source data in TFA-VOX |
| `main.fall` | `fall` | Default `min_fall_distance: 22`; omitted if no sounds |
| `jump` / `step` / `heal` / `noammo` | discarded | No equivalent in PlayerVOX |
| `spot` / `taunt` / `external` | discarded | No equivalent in PlayerVOX |

---

### Known Issues and Manual Adjustments Required

The scripts handle structure conversion automatically, but **manual review is always necessary** before the pack is ready to use.

**1. Audio file paths**

TFA-VOX stores audio under `sound/player/<name>/file.wav`. PlayerVOX expects audio under `assets/<pack_id>/vox_sounds/file.ogg`. The script generates `sound` fields like `takina:death1` (pack ID + filename only), so you need to:

- Convert audio files to OGG using `audio_convert.py`
- Place the converted files at `assets/<pack_id>/vox_sounds/`
- Verify the filenames match the generated `sound` fields

**2. Non-OGG source files**

The script will warn about WAV/MP3 files and still generate entries for them. Run `audio_convert.py` first, then check that filenames are consistent.

**3. TACZ trigger skeletons**

`tacz_shoot.json`, `tacz_kill.json`, and `tacz_melee.json` are generated as empty skeletons (no entries). Fill them in manually if needed. See [TACZ Compatibility](TACZ-Compatibility) for details.

**4. Cooldown values**

Default cooldowns are set conservatively. Adjust them to match the character's personality and audio lengths.

**5. Low-health threshold**

The script uses 35% HP as the low-health threshold for both `crithit` and `crithealth`. `crithit` sounds go into `hurt.json` with `"max_health_percent": 0.35` (fires on hit while low on health); `crithealth` sounds go into `low_health.json` with the same threshold (loops while low). Adjust `max_health_percent` in either file to better fit your audio.

**6. `pack_meta.json`**

The generated `pack_meta.json` has an empty `description` field and references `icon.png`. Add a description and place your icon at `assets/<pack_id>/textures/icon.png`.

---

---

## 中文

这两个 Python 脚本用于帮助创作者将 [TFA-VOX](https://steamcommunity.com/sharedfiles/filedetails/?id=2840033698)（Garry's Mod）语音包迁移到 PlayerVOX 格式。

### 环境要求

- Python 3.8 或更高版本
- [ffmpeg](https://ffmpeg.org/download.html)（仅 `audio_convert.py` 需要）
  - 需要在系统 `PATH` 中，或与脚本放在同一目录

两个脚本均位于仓库的 [`tools/`](https://github.com/scarls686/PlayerVOX/tree/master/tools) 目录。

---

### `audio_convert.py` — 批量音频转换

将音频文件（WAV / MP3 / OGG / FLAC / M4A / AAC）转换为 **单声道 OGG Vorbis** 格式（PlayerVOX 所需格式）。

**用法：**
```
python audio_convert.py <输入目录> [输出目录]
```

- `输入目录`：包含音频文件的文件夹（递归扫描子目录）
- `输出目录`：可选，默认为 `<输入目录>_converted`

**示例：**
```
python audio_convert.py "sound/player/takina" "output/takina_ogg"
```

**输出：**
- 保留原始目录结构
- 所有文件扩展名改为 `.ogg`
- 立体声自动合并为单声道

---

### `tfa_to_playervox.py` — Trigger JSON 生成器

解析 TFA-VOX `.lua` 语音包文件，生成对应的 PlayerVOX trigger JSON 文件。

**用法：**
```
python tfa_to_playervox.py <lua文件路径>
```

脚本会交互式询问：
- **Pack ID** — 用于 ResourceLocation 命名空间和输出目录名（如 `takina`）
- **显示名** — 在语音包选择界面显示的名称
- **输出目录** — 默认为 `./output`

**示例：**
```
python tfa_to_playervox.py "takina_vox/lua/tfa_vox/packs/takina.lua"

Pack ID: takina
显示名: 井之上泷奈
输出目录 [默认 ./output]: ./takina_pack
```

**输出结构：**
```
takina_pack/
├── pack_meta.json
├── data/takina/vox/triggers/
│   ├── death.json
│   ├── login.json
│   ├── respawn.json
│   ├── hurt.json
│   ├── kill.json
│   ├── low_health.json
│   ├── pickup.json          ← main.pickup 无音效时不生成
│   ├── tacz_reload.json
│   ├── tacz_shoot.json      ← 空骨架
│   ├── tacz_kill.json       ← 空骨架
│   └── tacz_melee.json      ← 空骨架
└── data/takina/vox/radial/
    └── <id>.json            ← 每个 callout 一个，每页最多 8 个 slot
```

---

### 事件映射关系

| TFA-VOX 事件 | PlayerVOX trigger | 说明 |
|---|---|---|
| `main.death` | `death` | |
| `main.spawn` | `login` + `respawn` | 生成两个 JSON，音效相同 |
| `main.crithit` | `hurt` | 生成带 `max_health_percent: ≤35%` 条件的 entry，排在普通受伤音效前——低血量被击中时触发 |
| `main.crithealth` | `low_health` | 条件：血量 ≤35%，按冷却循环触发 |
| `main.healmax` | `low_health` | 条件：血量 = 100%，`once: true` |
| `main.pickup` | `pickup` | 无物品条件，任意拾取触发，靠 cooldown 限频 |
| `main.reload` | `tacz_reload` | |
| `damage[*]` | `hurt` | 所有 hitgroup 合并；排在 `crithit` entry 之后 |
| `murder[*]` | `kill` | 忽略 NPC 分类，全部合并 |
| `callouts[*]` | 轮盘 `<id>` | 每个 callout 一个轮盘 slot，每页最多 8 个 |
| `tacz_shoot` / `tacz_kill` / `tacz_melee` | （空骨架） | TFA-VOX 中无对应事件 |
| `main.fall` | `fall` | 默认 `min_fall_distance: 22`；无音效时不生成 |
| `jump` / `step` / `heal` / `noammo` | 丢弃 | PlayerVOX 无对应 trigger |
| `spot` / `taunt` / `external` | 丢弃 | PlayerVOX 无对应 trigger |

---

### 已知问题与必要的手动调整

脚本自动处理结构转换，但语音包发布前**务必手动检查以下内容**。

**1. 音频文件路径**

TFA-VOX 的音频存放在 `sound/player/<名称>/file.wav`，PlayerVOX 需要放在 `assets/<pack_id>/vox_sounds/file.ogg`。脚本生成的 `sound` 字段格式为 `takina:death1`（pack ID + 文件名），因此你需要：

- 用 `audio_convert.py` 将音频转换为 OGG
- 将转换后的文件放到 `assets/<pack_id>/vox_sounds/`
- 确认文件名与生成的 `sound` 字段一致

**2. 非 OGG 源文件**

脚本会对 WAV/MP3 文件给出警告，并仍然生成对应的 entry。建议先运行 `audio_convert.py`，再检查文件名是否对应。

**3. TACZ trigger 空骨架**

`tacz_shoot.json`、`tacz_kill.json`、`tacz_melee.json` 生成时没有 entry，按需手动填写。详见 [TACZ 兼容](TACZ-Compatibility)。

**4. 冷却时间**

脚本使用保守的默认冷却值，建议根据角色风格和实际音频长度进行调整。

**5. 低血量阈值**

`crithit` 和 `crithealth` 均以 35% 为阈值。`crithit` 音效写入 `hurt.json`，条件为 `"max_health_percent": 0.35`（低血量时被击中触发）；`crithealth` 音效写入 `low_health.json`，同阈值（低血量期间循环触发）。可根据实际音频语义分别调整各文件中的 `max_health_percent`。

**6. `pack_meta.json`**

生成的 `pack_meta.json` 的 `description` 字段为空，`icon` 字段引用 `icon.png`。请补充描述，并将图标放置到 `assets/<pack_id>/textures/icon.png`。
