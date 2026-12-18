---
title: Pipeline - FFmpeg + Whisper + Remotion
tags: [workflow, video, ffmpeg, whisper, remotion]
created: 2026-12-18
---

# Pipeline: FFmpeg + Whisper + Remotion

ใช้ 3 ตัวร่วมกัน ทำ **คลิปสั้นแนวตั้งพร้อมซับ animate ทีละคำ** (แบบ TikTok/Reels/Shorts) จากวิดีโอดิบ

กลับไป: [[00 Video Tools MOC]]

```mermaid
flowchart LR
  A[raw.mp4] -->|FFmpeg: ตัด + ครอป 9:16| B[clip.mp4]
  B -->|FFmpeg: ดึงเสียง 16kHz mono| C[audio.wav]
  C -->|Whisper: ถอดเสียงระดับคำ| D[captions.json]
  B --> E[Remotion]
  D --> E
  E -->|render| F[final.mp4]
  F -->|FFmpeg: loudnorm + บีบอัด| G[upload.mp4]
```

---

## ขั้นที่ 1 — เตรียมคลิปด้วย [[FFmpeg]]

```bash
# ตัดช่วงที่ต้องการ + ครอปเป็นแนวตั้ง 1080x1920 + 30fps
ffmpeg -ss 00:02:10 -to 00:03:05 -i raw.mp4 \
  -vf "crop=ih*9/16:ih,scale=1080:1920,fps=30" \
  -c:v libx264 -crf 18 -c:a aac -b:a 192k my-video/public/clip.mp4

# ดึงเสียงสำหรับ Whisper (normalize ความดังก่อนช่วยให้แม่นขึ้น)
ffmpeg -i my-video/public/clip.mp4 -vn -af loudnorm -ar 16000 -ac 1 -c:a pcm_s16le audio.wav

# ความยาวคลิป (ใช้ตั้ง durationInFrames)
ffprobe -v error -show_entries format=duration -of csv=p=0 my-video/public/clip.mp4
```

## ขั้นที่ 2 — ถอดเสียงด้วย [[Whisper]] → `captions.json` (format ของ `@remotion/captions`)

```python
# transcribe.py
import json
from faster_whisper import WhisperModel

model = WhisperModel("large-v3", device="auto", compute_type="auto")
segments, _ = model.transcribe("audio.wav", language="th",
                               word_timestamps=True, vad_filter=True)

captions = []
for seg in segments:
    for w in seg.words or []:
        captions.append({
            "text": w.word,                 # คำ (อาจมีช่องว่างนำหน้า)
            "startMs": round(w.start * 1000),
            "endMs": round(w.end * 1000),
            "timestampMs": round((w.start + w.end) / 2 * 1000),
            "confidence": w.probability,
        })

json.dump(captions, open("my-video/public/captions.json", "w", encoding="utf-8"),
          ensure_ascii=False, indent=2)
print(f"{len(captions)} words")
```
```bash
python transcribe.py
```
> [!tip] เปิด `captions.json` ตรวจคำผิดก่อน render เสมอ — แก้ใน JSON ง่ายกว่าแก้วิดีโอ

## ขั้นที่ 3 — ประกอบวิดีโอใน [[Remotion]]

```tsx
// src/Short.tsx
import { AbsoluteFill, OffthreadVideo, staticFile } from "remotion";
import { Captions } from "./Captions"; // component จากโน้ต [[Remotion#4. ซับแบบ animate จาก Whisper]]

export const Short = () => (
  <AbsoluteFill>
    <OffthreadVideo src={staticFile("clip.mp4")} />
    <Captions />
  </AbsoluteFill>
);
```
```tsx
// src/Root.tsx  — durationInFrames = ความยาว(วินาที) × 30
<Composition id="Short" component={Short} fps={30} width={1080} height={1920} durationInFrames={Math.ceil(55 * 30)} />
```
```bash
npm run dev                                   # ดู preview, ปรับสไตล์ซับ
npx remotion render Short out/final.mp4 --crf=18
```

## ขั้นที่ 4 — Final touch ด้วย [[FFmpeg]]

```bash
# ปรับความดังเป็นมาตรฐานแพลตฟอร์ม (-14 LUFS) + faststart สำหรับอัปโหลด
ffmpeg -i out/final.mp4 -c:v copy -af loudnorm=I=-14:TP=-1.5:LRA=11 \
  -c:a aac -b:a 192k -movflags +faststart upload.mp4

# thumbnail
ffmpeg -ss 1 -i upload.mp4 -frames:v 1 thumb.jpg
```

---

## Checklist

- [ ] คลิปดิบ → ตัด + ครอป 9:16 (FFmpeg)
- [ ] ดึงเสียง 16kHz mono (FFmpeg)
- [ ] ถอดเสียง `--language th` + word timestamps (Whisper)
- [ ] ตรวจ/แก้คำใน `captions.json`
- [ ] ตั้ง `durationInFrames` ให้ตรงความยาวคลิป
- [ ] Preview ใน Remotion Studio
- [ ] Render
- [ ] loudnorm + faststart (FFmpeg)
- [ ] อัปโหลด 🚀

## ไอเดียต่อยอด
- ทำทุกขั้นเป็นสคริปต์เดียว (`make` / `npm run build:short`) และ render เป็นชุดด้วย `renderMedia()`
- ใช้ `silencedetect` (FFmpeg) หาจุดเงียบ → ตัดช่วงพูดติดขัดอัตโนมัติ
- แปลซับเป็นภาษาอังกฤษด้วย Whisper `--task translate` ทำเวอร์ชัน 2 ภาษา
- ใช้ WhisperX แยกผู้พูด → ใส่สีซับต่างกันตามคน
