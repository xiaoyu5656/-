# 服装设计 — 模特穿搭效果图

> 来源：`workflows/sd15-furnature-API.json`
> 节点：CLIPTextEncode #274 + JjkText #316「需要写衣服的材质，布料，颜色等提示词」

## 主提示词（CLIPTextEncode）

```
Fashion design of female model in trendy clothes, denim material, texture, realistic wear, natural light and shadow, detailed display of elegant and unique design of clothing and accessories, white background,
```

## 材质/颜色提示（JjkText #316）

```
Real fabric texture, fashion, top quality, blockbuster, trend, high-end, sense of space, ground,
```

## 质量增强（自动拼接）

```
Top quality, original painting, top quality, high resolution, clear, realistic, extreme, masterpiece,
```

## 组合示例

```
Fashion design of female model in trendy clothes, denim material, texture, realistic wear, natural light and shadow, detailed display of elegant and unique design of clothing and accessories, white background, Real fabric texture, fashion, top quality, blockbuster, trend, high-end, sense of space, ground, Top quality, original painting, top quality, high resolution, clear, realistic, extreme, masterpiece,
```

## 参数

| 参数 | 值 |
|------|-----|
| 基础模型 | SD1.5 + epiCPhotoGasm V1 |
| LoRA | 室内设计奶油风 V2.0 (0.15) — ⚠️ 服装场景建议换成服装类 LoRA |
| 采样器 | dpmpp_2m / karras / 7 steps |
| ControlNet 强度 | LineArt 0.6 / Depth 0.4 / Scribble 0.7 |

## 建议替换

- `denim material` → 按需改为 `silk`, `cotton`, `leather`, `wool` 等
- `female model` → 可改为 `male model`
- `white background` → 可改为纯色或场景背景
