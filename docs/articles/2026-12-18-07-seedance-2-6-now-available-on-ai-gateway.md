# Seedance 2.6 now available on AI Gateway

- **Source:** Vercel
- **Rank (today):** #7
- **Ranking metrics:** RSS curated source
- **Published (UTC):** 2026-12-18 18:43
- **Original:** https://vercel.com/changelog/seedance-2-6-now-available-on-ai-gateway

## Summary

Seedance 2.6 from ByteDance (bytedance/seedance-2.6) is now available on AI Gateway. Building on Seedance 2.5's capabilities, it brings quality improvements across prompt following, fast-motion stability, visual consistency, video editing, and clip extension. - Quality upgrades over Seedance 2.5: Follows sequences of actions, camera moves, and dialogue more closely, keeps fast motion steadier, preserves faces, clothing, and props across angles, and handles edits and extensions more reliably.

## Key Takeaways

- - Multimodal generation and references: Generates from text, first and last frames, or up to 50 references (up to 30 images, 10 videos, and audio clips), and edits or extends existing clips.
- - Output formats: Produces 4 to 30 second clips at 24 fps with native audio in 720p, 1080p, or 4K, across 21:9, 16:9, 4:3, 1:1, 3:4, 9:16, and adaptive aspect ratios.
- Use bytedance/seedance-2.6 as the model name: import { experimental_generateVideo as generateVideo } from 'ai'; const { videos } = await generateVideo({ model: 'bytedance/seedance-2.6', prompt: 'A paper boat drifts down a rainy street, then the camera rises to the rooftops.', aspectRatio: '16:9', duration: 5,}); Pass reference images, videos, and audio with inputReferences, and refer to them in the prompt by position: import { experimental_generateVideo as generateVideo } from 'ai'; const { videos } = await generateVideo({ model: 'bytedance/seedance-2.6', prompt: 'The cat from [Image 1] walks into the scene from [Video 1].', aspectRatio: '16:9', duration: 5, inputReferences: [ { data: 'https://raw.githubusercontent.com/vercel/ai/refs/heads/main/examples/ai-functions/data/comic-cat.png', mediaType: 'image/png', }, { data: 'video url', mediaType: 'video/mp4', }, ],}); Try Seedance 2.6 in the model playground.

---
_Auto-generated daily digest entry._
