# useapi.net API examples

Node.js and Python examples for the APIs provided by [useapi.net](https://useapi.net): the [InsightFaceSwap API](https://useapi.net/docs/api-faceswap-v1), the [PixVerse API v2](https://useapi.net/docs/api-pixverse-v2) and the old Midjourney API v3.

> **The old Midjourney API has ended.** The Midjourney API of useapi.net that worked through your own Discord account ended on June 24, 2026. Midjourney V8.2 and Niji V7 images now work through our PixVerse API, with vary and upscale: see [Midjourney API: How to Make Midjourney Images from Code](https://useapi.net/docs/articles/midjourney-api) and [POST /images/create](https://useapi.net/docs/api-pixverse-v2/post-pixverse-images-create#midjourney-images). A ready script for it is in [pixverse-api/midjourney](https://github.com/useapi/pixverse-api/tree/main/midjourney). You need a PixVerse plan, Standard or higher, and no Midjourney subscription or Discord. The examples that use the old Midjourney API are kept as they were and are marked below.

Each example ships parallel `example.js` (Node.js) and `example.py` (Python) implementations, with its own README.

* [Automate asset generation with the Midjourney API](https://github.com/useapi/examples/tree/main/generate-assets) — batch-generate images from a list of prompts. Ended: it uses the old Midjourney API.
* [Automate asset generation with the Midjourney API (webhook)](https://github.com/useapi/examples/tree/main/generate-assets-with-webhook) — the same workflow driven by `replyUrl` webhooks instead of polling. Ended: it uses the old Midjourney API.
* [Create AI videos with the PixVerse API](https://github.com/useapi/examples/tree/main/pixverse-demo) — text-to-video and image-to-video generation with PixVerse v2. Still works.
* [Animate Midjourney images with PixVerse (webhook)](https://github.com/useapi/examples/tree/main/animate-midjourney-images-with-pixverse) — generate images with Midjourney v3, then animate them with PixVerse v2. The Midjourney step ended; the PixVerse step still works.
* [Face swap and animate Midjourney images (webhook)](https://github.com/useapi/examples/tree/main/imagine-faceswap-animate) — generate with Midjourney v3, face-swap with InsightFaceSwap, animate with PixVerse v2. The Midjourney step ended; the face swap and PixVerse steps still work.

Visit our [Discord Server](https://discord.gg/w28uK3cnmF) or [Telegram Channel](https://t.me/use_api) for any support questions and concerns.

We regularly post guides and tutorials on the [YouTube Channel](https://www.youtube.com/@useapi-net).
