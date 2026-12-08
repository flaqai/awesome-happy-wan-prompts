# Happy Wan on X and YouTube / 视频与提示词实操

[178 scenes / 场景目录](../prompts/README.md) · [8 bilingual exercises / 双语练习](../prompts/studies.md) · [17 languages / 语言](../locales/README.md)

Checked 2026-12-08 against X post text and video metadata, YouTube descriptions, chapter lists and attribution where available. These links open the publishers’ originals. The exercises are newly written, untested interpretations. No frame-by-frame verification or independent performance ranking was performed.

以下按制作问题整理。核对范围包括帖子文字、视频元数据及可获取的作者简介和章节。练习由本项目另写，尚未实测。平台可能要求登录。

## X

| Source / 来源 | What to inspect / 观察重点 | Practice / 练习 |
|---|---|---|
| [HappyWan AI · launch film](https://x.com/HappyWanAI/status/2129968179116113926) | The announcement covers long stories, references, editing and languages. Test one capability per run. 发布片涵盖多项能力，建议分开验证。 | [Dialogue / 对白](../prompts/studies.md#voice) |
| [Venice · two storm sequences](https://x.com/VeniceAI/status/2130005202367615007) | The publisher describes two unedited 15-second runs with the same prompt. Track the horizon and the boat through spray. 暂停比较浪花遮挡前后的船体。 | [Storm / 风浪](../prompts/studies.md#storm) |
| [Omid Aziz · opening and pouring a drink](https://x.com/omidaziz/status/2130013025180733886) | Check when liquid starts and stops. Timing and cost observations apply to this author’s run. 检查拉环、出水与液面变化的先后。 | [Pour / 倒水](../prompts/studies.md#pour) |

The three post captions do not supply a complete reproducible request. [GIGAZINE also documents the posts](https://gigazine.net/news/20261208-alibaba-happywan-video-generation-ai/).

## YouTube

### Rourke · English / 英语

[Full tutorial](https://www.youtube.com/watch?v=hDcMWE0FtTU). The description discloses Higgsfield sponsorship and points to the creator’s prompts. 作者在简介提供提示词入口并披露赞助。

| Jump / 跳转 | Try / 动手做 |
|---|---|
| [02:58 Sound / 声音](https://www.youtube.com/watch?v=hDcMWE0FtTU&t=178s) | [Match two impacts to two sounds / 两次落点与声音同步](../prompts/studies.md#sound) |
| [04:20 FPV / 穿越镜头](https://www.youtube.com/watch?v=hDcMWE0FtTU&t=260s) | [Pass three landmarks in order / 按顺序穿过三个地标](../prompts/studies.md#path) |
| [04:50 Loop / 循环](https://www.youtube.com/watch?v=hDcMWE0FtTU&t=290s) | [Check velocity across the seam / 检查接缝速度](../prompts/studies.md#loop) |
| [06:27 Commercial / 广告](https://www.youtube.com/watch?v=hDcMWE0FtTU&t=387s) | [Plan a 45-second product story / 规划长广告](../prompts/studies.md#ad) |
| [08:40 Languages / 多语言](https://www.youtube.com/watch?v=hDcMWE0FtTU&t=520s) | [Change only the spoken line / 只改台词](../prompts/studies.md#voice) |

### Sanji Nai-Chien · English / 英语

[Commercial walkthrough](https://www.youtube.com/watch?v=BPklsxIzp14). The creator lists prompt resources in the description. Start at [03:13 concept / 构思](https://www.youtube.com/watch?v=BPklsxIzp14&t=193s), [05:14 reference assets / 参考素材](https://www.youtube.com/watch?v=BPklsxIzp14&t=314s), [08:47 prompt and settings / 提示词与设置](https://www.youtube.com/watch?v=BPklsxIzp14&t=527s) or [10:30 literal interpretation / 指令歧义](https://www.youtube.com/watch?v=BPklsxIzp14&t=630s). Try [separating identity and location / 分离主体与场景参考](../prompts/studies.md#refs). Access to linked resources may vary.

### Ozan Sihay · Türkçe / 土耳其语

[HappyWan comparison on fal](https://www.youtube.com/watch?v=GEirNm5uEBg) · [Türkçe rehber](../README.tr.md). Verified title, author and indexed description only. When comparing providers, record actual settings and failed attempts alongside the best take. 已核对作者、标题和索引简介。比较时保留失败次数与实际参数。

## Published prompts / 可对照原提示词的样片

[fal pairs four generated clips with their input prompts](https://fal.ai/learn/devs/happywan#happywan-examples). Compare the brief comedy prompt with the timed documentary and the recurring character in the fantasy sequence. 先读原文预测镜头，再看视频，标记哪些细节来自指令、哪些由模型补全。

## Run log / 对照记录

Copy one row per attempt. Keep inputs, model version, audio flag, duration, ratio and seed (if exposed) fixed when comparing languages. Record the first visible failure time. Check audio separately with a fluent listener. 同一镜头只改变一个变量，保留所有尝试，记录首次出错时间。成本按全部尝试费用除以可用成片数计算。

| Date / 日期 | Provider, model / 平台模型 | Prompt, language / 文本语言 | Inputs, settings / 素材设置 | First issue / 首次偏差 | Cost, result / 费用结果 |
|---|---|---|---|---|---|
| | | | | | |
