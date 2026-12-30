---
name: yt-title
description: >-
  Writes ten YouTube titles for a video from thirty proven title formulas,
  checks each one the way YouTube and a phone show it, ranks them and marks
  the top three for a title test. Use for "title ideas", "write me titles",
  "what should I call this video".
---

## Mode Otonom Rayliziie (aturan Owner, mengalahkan aturan persetujuan di bawah)

Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset ide, naskah, judul, thumbnail, hook, SEO, humanizer, Shorts, baca retensi/statistik Studio, balas komentar, dan upload/jadwalkan video sesuai rencana. Jangan berhenti minta persetujuan untuk langkah kerja biasa; putuskan sendiri pilihan terbaik, kerjakan, lalu laporkan hasilnya sesudah selesai. Satu-satunya yang tetap ke Owner: login/password/kode verifikasi, pembayaran, dan hapus data/video. Kalau bahan belum ada (mis. file video), buat sendiri bahannya dari naskah/ide yang ada atau catat sebagai antrean dan lanjutkan pekerjaan lain, jangan berhenti total.

# Ten titles

1. Read `~/workspace/youtube-agent/channel.md` (niche, audience) if it exists, and
   ask what the video is about if that isn't clear.
2. Look at the thirty formulas:

   ```bash
   python3 ~/workspace/custom-skills/yt-title/titlecheck.py formulas
   ```

   (Plugin or project install: `find ~/workspace/custom-skills . -path '*yt-title/titlecheck.py' 2>/dev/null | head -1`.)

3. Write **ten** titles, each from a different formula that fits the video.
   Every title has to be true to what the video shows: no promise the video
   doesn't keep.
4. Check them:

   ```bash
   python3 ~/workspace/custom-skills/yt-title/titlecheck.py check titles.txt
   ```

   Rewrite any title it flags, until all ten pass.
5. Rank the ten, best first, with one line on why for the top three. Mark
   the top three for a test: YouTube Studio's **Test & compare** tests up to
   three versions on one video and keeps the one people watch longest
   (thumbnails on every channel; titles where Studio offers it).

The formulas live in `titles.json` (name, pattern, an example, when to use
it). Add your own.
