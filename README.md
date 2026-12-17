---
base_model: OpenMOSS-Team/MOSS-Image-Base
tags:
- lora
- moss-image
- text-to-image
- anime
- character
- bocchi-the-rock
license: other
language:
- zh
- en
---

# 伊地知虹夏 / Ijichi Nijika (Bocchi the Rock!) — MOSS-Image 角色 LoRA · v11

《孤独摇滚！》伊地知虹夏（Ijichi Nijika）的角色 LoRA，为 **MOSS-Image-Base** 训练。
这是 **MOSS-Image** 架构的 LoRA，不能用于 SD1.5 / SDXL / Illustrious 等模型。

## 下载 / Download

权重与样张托管在 Hugging Face（本 GitHub 仓库仅存放模型卡）：

- 仓库页面：<https://huggingface.co/bolio233/nijika-moss-image-lora>
- 权重直链：<https://huggingface.co/bolio233/nijika-moss-image-lora/resolve/main/nijika_v11.safetensors>
- 命令行：`hf download bolio233/nijika-moss-image-lora nijika_v11.safetensors --local-dir .`

## 文件 / Files

| 文件 | 说明 |
| --- | --- |
| `nijika_v11.safetensors` | LoRA 权重（297,387,688 字节，dim 32 / alpha 32，UNet-only）；SHA256 `79cfeeee31e25e26889a5e9d7f514835ecafc4df7cd47920c5b9fe49607f5faf` |
| `samples/` | v11 直出样张与对比图（ComfyUI + MOSS-Image-Base），托管在 HF 仓库 |

## 使用方法 / Usage

- **触发词**：`njkchr`
- **推荐权重**：`0.85 – 0.95`（0.95 附近身份、发型最稳；1.0 刘海中央偶尔开缝；≤0.70 开始丢身份）
- **底模**：`OpenMOSS-Team/MOSS-Image-Base`（官方建议在 Base 上训练/使用 LoRA，本 LoRA 也是 Base 线）
- **采样**：官方默认即可 —— Flow-matching Euler / 50 步 / CFG 3 / shift 5 / uncond skip layer 22；分辨率 1–1.3 MP（如 1152×896、1024×1024）
- 需要更稳的身份（远景、多人、复杂场景）时，可搭配参考图适配器（如 SnapRef，fidelity 0.7 + LoRA 0.6）一起使用

### 示例提示词 / Example prompt

v11 用长自然语言英文 caption 训练，模型吃的是「触发词 + 自然语言描述」而不是 tag 串，最少可以只写：

```text
A medium shot of njkchr, a petite teenage girl with bright yellow-blonde hair tied in a single side ponytail on the left side, a small cowlick on top of her head, large red eyes with thick upper lashes, thick full bangs covering her forehead, wearing a white short-sleeved shirt with a red bow and a dark navy pleated skirt, standing on a school rooftop at sunset, warm golden rim light, shallow depth of field, cel-shaded anime film style.
```

需要精确控制时可以按训练时的写法叠加：`njkchr` + 身份句（单侧马尾在左耳后、整片齐刘海盖住额头、呆毛、红瞳、圆短脸）→ 构图 / 镜头 → 场景与光线 → 画风。

## 训练信息 / Training details

| 项 | 值 |
| --- | --- |
| 底模 | `OpenMOSS-Team/MOSS-Image-Base`（5B DiT；INT8 ConvRot 量化权重 + Qwen3.5-9B 文本编码器 + FLUX.2 small VAE） |
| 训练脚本 | `kohya-ss/sd-scripts` 的 `moss_image_train_network.py`（`networks.lora_generic`） |
| 数据集 | 47 张：35 张全身/半身（长边 1344）+ 12 张近景特写（1024²）；repeats 6 / 22；英文长句 caption |
| 网络 | dim 32 / alpha 32，UNet-only（文本编码器冻结） |
| 学习率 | 2.5e-5，constant |
| 优化器 | AdamW8bit |
| 时间步采样 | `truncated_logit_normal`（mean -1.09, std 0.95），`discrete_flow_shift 1.0` |
| 轮数 / 步数 | 4 epochs / 1896 steps，batch size 1 |
| 分辨率 | 1024（bucketed，768–1344，step 64） |
| 精度与缓存 | bf16，gradient checkpointing，latents / text encoder outputs 落盘缓存 |
| 显存优化 | `--blocks_to_swap 16`（单卡 8GB 可训） |
| 随机种子 | 42 |
| 热启动 | 从上一版 `nijika_v10` 权重续训 |
| 训练耗时 | 约 5 小时 54 分（11.2 秒/步，RTX 4060 笔记本 8GB） |
| 末段 loss | 0.329 |

## 已知局限 / Limitations

- 手部、复杂动作和多人交互仍偏弱（训练集以全身站姿/半身为主）。
- 权重 ≥ 1.0 时刘海中央可能开缝、脸被纵向拉长；≤ 0.70 时身份明显变弱。
- 画风为赛璐璐平涂的日系动画风，与写实 / 3D 风格混用会互相拉扯。
- 只在单一角色上验证过。

## 样张 / Samples

样张托管在 HF 仓库 `samples/` 目录：<https://huggingface.co/bolio233/nijika-moss-image-lora/tree/main/samples>

- `01_v11_vs_v10_compare.jpg`：左 v11 @ seed 9901；中 v11 @ seed 9711；右 v10 @ seed 9901（同提示词）。
- `02_four_angles.jpg`：同一角色四个机位/姿势（高角度靠栏杆、侧面 90°、背影回头、蹲姿抱膝）。
- `03_v11_snapref_compare.jpg`：左 SnapRef 参考图 + v11；中 仅 v11（3D 低角度提示词）；右 v10 基线；下排为脸部裁切。

## 版权与许可 / License & disclaimer

- 本 LoRA 基于 Apache-2.0 许可的 `OpenMOSS-Team/MOSS-Image-Base` 训练得到。
- 《孤独摇滚！》及「伊地知虹夏」角色版权归 あfろ / 芳文社 所有；本 LoRA 为非官方同人创作，仅供学习与个人非商业用途，请勿商用。
