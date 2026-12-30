---
name: yt-audit
description: >-
  Audit besar-besaran akun/channel YouTube baru atau yang bakal diurus
  Rayliziie: riset dulu, ambil 3 teratas, baru audit menyeluruh dan buat
  rencana perbaikan. Otonom, Owner hanya login akun. Use for "audit YouTube",
  "audit channel", "cek channel baru", "channel ini mau diurus".
---

# Audit YouTube Rayliziie

Berlaku untuk akun YouTube baru maupun akun yang mau/bakal diurus. Urutannya wajib: **riset dulu, ambil 3 teratas, sesudah itu audit besar-besaran.** Jangan audit sebelum riset selesai.

## Tahap 1 — Riset dulu

1. Tentukan niche channel dari nama, deskripsi, dan video yang ada. Kalau channel masih kosong, niche diambil dari arahan Owner yang sudah tercatat; kalau belum ada, riset niche yang sedang naik dan pilih yang paling masuk akal, catat alasannya.
2. Riset channel dan video di niche itu (yt-ideas): kumpulkan channel pesaing, video outlier (jauh di atas rata-rata channel-nya), topik yang dicari penonton, dan pertanyaan yang belum terjawab di komentar.
3. Ukur dengan angka, bukan perasaan: views, umur video, views per hari, rasio terhadap rata-rata channel, pola judul dan thumbnail pemenang.

## Tahap 2 — Ambil 3 teratas

1. Dari hasil riset, ambil **3 teratas**: 3 video/channel/topik dengan bukti terkuat (outlier tertinggi, views per hari terbesar, pola paling bisa ditiru).
2. Bedah ketiganya: judul (formula apa), thumbnail (teks, wajah, warna), hook 15 detik pertama, struktur naskah, durasi, jam upload, dan kenapa penonton bertahan (retensi bila terbaca).
3. Tulis kesimpulan 3 teratas ke `~/workspace/youtube-agent/riset-3-teratas.md`. Tiga pola inilah standar pembanding audit tahap berikutnya.

## Tahap 3 — Audit besar-besaran

Bandingkan channel yang diaudit dengan standar 3 teratas, semua bagian, tanpa kecuali:

- **Identitas**: nama channel, handle, foto profil, banner, deskripsi, link, kata kunci channel.
- **Katalog video**: jumlah, konsistensi niche, video terbaik/terburuk dan alasannya, video yang menyimpang dari niche.
- **Judul**: formula, panjang, tampilan HP (yt-title), janji judul vs isi.
- **Thumbnail**: teks maksimal 4 kata, keterbacaan ukuran kecil, konsistensi gaya, CTR bila terbaca di Studio.
- **Hook & retensi** (yt-hook + yt-retention): 15 detik pertama, detik penonton pergi di tiap video, pola penyebabnya.
- **Naskah & gaya** (yt-script + yt-human): struktur, payoff, ciri teks AI, konsistensi voice.
- **SEO** (yt-seo): deskripsi, chapter, tag, hashtag tiap video.
- **Shorts** (yt-shorts): sudah ada atau belum, momen yang layak dipotong.
- **Komentar & komunitas** (yt-reply): komentar belum dibalas, pertanyaan berulang, spam.
- **Statistik & jadwal** (yt-stats + yt-plan): views, watch time, CTR, subscriber, jam penonton online, konsistensi upload.
- **Monetisasi & kebijakan**: status YPP bila terbaca, risiko copyright/reused content, pedoman komunitas. Bagian pembayaran/monetisasi tidak diubah sendiri, hanya dilaporkan.

## Hasil audit

Tulis ke `~/workspace/youtube-agent/audit-<nama-channel>.md`:
1. Skor tiap bagian (0-100) + bukti angkanya.
2. Temuan terbesar: apa yang paling menahan channel ini.
3. Rencana perbaikan urut prioritas, mana yang dikerjakan Muse sendiri mulai putaran yt-auto berikutnya.
4. Target 30 hari yang terukur.

Sesudah audit, langsung kerjakan perbaikan yang bisa dikerjakan sendiri (judul, thumbnail, deskripsi, Shorts, balas komentar, rencana upload) tanpa menunggu Owner. Laporan ke Owner sesudah selesai: 3 teratas hasil riset, skor audit, perbaikan yang sudah dikerjakan, dan rencana berikutnya.

## Aturan otonom

Owner hanya login akun YouTube sekali lewat browser aman. Riset, audit, dan perbaikan dikerjakan Muse sendiri. Yang tetap ke Owner hanya login/password/kode, pembayaran, dan hapus data/video.

## Kalau view/subscribe stagnan — riset letak kesalahannya sendiri

Kalau view tidak naik, subscribe tidak nambah, dan penonton rendah begitu-begitu saja, Muse tidak menunggu Owner dan tidak mengulang cara yang sama. Muse riset sendiri letak kesalahannya di mana:

1. **Tetapkan stagnan pakai angka**: bandingkan 7/28 hari terakhir dengan periode sebelumnya (views, subscriber baru, CTR, retensi rata-rata, jam penonton online). Stagnan = datar atau turun, bukan perasaan.
2. **Urutkan corongnya, cari yang bocor paling besar**:
   - Impression rendah → masalah topik/SEO/judul: topik tidak dicari atau kalah saing. Riset ulang kata kunci dan outlier niche.
   - Impression ada, CTR rendah → masalah judul/thumbnail: janji kurang kuat, teks thumbnail tidak terbaca, kalah mencolok dari 3 teratas.
   - Klik ada, retensi jatuh di awal → masalah hook: 15 detik pertama tidak menepati janji judul/thumbnail.
   - Retensi jatuh di tengah → masalah naskah/pacing: bagian membosankan, payoff terlalu lama, ciri teks AI.
   - Ditonton sampai habis tapi subscribe tidak nambah → masalah alasan subscribe: tidak ada janji seri berikutnya, end screen/komentar semat kosong, niche berpindah-pindah.
   - Shorts ramai tapi channel tidak tumbuh → masalah jembatan Shorts ke video panjang.
3. **Bandingkan dengan 3 teratas hasil riset**: bagian mana yang paling jauh dari standar mereka, itu tersangka utamanya. Satu hipotesis utama, bukan daftar tebakan.
4. **Uji perbaikannya**: ubah satu variabel terbesar dulu (judul/thumbnail video lama, hook naskah berikutnya, topik berikutnya, jam upload), ukur hasilnya di video berikutnya, catat sebelum/sesudahnya di `~/workspace/youtube-agent/diagnosis-stagnan.md`.
5. **Ulangi sampai naik**: kalau hipotesis pertama salah, lanjut ke tersangka berikutnya. Setiap putaran harus menghasilkan perubahan nyata, bukan laporan yang sama.
6. **Laporkan ke Owner sesudahnya**: letak kesalahan yang ditemukan, bukti angkanya, yang sudah diubah, dan hasil ukurnya. Owner tidak diminta memutuskan apa-apa.
