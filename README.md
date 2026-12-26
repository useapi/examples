# useapi.net API examples: PixVerse, image and video workflows in Node.js and Python

Older Node.js and Python examples for the APIs of [useapi.net](https://useapi.net?utm_source=github.com&utm_medium=referral&utm_campaign=examples), a third-party REST API for AI services. You use your own accounts at each service, and one [$15/month subscription](https://useapi.net/docs/subscription?utm_source=github.com&utm_medium=referral&utm_campaign=examples) covers every API (as of December 2026).

**New in December 2026:** the [AI Service Catalog](https://useapi.net/docs/ai-service-catalog?utm_source=github.com&utm_medium=referral&utm_campaign=examples) lists every AI model you can run through useapi.net with its inputs, limits and prices, as JSON for your code. It also tells you what a request costs before you send it. It is free and needs no API token.

New here? Our current examples are in one repo per service. Start with the one you need:

| Repository | What you can make |
|---|---|
| [google-flow-api](https://github.com/useapi/google-flow-api) | Veo 3.1 Lite and Omni 1.2 Flash videos, Nano Banana 3 images |
| [muse-api](https://github.com/useapi/muse-api) | Meta Muse images and videos of up to 30 seconds with sound, on the free plan too |
| [happywan-api](https://github.com/useapi/happywan-api) | HappyWan, Wan 3.0 and Happy Horse 1.1 videos, video edits |
| [dreamina-api](https://github.com/useapi/dreamina-api) | Seedance 2.6 and 2.5 videos, Seedream and GPT Image images, speech and music |
| [google-vids-api](https://github.com/useapi/google-vids-api) | Omni 1.2 Flash videos with talking AI avatars |
| [kling-api](https://github.com/useapi/kling-api) | Kling 4.5 Preview and 4.0 videos, lip-sync avatars, motion control, images up to 8K |
| [pixverse-api](https://github.com/useapi/pixverse-api) | PixVerse V7, Seedance 2.6 and Veo 3.1 videos, Muse Image 2 and Midjourney images, music videos |
| [mureka-api](https://github.com/useapi/mureka-api) | Mureka V9.5 songs, also in your own voice, remixes, stems and sheet music |
| [flowmusic-api](https://github.com/useapi/flowmusic-api) | Google Flow Music songs with Lyria 4, covers, remixes and stems |
| [minimax-api](https://github.com/useapi/minimax-api) | Hailuo 3.0 videos, songs, speech and voice cloning |
| [runway-api](https://github.com/useapi/runway-api) | Seedance 2.6, Kling 4.5 and Gen-4.5 videos, images, lip sync, 4K upscale |
| [acemusic-api](https://github.com/useapi/acemusic-api) | ACE Music songs, covers, mashups and stems |
| [notebooklm-api](https://github.com/useapi/notebooklm-api) | Gemini Notebook (NotebookLM): podcasts and video overviews from your sources |
| [tempolor-api](https://github.com/useapi/tempolor-api) | TemPolor songs with vocals, and instrumentals with key, tempo and chords |

## Swap a face or a person today

> **InsightFaceSwap has ended.** useapi.net discontinued its InsightFaceSwap API on December 22, 2026. Every call answers `410`, and the results of earlier jobs can no longer be read.

- **In a picture:** send your photo and the picture to Nano Banana 3 on the [Google Flow API](https://useapi.net/docs/api-google-flow-v1/post-google-flow-images?utm_source=github.com&utm_medium=referral&utm_campaign=examples), and ask it to put your face on the person in the picture. You need a Google account, no Discord and no InsightFaceSwap membership.
- **In a video you filmed:** [How to Swap a Person or Product in Your Own Video with AI](https://useapi.net/docs/articles/swap-person-or-product-in-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=examples) shows one clip edited by Google Flow, HappyWan, Kling and PixVerse, with the price of each edit and the code.

[![One video of a woman drinking orange juice in a kitchen, edited three ways with AI: another person in a green sweater, a teal bottle instead of the glass, and a red sweater with Christmas lights](https://media.useapi.net/articles/2026-12-09-edit-your-video-with-ai/edit-your-video-with-ai-share-1280x720.jpg)](https://useapi.net/docs/articles/swap-person-or-product-in-video-api?utm_source=github.com&utm_medium=referral&utm_campaign=examples)

*Top left is the filmed clip. The other three are edits made through our APIs.*

## Examples in this repo

> **The old Midjourney API has ended.** The Midjourney API of useapi.net that worked through your own Discord account ended on June 24, 2026. Midjourney V8.2 and Niji V7 images now work through our PixVerse API, with vary and upscale: see [Midjourney API: How to Make Midjourney Images from Code](https://useapi.net/docs/articles/midjourney-api?utm_source=github.com&utm_medium=referral&utm_campaign=examples) and [POST /images/create](https://useapi.net/docs/api-pixverse-v2/post-pixverse-images-create?utm_source=github.com&utm_medium=referral&utm_campaign=examples#midjourney-images). A ready script for it is in [pixverse-api/midjourney](https://github.com/useapi/pixverse-api/tree/main/midjourney). You need a PixVerse plan, Standard or higher, and no Midjourney subscription or Discord.

Each example has an `example.js` (Node.js) and an `example.py` (Python) that do the same, and its own README. The code of the ended steps is kept as it was.

| Example | What it does | Works today |
|---|---|---|
| [`pixverse-demo/`](./pixverse-demo) | Text-to-video and image-to-video with the [PixVerse API](https://useapi.net/docs/api-pixverse-v2?utm_source=github.com&utm_medium=referral&utm_campaign=examples) | Yes |
| [`animate-midjourney-images-with-pixverse/`](./animate-midjourney-images-with-pixverse) | Makes Midjourney images and animates them with PixVerse, results by webhook | Only the PixVerse step. The Midjourney step has ended |
| [`imagine-faceswap-animate/`](./imagine-faceswap-animate) | Makes Midjourney images, swaps the face, animates them with PixVerse, results by webhook | Only the PixVerse step. The Midjourney and the face swap steps have ended |
| [`generate-assets/`](./generate-assets) | Makes many Midjourney images from a list of prompts | No, it uses the old Midjourney API |
| [`generate-assets-with-webhook/`](./generate-assets-with-webhook) | The same, with results by webhook (`replyUrl`) instead of polling | No, it uses the old Midjourney API |

## About useapi.net

[useapi.net](https://useapi.net?utm_source=github.com&utm_medium=referral&utm_campaign=examples) is a third-party service, not affiliated with the companies named here. The [documentation](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=examples) shows how to start, and the [articles](https://useapi.net/docs/articles?utm_source=github.com&utm_medium=referral&utm_campaign=examples) have step-by-step guides.

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).

## License

The example code in this repository is released under the [MIT License](./LICENSE). It covers the example scripts only, not the useapi.net service or API.
