# Awesome Happy Wan Prompts

[简体中文](README.zh-CN.md) · [Browse 170 prompts](prompts/README.md) · [First and last frames](prompts/frames.md) · [Longer sequences](prompts/long.md) · [MIT license](LICENSE)

![Cinematic, product, documentary and fantasy scene studies](assets/cover.webp)

A community directing library for **Happy Wan (HappyWan)**. Start with a shot you can check visually. Can a train cross a bridge without changing its carriage count? Can a printer lift a sheet and reveal the right image at the right moment?

The collection includes **160 adapted briefs**, **6 bilingual animation exercises** and **4 new narrative exercises**. The catalog mixes English and Chinese. Translations of the same scene count once. The prompts have not been benchmarked on HappyWan.

## Try a shot with matching media

Open a scene for both PNG frames and a copyable prompt. Set 16:9 and six seconds, attach the frames in order, then compare the motion halfway through. The silent clips are locally drawn storyboards. For actual model output, see [fal’s four HappyWan videos with the prompts used](https://fal.ai/learn/devs/happywan#happywan-examples).

| First frame | Prompt and last frame | Storyboard |
|---|---|---|
| ![Lighthouse sweep](assets/coast.png) | [Lighthouse sweep](prompts/frames.md#coast) | [MP4](assets/coast.mp4) |
| ![Valley train](assets/rail.png) | [Valley train](prompts/frames.md#rail) | [MP4](assets/rail.mp4) |
| ![Orbital arc](assets/orbit.png) | [Orbital arc](prompts/frames.md#orbit) | [MP4](assets/orbit.mp4) |
| ![Paper rosette](assets/bloom.png) | [Paper rosette](prompts/frames.md#bloom) | [MP4](assets/bloom.mp4) |
| ![Crossing the bay](assets/tide.png) | [Crossing the bay](prompts/frames.md#tide) | [MP4](assets/tide.mp4) |
| ![Mountain ascent](assets/balloon.png) | [Mountain ascent](prompts/frames.md#balloon) | [MP4](assets/balloon.mp4) |

## What HappyWan supports

Alibaba Cloud lists the standard model as `happywan`. Its [model card](https://www.alibabacloud.com/help/en/model-studio/happywan) and [API reference](https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference) document up to **45 seconds**, **24 fps** by default and **480P, 720P or 1080P** output. These are Model Studio specifications checked on 8 December 2026. Providers may expose different settings.

| Goal | Input and practical direction |
|---|---|
| Invent a shot | Write the subject, action, camera path and final composition. Try [cinematic storytelling](prompts/cinematic-storytelling.md). |
| Control the composition | Supply a first frame, last frame or both. Describe what changes between them. |
| Keep an object recognizable | Assign one role per reference, such as shape, movement or rhythm. The documented ceilings are 50 images, 10 videos and 10 audio clips, subject to mode and file limits. |
| Edit footage | Name the change and what stays fixed. Model Studio edit uses adaptive framing and duration `-1`. See [production exercises](prompts/production-control.md). |
| Extend footage | Match direction, light and sound at the join. Single-direction extension returns the new segment. See [Return trip](prompts/long.md). |

For direct Model Studio calls, match the workspace endpoint, key and model region. Save the asynchronous task ID and poll for completion. Budget for billable input video as well as output. Keep the prompt, settings and source permissions with each result. When a brief mentions a document or webpage, extract the relevant facts into text first. Add exact typography in editing.

## Flaq.ai for creators and developers

[Flaq.ai](https://flaq.ai/) provides hosted access to generative media models and APIs. Its [Happy Wan page](https://flaq.ai/models/alibaba/happy-wan/) is a starting point for model access, examples and pricing. It displayed “coming soon” when checked. Confirm availability and the provider’s own request fields before scheduling a batch.

The [Flaq.ai Affiliate Program](https://flaq.ai/affiliate-program/) lets creators, educators and developers share a personal referral link after enrollment. Published terms list 20% on the first eligible order and 10% on subsequent eligible orders within the 60-day attribution window. Eligibility, refunds and the current agreement govern payouts. This link goes directly to the program page.

## Sources and contributions

Flaq AI’s earlier MIT-licensed collection supplied the 160 adapted briefs, banner and ten category illustrations. The covers illustrate themes. The six new MP4s and their PNG endpoints were rendered locally for this project. External videos remain with their publishers.

For a tested contribution, include the exact prompt, provider, model ID, date, settings, permitted inputs, result and one observation about continuity. Keep submissions suitable for all ages. Never include API keys.
