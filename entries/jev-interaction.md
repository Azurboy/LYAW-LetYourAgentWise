---
title: Jev-Interaction：何时开口是可写的决策
title_en: "Jev-Interaction: when to speak is a written decision"
primary: engineering
sides: [interaction, practice]
topics: [turn-taking, full-duplex, cascade, policy, replay, evaluation]
date: 2026-11-30
sources:
  - title: native-bond-lab/Jev-Interaction
    url: https://github.com/native-bond-lab/Jev-Interaction
  - title: README.zh-CN.md（默认分支 dev）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/dev/README.zh-CN.md
  - title: README.zh-CN.md（发布分支 main，基准表仍在这篇里）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/main/README.zh-CN.md
  - title: 通话策略（dev）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/policy.zh-CN.md
  - title: 基准测试（dev）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/benchmarks.zh-CN.md
  - title: 常见问题（dev）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/faq.zh-CN.md
  - title: Call protocol（dev）
    url: https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/protocol.md
  - title: Release v0.3.0
    url: https://github.com/native-bond-lab/Jev-Interaction/releases/tag/v0.3.0
  - title: Release v0.2.0
    url: https://github.com/native-bond-lab/Jev-Interaction/releases/tag/v0.2.0
  - title: 科技爱好者周刊 · 开源自荐 #13668
    url: https://github.com/ruanyf/weekly/issues/13668
status: active
---

# Jev-Interaction：何时开口是可写的决策

## 判断

Jev-Interaction 把「这一刻开不开口、怎么开口」从「说什么」里拆出来。回答用的语言模型负责内容。Jev 负责时机：对一道用自然语言写的选择题给出各选项的概率，策略再把概率变成一个动作。这样就不需要为了轮次去训练一个新的端到端全双工、speech-to-speech 模型。

它是级联，不是一套开源的语音到语音权重。仓库是 Apache-2.0 的 alpha 交互框架，包版本 0.3.0。默认法官是托管 API，调用要 `JEV_API_KEY`。框架开源，不等于默认的整条语音栈可以离线运行。

同一段停顿不该只有一个动作。对方可能还在念号码，也可能刚刚讲完一件难事。静音时长读不出这个差别。所以轮次要能按任务改，并且改完能对照录下来的通话。能改，也不等于评测表上的数字就是克隆仓库、用默认配置会得到的行为。下文的数字都是项目自己报告的。

这篇按 2026-11-30 的默认分支 `dev`（`5cd0aa4`）来写。2026-11-13 的中文长文早于 v0.2.0（2026-11-16）和 v0.3.0（2026-11-20）。两边不一致时，以现行仓库为准，并在「边界与反例」里记下文章里后来变掉的部分。

## 为什么重要

语音里的全双工，难的往往不是下一句写什么，而是这一拍谁拥有话轮。两秒没有声音，在客服里可能要继续等，在陪伴里可能该应一声。专用的轮次检测模型或端到端语音模型可以把这件事做快，但产品侧不容易看见它为什么停，也不容易按任务改。

Jev-Interaction 的做法是把控制面留在文字和策略里：耳朵（人声检测、识别、可选的声音模型和声纹）只出信号；Jev 回答关于用户和这通电话的小事实；策略在阈值上选一个动作；语言模型写台词。慢的一层和快的一层互不等待。这个拆分可以搬到别的 agent 上：把「做什么」和「现在做不做」分成两个可分别审计的决定，而不是指望一个生成模型顺带把时机也学对。

## 值得内化的原则

**时机和内容分开。** 现行中文 README 的结构仍是：语音识别 → Jev 判断 → 任意大模型 → 任意语音合成。识别、回答模型和合成都可以换，轮次规则不必跟着重写。会话接口仍按 16 kHz、单声道 PCM16、每帧 200 毫秒送音频，助手说话时音频也继续上行。

**判断写成题、概率和策略。** 一道题描述这一刻的事实，Jev 返回选项上的概率，`ThresholdPolicy`、`ArgmaxPolicy` 或 `SamplePolicy` 把它变成动作。`Config` 的默认策略是阈值，集中在一处。抽签还在，要自己选。客服配置把冷场设成取最大项，那一步仍然是确定的。阈值或取最大项都让同一组概率走出同一个动作，录下来的通话才重放得动。

**问事实，用人设改阈值和时机。** v0.3 起，题目问的是用户和这通电话上的小事（说完了没有、上一句把话轮留给了谁、压着说的是附和还是自己的话），不问「模型现在该怎么做」。题目不随人设改写。`prompt` 给回答模型；`manner` 仍出现在 Jev 读到的状态开头；行为差别主要由 `turn_taking` 的让路、插话和冷场时机承担。项目用写好的时刻测过两个人设：用户事实的概率几乎不动（平均差 0.002 到 0.048），该不同的地方不同在阈值上。这是他们自己的测量。

**四个时刻，一次回答，一个动作。** 用户在说、双方都安静、两人同时说、模型在说。每个时刻只有一组互不重叠的动作。模型正在说的时刻不问 Jev。用户持有话轮时，接话、插话和垫一声是同一次选择，而不是三道各判各的题。冷场问四件关于记录的事实，安静了多久由引擎的时钟决定，不再问「以这个人设，现在该不该开口」。

**同一个声音不是同一个行为。** 停顿、重叠和一声「嗯」都要先落到时刻和任务上。只有声音、识别还没有词时，不向 Jev 发让路题，播放也不先按住。声音若压在线上持续到 `JEV_BARGE_STOP_MS`（默认 1200 毫秒），这句仍会停，不管法官有没有被问到。有了词之后，`overlap_ask_ms`（默认 400 毫秒）到点就把迄今的词送去问；话继续放，直到 Jev 判定对方需要话轮，或碰到同一条上限。客服配置可以把句中长停顿留给他（可能在念号码）；陪伴配置会更快接话、更常应声。信号相同，策略可以不同。

**播放、生成和对方真正听到的，分开记。** 计划中的回复、已经生成并送给客户端的 `line`、客户端上报的 `playback`（`playing` / `idle`）、以及 `stop` 之后回报的 `heard`，不是同一份文本。账本把对方听到的留在这一回合里，没听到的记入 `Turn.unheard`。`finish_line` 丢掉还没播的队列，让当前句说完；`stop` 丢掉播放。让路停的是这句语音。

**让路不自动撤销已经发生的事。** 在 2026-11-30 的 `dev` 上，`_stop_line` 推进回复代号、结束生成和播放，并通知客户端；它不取消后台 executor。任务要 `/stop` 或通话结束才停。任务的进展写在同一条只追加的 `Ledger` 上，这句话还没被说出来，记录也还在。进程外面已经做成的事（下单、付款）不在轮次层回滚。v0.3.0 标签里还没有 `tasks.py`，后台任务是默认分支上尚未发布的部分。

**先重放，再相信一句改动。** 日志记下 Jev 读到的状态、题目和概率。改阈值可以在这些概率上重走。`jev-interaction replay` 会把录下的题目，或改写后的题目，重新发给法官。没有人工标签时，选项翻转只说明行为变了，不是准确率变好。重放会再次调用法官，不是离线把声音再播一遍。

## 边界与反例

**开源框架，不是离线的语音模型。** 状态栏写的是 alpha。决策层是仓库声称在他们消费级语音产品里规模化跑过的部分；网页客户端是最简示例；基准脚本还没放进仓库。Jev 不听音频，也不判断有没有人在说话。耳朵出信号，Jev 回答文本状态上的题。可选的 SmartTurn 等声音模型会读音频，那是耳朵，不是法官。识别可以换成免密钥的 sherpa-onnx，合成可以换成 Edge TTS，`JEV_URL` 也可以指向另一个讲同一协议的法官（发布说明里的中国大陆方案用百炼）。这些替换都要单独接、单独验。默认路径仍然是托管的 Jev。项目写明自己与 TypeSafe 无关联、未获其背书。

**2026-11-13 的长文有几处已被后来的版本改掉。** 公开检索没有找到这篇长文的稳定 URL，下面只记录它和现行仓库对得上、以及对不上的地方，不转载原文。

- 文章把 `turn`、`listen`、`floor`、`cut_in`、`quiet` 写成五类相对独立的决策，`turn` 里还包括等多久、该回复还是只应声。v0.3.0 改成上面的四个时刻和「一次回答，一个动作」。`wait` 和默认情况下的 `kind` 不再发送。旧日志要用当时的题目重放。
- 文章把 Hold 播放写成正常路径：检测到声音先按住，等识别，没有有效文本再续上。v0.2.0 删除了 `hold` / `unhold`。现行路径不先按住播放；让路题要等识别出词。声音压在线上达到默认 1200 毫秒时，仍会停掉这句。
- 文章所处的评测把弱点概括成主要读文字和计时。0.3.0 起，默认可以让 Jev 和 SmartTurn v3.2 都对「说完没有」投票，两边都说完才接（`sound_rule = "and"`）。Jev 仍然不分类原始音频。
- 文章里的 `SamplePolicy` 还在。变的是默认值：现在默认阈值，发出去的人设不再靠抽签。`support.yaml` 的 `quiet` 仍是 `argmax`。中文 README 的总表把客服策略写成「阈值」；以配置文件为准，`quiet` 是取最大项，其余几项是阈值。取最大项是确定的，和抽签不同。

**旋钮能改变行为。这不等于文本法官换掉了专用的音频轮次检测。** 基准文档写明：数字测的是产品里的通话引擎，按 0.1 的做法（同一决策层；0.1 之后实验性的应声和打断改动还没重测）。「零样本」指没有用这些基准的数据训练这套控制；它不表示法官本身没有训练，也不表示没有在测试里选过配置。

项目报告、且文档自己标了条件的数字，只保留下面这些：

- Full-Duplex-Bench v1.0，每类固定种子 50 条。真人对话停顿被当成说完：0.18。两处测试改动之后为 0.08：用户声音还在继续时不问「要不要开口」；应声限制在 3 个词以内。合成停顿从 0.12 到 0.06。文档写这两处当时只在测试里验证，还没进当时的引擎。现行默认的应声上限是 6 个词（`listen_max_words`），测试用的是 3。路线图仍写着要在产品引擎里打开测过的旋钮。0.08 和 0.06 不是默认配置的成绩。
- 另有一个未默认开启的阈值：Jev 对「说完了」的把握到 0.8 才回答。真人对话停顿降到 0.04，平常回答的中位等待从 0.8 秒到 1.8 秒。
- 「全部旋钮一起开」是另一组测试配置（`overlap_ask_ms=1000`，默认 400；`listen_max_words=3`，默认 6；`not_for_me=True`，默认关；`far_db=10`，默认不设），不是上面那一行的终点，也不是线上默认。真人对话停顿 0.06，对照 Gemini（high）0.10；插话被接住 0.98，对照 Gemini（minimal）1.0；合成停顿 0.14，对照 Gemini（high）0.007。被插话后多久回话，这一列是 1.68 秒，对照 0.34 秒。这是插话之后的回话时间，不是平常回答的中位延迟。v1.5 上用户真插话时的停下延迟 1.21 秒，对照 GPT-4o 0.23 秒；对方在跟旁人说话时接着说 0.40，对照 Gemini 0.99；背景人声下接着说 0.56，对照 Nova Sonic 0.98。v1.5 每类 25 条，文档写调整前后的变化落在 ±0.08 里。
- LiveKit eot-bench，只看文字、英文验证集：误切 5% 要等 924 毫秒，文档放在所列表的中游。0.3.0 起引擎默认是文字和声音一起、两边都说完才接。同一文档给出的 eot-bench v1.0：中文在误切 2% 时等 1050 毫秒（VoxTurn 1078，闭源 LiveKit v1 1006）；英文 1248 毫秒（VoxTurn 1000）。300 毫秒这一档，中文误切 32.2%，高于 VoxTurn 的 25.0% 和 LiveKit v1 的 20.6%。这两条线是在同一批数据上选的，没有留出集，也还没在录下来的真实通话上测过。
- TurnBench 只跑了 dev 集 6 段对话、约 1 小时。阈值和问法在这 6 段上挑，文档写明数字偏乐观。只看文字：说完了的召回 0.67（16 个里第 8，误判不超过 0.10），插话召回 0.92（第 4）。路线图里的完整 dev 集是 38 段，这次没有跑。
- 任务配置是否拉开行为：四份配置、12 段录音，每格 3 条。文档自己的结论是只能看方向。

README 开头的「领先」摘要，用的是打开测过的旋钮之后的名次（16 项里 3 项第一、8 项前三）。读摘要时要连同上面的条件。文档还写了一句「据我们所知，这是第一个……」。这篇笔记不采用这个说法。

**作者自己把声学稳健性划在级联外面。** 2026-11-21，署名为汤圆llm 的回复，针对孙杨在 2026-11-18 提出的口音、语速、噪声和干扰问题，说明这是级联，这些维度「应该都不太行」。公开检索没有找到这条评论的稳定链接，所以这里只把它当作作者陈述的限度，不当作独立测量。它和现行架构是对齐的：这些维度落在耳朵上。Jev 看不到原始音频。背景人声和纯声学节奏，也正是项目报告里落后的项目；即使用上声音模型，300 毫秒档和英文端点仍然落后于专门的音频模型。

**`dev`、`main` 和版本号不是同一棵树。** 默认分支是 `dev`。贡献说明写明改动先进入 `dev`，`main` 只放发布。2026-11-30 的 `dev` 比 v0.3.0 标签多出未发布改动，包括编程助手里的语音、后台任务和休眠；`pyproject` 里的版本号仍是 0.3.0。`main`（`bd9e3c0`，2026-11-23）还没有 `docs/policy.zh-CN.md` 和 `docs/benchmarks.zh-CN.md`，策略和基准表仍写在中文 README 里。`dev` 把这些原文挪进了 `docs/`。核对数字时两边都能对上；引用路径时要写明分支。

## 来源

2026-11-30 逐条打开。仓库事实对的是当天的 `dev` `5cd0aa4`，并对照了 `main` `bd9e3c0` 和标签 v0.3.0（`47ffd26`）、v0.2.0。

- 仓库与中文说明：<https://github.com/native-bond-lab/Jev-Interaction>，默认分支 `dev` 的 [README.zh-CN.md](https://github.com/native-bond-lab/Jev-Interaction/blob/dev/README.zh-CN.md)。发布分支上的 [中文 README](https://github.com/native-bond-lab/Jev-Interaction/blob/main/README.zh-CN.md) 仍包含完整基准表。
- 现行策略、基准、常见问题和通话协议：[`docs/policy.zh-CN.md`](https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/policy.zh-CN.md)、[`docs/benchmarks.zh-CN.md`](https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/benchmarks.zh-CN.md)、[`docs/faq.zh-CN.md`](https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/faq.zh-CN.md)、[`docs/protocol.md`](https://github.com/native-bond-lab/Jev-Interaction/blob/dev/docs/protocol.md)。「Jev 不听音频」写在策略说明和常见问题里。
- 版本： [v0.3.0](https://github.com/native-bond-lab/Jev-Interaction/releases/tag/v0.3.0)（2026-11-20）写明四个时刻、阈值、SmartTurn、声纹、中国大陆法官和 `TTS_API_KEY`。[v0.2.0](https://github.com/native-bond-lab/Jev-Interaction/releases/tag/v0.2.0)（2026-11-16）去掉 Hold，并写明当时 README 里的基准仍是 0.1 行为，实验改动尚未重测。
- 播放与任务的行为，对的是 `dev` 上的 `session.py`、`ledger.py`、`decisions/floor.py`、`tasks.py`、`replay.py` 和 `profiles/support.yaml`。v0.3.0 树里没有 `tasks.py`。
- 在线演示的 URL 当天返回成功：<https://pupunpu-jev-interaction.hf.space/>，以及 README 列出的 <https://huggingface.co/spaces/pupunpu/Jev-Interaction>。这篇的判断不依赖演示当时的通话质量。
- 账号 yj972（v0.3.0 的发布者）在 2026-11-23 的开源自荐只复述了核心做法，不是 11 月 13 日那篇长文：<https://github.com/ruanyf/weekly/issues/13668>。
- 2026-11-13 长文的标题是「Jev-Interaction：不训练新的全双工模型，把“什么时候说话”写成自然语言决策」。当天没有找到可核对的公开 URL，因此来源列表不给链接。候选页 <https://blog.mushroom.cv/blog/jev-interaction-full-duplex-voice-decisions/> 是另一篇 2026-11-11 的第三方笔记，写的是 0.1.0 快照，不是这篇长文。
- 汤圆llm 在 2026-11-21 的那句限度，来自该长文下的评论记录。没有找到稳定链接，不单列 URL。
