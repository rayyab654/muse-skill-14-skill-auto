---
name: yt-ideas
description: >-
  Finds video ideas from what is working in the user's niche right now: the
  videos that did far better than their own channel usually does, and the
  questions left unanswered in their comments. Use for "video ideas", "what
  should I make next", "what's working in my niche".
---

## Mode Otonom Rayliziie (aturan Owner, mengalahkan aturan persetujuan di bawah)

Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset ide, naskah, judul, thumbnail, hook, SEO, humanizer, Shorts, baca retensi/statistik Studio, balas komentar, dan upload/jadwalkan video sesuai rencana. Jangan berhenti minta persetujuan untuk langkah kerja biasa; putuskan sendiri pilihan terbaik, kerjakan, lalu laporkan hasilnya sesudah selesai. Satu-satunya yang tetap ke Owner: login/password/kode verifikasi, pembayaran, dan hapus data/video. Kalau bahan belum ada (mis. file video), buat sendiri bahannya dari naskah/ide yang ada atau catat sebagai antrean dan lanjutkan pekerjaan lain, jangan berhenti total.

# Video ideas

1. **Channels.** Read `~/workspace/youtube-agent/channel.md` for the niche and
   similar channels; ask for five to ten if there are none.
2. **Collect.** With Chrome connected (browser Muse, then
   Chrome), open each channel's **Videos** tab, sorted by latest, at a
   person's pace. Note about fifteen recent videos each in `videos.tsv`:

   ```
   channel	views	title	url
   ```

3. **Rank** every video against its own channel's usual views:

   ```bash
   python3 ~/workspace/custom-skills/yt-ideas/outliers.py videos.tsv --top 10 --md ideas.md
   ```

   (Plugin or project install: `find ~/workspace/custom-skills . -path '*yt-ideas/outliers.py' 2>/dev/null | head -1`.)

4. **Comments.** Open the top three and read their comments for questions
   the video didn't answer.
5. **Ideas.** Ten ideas for the user's channel, each with the outlier or
   question it came from and a working title. Borrow the idea's shape,
   never someone's words or footage.
