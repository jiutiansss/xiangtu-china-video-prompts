# Workflow

## Six-part prompt template

```
[Duration / aspect] [One-sentence scene]
Character: age / gender / appearance / clothing / hairstyle (exact colours and styles)
Setting: place / time / light / atmosphere
Beats (with timecode):
  0-2s: ...
  2-5s: ...
Camera: position / movement / shot size / handheld or stable / forbidden moves
Sound: ambient sound / foley / dialogue (if any)
Restrictions: do not ... (list every forbidden item: clipping, deformation, skin smoothing, etc.)
```

Character description is copied **verbatim** into every segment. Rewriting it is the #1 cause of face drift.

## Multi-segment long video (>10s)

- One prompt per segment, max 10s each, 2–3 shots per segment.
- Each segment header: `This is segment N of a 60-second short (X–Y seconds), continuing the same character / setting / light / texture as the previous segment.`
- Generate segment 1 normally, note its `snapshot_id`.
- Segment N+1 passes `resume_from_snapshot_id = segment N's snapshot_id`. Do not resend the reference image.
- Check every segment is the same size (ffprobe width/height) before stitching.

## Stitching

```bash
printf "file 'seg1.mp4'\nfile 'seg2.mp4'\nfile 'seg3.mp4'\n" > concat-list.txt
ffmpeg -y -loglevel error -f concat -safe 0 -i concat-list.txt -c copy <title>-full.mp4
ffprobe -v error -show_entries stream=duration -of default=noprint_wrappers=1 <title>-full.mp4
```

## Verification

- Extract 3 frames per segment. Check: character / clothing / setting — what matched, what drifted.
- Check segment boundaries ±1s and every key beat for face change, clothing jumps, setting breaks.
- Audio and motion continuity cannot be fully checked from frames — final check is watching the finished video.

## Known limits (honest)

- Built-in video face-lock is weak. Reference images do not guarantee likeness. No face swap is used in this project.
- AI text on signs, plaques and packaging is often garbled — keep text out of close-ups.
- Side faces can come out closer than the brief. Back views are the safest.
