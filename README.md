# Sprite Action Library · 精灵扩展动作库

[Sprite Action Studio](https://github.com/hunmer/sprite-action-studio) 的扩展资源，共 51 个动作。每个动作提供一张横向透明 PNG 帧条，中文名称、帧数、播放速度和分组记录在 [catalog.json](catalog.json)。每套骨架的 10 个基础动作随工坊提供。

| 骨架 | 单帧尺寸 | 扩展动作数 | 示例 |
| --- | --- | ---: | --- |
| [64px_3h](64px_3h/) | 64 × 64 | 42 | 武器攻击、翻滚、攀爬、骑行、表情 |
| [64px_chibi_2h](64px_chibi_2h/) | 64 × 64 | 8 | 斜向待机、步行、多方向奔跑 |
| [256px_hd_chibi](256px_hd_chibi/) | 256 × 256 | 1 | 掏枪左右扫射 |

**双手持手枪射击** · `64px_3h / pistol_shoot` · 12 帧，12 FPS

![双手持手枪射击的横向帧条](64px_3h/pistol_shoot/pistol_shoot-90.png)

## 预览与搜索

使用 Python 3.10+。在线查看仅需克隆工坊。已有工坊时，直接在工坊根目录运行后两条命令。

```bash
git clone https://github.com/hunmer/sprite-action-studio.git
cd "sprite-action-studio"
python3 "scripts/sprite_to_mannequin.py" search "手枪" --source github
python3 "scripts/serve.py"
```

打开 [GitHub 动作预览](http://127.0.0.1:8765/preview.html#github)，选择对应骨架，输入动作 ID 或中文名称查看动画。

要离线使用或编辑资源，在工坊根目录运行以下命令，将两个仓库放在同一级目录。

```bash
git clone https://github.com/hunmer/sprite-action-library.git "../sprite-action-library"
python3 "scripts/sprite_to_mannequin.py" search "手枪" --source local
```

已有本地动作库时可用 `git -C "../sprite-action-library" pull --ff-only` 更新。自定义路径和仓库地址见[工坊配置](https://github.com/hunmer/sprite-action-studio#readme)。

## 目录与索引格式

```text
catalog.json
64px_3h/
├── pistol_shoot/
│   └── pistol_shoot-90.png
└── sword_slash/
    └── sword_slash-45.png
256px_hd_chibi/
└── gun_sweep/
    └── gun_sweep-0.png
```

实际文件路径为 `<骨架 ID>/<动作 ID>/<PNG 文件名>`。例如，`catalog.json` 中 `64px_3h.actions.pistol_shoot` 的内容如下。

```json
{
  "label": "双手持手枪射击",
  "frame_count": 12,
  "fps": 12,
  "strip": "attack/pistol_shoot-90.png",
  "custom": true
}
```

- `strip` 中的 `attack` 表示预览分类。读取文件时取末尾文件名，拼到骨架和动作目录下。
- 帧条从左到右播放。图片宽度等于单帧宽度乘以帧数，高度等于单帧高度。示例为 768 × 64 像素。部分旧动作使用 `frames` 数组，帧数取数组长度。
- `actions` 存放扩展动作。统计数量时使用该字段。`order` 定义合并后的显示顺序，可以包含基础动作。
- `groups` 定义动作组，`aliases` 和 `alias_labels` 记录别名及其标签。同名分组会覆盖工坊预设中的分组，编辑时保留需要的基础动作。

## 维护动作库

1. 在工坊中按[生成与质检指南](https://github.com/hunmer/sprite-action-studio/blob/main/SKILL.md) 准备动作，检查透明度、帧序和脚底位置。新动作使用独立 ID，避免覆盖基础动作。
2. 在工坊根目录执行 `commit-action`。例如，以下命令假设暂存目录已包含 `staging_action.json` 及对应 PNG。

   ```bash
   python3 "scripts/sprite_to_mannequin.py" commit-action \
     --skeleton 64px_3h --staging "gen/mannequin/staging/cast_spell" --group combat
   ```

3. 选择本地源，刷新预览，确认帧数和播放效果。若手动添加 PNG，需同步更新索引，仅复制文件不会被识别。
4. 在动作库仓库中检查变更，将 PNG 和 `catalog.json` 一起提交。`commit-action` 只写本地文件，不会执行 Git 提交或推送。
