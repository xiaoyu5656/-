# 小宇的 AI 设计工作流仓库 🎨

> ComfyUI 工作流 & 提示词管理 | 室内设计 · 服装设计

## 📁 目录结构

```
├── workflows/          # ComfyUI 工作流 JSON
├── prompts/            # 提示词库
│   ├── interior/       #   室内设计
│   └── fashion/        #   服装设计
├── models-list.md      # 模型清单 & 下载链接
└── .gitignore
```

## 🛠 工作流

| 文件 | 用途 | 基础模型 |
|------|------|----------|
| `sd15-furnature-API.json` | 室内/家具效果图生成 | SD1.5 + epiCPhotoGasm |

### 核心管线
- **ControlNet** ×3：LineArt + Scribble + Depth
- **BrushNet**：分割引导修复
- **BRIA RMBG**：背景去除
- **RealESRGAN**：超分辨率 ×2
- **WD14 Tagger**：自动打标
- **LoRA**：室内设计奶油风

## 🚀 使用方式

```bash
# 克隆
git clone https://github.com/xiaoyu5656/-.git

# 加载工作流
# 将 workflows/ 下的 JSON 拖入 ComfyUI 界面即可
```

## 📝 更新日志

- 2026-05-10：初始化仓库，上传 sd15-furnature 工作流
