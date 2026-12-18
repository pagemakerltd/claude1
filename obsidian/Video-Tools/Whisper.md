---
title: Whisper
tags: [ai, speech-to-text, subtitle, whisper]
aliases: [OpenAI Whisper, faster-whisper, whisper.cpp]
created: 2026-12-18
links: https://github.com/openai/whisper
---

# Whisper

> [!info] คืออะไร
> Whisper คือโมเดล AI **ถอดเสียงพูดเป็นข้อความ (ASR)** แบบโอเพนซอร์สของ OpenAI รองรับ ~99 ภาษารวมถึง **ภาษาไทย**
> ทำได้ทั้ง ถอดเสียง (transcribe), แปลเป็นภาษาอังกฤษ (translate), สร้างซับ `.srt/.vtt` พร้อม timestamp
> รันบนเครื่องตัวเองได้ฟรี ไม่ต้องส่งไฟล์ขึ้นคลาวด์

กลับไป: [[00 Video Tools MOC]] · ต้องใช้ [[FFmpeg]] ในการอ่านไฟล์

---

## 1. เลือกตัวไหนดี

| ตัว | ภาษา | จุดเด่น | เหมาะกับ |
|---|---|---|---|
| **openai-whisper** | Python (PyTorch) | ตัวต้นฉบับ ใช้ง่าย | เริ่มต้น, มี GPU NVIDIA |
| **faster-whisper** | Python (CTranslate2) | เร็วกว่า ~4 เท่า ใช้ RAM น้อยกว่า | งานจริง, batch |
| **whisper.cpp** | C/C++ | ไม่ต้องมี Python, เร็วบน Mac (Metal) / CPU | Mac M-series, เครื่องสเปกต่ำ |
| **WhisperX** | Python | timestamp ระดับ **คำ** แม่นยำ + แยกผู้พูด (diarization) | ซับ karaoke, podcast หลายคน |
| **OpenAI API** (`whisper-1` / `gpt-4o-transcribe`) | Cloud | ไม่ต้องมีเครื่องแรง | ไฟล์ไม่ลับ, ต้องการความสะดวก |

---

## 2. ขนาดโมเดล

| โมเดล | พารามิเตอร์ | VRAM โดยประมาณ | ความเร็ว | หมายเหตุ |
|---|---|---|---|---|
| `tiny` | 39M | ~1 GB | เร็วสุด | ไทยไม่ค่อยแม่น |
| `base` | 74M | ~1 GB | | |
| `small` | 244M | ~2 GB | | พอใช้สำหรับไทย |
| `medium` | 769M | ~5 GB | | ไทยดี |
| `large-v3` | 1.55B | ~10 GB | ช้าสุด | **แม่นที่สุด แนะนำสำหรับไทย** |
| `turbo` (large-v3-turbo) | 809M | ~6 GB | เร็วกว่า large ~8x | สมดุลดี (ไม่รองรับ translate) |

> [!tip] ภาษาไทย
> ใช้ `large-v3` หรือ `turbo` และ **ระบุ `--language th`** เสมอ จะแม่นกว่าปล่อยให้ตรวจจับเอง
> มีโมเดลที่ fine-tune ภาษาไทยโดยเฉพาะบน Hugging Face (เช่นของ biodatlab "Thonburian Whisper") ลองเทียบได้

---

## 3. ติดตั้ง

```bash
# ต้องมี FFmpeg ก่อน → ดู [[FFmpeg]]
# openai-whisper
pip install -U openai-whisper
# faster-whisper
pip install -U faster-whisper
# whisper.cpp
git clone https://github.com/ggml-org/whisper.cpp && cd whisper.cpp
cmake -B build && cmake --build build -j --config Release
sh ./models/download-ggml-model.sh large-v3-turbo
```

---

## 4. ใช้งานผ่าน Command line (openai-whisper)

```bash
# ถอดเสียงไทย ได้ไฟล์ทุกแบบ (txt, srt, vtt, tsv, json)
whisper audio.mp3 --model large-v3 --language th

# เอาแค่ srt ไว้ในโฟลเดอร์ subs
whisper video.mp4 --model turbo --language th --output_format srt --output_dir subs

# แปลเป็นภาษาอังกฤษ (ใช้ large-v3/medium ไม่ใช่ turbo)
whisper audio.mp3 --model large-v3 --task translate

# timestamp ระดับคำ + จำกัดความยาวบรรทัดซับ
whisper audio.mp3 --model large-v3 --language th --word_timestamps True \
  --max_line_width 42 --max_line_count 2 --output_format srt

# ใส่คำใบ้ศัพท์เฉพาะ/ชื่อเฉพาะ ช่วยให้สะกดถูก
whisper audio.mp3 --language th --initial_prompt "Remotion, FFmpeg, ไพธอน, คุณสมชาย"
```

| Option | ความหมาย |
|---|---|
| `--model` | tiny / base / small / medium / large-v3 / turbo |
| `--language` | รหัสภาษา (`th`, `en`, `ja` …) |
| `--task` | `transcribe` (default) / `translate` (→ อังกฤษ) |
| `--output_format` | `txt` `srt` `vtt` `tsv` `json` `all` |
| `--device` | `cuda` / `cpu` |
| `--fp16 False` | ใช้เมื่อรันบน CPU (ตัด warning) |
| `--word_timestamps True` | เวลาระดับคำ |
| `--initial_prompt` | ข้อความชี้นำ สไตล์/ศัพท์ |
| `--temperature 0` | ผลลัพธ์คงที่ ลดการเดา |

---

## 5. ใช้งานใน Python

### openai-whisper
```python
import whisper

model = whisper.load_model("turbo")
result = model.transcribe("audio.mp3", language="th", word_timestamps=True)

print(result["text"])
for seg in result["segments"]:
    print(f'[{seg["start"]:.2f} → {seg["end"]:.2f}] {seg["text"]}')
```

### faster-whisper (แนะนำสำหรับงานจริง)
```python
from faster_whisper import WhisperModel

model = WhisperModel("large-v3", device="cuda", compute_type="float16")
# CPU: WhisperModel("large-v3", device="cpu", compute_type="int8")

segments, info = model.transcribe(
    "audio.wav",
    language="th",
    beam_size=5,
    vad_filter=True,          # ตัดช่วงเงียบ ลดการ "หลอน" ข้อความ
    word_timestamps=True,
)
print("ภาษา:", info.language, info.language_probability)

def ts(t):
    h, r = divmod(t, 3600); m, s = divmod(r, 60)
    return f"{int(h):02}:{int(m):02}:{int(s):02},{int((s % 1) * 1000):03}"

with open("audio.srt", "w", encoding="utf-8") as f:
    for i, seg in enumerate(segments, 1):
        f.write(f"{i}\n{ts(seg.start)} --> {ts(seg.end)}\n{seg.text.strip()}\n\n")
```

### Export เป็น JSON สำหรับ [[Remotion]] (ซับแบบทีละคำ)
```python
import json
words = [{"text": w.word, "start": w.start, "end": w.end}
         for seg in segments for w in (seg.words or [])]
json.dump(words, open("captions.json", "w", encoding="utf-8"), ensure_ascii=False, indent=2)
```

---

## 6. whisper.cpp

```bash
# whisper.cpp ต้องการ WAV 16kHz mono → แปลงด้วย FFmpeg ก่อน
ffmpeg -i video.mp4 -ar 16000 -ac 1 -c:a pcm_s16le audio.wav
./build/bin/whisper-cli -m models/ggml-large-v3-turbo.bin -f audio.wav -l th -osrt -oj
#   -osrt = ออก .srt, -ovtt = .vtt, -oj = .json, -ml 42 = ความยาวบรรทัดสูงสุด
```

---

## 7. OpenAI API (คลาวด์)

```python
from openai import OpenAI
client = OpenAI()  # ใช้ OPENAI_API_KEY จาก environment
with open("audio.mp3", "rb") as f:
    srt = client.audio.transcriptions.create(
        model="whisper-1", file=f, language="th", response_format="srt")
open("audio.srt", "w", encoding="utf-8").write(srt)
```
> [!warning] จำกัดขนาดไฟล์ 25 MB → ใช้ FFmpeg บีบเสียงก่อน เช่น
> `ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 -b:a 32k small.mp3`

---

## 8. เคล็ดลับเพิ่มความแม่นยำ

- [ ] แปลงเสียงเป็น **16 kHz mono** และ normalize ด้วย `loudnorm` ([[FFmpeg]])
- [ ] ลด noise ก่อน (`afftdn`) หรือแยกเสียงร้องด้วย Demucs ถ้ามีเพลงพื้นหลัง
- [ ] ระบุ `language="th"` เสมอ
- [ ] เปิด `vad_filter=True` เพื่อลดอาการ **hallucination** (ข้อความซ้ำๆ / ข้อความที่ไม่มีคนพูด ในช่วงเงียบ)
- [ ] ใช้ `initial_prompt` ใส่ชื่อเฉพาะ / ศัพท์เทคนิค
- [ ] ไฟล์ยาวมาก → ตัดเป็นท่อน ([[FFmpeg]] `-f segment -segment_time 600`)
- [ ] ตรวจซับด้วยตาอีกรอบเสมอ โดยเฉพาะการตัดคำไทย

## 9. ปัญหาที่เจอบ่อย

| อาการ | วิธีแก้ |
|---|---|
| `FileNotFoundError: ffmpeg` | ติดตั้ง FFmpeg และให้อยู่ใน PATH |
| ข้อความซ้ำวนลูป | `vad_filter=True`, `condition_on_previous_text=False`, `temperature=0` |
| ช้ามากบน CPU | ใช้ faster-whisper `int8` หรือ whisper.cpp, หรือโมเดลเล็กลง |
| CUDA out of memory | ใช้โมเดลเล็กลง หรือ `compute_type="int8_float16"` |
| ซับไทยบรรทัดยาวเกิน | `--max_line_width` + `--word_timestamps True` |

## ดูเพิ่ม
- [[FFmpeg]] · [[Remotion]] · [[Pipeline - FFmpeg + Whisper + Remotion]]
- https://github.com/SYSTRAN/faster-whisper · https://github.com/ggml-org/whisper.cpp · https://github.com/m-bain/whisperX
