# Muse Image 2.0 and Muse Video 2.0 now available on AI Gateway

- **Source:** Vercel
- **Rank (today):** #6
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-17 18:54
- **Original:** https://vercel.com/changelog/muse-image-2-0-and-muse-video-2-0-now-available-on-ai-gateway

## Summary

Muse Image 2.0 and Muse Video 2.0 from Meta are now available on AI Gateway. Muse Image 2.0 generates and edits images from text and reference images. Muse Video 2.0 generates 720p clips from 4 to 30 seconds, with sound, from a prompt and optional reference images, videos and audio.

## Key Takeaways

- - Edit or combine up to 10 input images in one request, referenced in the prompt as @Image1, @Image2, and so on - Better text rendering, with people and products that stay recognizable across images - Exact output sizes at any aspect ratio from 1:4 to 4:1, up to about 4.6 million pixels - WebP, PNG, or JPEG output, with up to 10 images per request Use meta/muse-image-2.0 as the model name: import { generateImage } from 'ai';import { writeFileSync } from 'node:fs'; const { image } = await generateImage({ model: 'meta/muse-image-2.0', prompt: 'A jazz night poster that reads "Blue Hour"', size: '1536x1024',}); writeFileSync('poster.webp', image.uint8Array); To combine images, pass them with the prompt and refer to each by position: import { generateImage } from 'ai';import { readFileSync, writeFileSync } from 'node:fs'; const { image } = await generateImage({ model: 'meta/muse-image-2.0', prompt: { text: 'Put the cat from @Image1 in the garden from @Image2', images: [readFileSync('cat.png'), readFileSync('garden.jpg')], },}); writeFileSync('scene.webp', image.uint8Array); Use meta/muse-video-2.0: import { experimental_generateVideo as generateVideo } from 'ai'; const { videos } = await generateVideo({ model: 'meta/muse-video-2.0', prompt: 'A paper sailboat drifts on a quiet pond at sunrise.', duration: 5, aspectRatio: '16:9',}); Try Muse Image 2.0 and Muse Video 2.0 in the model playground, or see the image generation and video generation guides.
- AI Gateway provides a unified API for calling models, tracking usage and cost, and configuring retries, failover, and performance optimizations for higher-than-provider uptime.
- It includes built-in custom reporting, Zero Data Retention support, budgets for API keys, routing rules, and more.

---
_Auto-generated daily digest entry._
