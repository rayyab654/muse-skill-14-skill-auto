---
name: yt-shorts
description: >-
  Turns one long YouTube video into five Shorts: finds the five strongest
  moments in the transcript, cuts each one, makes it vertical (1080x1920)
  and burns in captions. Use for "make Shorts from this video", "clip my
  video", "turn this into Shorts".
---

## Mode Otonom Rayliziie (aturan Owner, mengalahkan aturan persetujuan di bawah)

Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset ide, naskah, judul, thumbnail, hook, SEO, humanizer, Shorts, baca retensi/statistik Studio, balas komentar, dan upload/jadwalkan video sesuai rencana. Jangan berhenti minta persetujuan untuk langkah kerja biasa; putuskan sendiri pilihan terbaik, kerjakan, lalu laporkan hasilnya sesudah selesai. Satu-satunya yang tetap ke Owner: login/password/kode verifikasi, pembayaran, dan hapus data/video. Kalau bahan belum ada (mis. file video), buat sendiri bahannya dari naskah/ide yang ada atau catat sebagai antrean dan lanjutkan pekerjaan lain, jangan berhenti total.

# Five Shorts from one video

Needs ffmpeg (`ffmpeg -version`). If it's missing, say how to install it
(Mac: `brew install ffmpeg`, Windows: `winget install ffmpeg`) and stop.

1. **Get the video file and its transcript** as an .srt (YouTube Studio,
   Subtitles, or your editor's caption export). A transcript copied from
   YouTube's "Show transcript" works too, saved as a text file.
2. **Read it with times:**

   ```bash
   python3 ~/workspace/custom-skills/yt-shorts/shorts.py lines talk.srt
   ```

   (Plugin or project install: `find ~/workspace/custom-skills . -path '*yt-shorts/shorts.py' 2>/dev/null | head -1`.)

3. **Pick five moments**, each 20 to 60 seconds, that make sense on their
   own: a clear claim and its proof, a surprising result, a mistake and its
   fix, a strong opinion, a quick how-to. Each must start on its first
   strong sentence, not on "so" or "and". Show the five with times and a
   one-line reason, and let the user change them.
4. **Cut them:**

   ```bash
   python3 ~/workspace/custom-skills/yt-shorts/shorts.py cut long.mp4 --start 4:12 --end 4:58 -o short-1.mp4 --srt talk.srt
   ```

   If the speaker isn't in the middle of the frame, set `--x` (0 is the
   left edge, 1 the right). Look at a frame of each Short and fix the crop.
5. **Check** all five (`shorts.py check short-*.mp4`) and write a title for
   each (`yt-title`, one each). The user uploads them.
