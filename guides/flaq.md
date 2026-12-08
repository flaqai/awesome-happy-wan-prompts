# Flaq.ai · API and affiliate guide / 平台接入与联盟营销

[English](../README.md) · [简体中文](../README.zh-CN.md) · [17 languages](../locales/README.md)

Checked 2026-12-08. [Flaq.ai](https://flaq.ai/) offers hosted generative media tools and model APIs. Its [Happy Wan listing](https://flaq.ai/models/alibaba/happy-wan/) displayed “coming soon” when checked. Check availability before budgeting. 阿里云模型规格与第三方平台的开放状态、字段及定价需分别核对。

## From one shot to a batch / 从单镜头到批量制作

1. Pick a measurable shot such as [the train](../prompts/frames.md#rail). Keep the same two frames and change only one instruction. 先检查车厢数量和行驶方向，再调整速度。
2. Consult the [API docs](https://flaq.ai/docs/) for the selected route. Keep credentials server-side. Save the request without secrets, model identifier, task ID if provided and output. 按实际接口确认素材格式、音频、时长、任务查询和失败处理。
3. Count every billed attempt. If five attempts cost $2 each and two clips are usable, the cost is $5 per usable clip. This is illustrative. 示例数字仅演示算法，实际价格以平台为准。

## Affiliate workflow / 联盟推广实操

Use the [official enrollment page](https://flaq.ai/affiliate-program/). Sign in, complete your profile, accept the terms and create a referral link. Pair it with something reproducible, such as a side-by-side comparison using the same inputs. Keep dates, expenses and failed attempts visible. 在教程、评测或课程中展示可复现的参数，标注测试日期、失败次数和素材来源。使用个人链接前说明利益关系。

> Example disclosure / 披露示例
> I may earn a commission on eligible purchases made through this referral link.
> 如果你通过此推荐链接完成符合条件的购买，我可能获得佣金。

### Example / 佣金示例

Assume the same attributed user places two eligible orders during the 60 days following registration. 假设同一被推荐用户在注册后 60 天内完成以下两笔有效订单。

| Order / 订单 | Eligible amount / 可计佣金额 | Rate / 比例 | Estimated / 预估 |
|---|---:|---:|---:|
| First / 首笔 | $50 | 20% | $10 |
| Next / 后续 | $30 | 10% | $3 |

The illustrative total is $13 before review. Orders outside the window are excluded from this example. Refunds, chargebacks, risk cancellations, attribution and policy checks can affect payment. 实际结算以审核及现行协议为准。本文链接不带个人推广码。
