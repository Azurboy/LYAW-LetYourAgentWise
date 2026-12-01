---
title: Unlimited-SVG：把图像重绘成可编辑的 SVG
title_en: "Unlimited-SVG: redraw an image as editable SVG"
primary: engineering
sides: [practice]
topics: [svg, vision-language, moe, inference, deepseek-ocr]
date: 2026-12-01
sources:
  - title: Hugging Face model card baidu/Unlimited-SVG
    url: https://huggingface.co/baidu/Unlimited-SVG
  - title: Unlimited SVG Works project site
    url: https://unlimited-svg.github.io/
  - title: baidu/Unlimited-SVG (code)
    url: https://github.com/baidu/Unlimited-SVG
  - title: ModelScope baidu/Unlimited-SVG
    url: https://modelscope.cn/models/baidu/Unlimited-SVG
  - title: "DeepSeek-OCR: Contexts Optical Compression"
    url: https://arxiv.org/abs/2510.18234
status: active
---

# Unlimited-SVG：把图像重绘成可编辑的 SVG

## 判断

Unlimited-SVG，项目页上也叫 Unlimited SVG Works，是百度文心多模态团队放出的多模态模型：把一张图重绘成结构化、可以再编辑的 SVG，而不是再写一段看图说话。模型卡的发布行是 2026-12-01。引用题名是 “Unlimited SVG Works: Trace On -- Projection of Visual Worlds into SVG-Anything”。

它声明自己建在 DeepSeek-OCR 上。输入侧用 DeepEncoder，把一张 2048×2048 的图压成 1024 个视觉 token；解码侧是 MoE，并称每个 token 只激活约 0.5B 参数，用来撑起常常超过 10,000 token 的 SVG。这两句是项目自己的架构说明。Hub 上能单独核对的是另一组数：检查点为 BF16，参数总量 3,336,106,240，权重文件约 6.67 GB。总量和「每 token 激活约 0.5B」不是同一个口径。

仓库里有权重、配置和一条写明的推理路径。项目页写着技术报告 coming soon。模型卡、GitHub README 和项目页都没有评测表，也没有 tokens/s 或显存数字。下面把能核对的设计和不能外推的宣传分开。

## 为什么重要

看图说话停在名字和关系上，对不齐坐标、线宽、字体和前后层次，也没法把输出渲染回去和原图核对。SVG 是一份直接可渲染的标记：形状有坐标和颜色，图层表达谁挡住谁。对 agent 来说，这是一条把「看见」写成可检查工件的路，而不是多要一段无法回放的描述。

长 SVG 贵在解码，不在那一眼。复杂图的标记经常很长。视觉前缀如果也长，预填充和解码都会被拖住。Unlimited-SVG 的设计选择是把前缀压短，让有限的上下文主要留给输出，并用稀疏激活去写这串长 token。这是工程上值得留下的拆法。它没有同时证明画得准。

## 值得内化的原则

**先分清三套数字。** 项目声称：2048×2048 → 1024 个视觉 token；每 token 激活约 0.5B；复杂 SVG 经常超过 10,000 token，并能以实时速度写过这个长度。Hub 报告的是权重总量 3,336,106,240（BF16）和约 6.67 GB 的单文件 `model-00001-of-000001.safetensors`。配置里写得下的是结构：`max_position_embeddings` 32768，64 个路由专家、2 个共享专家、每 token 6 个专家，12 层，`hidden_size` 1280，`model_type` 为 `deepseek_vl_v2`，类名是 `UnlimitedSVGForCausalLM`（并列出 `DeepseekOCRForCausalLM`）。结构说明它是 MoE、上下文留得下长输出。它单独证明不了 0.5B 这个激活数，也证明不了实时。

**预处理是模型的一部分。** 卡片和 GitHub README 的路径一致，平台是 x86-64 Linux，用 `uv`，NVIDIA 驱动，一块能跑 BF16 的 GPU。没有写显存下限。图先把透明通道合成到白底，避免透明变成黑；再按长边缩放到 2048、保持比例，居中垫到 2048×2048 的灰底（RGB 127,127,127），不切块。提示是 `<image> SVG:`。推理调用使用 `base_size=2048`、`image_size=2048`、`crop_mode=False`。输出里取第一段完整的 `<svg>…</svg>`，并用 XML 解析检查它是否完整。两条路径都有：Transformers 直接加载 `baidu/Unlimited-SVG`；vLLM 把同一模型当成本地服务。vLLM 示例会改已安装包里的 `vllm/.../deepseek_ocr.py`，把 `BASE_SIZE`、`IMAGE_SIZE` 设为 2048、`CROP_MODE` 设为 false，再以上下文 32768、一次一条序列启动，客户端最多要 30000 个新 token。安装命令和脚本以卡片为准，这里不抄。

**温度按图种选，示例默认却是贪心。** 卡片写：CAD、示意图、图表用低温度（例如 0–0.3），保住几何和文字；照片和自然场景用更高温度（例如 0.5–0.8），避免笔画循环。两条示例默认都不采样：Transformers 里 `do_sample=False`，vLLM 里 `temperature=0`。印出来的 Transformers 包装会把传入的 `temperature` 丢掉，再强制贪心。卡片自己也写了：要采样，就换成 `do_sample=True` 并传入 `temperature`，不要留着那段贪心覆盖。贪心的意义是同一张图尽量走出同一份 SVG，便于比较改动。

**许可只覆盖这份发布。** GitHub 仓库和 Hugging Face 模型仓库的 `LICENSE` 都是 MIT，版权 2026 Baidu；Hub 卡片的 `license` 为 `mit`，权重未 gated。卡片上没有另附权重许可或使用附加条款。DeepSeek-OCR 的论文和代码不因此改许可。

## 边界与反例

**没有技术报告，就没有质量结论。** 项目页写 Technical report coming soon。引用是 `@misc`，URL 指向项目站，不是一篇 arXiv 论文。检索没有找到同名技术报告。因此「细小文字、细线和精确坐标都被保住」「像人一样分层重绘」「任意图像」都还是项目页和模型卡的说法。项目页有原图和 SVG 渲染的案例，这次没有把案例当测量。演示页 <https://unlimited-svg.github.io/demo/> 能打开，这次没有跑一张图。

**「实时」和「可本地部署」没有硬件账。** 卡片没有 tokens/s，也没有最低显存。vLLM 示例是单序列（`--max-num-seqs 1`），`--gpu-memory-utilization 0.8`，`--max-model-len 32768`，每条 prompt 限一张图，客户端 `max_tokens=30000`。卡片又说图像占 1024 个视觉 token。这三条上限加一条短提示，在 32768 里还放得下，余量不大。它们是配方，不是测出来的速度。

**配置里的分辨率和推理设置不是同一档。** `config.json` 的 `candidate_resolutions` 和 `vision_config.image_size` 写的是 1024。推理示例把 `base_size` 和 `image_size` 设成 2048，并关掉切块。1024 个视觉 token 是卡片对 2048 这一档的说法，配置文件里没有这个计数字段。

**不要把 DeepSeek-OCR 的 OCR 数字挪过来。** 论文（arXiv:2510.18234）写的是光学压缩：DeepEncoder 约 380M，80M 的 SAM-base 加 300M 的 CLIP-large，中间用 16 倍卷积压缩；解码器是 3B MoE。推理时在 64 个路由专家里激活 6 个，另加 2 个共享专家，约 570M 激活参数。论文给出的原生分辨率是 512（64 token）、640（100）、1024（256）、1280（400）；1024×1024 的例子是 4096 个 patch 压成 256 个视觉 token。摘要里的精度是文档 OCR：压缩比小于 10 倍时 97%，约 20 倍时仍约 60%。这不是 SVG 还原。Unlimited-SVG 的 `language_config` 写着同一组专家数（64、6、2）。这只能说明配置长得像，不能把论文的 570M 或 OCR 精度记到它头上。`hidden_size` 1280、12 层是不是那颗 3B 解码器，两边都没有写明。Unlimited-SVG 的 2048、不切块，是它自己的推理设置。按论文的 16 倍压缩，2048 的图会落到 1024 个视觉 token，和卡片的说法在算术上一致；卡片没有另给这个模型的 token 计数或还原误差。激活约 0.5B 与论文的 570M 接近，仍是项目声明，不是这份笔记重算的结果。

**点名的前沿模型不是一次 SVG 对照实验。** 模型卡把 GPT-6.2 Astra 和 Claude Fable 5.2 写成不想依赖的大型 API。项目页多写了 Gemini 4 Argon，并给了三条厂商发布作为参考文献（OpenAI，2026 年 11 月；Anthropic，2026 年 11 月；Google，2026 年 9 月）。这次打开了 OpenAI 的《Introducing GPT-6.2 Astra and Sol》，页内也使用 Claude Fable 5.2 这个名字。没有打开 Anthropic 或 Google 的发布页。Unlimited-SVG 没有在同一套图上给出和它们的 SVG 对比。

**展望不是能力。** 项目页后半写了三件尚未交付的事：把 SVG 合成当作通用视觉语言模型的预训练任务、用可渲染代码把理解和生成合成一件事、以及服务具身操作。读的时候停在已发布的权重和推理路径上。

Hub 仓库创建于 2026-11-25，这次核对时最后修改是 2026-12-01（提交 `b75458ab`）。GitHub 仓库同样创建于 2026-11-25，最后推送也是 2026-12-01。模型卡的发布行写的是同一天，并另写了一条：权重也放在 ModelScope。这篇按当天打开的页面写，不把新闻稿里的转述当作第二来源。

## 来源

2026-12-01 打开。

- 模型卡与权重元数据：<https://huggingface.co/baidu/Unlimited-SVG>。发布行、架构叙述、温度、预处理和两条推理路径在这里。Hub API 给出 BF16 参数总量 3,336,106,240；文件列表给出约 6.67 GB 的 safetensors。`config.json` 提供专家数、上下文长度、`vision_config.image_size` 和 `deepseek_vl_v2`。`LICENSE` 为 MIT，版权 2026 Baidu。
- 同文的代码仓库：<https://github.com/baidu/Unlimited-SVG>。README 与模型卡的推理说明一致，许可证同为 MIT。权重在 Hugging Face，不在这个 Git 仓库的体积里。README 把 ModelScope 页写成另一处权重地址：<https://modelscope.cn/models/baidu/Unlimited-SVG>。该页当时能打开；这篇的数字不取自对它的转写。
- 项目站：<https://unlimited-svg.github.io/>。同一套架构数字，并多了 Gemini 4 Argon、案例页，以及 “Technical report coming soon”。演示：<https://unlimited-svg.github.io/demo/>。
- DeepSeek-OCR 论文：<https://arxiv.org/abs/2510.18234>。用来核对 DeepEncoder 的 16 倍压缩、已发表分辨率档，以及 OCR 指标不能挪作 SVG 成绩。
- GPT-6.2 Astra 的厂商页：<https://openai.com/index/introducing-gpt-6-2-astra-sol/>。只用来确认这个名字是 OpenAI 的公开称呼，页内也写了 Claude Fable 5.2。不把它当作 SVG 质量的证据。
