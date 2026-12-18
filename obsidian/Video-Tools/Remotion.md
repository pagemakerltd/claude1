---
title: Remotion
tags: [video, react, motion-graphics, remotion]
aliases: [remotion]
created: 2026-12-18
links: https://www.remotion.dev/docs
---

# Remotion

> [!info] คืออะไร
> Remotion คือ framework สำหรับ **สร้างวิดีโอด้วย React** — เขียน component, ใช้ CSS/SVG/Canvas/WebGL แล้ว render ออกมาเป็น MP4
> เหมาะกับ: motion graphics, ซับแบบ animate, วิดีโอที่สร้างจากข้อมูล (data-driven), วิดีโอเป็นชุดจาก template, intro/outro
> เบื้องหลังใช้ headless Chrome จับภาพทีละเฟรม แล้วใช้ [[FFmpeg]] (มาในตัว) รวมเป็นวิดีโอ

กลับไป: [[00 Video Tools MOC]]

> [!warning] License
> ใช้ฟรีสำหรับบุคคล / ทีมเล็ก (ตามเงื่อนไขของ Remotion) บริษัทที่ใหญ่กว่านั้นต้องซื้อ Company License — เช็ค https://www.remotion.dev/license ก่อนใช้เชิงพาณิชย์

---

## 1. เริ่มโปรเจกต์

```bash
# ต้องมี Node.js 18+ (แนะนำ LTS ล่าสุด)
npx create-video@latest          # เลือก template เช่น Hello World, Blank, TikTok
cd my-video
npm run dev                      # เปิด Remotion Studio (preview ในเบราว์เซอร์)
```

โครงสร้างหลัก:
```
my-video/
├─ src/
│  ├─ index.ts        ← registerRoot(RemotionRoot)
│  ├─ Root.tsx        ← ประกาศ <Composition> ทั้งหมด
│  └─ MyVideo.tsx     ← component วิดีโอ
├─ public/            ← ไฟล์ asset (วิดีโอ, เสียง, รูป, ฟอนต์, captions.json)
└─ remotion.config.ts ← ตั้งค่า render
```

---

## 2. แนวคิดหลัก

| แนวคิด | อธิบาย |
|---|---|
| **Composition** | "วิดีโอ 1 ตัว" กำหนด `id`, `width`, `height`, `fps`, `durationInFrames` |
| **Frame** | ทุกอย่างคิดเป็นเฟรม ไม่ใช่วินาที → `วินาที × fps = เฟรม` |
| `useCurrentFrame()` | เฟรมปัจจุบัน (เริ่มที่ 0) — หัวใจของ animation |
| `useVideoConfig()` | อ่าน `fps`, `width`, `height`, `durationInFrames` |
| `interpolate()` | แปลงช่วงเฟรม → ค่า (opacity, ตำแหน่ง ฯลฯ) |
| `spring()` | animation แบบสปริง เป็นธรรมชาติ |
| `<Sequence>` | เลื่อนเวลาเริ่ม/จำกัดความยาวของ component ลูก |
| `<Series>` | เรียง Sequence ต่อกันอัตโนมัติ |
| `<AbsoluteFill>` | div เต็มจอแบบ absolute (ใช้ซ้อน layer) |
| `staticFile()` | อ้างไฟล์ใน `public/` |

> [!important] กฎทอง
> animation ต้อง **ขึ้นกับ `frame` เท่านั้น** — ห้ามใช้ CSS transition/animation, `setTimeout`, `Math.random()` (ใช้ `random('seed')` ของ Remotion แทน) เพราะ render แบบขนานหลายเฟรมพร้อมกัน

---

## 3. ตัวอย่างโค้ด

### Root.tsx
```tsx
import { Composition } from "remotion";
import { MyVideo } from "./MyVideo";

export const RemotionRoot = () => (
  <>
    <Composition
      id="MyVideo"
      component={MyVideo}
      durationInFrames={30 * 10}   // 10 วินาที ที่ 30fps
      fps={30}
      width={1080}
      height={1920}                // แนวตั้ง 9:16
      defaultProps={{ title: "สวัสดี Remotion" }}
    />
  </>
);
```

### MyVideo.tsx — fade + slide + spring
```tsx
import { AbsoluteFill, interpolate, spring, useCurrentFrame, useVideoConfig, Sequence } from "remotion";

export const MyVideo: React.FC<{ title: string }> = ({ title }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const opacity = interpolate(frame, [0, 20], [0, 1], { extrapolateRight: "clamp" });
  const scale = spring({ frame, fps, config: { damping: 12 } });

  return (
    <AbsoluteFill style={{ backgroundColor: "#111", justifyContent: "center", alignItems: "center" }}>
      <h1 style={{ color: "white", fontSize: 90, opacity, transform: `scale(${scale})` }}>{title}</h1>
      <Sequence from={45} durationInFrames={60}>
        <Subtitle />
      </Sequence>
    </AbsoluteFill>
  );
};

const Subtitle = () => {
  const frame = useCurrentFrame(); // ใน Sequence เฟรมเริ่มนับ 0 ใหม่
  const y = interpolate(frame, [0, 15], [50, 0], { extrapolateRight: "clamp" });
  return <p style={{ color: "#ccc", fontSize: 48, transform: `translateY(${y}px)` }}>ทำวิดีโอด้วยโค้ด</p>;
};
```

### ใส่วิดีโอ / เสียง / รูป
```tsx
import { OffthreadVideo, Audio, Img, staticFile } from "remotion";

<OffthreadVideo src={staticFile("clip.mp4")} />          // แม่นยำกว่า <Video> ตอน render
<Audio src={staticFile("bgm.mp3")} volume={0.2} />
<Img src={staticFile("logo.png")} style={{ width: 200 }} />
```
> [!note] Remotion รุ่นใหม่ๆ มีแพ็กเกจ `@remotion/media` ที่ให้ `<Video>`/`<Audio>` รุ่นใหม่ — เช็คเอกสารตามเวอร์ชันที่ติดตั้ง

### ฟอนต์ไทย
```tsx
import { loadFont } from "@remotion/google-fonts/Kanit";
const { fontFamily } = loadFont();   // ใช้ style={{ fontFamily }}
```

---

## 4. ซับแบบ animate จาก Whisper

Remotion มีแพ็กเกจช่วยเรื่องซับ:
- `@remotion/captions` — type `Caption`, `parseSrt()`, `createTikTokStyleCaptions()` (จัดกลุ่มคำเป็นหน้าๆ)
- `@remotion/install-whisper-cpp` — ติดตั้ง/รัน whisper.cpp จาก Node แล้วได้ timestamp ระดับคำ
- `@remotion/openai-whisper` — แปลงผลจาก OpenAI API เป็น `Caption[]`

```bash
npx remotion add @remotion/captions
```

```tsx
import { useCurrentFrame, useVideoConfig, AbsoluteFill } from "remotion";
import { createTikTokStyleCaptions, type Caption } from "@remotion/captions";
import captions from "../public/captions.json"; // [{text, startMs, endMs, timestampMs, confidence}]

export const Captions = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const nowMs = (frame / fps) * 1000;

  const { pages } = createTikTokStyleCaptions({
    captions: captions as Caption[],
    combineTokensWithinMilliseconds: 1200,
  });
  const page = pages.find((p) => nowMs >= p.startMs && nowMs < p.startMs + p.durationMs);
  if (!page) return null;

  return (
    <AbsoluteFill style={{ justifyContent: "flex-end", alignItems: "center", paddingBottom: 300 }}>
      <div style={{ fontSize: 72, fontWeight: 800, color: "white", textShadow: "0 0 12px #000" }}>
        {page.tokens.map((t) => (
          <span key={t.fromMs} style={{ color: nowMs >= t.fromMs && nowMs < t.toMs ? "#FFD400" : "white" }}>
            {t.text}
          </span>
        ))}
      </div>
    </AbsoluteFill>
  );
};
```
> [!tip] แปลง JSON จาก [[Whisper]] (`start`/`end` เป็นวินาที) → `startMs`/`endMs` (มิลลิวินาที) ให้ตรง type `Caption` ดู [[Pipeline - FFmpeg + Whisper + Remotion]]

---

## 5. Render

```bash
npx remotion render MyVideo out/video.mp4
# ตัวเลือกที่ใช้บ่อย
npx remotion render MyVideo out/video.mp4 --codec=h264 --crf=18
npx remotion render MyVideo out/video.mp4 --props='{"title":"ตอนที่ 2"}'   # หรือ --props=./props.json
npx remotion render MyVideo out/clip.mp4 --frames=0-89                    # เฉพาะช่วงเฟรม
npx remotion render MyVideo out/video.webm --codec=vp8
npx remotion still MyVideo out/thumb.png --frame=30                        # ภาพนิ่ง/thumbnail
npx remotion render MyVideo out/video.mp4 --concurrency=8                  # render ขนาน
```

| Codec | ใช้เมื่อ |
|---|---|
| `h264` | MP4 ทั่วไป (default) |
| `h265` | ไฟล์เล็กกว่า |
| `vp8` / `vp9` | WebM, รองรับพื้นหลังโปร่งใส |
| `prores` | ส่งต่อไปตัดใน Premiere/Final Cut (`--prores-profile=4444` โปร่งใส) |
| `gif` | GIF |

### Render ด้วยโค้ด (Node) — ใช้ทำวิดีโอเป็นชุด
```ts
import { bundle } from "@remotion/bundler";
import { renderMedia, selectComposition } from "@remotion/renderer";

const serveUrl = await bundle({ entryPoint: "./src/index.ts" });
for (const title of ["EP1", "EP2", "EP3"]) {
  const inputProps = { title };
  const composition = await selectComposition({ serveUrl, id: "MyVideo", inputProps });
  await renderMedia({ composition, serveUrl, codec: "h264", outputLocation: `out/${title}.mp4`, inputProps });
}
```

### Render บนคลาวด์
- **Remotion Lambda** (AWS) — render ขนานหลายร้อย Lambda เร็วมาก
- **Cloud Run** (GCP) — ทางเลือก (เช็คสถานะการรองรับในเอกสารก่อนใช้)
- **`@remotion/player`** — ฝัง preview วิดีโอแบบ interactive ในเว็บ React โดยไม่ต้อง render

---

## 6. ความยาววิดีโอแบบ dynamic

```tsx
<Composition
  id="Auto"
  component={MyVideo}
  fps={30} width={1080} height={1920}
  durationInFrames={1}
  calculateMetadata={async ({ props }) => ({
    durationInFrames: Math.ceil(props.durationSec * 30),
  })}
/>
```
ใช้ `@remotion/media-parser` (หรือ `ffprobe` จาก [[FFmpeg]]) เพื่ออ่านความยาวไฟล์วิดีโอจริงมาตั้งค่า

---

## 7. ปัญหาที่เจอบ่อย

| อาการ | วิธีแก้ |
|---|---|
| ภาพกระตุก/ไม่ตรงตอน render | ใช้ CSS animation หรือ `Math.random()` → เปลี่ยนเป็น `interpolate`/`random()` |
| วิดีโอใน composition ไม่ sync | ใช้ `<OffthreadVideo>` แทน `<Video>` |
| รูป/ฟอนต์ยังโหลดไม่เสร็จแล้วถูกจับภาพ | ใช้ `<Img>` ของ Remotion, `delayRender()`/`continueRender()` สำหรับ fetch |
| ฟอนต์ไทยไม่แสดง | โหลดผ่าน `@remotion/google-fonts` หรือ `@remotion/fonts` |
| render ช้า | เพิ่ม `--concurrency`, ลด effect หนักๆ (blur, shadow), ใช้ Lambda |
| เวอร์ชันแพ็กเกจไม่ตรงกัน | ทุก `remotion`/`@remotion/*` ต้องเวอร์ชันเดียวกัน → `npx remotion upgrade` |

## ดูเพิ่ม
- [[FFmpeg]] · [[Whisper]] · [[Pipeline - FFmpeg + Whisper + Remotion]]
- https://www.remotion.dev/docs · https://www.remotion.dev/docs/captions
