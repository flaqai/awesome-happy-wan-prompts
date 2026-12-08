# Awesome Happy Wan 视频提示词库

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português do Brasil](README.pt-BR.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [Русский](README.ru.md) · [Bahasa Indonesia](README.id.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [हिन्दी](README.hi.md) · [Türkçe](README.tr.md)

[English](README.md) · [全部 178 个场景](prompts/README.md) · [首尾帧练习](prompts/frames.md) · [长镜头、续写与对白](prompts/long.md) · [MIT 许可](LICENSE)

![电影、商品、纪实和幻想场景示意](assets/cover.webp)

这里收录了 160 条改编提示词、新增的 6 组双语动画练习、4 条叙事练习和 8 条视频实操练习。目录保留各条目的原始写作语言，同一场景的中英文只计一次。主题涵盖商品广告、短剧、自然观察、建筑、工业、科普和镜头连续性。库内提示词尚未逐条用 HappyWan 实测。

## 从 X 和 YouTube 学拍视频

[6 条视频来源与教程章节](guides/videos.md) · [8 条中英双语练习](prompts/studies.md) · [17 种语言的倒水提示词](locales/pour.md)

从[倒水](prompts/studies.md#pour)检查物理连续性，跟着[循环镜头](prompts/studies.md#loop)练接缝，再用[45 秒台灯广告](prompts/studies.md#ad)练分镜。新增练习根据公开主题独立编写，尚未实测。

## 用一组首尾帧开始

点击场景名，下载两张 PNG，按顺序设为首帧和尾帧。选择 16:9、6 秒，复制中文或英文提示词。先看中间一帧的运动路径，再检查结尾。比如列车过桥时，即使首尾位置正确，也要看中途有没有多出车厢。

下表视频均为本地绘制的无声动态分镜。要查看真实模型输出，可对照 [fal 发布的四组 HappyWan 视频与原提示词](https://fal.ai/learn/devs/happywan#happywan-examples)，其中包括长篇自然纪实和多镜头幻想场景。

| 首帧 | 提示词与尾帧 | 动态分镜 |
|---|---|---|
| ![灯塔扫海](assets/coast.png) | [灯塔扫海](prompts/frames.md#coast) | [MP4](assets/coast.mp4) |
| ![山谷列车](assets/rail.png) | [山谷列车](prompts/frames.md#rail) | [MP4](assets/rail.mp4) |
| ![星体绕行](assets/orbit.png) | [星体绕行](prompts/frames.md#orbit) | [MP4](assets/orbit.mp4) |
| ![纸花展开](assets/bloom.png) | [纸花展开](prompts/frames.md#bloom) | [MP4](assets/bloom.mp4) |
| ![帆船过湾](assets/tide.png) | [帆船过湾](prompts/frames.md#tide) | [MP4](assets/tide.mp4) |
| ![热气球升空](assets/balloon.png) | [热气球升空](prompts/frames.md#balloon) | [MP4](assets/balloon.mp4) |

## Happy Wan 模型介绍

阿里云文档使用 **HappyWan**，标准版模型标识为 `happywan`。根据 2026 年 12 月 8 日核对的[模型说明](https://www.alibabacloud.com/help/en/model-studio/happywan)和 [API 文档](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference)，单次生成最长 45 秒，默认 24 fps，提供 480P、720P 和 1080P。具体平台可能只开放其中一部分规格。

| 创作任务 | 输入与写法 |
|---|---|
| 文生视频 | 交代主体、动作、机位和落幅。长片按时间段写，每段安排一个可检查的变化。可从[电影叙事](prompts/cinematic-storytelling.md)开始。 |
| 图生视频 | 可指定首帧、尾帧或首尾两帧。重点写运动方向、速度和需要保持的细节。 |
| 多素材参考 | 图片定外观，视频定动作，音频定节奏。文档列出的上限分别为 50 张、10 段和 10 段，还需满足具体模式与文件限制。 |
| 视频编辑 | 同时写清修改区域和保留区域。阿里云编辑模式使用自适应比例，时长参数为 `-1`。参考[制作控制练习](prompts/production-control.md)。 |
| 视频续写 | 先描述接缝处的光线、运动和环境声。单向续写返回新增片段，需与原片拼接。可练习[渡船返航](prompts/long.md)。 |

直连阿里云时，工作空间域名、密钥和模型地域需匹配。提交异步任务后保存任务 ID，轮询结果。估算费用时也要考虑输入视频秒数。脚本中的特殊画幅可在后期裁切，网页、表格和文档先整理成已核对的文字，精确字幕和数据建议后期添加。

## Flaq.ai 项目介绍

[Flaq.ai](https://flaq.ai/) 为创作者和开发者提供生成式媒体模型与托管 API，可通过 [Happy Wan 中文模型页](https://flaq.ai/zh/models/alibaba/happy-wan/)了解模型、示例和接入信息。核对时英文页面仍显示即将上线。批量调用前，请确认平台开放状态、请求字段与当前价格。

创作者可以用同一张已授权的商品图，比较不同模型对构图、动作和材质的还原。开发者可从 [Flaq.ai API 文档](https://flaq.ai/docs/)查看认证方式、请求示例和模型参数。先跑一个短镜头，记录输入、设置和失败次数，再估算整条片子的成本。

[接入检查清单、佣金计算与推广示例](guides/flaq.md)

## Flaq.ai 联盟营销计划

[Flaq.ai 官方联盟计划](https://flaq.ai/affiliate-program/)适合制作教程、模型评测、课程或工具集成的创作者和开发者。用普通账号登录，填写联盟资料并确认协议，即可创建个人推荐链接。在教程或评测中分享时，建议在链接旁说明佣金关系。

| 被推荐用户注册后 60 天归因期内的订单 | 公布的佣金比例 |
|---|---:|
| 首笔有效付费订单 | 20% |
| 后续有效付费订单 | 10% |

退款、拒付、风控取消、归因记录和违规审核都会影响结算。具体以现行协议为准。本项目链接直达官方介绍页，不含个人推荐码。

## 素材与投稿

160 条改编提示词、横幅和 10 张分类配图来自 Flaq AI 原有的 MIT 许可项目。分类配图用于说明题材。新增的 6 组首尾帧和 MP4 在本地绘制，外部实测视频保留在发布方页面。

欢迎提交适合全年龄阅读的案例。请附完整提示词、平台、模型标识、日期、参数、素材授权情况、结果和一条具体观察。请勿提交密钥。
