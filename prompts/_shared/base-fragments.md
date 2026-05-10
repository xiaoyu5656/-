# 共享提示词片段

> 工作流中多处复用的通用提示词，按需拼装。

---

## 质量增强

```
Top quality, original painting, top quality, high resolution, clear, realistic, extreme, masterpiece,
```

## 负向提示词（基础）

```
Breast, chest, embedding:ng_deepnegative_v1_75t, NSFW,
```

## WD14 自动排除

```
lineart, black_hair, black_footwear, white_pants, monochrome, grayscale, transparent, line drawing,
```

## LoRA 触发词

```
quhanlora,
```

## 采样器参数参考

| 阶段 | 采样器 | 调度器 | Steps | Denoise |
|------|--------|--------|-------|---------|
| 第一阶段 (BrushNet) | dpmpp_2m | karras | 7 | 0.7 |
| 第一阶段 (粗采样) | euler_ancestral | normal | 20 | 1.0 |
| 第二阶段 (修复) | dpmpp_2m | karras | 7 | 0.4 |

## ControlNet 强度参考

| CN 类型 | 强度 | 起点 | 终点 |
|---------|------|------|------|
| Depth | 0.4 | 0 | 0.4 |
| Scribble | 0.7 | 0 | 1.0 |
| LineArt | 0.6 | 0 | 0.5 |
