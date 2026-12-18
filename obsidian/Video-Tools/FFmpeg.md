---
title: FFmpeg
tags: [video, audio, cli, ffmpeg]
aliases: [ffmpeg, ffprobe]
created: 2026-12-18
links: https://ffmpeg.org/documentation.html
---

# FFmpeg

> [!info] คืออะไร
> FFmpeg คือเครื่องมือ command-line โอเพนซอร์สสำหรับ **แปลง ตัด ต่อ บีบอัด สตรีม** ไฟล์วิดีโอ/เสียงแทบทุกฟอร์แมต
> มาพร้อม 3 โปรแกรม: `ffmpeg` (แปลง/ประมวลผล), `ffprobe` (ดูข้อมูลไฟล์), `ffplay` (เล่นไฟล์)

กลับไป: [[00 Video Tools MOC]]

---

## 1. ติดตั้ง

```bash
# macOS
brew install ffmpeg
# Ubuntu / Debian
sudo apt update && sudo apt install ffmpeg
# Windows
winget install Gyan.FFmpeg      # หรือ: choco install ffmpeg
# เช็คว่าติดตั้งแล้ว
ffmpeg -version
```

---

## 2. โครงสร้างคำสั่ง

```
ffmpeg [ตัวเลือกส่วนกลาง] [ตัวเลือก input] -i input [ตัวเลือก output] output
```

> [!important] ตำแหน่งของ option สำคัญ
> option ที่อยู่ **ก่อน** `-i` จะมีผลกับ input, ที่อยู่ **หลัง** จะมีผลกับ output

| Option | ความหมาย |
|---|---|
| `-i file` | ไฟล์ input (ใส่ได้หลายตัว) |
| `-y` / `-n` | เขียนทับไฟล์เดิมโดยไม่ถาม / ห้ามเขียนทับ |
| `-c:v` / `-c:a` | codec วิดีโอ / เสียง (เช่น `libx264`, `aac`, `copy`) |
| `-c copy` | ไม่ encode ใหม่ (เร็วมาก ไม่เสียคุณภาพ) |
| `-ss` / `-to` / `-t` | เวลาเริ่ม / เวลาจบ / ความยาว |
| `-vf` / `-af` | video filter / audio filter |
| `-filter_complex` | filter หลาย input/output |
| `-r` | frame rate |
| `-b:v` / `-b:a` | bitrate วิดีโอ / เสียง |
| `-crf` | คุณภาพ (x264: 0–51, ต่ำ = ชัด, แนะนำ 18–28) |
| `-preset` | ความเร็ว encode (`ultrafast` … `veryslow`) |
| `-an` / `-vn` / `-sn` | ตัดเสียง / ตัดภาพ / ตัดซับ |
| `-map` | เลือก stream ที่จะใส่ใน output |
| `-hide_banner` | ซ่อนข้อความหัวที่ยาว |

---

## 3. ดูข้อมูลไฟล์ (ffprobe)

```bash
ffprobe -hide_banner input.mp4
# แบบ JSON อ่านง่าย/เอาไปใช้ในสคริปต์
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4
# เอาแค่ความยาว (วินาที)
ffprobe -v error -show_entries format=duration -of csv=p=0 input.mp4
```

---

## 4. คำสั่งที่ใช้บ่อย (Cheat sheet)

### แปลงฟอร์แมต
```bash
ffmpeg -i input.mov output.mp4
# MP4 ที่เล่นได้ทุกที่ (H.264 + AAC)
ffmpeg -i input.mov -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 192k -movflags +faststart output.mp4
```
> [!tip] `-movflags +faststart` ทำให้วิดีโอเริ่มเล่นบนเว็บได้ทันทีโดยไม่ต้องโหลดทั้งไฟล์

### บีบอัดไฟล์ให้เล็กลง
```bash
ffmpeg -i input.mp4 -c:v libx264 -crf 28 -preset slow -c:a aac -b:a 128k small.mp4
# H.265 เล็กกว่า ~40% แต่บางอุปกรณ์เล่นไม่ได้
ffmpeg -i input.mp4 -c:v libx265 -crf 28 -tag:v hvc1 -c:a aac small_hevc.mp4
```

### ตัดคลิป (Trim)
```bash
# ตัดเร็ว ไม่ encode ใหม่ (อาจคลาดเคลื่อนตาม keyframe)
ffmpeg -ss 00:01:00 -to 00:02:30 -i input.mp4 -c copy clip.mp4
# ตัดแม่นยำระดับเฟรม (encode ใหม่)
ffmpeg -i input.mp4 -ss 00:01:00 -to 00:02:30 -c:v libx264 -crf 18 -c:a aac clip.mp4
```

### ต่อไฟล์หลายไฟล์ (Concat)
```bash
# list.txt:
# file 'part1.mp4'
# file 'part2.mp4'
ffmpeg -f concat -safe 0 -i list.txt -c copy merged.mp4
```
> [!warning] `-c copy` ใช้ได้เมื่อทุกไฟล์มี codec/ความละเอียด/fps เหมือนกัน ถ้าไม่เหมือนให้ encode ใหม่

### ดึงเสียงออกจากวิดีโอ
```bash
ffmpeg -i input.mp4 -vn -c:a copy audio.m4a              # เอาเสียงเดิม
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 audio.mp3  # เป็น MP3
# สำหรับ Whisper: 16kHz mono WAV
ffmpeg -i input.mp4 -vn -ar 16000 -ac 1 -c:a pcm_s16le audio.wav
```
ดู [[Whisper]]

### เปลี่ยน/ลบ/ผสมเสียง
```bash
ffmpeg -i video.mp4 -i music.mp3 -map 0:v -map 1:a -c:v copy -shortest out.mp4   # แทนเสียง
ffmpeg -i input.mp4 -an -c:v copy mute.mp4                                       # ลบเสียง
ffmpeg -i video.mp4 -i bgm.mp3 -filter_complex \
  "[1:a]volume=0.2[bg];[0:a][bg]amix=inputs=2:duration=first[a]" \
  -map 0:v -map "[a]" -c:v copy out.mp4                                          # ผสมเพลงพื้นหลังเบาๆ
```

### ปรับขนาด / ครอป / หมุน
```bash
ffmpeg -i in.mp4 -vf "scale=1280:-2" out.mp4               # กว้าง 1280 สูงตามสัดส่วน (-2 = หาร 2 ลงตัว)
ffmpeg -i in.mp4 -vf "crop=1080:1920:420:0" vertical.mp4   # crop=w:h:x:y
# แปลงแนวนอน 16:9 → แนวตั้ง 9:16 (Reels/TikTok) ครอปตรงกลาง
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4
ffmpeg -i in.mp4 -vf "transpose=1" rotated.mp4             # หมุน 90° ตามเข็ม
```

### ความเร็ว
```bash
# เร็ว 2 เท่า (ภาพ+เสียง)
ffmpeg -i in.mp4 -filter_complex "[0:v]setpts=0.5*PTS[v];[0:a]atempo=2.0[a]" -map "[v]" -map "[a]" fast.mp4
```

### ภาพนิ่ง / GIF / Thumbnail
```bash
ffmpeg -ss 00:00:05 -i in.mp4 -frames:v 1 thumb.jpg     # ภาพเดียว
ffmpeg -i in.mp4 -vf fps=1 frames/img_%04d.png           # 1 ภาพต่อวินาที
ffmpeg -framerate 30 -i img_%04d.png -c:v libx264 -pix_fmt yuv420p out.mp4  # ภาพ → วิดีโอ
# GIF คุณภาพดี (สร้าง palette)
ffmpeg -i in.mp4 -vf "fps=15,scale=480:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif
```

### ซับไตเติล
```bash
# Hard sub (ฝังลงภาพถาวร) — ต้องมี libass
ffmpeg -i in.mp4 -vf "subtitles=subs.srt:force_style='FontName=Sarabun,FontSize=24'" -c:a copy out.mp4
# Soft sub (เปิด/ปิดได้) ใน MP4
ffmpeg -i in.mp4 -i subs.srt -c copy -c:s mov_text -metadata:s:s:0 language=tha out.mp4
# แปลง srt ↔ vtt
ffmpeg -i subs.srt subs.vtt
```
> [!tip] ภาษาไทย
> ถ้าซับไทยเป็นสี่เหลี่ยม ให้ระบุฟอนต์ที่รองรับไทย เช่น `Sarabun`, `Noto Sans Thai`, `Kanit` ผ่าน `force_style` หรือ `fontsdir=`

### ลายน้ำ / โลโก้ / ข้อความ
```bash
ffmpeg -i in.mp4 -i logo.png -filter_complex "overlay=W-w-20:20" out.mp4     # โลโก้มุมขวาบน
ffmpeg -i in.mp4 -vf "drawtext=text='Hello':fontfile=Sarabun.ttf:fontsize=48:fontcolor=white:x=(w-tw)/2:y=h-100" out.mp4
```

### เสียง: ปรับความดังให้มาตรฐาน / ลดเสียงรบกวน
```bash
ffmpeg -i in.mp4 -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:v copy out.mp4   # -14 LUFS (YouTube/Spotify)
ffmpeg -i in.wav -af "highpass=f=80,afftdn=nf=-25" clean.wav            # ตัดเสียงต่ำ + ลด noise
```

### ตัดช่วงเงียบ / หาช่วงเงียบ
```bash
ffmpeg -i in.wav -af silencedetect=noise=-30dB:d=0.5 -f null -   # แสดงช่วงที่เงียบ
```

### บันทึกหน้าจอ
```bash
ffmpeg -f avfoundation -i "1:0" screen.mp4            # macOS
ffmpeg -f gdigrab -i desktop screen.mp4               # Windows
ffmpeg -f x11grab -i :0.0 screen.mp4                  # Linux
```

---

## 5. Hardware acceleration (เร็วขึ้นมาก)

| แพลตฟอร์ม | Encoder H.264 | Encoder H.265 |
|---|---|---|
| NVIDIA | `h264_nvenc` | `hevc_nvenc` |
| macOS (Apple) | `h264_videotoolbox` | `hevc_videotoolbox` |
| Intel | `h264_qsv` | `hevc_qsv` |
| AMD | `h264_amf` | `hevc_amf` |

```bash
ffmpeg -hwaccel cuda -i in.mp4 -c:v h264_nvenc -preset p5 -cq 23 out.mp4
ffmpeg -i in.mp4 -c:v h264_videotoolbox -b:v 6M out.mp4
```

---

## 6. ทำเป็นชุด (Batch)

```bash
# bash: แปลงทุก .mov ในโฟลเดอร์เป็น .mp4
for f in *.mov; do ffmpeg -i "$f" -c:v libx264 -crf 23 -c:a aac "${f%.*}.mp4"; done
```
```powershell
# PowerShell
Get-ChildItem *.mov | % { ffmpeg -i $_.FullName -c:v libx264 -crf 23 -c:a aac ($_.BaseName + ".mp4") }
```

---

## 7. ปัญหาที่เจอบ่อย

| อาการ | สาเหตุ / วิธีแก้ |
|---|---|
| เล่นใน QuickTime/มือถือไม่ได้ | ใส่ `-pix_fmt yuv420p` และใช้ H.264 + AAC |
| `height not divisible by 2` | ใช้ `scale=1280:-2` แทน `-1` |
| ตัดด้วย `-c copy` แล้วต้นคลิปภาพค้าง/ดำ | เพราะไม่ได้เริ่มที่ keyframe → encode ใหม่ |
| ภาพกับเสียงไม่ sync หลัง concat | ไฟล์มี timebase ต่างกัน → ใช้ concat filter แทน demuxer |
| `Unknown encoder 'libx264'` | build ของ FFmpeg ไม่มี x264 → ติดตั้งเวอร์ชันเต็ม |

## ดูเพิ่ม
- [[Whisper]] · [[Remotion]] · [[Pipeline - FFmpeg + Whisper + Remotion]]
- เอกสาร: https://ffmpeg.org/ffmpeg-filters.html
