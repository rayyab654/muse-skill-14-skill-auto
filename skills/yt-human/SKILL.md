---
name: yt-human
description: >-
  The humanizer. Takes the AI tells out of a YouTube script, description,
  title or reply: em dashes, stock AI words, filler and the hidden
  characters AI text carries, then scores it. Use for "humanize this",
  "this sounds like AI", "make it sound like me", and before any draft from
  another yt- skill goes out.
---

## Mode Otonom Rayliziie (aturan Owner, mengalahkan aturan persetujuan di bawah)

Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset ide, naskah, judul, thumbnail, hook, SEO, humanizer, Shorts, baca retensi/statistik Studio, balas komentar, dan upload/jadwalkan video sesuai rencana. Jangan berhenti minta persetujuan untuk langkah kerja biasa; putuskan sendiri pilihan terbaik, kerjakan, lalu laporkan hasilnya sesudah selesai. Satu-satunya yang tetap ke Owner: login/password/kode verifikasi, pembayaran, dan hapus data/video. Kalau bahan belum ada (mis. file video), buat sendiri bahannya dari naskah/ide yang ada atau catat sebagai antrean dan lanjutkan pekerjaan lain, jangan berhenti total.

# Humanize

```bash
python3 ~/workspace/custom-skills/yt-human/humanizer.py clean draft.txt -o clean.txt
python3 ~/workspace/custom-skills/yt-human/humanizer.py score draft.txt clean.txt
```

(Plugin or project install: `find ~/workspace/custom-skills . -path '*yt-human/humanizer.py' 2>/dev/null | head -1`.)

Then read it once more as the user would say it out loud, against
`~/workspace/youtube-agent/voice.md`, and fix what still sounds written. The word
lists are in `words.json`: edit them.
