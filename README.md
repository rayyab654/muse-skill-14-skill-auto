# Muse Skill 14 Skill Auto

YouTube agent skill for Muse — 14 skill otonom (yt-auto + yt-audit + 12 yt-*). Repo privat Rayliziie.

Adaptasi untuk Muse dari [pedrambuilds/youtube-agent-skill](https://github.com/pedrambuilds/youtube-agent-skill) (asal MIT, pemberitahuan aslinya di LICENSE; bagian Rayliziie Group di LICENSE-RAYLIZIIE.md).

Empat belas skill Muse (12 yt-* + yt-auto orkestrator + yt-audit) buat menjalankan channel YouTube bareng kamu: naskah video utuh, sepuluh judul dari tiga puluh formula, tiga thumbnail buat dites, video panjang jadi lima Shorts, draft balasan komentar, deskripsi + chapter + tag, hook, humanizer, ide dari outlier, retensi penonton, statistik mingguan, dan rencana upload.

**Mode Otonom Rayliziie:** Owner hanya login akun YouTube sekali lewat browser aman. Sesudah itu Muse mengerjakan semuanya sendiri tanpa campur tangan Owner: riset, naskah, judul, thumbnail, produksi, SEO, upload/jadwal, Shorts, balas komentar, statistik, retensi, dan laporan sesudah selesai. Yang tetap ke Owner hanya login/password/kode, pembayaran, dan hapus data/video. Password tidak pernah diminta di chat.

## Install di Muse

Salin dua belas folder `skills/yt-*` ke `~/workspace/custom-skills/`:

```bash
mkdir -p ~/workspace/custom-skills ~/workspace/youtube-agent
cp -R skills/yt-* ~/workspace/custom-skills/
ls -d ~/workspace/custom-skills/yt-*
```

Sesudah itu cukup chat biasa ke Muse, misalnya "buatkan naskah video tentang ..." (yt-script), "kasih ide judul" (yt-title), "jadikan Shorts" (yt-shorts). Tidak perlu slash command.

Butuh Python 3 dan ffmpeg (yt-thumb, yt-shorts). Skill yang membaca YouTube Studio (yt-retention, yt-reply, yt-stats, yt-plan) memakai browser Muse yang sudah login akun YouTube kamu.

Data channel dan gaya bahasa disimpan di `~/workspace/youtube-agent/` (`channel.md`, `voice.md`, `retention-notes.md`).

## Dua belas skill

| skill | fungsi |
|---|---|
| yt-script | naskah video utuh dengan gaya bahasamu |
| yt-title | 10 judul dari 30 formula, dicek tampilan HP |
| yt-thumb | 3 thumbnail 1280x720 buat Test & compare |
| yt-hook | 3 pembuka 15 detik pertama |
| yt-shorts | video panjang jadi 5 Shorts vertikal + caption |
| yt-seo | deskripsi, chapter, tag, hashtag |
| yt-human | hilangkan ciri teks AI, skor hasilnya |
| yt-ideas | ide dari video outlier di niche kamu |
| yt-retention | detik penonton pergi + perbaikannya |
| yt-reply | draft balasan komentar, naik sesudah disetujui |
| yt-stats | laporan mingguan channel |
| yt-plan | rencana upload seminggu |
| yt-auto | orkestrator otonom: jalankan semua dari ide sampai upload + laporan |
| yt-audit | akun baru/bakal diurus: riset dulu, ambil 3 teratas, audit besar-besaran, perbaiki |
