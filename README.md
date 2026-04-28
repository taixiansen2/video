# Video Production Toolkit

Tai's Tech Lab 视频制作工作流和模板。

```
资料 → 台词 → Remotion动画 → Pexels素材 → 拍摄 → 抠像 → 组装 → 字幕
```

详见 [WORKFLOW.md](WORKFLOW.md)

## 快速开始

1. 复制 `template/` 为新一期目录
2. 安装依赖（Python + Node.js）
3. 按 WORKFLOW 逐步执行

## 核心脚本

| 脚本 | 功能 |
|------|------|
| `scripts/preprocess_hero.py` | rembg AI 抠像 + 背景替换 (GPU DirectML) |
| `scripts/assemble_full_episode.py` | A-roll/B-roll 混合组装 |
| `remotion/` | Remotion React 动画项目 |

## 依赖

```bash
pip install opencv-python numpy onnxruntime-directml rembg tqdm Pillow
cd remotion && npm install
```
