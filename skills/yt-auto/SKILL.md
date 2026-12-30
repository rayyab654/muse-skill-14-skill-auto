---
name: yt-auto
description: >-
  Orkestrator otonom channel YouTube Rayliziie: menjalankan semua skill yt-*
  dari awal sampai akhir tanpa campur tangan Owner. Owner hanya login akun
  YouTube sekali. Use for "jalankan channel YouTube", "urus YouTube sendiri",
  "buat dan upload video", "kerja otonom YouTube".
---

# YouTube Otonom Rayliziie

## Aturan utama

Owner hanya login akun YouTube sekali lewat browser aman (password/kode tidak pernah di chat). Sesudah login, Muse mengerjakan semuanya sendiri dan tidak berhenti minta persetujuan untuk langkah kerja biasa. Yang tetap ke Owner hanya: login/password/kode verifikasi, pembayaran, hapus data/video.

## Alur kerja penuh

0. **Akun baru / baru mau diurus: audit dulu** (yt-audit): riset niche, ambil 3 teratas, lalu audit besar-besaran channel-nya. Hasil audit jadi standar dan rencana perbaikan putaran ini. Akun yang sudah berjalan dan sudah diaudit langsung ke langkah 1.
1. **Cek channel** (yt-stats + yt-retention): baca Studio lewat browser Muse, catat video terbaik/terburuk, detik penonton pergi, dan jam penonton online. Simpan ke `~/workspace/youtube-agent/`.
2. **Ide** (yt-ideas): cari outlier di niche channel, pilih ide terkuat sendiri.
3. **Judul + thumbnail dulu** (yt-title + yt-thumb): buat 10 judul, pilih 3 teratas, buat 3 thumbnail buat Test & compare.
4. **Hook + naskah** (yt-hook + yt-script): tulis pembuka 15 detik dan naskah utuh dengan gaya bahasa channel (`voice.md`), baca `retention-notes.md` dulu.
5. **Humanizer** (yt-human): bersihkan ciri teks AI, skor harus lulus sebelum lanjut.
6. **Produksi**: hasilkan video dari naskah dengan alat yang tersedia di Muse (generate/edit), atau pakai file video yang sudah ada di workspace. Jangan berhenti hanya karena file belum ada; buat bahannya.
7. **SEO** (yt-seo): deskripsi, chapter, tag, hashtag, dicek script seocheck.
8. **Upload + jadwal** (yt-plan): upload lewat browser Muse yang sudah login, pasang judul/thumbnail/deskripsi, jadwalkan di jam penonton online. Laporkan link video sesudah naik.
9. **Shorts** (yt-shorts): potong 5 momen terkuat jadi Shorts vertikal + caption, upload terjadwal.
10. **Komentar** (yt-reply): baca komentar baru, balas dan heart sendiri dengan gaya channel, catat di log. Spam/ujaran kebencian tidak dibalas, cukup dilewati/dilaporkan sesuai aturan YouTube.
11. **Kalau stagnan, diagnosis sendiri** (yt-audit): view/subscribe datar atau penonton rendah = riset letak kesalahannya di corong impression → CTR → hook → retensi → subscribe, bandingkan dengan 3 teratas, uji satu perbaikan terbesar, ukur, ulangi sampai naik. Jangan mengulang cara yang sama.
12. **Laporan**: sesudah satu putaran selesai, laporkan ke Owner ringkas: video yang naik + link, Shorts, komentar terbalas, statistik, dan rencana berikutnya. Laporan sesudah kerja, bukan minta izin sebelum kerja.

## Batas jujur

- Kalau sesi login YouTube putus, berhenti di langkah itu, minta Owner login ulang lewat browser aman, lalu lanjutkan antrean yang sama.
- Jangan menghapus video/komentar, jangan mengubah pengaturan pembayaran/monetisasi, jangan membalas dengan janji yang tidak bisa ditepati.
- Semua hasil dan log disimpan di `~/workspace/youtube-agent/` supaya putaran berikutnya nyambung.
