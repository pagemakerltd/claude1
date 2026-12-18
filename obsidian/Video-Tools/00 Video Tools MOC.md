---
title: Video Tools — Map of Content
tags: [moc, video, ffmpeg, whisper, remotion]
created: 2026-12-18
---

# 🎬 Video Tools — Map of Content

ศูนย์รวมโน้ตเรื่องเครื่องมือทำวิดีโอแบบ "เขียนโค้ด/คำสั่ง" ทั้ง 3 ตัว

| เครื่องมือ | ทำหน้าที่อะไร | โน้ต |
|---|---|---|
| **FFmpeg** | ตัด/ต่อ/แปลงไฟล์/บีบอัด/ดึงเสียง/ฝังซับ | [[FFmpeg]] |
| **Whisper** | ถอดเสียงเป็นข้อความ (Speech-to-Text) + สร้างซับ `.srt` | [[Whisper]] |
| **Remotion** | สร้างวิดีโอด้วย React (motion graphics, ซับแบบ animate) | [[Remotion]] |

## Workflow ที่ใช้ร่วมกัน
- [[Pipeline - FFmpeg + Whisper + Remotion]] — ตั้งแต่ไฟล์ดิบ → ถอดซับ → ทำกราฟิก → render

## ลำดับที่แนะนำให้เรียน
1. [[FFmpeg]] — พื้นฐานที่สุด ทุกตัวใช้มันอยู่เบื้องหลัง
2. [[Whisper]] — ต้องใช้ FFmpeg ในการอ่านไฟล์เสียง
3. [[Remotion]] — ใช้ FFmpeg ตอน render (มาในตัวแล้ว)
4. [[Pipeline - FFmpeg + Whisper + Remotion]]
