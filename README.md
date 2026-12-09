# 乡土中国 · AI 短视频提示词库

Xianyang, Shaanxi, China, around 2010. Rural China short videos, made with Muse Video, 60 seconds each, 16:9, 6 x 10-second segments.

A real, working prompt library — not a template collection. Every prompt below was used to generate a finished 60-second video. The four videos in this repo are originals, made for Douyin's 中视频计划 (3+ original horizontal videos over 1 minute).

## The rules that make it work

- Place: Guanzhong Plain around Xianyang, Shaanxi — **not** the Loess Plateau.
- Era: around 2010. Houses are intact: neat red brick, whitewashed cement walls, grey tile roofs, complete courtyard walls and doors. Never dilapidated.
- Protagonist: a young man, about 20, black short hair, black hoodie, dark trousers. Back and side views only. **No face swap.**
- Sound: ambient sound only. No dialogue, no narration, no subtitles, no background music.
- Look: low saturation, film grain, slow documentary rhythm, hard cuts between segments.
- Continuity: the character description is copied verbatim into every segment prompt. Segments are chained with `resume_from_snapshot_id`, then stitched losslessly with ffmpeg.
- Verification: 3 frames extracted per segment and checked before stitching. What matched the prompt and what drifted is written down in each video's notes.

## Videos

| # | Title | Setting | Length |
|---|-------|---------|--------|
| 1 | 村里走路 / Walking in the village | Xianyang village, poplar road, drying ground, well, village archway | 60.04s |
| 2 | 村口小卖部 / Village-entrance shop | Village archway, poplar road, wheat, shop, drying ground, well | 60.07s |
| 3 | 城市打工回乡 / Returning home from the city | Xi'an construction site, overpass, bus home, Xianyang village | 60.05s |
| 4 | 冬日赶集 / Winter market day | Xianyang village winter market, stalls, drying ground, courtyard, cooking smoke | 60.00s |

Prompts: `prompts/video-1-walk.md`, `prompts/video-2-shop.md`, `prompts/video-3-city-return.md`, `prompts/video-4-market.md`.

Workflow: `docs/workflow.md` — six-part prompt template, segment chaining, stitching, frame verification.

## How it was built

- Video generation: Muse Video, ~10s per segment, 6 segments per video.
- Prompt workflow: `muse-video-prompt-skill` (six-part template → generation → multi-segment stitching → frame verification).
- Stitching: ffmpeg concat, `-c copy`.
- Verification: `extract_frames.py` (ffprobe / ffmpeg, local only).

## License

MIT. The prompts are free to reuse; the generated videos themselves are original works by the author.
