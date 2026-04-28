# Video Production Workflow

Tai's Tech Lab 视频制作全流程，8 个步骤从资料到成品。

---

## 工作流总览

```
资料收集 → 台词撰写 → Remotion动画 → Pexels素材 → 拍摄 → 抠像 → 组装 → 字幕
```

| 步骤 | 工具 | 输出 |
|:---:|------|------|
| 1 | 浏览器 / Markdown | `scripts/*.md` 逐字稿 |
| 2 | 编辑器 | `scripts/` 台词标注时间戳 |
| 3 | Remotion (React) | `exports/remotion-chapter-*.mp4` |
| 4 | Pexels API / ffmpeg | `assets/pexels/*.mp4` |
| 5 | iPhone 拍摄 | `assets/hero/*.MOV` |
| 6 | Python + rembg + ONNX DirectML | `assets/hero_processed/*_processed.mp4` |
| 7 | Python + ffmpeg | `exports/final/episode01-fullcut.mp4` |
| 8 | whisper / 剪映 | SRT 字幕文件 |

---

## 详细步骤

### 1. 资料收集
- 收集选题相关的文章、论文、同类视频
- 整理核心数据、关键概念、故事线
- 输出：Markdown 笔记，作为台词基础

### 2. 台词撰写
- 撰写分章节逐字稿（每章一个主题段落）
- 标注每个 speech segment 的时间戳（拍完标注）
- 输出：`scripts/bittensor-episode-01.md`

### 3. Remotion 动画制作
- 按章节设计白蓝科技风 PPT 式动画
- 模板：hook / roles / subnets / miner_compare / validator_flow / capital_flow / dual_panels / risk_panels
- 启动开发服务器：`cd remotion && npm run studio`
- 批量渲染：`npm run render:all-chapters`
- 输出：`exports/remotion-chapter-01.mp4 ~ remotion-chapter-09.mp4`

### 4. Pexels 素材收集
- 按章节主题搜索对应 B-roll 素材（代码、数据中心、图表等）
- 配置在 `scripts/assemble_full_episode.py` 的 `PEXELS_CLIPS` 字典中
- 自动下载：组装脚本首次运行自动拉取

### 5. 素材拍摄
- iPhone 录制口播视频，一个 hero 文件对应一个章节
- 输出：`assets/hero/IMG_XXXX.MOV`
- 配置 speech segments 时间戳到 `CHAPTERS` 列表

### 6. 脚本抠像（背景替换）
- 使用 rembg + ONNX Runtime DirectML 进行 AI 背景去除
- GPU 加速：Intel Arc / NVIDIA / AMD 均可
- 背景替换为壁炉客厅主题图片
- 运行：`python scripts/preprocess_hero.py`
- 输出：`assets/hero_processed/IMG_XXXX_processed.mp4`

### 7. 视频组装
- Python 脚本自动拼接 A-roll（人物口播）+ B-roll（Remotion 动画 + Pexels 素材）
- 每章只播一次完整动画，其余以人物为主
- B-roll 时长根据段落自动计算（4-7s）
- 运行：`python scripts/assemble_full_episode.py`
- 输出：`exports/final/episode01-fullcut.mp4`

### 8. 字幕生成
- 使用 whisper 自动语音识别生成 SRT
- 或导入剪映手动调整
- 输出：`exports/subtitles/episode01.srt`

---

## 目录结构

```
episodeXX/
├── assets/
│   ├── brand/              # 品牌 logo
│   ├── hero/               # 原始口播视频 (.MOV)
│   ├── hero_processed/     # 抠像后视频 (.mp4)
│   ├── pexels/             # 下载的 B-roll 素材
│   │   └── fireplace-bg.jpg  # 虚拟背景图
│   ├── bittensor/          # 项目相关图片
│   └── web/                # 抓取的网页素材
├── config/
│   ├── episode01.json      # 章节定义
│   └── style.json          # 配色/字体/尺寸
├── exports/
│   ├── remotion-chapter-*.mp4  # Remotion 渲染的每章动画
│   └── final/
│       └── episode01-fullcut.mp4  # 最终成品
├── remotion/               # Remotion React 项目
│   ├── package.json
│   └── src/
│       ├── Root.jsx       # 注册 Composition
│       ├── Episode01.jsx  # 主时间线
│       ├── templates.jsx  # 各章动画模板
│       └── theme.js       # 配色/字体/尺寸
├── scripts/
│   ├── assemble_full_episode.py  # 视频组装主脚本
│   ├── preprocess_hero.py       # 抠像+背景替换
│   └── *.md                     # 逐字稿
└── temp/                   # 临时渲染片段
```

---

## 环境依赖

### Python
```bash
pip install opencv-python numpy onnxruntime-directml rembg tqdm Pillow
```

### Node.js (Remotion)
```bash
cd remotion && npm install
```

### 系统
- ffmpeg >= 5.0 (需在 PATH)
- Node.js >= 18
- Python >= 3.10
