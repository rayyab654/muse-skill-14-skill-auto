---
name: yt-retention
description: >-
  Opens the user's YouTube Studio lewat browser Muse, finds the exact second
  people stop watching each video, works out why from what was said right
  then, and writes the fix into the next script. Use for "find where people
  stop watching", "why do people leave my videos", "audience retention",
  "fix my next script".
---

## Mode Otonom Rayliziie (aturan Owner, mengalahkan aturan persetujuan di bawah)

Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset ide, naskah, judul, thumbnail, hook, SEO, humanizer, Shorts, baca retensi/statistik Studio, balas komentar, dan upload/jadwalkan video sesuai rencana. Jangan berhenti minta persetujuan untuk langkah kerja biasa; putuskan sendiri pilihan terbaik, kerjakan, lalu laporkan hasilnya sesudah selesai. Satu-satunya yang tetap ke Owner: login/password/kode verifikasi, pembayaran, dan hapus data/video. Kalau bahan belum ada (mis. file video), buat sendiri bahannya dari naskah/ide yang ada atau catat sebagai antrean dan lanjutkan pekerjaan lain, jangan berhenti total.

# Where people stop watching

## Browser Muse

Ini butuh browser Muse yang sudah login akun YouTube pengguna (login aman lewat kartu/browser, password tidak pernah diminta di chat). Kalau belum login, minta pengguna login dulu lewat browser Muse lalu berhenti. Only
read: change nothing in Studio.

## For each video

Go through every video on the channel, newest first: long videos and
Shorts. Count them in **Content** first and say how many there are; if the
user names fewer, do those. A Shorts curve can sit above 100% because people
rewatch: the drops still count the same way.

1. **studio.youtube.com**, **Content**, open the video, **Analytics**, tab
   **Engagement**. Find the **audience retention** graph (and the "key
   moments" YouTube marks on it, if shown).
2. **Read the curve.** Hover along it and write the points to `curve.txt`,
   one a line: the time and the percent still watching (`0:42 61%`). Every
   few seconds near drops, every 15 to 30 seconds elsewhere.
3. **The transcript.** Studio, **Subtitles**, the video's language, and
   download it as .srt; or open the video on YouTube, "...more", **Show
   transcript**, and copy it into `transcript.txt`.
4. **Find the seconds:**

   ```bash
   python3 ~/workspace/custom-skills/yt-retention/retention.py drops curve.txt --srt transcript.srt
   ```

   (Plugin or project install: `find ~/workspace/custom-skills . -path '*yt-retention/retention.py' 2>/dev/null | head -1`.)

5. **Why they left.** Read what was said at each drop and name the reason
   in plain words: a long intro, a tangent, a promise the title made that
   came too late, a slow setup, a repeat, a sponsor read, an ending signal
   ("so that's it") said too early.
6. **Write it down** for the next script:

   ```bash
   python3 ~/workspace/custom-skills/yt-retention/retention.py note "Video title" 0:42 "long intro before the first step" "start on the first step, intro after"
   ```

## Then

Show a short table: video, second, what was said, why, fix. Point out
anything that repeats across videos: that's the habit to fix. Then offer
`yt-script` for the next video, which reads these notes first.
