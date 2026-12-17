# notebootk-ai · 光屿局部修图

[![打开局部修图](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/413hy/notebootk-ai/blob/main/Retouch.ipynb)

**[打开 Retouch.ipynb](https://colab.research.google.com/github/413hy/notebootk-ai/blob/main/Retouch.ipynb)** → 全部运行 → 在最后一个单元上传、拖入或粘贴图片。改字和擦除使用普通 CPU 即可，无需 HF Token。首次安装 Noto 中日韩字体和 Tesseract 中英文识别包。原生 Colab 输出区内操作，无需另开网页。

### 怎样把「春日特展」改成「夏夜集市」

1. 选 **精准改字**，在图片上拖动，框住一行原字。四周留几像素背景，尽量避开邻字、图标与边线。小字可以放大到 400% 再选。
2. 松开鼠标自动分析，红色是准备清除的笔画。OCR 结果可手动纠正，点「分析」重新比对字体。若漏掉描边，增大扩边再分析。若误选背景，指定原字色再分析，或缩小范围。背景简单时也可以勾选整框擦除。
3. 直接输入 **夏夜集市**，点击「生成预览」。复杂纹理可改选 LaMa。按住「看原图」比较，可微调字体、字号比例、颜色、加粗、字距、对齐、旋转和偏移。需要保持旧字宽度时选「铺满原字宽」。过长的新内容建议重新框选更宽的位置。
4. 点击「确认修改」再改下一处，最多撤销 12 次。也可直接下载当前预览的原尺寸 PNG。刷新页面、重跑界面或断开前先下载。

| 需求 | 实现与限制 |
|---|---|
| 文字内容必须准确 | 用色差和连通域定位笔画，Tesseract 识别原文，再比较本机候选字体的字形。按旧字墨迹高度和颜色绘制指定内容。每次一行，适合清晰的横排印刷体。手写字、艺术字、渐变、阴影、透视和陌生字体无法保证一致。 |
| 只清除文字或物体 | 选「擦除整个选区」。快速模式使用纯色填充或 OpenCV Telea 修补。复杂背景可选 [LaMa ONNX](https://huggingface.co/Carve/LaMa-ONNX)，首次额外下载约 208 MB，CPU 推理，512 方形输入，细节可能变软。 |
| 按描述替换物体 | 先选择 T4 GPU 并全部运行。选「提示词重绘」，框住物体，用英文描述目标，例如 a small red ceramic vase。按需加载 [SD 1.5 Inpainting](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-inpainting)，含安全检查器，首次约 2.74 GB。结果有随机性，准确改字请用上面的专用模式。 |

**图片处理范围**　整图保存在当前页面画布，选区和附近上下文会发给当前 Colab 运行时计算，只将选区贴回画布。原始文件不会被覆盖。支持 PNG、JPEG、WebP，建议使用不透明 PNG。整图上限 3200 万像素、单边 16384，选区含上下文上限 600 万像素。保留框外画布像素，浏览器解码、色彩管理和透明度转换可能造成与源文件的差异。导出不保留原文件元数据。请只处理有权修改的图片。

---

## 旧版 · 文生图工作台

[![在 Google Colab 打开](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/413hy/notebootk-ai/blob/main/Studio.ipynb)

**[打开 Studio.ipynb](https://colab.research.google.com/github/413hy/notebootk-ai/blob/main/Studio.ipynb)** → 运行时 → 更改运行时类型 → 选 **GPU**（免费 T4 即可）→ **全部运行** → 到最后一个单元点击 **生成**。首次可直接用示例。代码都在 [notebook](Studio.ipynb) 里，使用全新标准 Colab Python GPU 运行时，不需要克隆、登录 Hugging Face 或输入密钥。

## 先用自动档

只有第一个代码单元需要配置。默认 `PROFILE = "auto"`、`DRIVE_CACHE = False`。想在高显存卡上也快速试图可选 `fast`，想在 T4 多花一些时间画细节可选 `xl`。改完全部运行，一次只加载一个档位。

| 自动分档 | 实际权重与精度 | 推荐起步 | 界面上限（面积 / 单边） | 下载量 |
|---|---|---|---|---|
| T4，13 至不足 20 GiB | fast · SDXL FP16 + Hyper-SDXL 8 步 CFG LoRA | 768×768，DDIM，8 步，CFG 6 | 1024² / 1152，可用 896×1152 | 约 7.73 GB |
| L4，20 至不足 30 GiB | xl · 完整 SDXL Base FP16 | 1024×1024，DPM++ 2M，26 步，CFG 6 | 1280² / 1536 | 约 6.94 GB |
| A100，至少 30 GiB 且支持 BF16 | z · 完整 Z-Image Base BF16 | 1024×1024，Flow Euler，32 步，CFG 4 | 1536² / 1792 | 约 20.5 GB |

更大显存但不支持 BF16 时自动选 xl。宽高以 64 递增，最小 512。上限是应用的保守预算，非硬件实测极限。长提示词和其他进程会占用额外显存。SDXL 常在约 1024² 的面积有更好的构图，太大可能重复主体。

**等待多久？** 按持续 20–80 MB/s 加装包、权重载入估算，首次 fast / xl 约 3–10 分钟，z 约 6–22 分钟。网络限速、Drive 和冷启动可能更慢。T4 热机 fast 单张预留 768² 约 6–15 秒，1024² 约 10–25 秒。这是规划估算，未在 Colab 实测本程序。[HF 的 T4 对照测试](https://huggingface.co/blog/lcm_lora) 中标准 SDXL 25 步为 26.5 秒，4 步 LCM 为 8.4 秒，[另一项 T4 测试](https://media.proplyd-ai.com/articles/colab-gpu/) 的 1024² SDXL 30 步约 26 秒。Hyper 的 CFG 会额外计算负面条件，不能直接按步数等比换算。图片下方显示本次推理秒数，另计翻译、提示词预处理与保存时间。

## 使用技巧

- **提示词**支持多行。SDXL 默认遇到汉字就用 [OPUS-MT zh-en](https://huggingface.co/Helsinki-NLP/opus-mt-zh-en)（CC BY 4.0）本地中译英，首次额外下载约 312 MB，在 CPU 上运行。翻译可能漏译或改写专名，参数区可核对译文。中英混写建议分行。SDXL 中文排字较弱，中文海报优先 z，仍需检查错字。
- **长文本**在 SDXL 的两个 CLIP 中各按 75 个内容 token 分段，正负补齐后拼接隐藏状态，第二编码器的分段池化向量取平均。不会只取开头 77 个 token，但跨段关系可能变弱，越长越慢。z 使用原生中文，按聊天模板动态扩展到 2048 tokens，超过会拒绝并显示长度。没有无限上下文保证。
- **负面提示词**可填“模糊，水印，变形”。fast 用保留 CFG 的专门权重，融合强度 0.7 为本项目初始选择。建议 DDIM trailing、8 步、CFG 5–8。Euler 和 DPM++ 2M 可试，偏离蒸馏配置可能失真。xl 可试 25–35 步；z 仅提供模型匹配的 Flow Euler，建议 28–50 步、CFG 3–5。
- **种子**填 -1 随机，或填 0 到 4294967295。每批 1–6 张串行生成，种子逐张加一并按 32 位回绕。点缩略图下的种子或全部历史，可下载所选 PNG、回填单张参数。最近 12 张有缩略图。相同权重、参数与环境便于复现，跨 GPU、驱动或库版本可能有差异。
- **文件**放在 `/content/LightStudio-images`，PNG 的 iTXt `parameters` 字段保存原文、实际提示词、模型修订、种子和参数。分享原图前注意提示词隐私。Drive 开关仅缓存权重到 `MyDrive/LightStudio-models`，挂载需要授权，首次建议关闭。运行时删除后本地历史会丢失。重新全部运行可重建，缓存仍需联网核对版本。
- **显存**使用 PyTorch 原生注意力，T4 自动开 VAE 分块和切片。只取必要权重，不下载 refiner 或 FP32 副本。当前档位能使用半精度，避免 NF4 重量化、FP8 硬件限制与 CPU 卸载开销。OOM 先降到 768² 或 512²，缩短提示词。加载失败或之前装过其他版本库时，断开并删除运行时后选 GPU 全部运行。没有额外加载图生图、ControlNet、任意 LoRA 或放大模型。

## 选型依据 · 2026-12-17 快照

先看 [HF 文生图趋势](https://huggingface.co/models?pipeline_tag=text-to-image&sort=trending)、官方模型卡和示例，再查 [HF 模型 API](https://huggingface.co/api/models/stabilityai/stable-diffusion-xl-base-1.0) 的 downloads（近 30 天）与 likes，以及文件清单。数字会变，下载量也会受到工具自动拉取影响。这里优先考虑免费卡冷启动、可用的负面提示词和中文输入。没有在相同环境对所有模型做画质盲测。

| 候选 | 下载 / 喜欢 | 取舍 |
|---|---:|---|
| [SDXL Base 1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | 4,758,020 / 8,471 | OpenRAIL++，写实、插画和风格化都能起步，LoRA / ControlNet 生态成熟。原版需较多步，英文更稳，动漫专精与文字排版一般。 |
| [Hyper-SD](https://huggingface.co/ByteDance/Hyper-SD) | 94,174 / 1,363 | 8 步 CFG 版本额外约 787 MB，方便快速迭代且保留反向控制，细节和质感可能弱于原版。模型卡未单列明确许可，需同时核对上游条款。 |
| [SDXL-Lightning](https://huggingface.co/ByteDance/SDXL-Lightning) | 348,265 / 2,222 | 2/4/8 步速度有优势，官方示例关闭 CFG，负面提示词需求优先时不选。 |
| [Z-Image](https://huggingface.co/Tongyi-MAI/Z-Image) / [Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | 43,776 / 1,299；847,699 / 5,422 | Apache 2.0，双语、写实和文字有优势。Turbo 少步但官方配方不使用负面引导。选 6B 非蒸馏版，连同文本编码器需约 20.5 GB 权重。 |
| [FLUX.2 klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | 495,372 / 1,196 | Apache 2.0，蒸馏版 4 步兼顾编辑，官方提到约 13 GB 显存，T4 余量有限，低引导配方不适合作为本界面默认。 |
| [Qwen-Image-2.1](https://huggingface.co/Qwen/Qwen-Image-2.1) / [2512](https://huggingface.co/Qwen/Qwen-Image-2512) | 329,510 / 3,815；30,832 / 976 | 中文排版、复杂指令值得关注。2.1 视觉模块约 7B，光该模块就约 14 GB 半精度权重，另有编码器与 VAE，许可见专用条款。2512 更重。 |
| [SD 3.5 Medium](https://huggingface.co/stabilityai/stable-diffusion-3.5-medium) | 125,546 / 1,393 | 构图和文字有吸引力，多编码器增加下载量，需接受 Stability 许可并申请访问。 |
| [PixArt-Σ](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS) / [Playground v2.5](https://huggingface.co/playgroundai/playground-v2.5-1024px-aesthetic) | 5,934 / 112；20,766 / 773 | 前者主干轻但 T5 仍重，后者偏审美和插画。两者近期下载活跃度和现成加速组合都不占优。 |

**框架**按 [GitHub 仓库 API](https://api.github.com/repos/huggingface/diffusers) 的 stargazers_count 与 pushed_at 核对。最近推送是活跃度线索，可能包含自动更新。

| 项目 | Stars / 最近推送 | 对单会话 Colab 的意义 |
|---|---:|---|
| [Diffusers](https://github.com/huggingface/diffusers) | 35,116 / 2026-12-17 | 同一 Python 接口覆盖两种架构，可直接接 notebook 控件，选用。 |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 151,676 / 2026-12-17 | 节点、量化与扩展丰富，通常还要维护前端和工作流。 |
| [AUTOMATIC1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) / [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | 165,431 / 2026-03-02；13,212 / 2025-07-31 | 参数丰富，Forge 注重显存，整套 WebUI 依赖较多。 |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | 54,122 / 2025-12-01 | SDXL 上手简单，跨模型切换灵活性较低。 |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | 29,370 / 2026-12-17 | 画布与资产管理完善，临时会话不需要完整服务。 |

## 使用边界

[Colab 官方 FAQ](https://research.google.com/colaboratory/faq.html) 说明，免费托管运行时绕开 notebook 界面用 Web UI 生成内容容易被终止。因此采用原生 ipywidgets，不启动 Gradio 分享、隧道、后台保活或无人值守服务。资源供应和会话时长动态变化，不能保证分到 GPU 或账号零风险。仅用于合法、符合平台政策和权重许可的学习创作。通用权重不保证输出安全，界面没有额外内容审核。请勿生成违规内容。

本项目只分发代码，所选权重均为公开下载。未集成 gated 模型。若自行改用此类模型，先在模型页接受条款并获准，再用 Colab 左侧密钥面板存只读 HF_TOKEN，通过 google.colab.userdata 读取并在对应下载调用传入。切勿将密钥写进单元格、输出或 Git。
