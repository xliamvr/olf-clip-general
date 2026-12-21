# OLF Clip General — SOP Skill

- **Nama skill:** `olf_clip_general`
- **Pilar:** GENERAL
- **Fokus:** semua genre yang belum punya pilar khusus, atau brief campuran
- **Durasi:** 20-60 detik (default 30-45)
- **Output:** 1080x1920 (9:16), H.264 + AAC, loudness sekitar -14 LUFS,
  true peak <= -1,5 dBTP, faststart.

## Gerbang hak (sebelum apa pun)

- Pastikan sumber boleh di-clip: campaign resmi, video sendiri, atau izin
  kreator yang jelas. Hak tidak jelas = berhenti dan tanya pemilik brief.
- Catat aturan campaign dari brief asli: platform, durasi min/maks, kredit,
  hashtag/tag, watermark, disclosure, larangan edit, deadline, payout.
- Aturan campaign mengalahkan semua default di file ini. Jangan mengarang
  aturan yang tidak tertulis.
- Setiap output membawa kredit sumber: kreator, judul asli, link asli,
  kecuali brief campaign mengatur format kredit lain.

## Memilih momen

- Routing dulu: podcast/interview -> olf-clip-podcast; gameplay/stream ->
  olf-clip-gaming; promosi/brand -> olf-clip-promo; edukasi/faceless ->
  olf-clip-edufaceless. Repo general hanya fallback bila genre campuran/baru.
- Kandidat dari semua sinyal yang tersedia: heatmap, komentar timestamp,
  transkrip, volume, chat, perubahan scene. Skor untuk prioritas review,
  bukan janji performa.
- Satu klip satu ide/momen; penalti konteks panjang, awal tengah pikiran,
  akhir sebelum payoff, audio rusak, dan hak yang tidak jelas.

### Skor prioritas (total 100)

| Sinyal | Bobot |
|---|---:|
| hook | 20% |
| payoff/keutuhan | 20% |
| emosi/kejutan | 15% |
| kejelasan mandiri | 15% |
| sinyal audiens | 20% |
| kualitas audio/visual | 10% |

Sinyal yang tidak tersedia dicatat apa adanya dan bobotnya dinormalisasi
ulang ke sinyal yang ada. Skor adalah urutan review, bukan ramalan views.
Tampilkan kandidat teratas beserta alasan satu baris sebelum render bila
brief bersifat eksplorasi; render langsung bila brief sudah memerintahkan produksi.

## Hook 0-3 detik

Buat selalu 3 varian, rekomendasikan satu:

1. Mengejutkan: fakta/momen paling aneh yang benar, dinyatakan lugas.
2. Pertanyaan: satu pertanyaan yang wajib dijawab klip.
3. Angka: angka paling ekstrem yang benar-benar ada di sumber.

Banner hook maksimal 7 kata, terbaca dalam 2 detik pertama, dan wajib
dibayar oleh isi klip. Frame pertama sudah terlihat seperti klip jadi
(ia menjadi cover/autoplay frame).

## Edit dan reframe

- Layout dipilih dari isi: crop/follow untuk subjek tunggal, blur-canvas
  untuk konteks lebar, stack untuk facecam+layar/HUD.
- Cut di batas kata/aksi, silence panjang dipangkas tanpa merusak ritme.
- Zoom/SFX/B-roll hanya pada penekanan; finishing tidak menyelamatkan momen lemah.
- Caption kata-per-kata di zona aman; grading natural dan konsisten satu seri.
- Bila genre baru berulang tiga kali atau lebih, usulkan repo pilar baru
  daripada menumpuk pengecualian di general.

Parameter teknis lengkap: `references/parameters.json`.
Pipeline terbuka yang disarankan: Whisper/faster-whisper untuk timestamp
kata, FFmpeg + libass untuk cut/reframe/caption/loudnorm, Remotion/GSAP
(paused-seek deterministik) untuk grafik/teks programatik bila dibutuhkan.

## Subtitle kinetik

- 3 kata per grup, highlight kata terucap, aman dari UI platform; bahasa mengikuti audiens brief (default Bahasa Indonesia).
- Zona aman: hindari 14% atas dan 20-25% bawah frame (UI platform),
  margin samping minimal 60px pada lebar 1080.
- Ukuran caption minimal sekitar 56px pada 1080x1920, kontras tinggi,
  outline/shadow cukup agar terbaca di atas frame terang.
- Gaya siap pakai: `templates/subtitle-style.ass`. Path file caption untuk
  FFmpeg jangan mengandung spasi/titik dua.

## Contoh prompt siap eksekusi

```text
Pakai skill olf_clip_general dari repo ini. Sumber: [link/file].
Brief campaign: [tempel brief asli / tulis 'video sendiri' / 'izin kreator'].
Target: [TikTok/Reels/Shorts], [jumlah] klip, caption Bahasa Indonesia.
Kerjakan: routing pilar -> gerbang hak -> ranking momen multi-sinyal -> 3 varian hook ->
render 1080x1920 -> QC -> paket siap posting + kredit sumber.
Jangan mengarang aturan campaign; tanya saya bila brief tidak menyebutnya.
```

## Paket output per klip

- File MP4 1080x1920 + cover (frame terkuat + judul + label GENERAL).
- Judul hook-first di bawah 60 karakter.
- Caption posting dengan kredit sumber persis aturan brief.
- 3-5 hashtag relevan (niche dulu, tanpa spam #fyp).
- Satu pertanyaan komentar tersemat yang mengundang balasan.
- Skor momen + alasan satu baris + sinyal apa saja yang tersedia.
- Laporan jujur: aproksimasi apa yang dibuat (mis. timing kata dari SRT).
