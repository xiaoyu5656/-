# 模型清单

> 本文件记录工作流使用的所有模型及其下载来源。
> 模型文件本身不存入 Git。

---

## 基础模型 (Checkpoint)

| 模型 | 文件 | 来源 |
|------|------|------|
| epiCPhotoGasm V1 | `通用风格epiCPhotoGasm_V1.safetensors` | [CivitAI](https://civitai.com/) / [HuggingFace](https://huggingface.co/) |

## LoRA

| 模型 | 文件 | 来源 |
|------|------|------|
| 室内设计奶油风 V2.0 | `室内设计奶油风（精品）_v2.0.safetensors` | CivitAI / Liblib |

## VAE

| 模型 | 文件 | 来源 |
|------|------|------|
| vae-ft-mse-840000 | `vae-ft-mse-840000-ema-pruned.safetensors` | [HuggingFace](https://huggingface.co/stabilityai/sd-vae-ft-mse) |

## ControlNet

| 模型 | 文件 | 用途 |
|------|------|------|
| LineArt | `control_v11p_sd15_lineart.pth` | 线稿控制 |
| Scribble | `control_v11p_sd15_scribble.pth` | 涂鸦控制 |
| Depth | `control_v11f1p_sd15_depth.pth` | 深度控制 |

来源：[lllyasviel/ControlNet-v1-1](https://huggingface.co/lllyasviel/ControlNet-v1-1)

## BrushNet

| 模型 | 文件 | 用途 |
|------|------|------|
| Segmentation Mask | `brushnet/segmentation_mask.safetensors` | 分割修复 |

来源：[BrushNet GitHub](https://github.com/TencentARC/BrushNet)

## 超分辨率

| 模型 | 文件 | 用途 |
|------|------|------|
| RealESRGAN x2 | `RealESRGAN_x2.pth` | 2倍超分 |

来源：[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)

## 背景去除

| 模型 | 用途 | 来源 |
|------|------|------|
| BRIA RMBG | 背景去除 | [BRIA AI](https://huggingface.co/briaai/RMBG-1.4) |

## 自动打标

| 模型 | 用途 | 来源 |
|------|------|------|
| WD14 Tagger | 图片自动标签 | [SmilingWolf](https://huggingface.co/SmilingWolf/wd-v1-4-vit-tagger) |
