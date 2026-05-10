# 室内设计 — 奶油风主题

> 来源：`workflows/sd15-furnature-API.json`
> 节点：JjkText #350「需要输入主题元素和背景」

## 正向提示词

```
Interior design, bright, sunny, spacious, herbal nature style theme, high-end color matching, sofa, carpet, blanket, seat, table, lamps,
quhanlora,
```

## 质量增强（自动拼接）

```
Top quality, original painting, top quality, high resolution, clear, realistic, extreme, masterpiece,
```

## 组合示例

```
quhanlora, Interior design, bright, sunny, spacious, herbal nature style theme, high-end color matching, sofa, carpet, blanket, seat, table, lamps, Top quality, original painting, top quality, high resolution, clear, realistic, extreme, masterpiece,
```

## 参数

| 参数 | 值 |
|------|-----|
| 基础模型 | SD1.5 + epiCPhotoGasm V1 |
| LoRA | 室内设计奶油风 V2.0 (0.15) |
| 采样器 | dpmpp_2m / karras / 7 steps |
| CFG | — |
| 尺寸 | 1024 × 1024 |

## 建议替换

- `herbal nature style` → `minimalist`, `japandi`, `wabi-sabi` 等风格词
- 家具列表按需替换：`sofa, carpet, blanket, seat, table, lamps`
