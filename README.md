# notebook-ai · 光屿局部修图

[![打开局部修图](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/413hy/notebook-ai/blob/main/Retouch.ipynb)

**[打开 Retouch.ipynb](https://colab.research.google.com/github/413hy/notebook-ai/blob/main/Retouch.ipynb)** → 全部运行 → 在最后一个单元上传、拖入或粘贴图片。改字和擦除使用普通 CPU 即可，无需 HF Token。首次安装 Noto 中日韩字体和 Tesseract 中英文识别包。原生 Colab 输出区内操作，无需另开网页。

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
