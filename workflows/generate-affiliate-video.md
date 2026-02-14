---
description: Workflow end-to-end untuk generate video affiliate dari deskripsi dan gambar produk menggunakan Veo 3
---

# Generate Affiliate Video — Workflow

Workflow lengkap dari input produk sampai video affiliate siap download.

## Prerequisites

- [ ] Google API Key sudah dikonfigurasi (`GOOGLE_API_KEY`)
- [ ] `ffmpeg` terinstall (`brew install ffmpeg`)
- [ ] Folder `output/` sudah dibuat

## Langkah-langkah

### 1. Terima Input dari User

Minta user memberikan:
- **Wajib**: Deskripsi produk (teks)
- **Wajib**: Gambar produk (minimal 1)
- **Opsional**: Harga, link affiliate, target audience, kategori

Validasi input:
```
✅ Deskripsi produk: ada
✅ Gambar produk: 2 file (product-front.jpg, product-back.jpg)
⬜ Harga: Rp 199.000
⬜ Link affiliate: https://tokopedia.link/xyz
⬜ Target audience: Wanita 18-35 tahun
```

### 2. Analisa Produk → Product Brief + Narasi

**Gunakan skill**: `product-analyzer`

```
📋 Instruksi untuk agent:
"Analisa produk berikut dan buat product brief + narasi marketing.
Deskripsi: {deskripsi_user}
Gambar: {path_gambar}
Info tambahan: {harga, link, audience}"
```

**Output yang diharapkan**:
- `output/analysis/{product-id}-brief.json` — Product brief terstruktur
- `output/narration/{product-id}-narration.md` — Narasi marketing (hook + body + CTA)

**Checkpoint**: Tampilkan hasil ke user. Tanya apakah narasi sudah sesuai atau perlu revisi.

---

### 3. Buat JSON Prompt Veo 3

**Gunakan skill**: `veo3-prompt-builder`

```
📋 Instruksi untuk agent:
"Berdasarkan product brief di output/analysis/{product-id}-brief.json
dan narasi di output/narration/{product-id}-narration.md,
buat JSON prompt untuk Veo 3 dengan minimal 3 adegan.
Format 9:16 untuk TikTok/Reels."
```

**Output yang diharapkan**:
- `output/prompts/{product-id}-scenes.json` — JSON prompt lengkap per scene

**Checkpoint**: Tampilkan preview scene ke user:
```
🎬 Scene Preview:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scene 1 | Hook        | 4s | Dramatic close-up...
Scene 2 | Product     | 6s | Floating product beauty shot...
Scene 3 | Benefit     | 5s | Happy user applying product...
Scene 4 | CTA         | 3s | Premium packaging shot...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total: 18 detik | 4 scenes | 9:16

Lanjut generate video? (y/n)
```

**⚠️ PENTING**: Jangan lanjut ke Step 4 tanpa approval user!

---

### 4. Generate Video + Voiceover

**Gunakan skill**: `video-assembler`

```
📋 Instruksi untuk agent:
"Generate video menggunakan Veo 3 dari prompt di
output/prompts/{product-id}-scenes.json.
Generate juga voiceover untuk setiap scene."
```

**Output yang diharapkan**:
- `output/videos/{product-id}-scene-01.mp4` s/d `scene-04.mp4`
- `output/voiceover/{product-id}-vo-01.mp3` s/d `vo-04.mp3`
- `output/videos/{product-id}-metadata.json`

**Progress tracking**: Agent akan menampilkan progress real-time.

---

### 5. Package Hasil Final

**Gunakan skill**: `download-packager`

```
📋 Instruksi untuk agent:
"Package semua video dan voiceover untuk {product-id}
menjadi satu video final + manifest + report."
```

**Output yang diharapkan**:
- `output/final/{product-id}-final.mp4` — Video final (video + voiceover)
- `output/final/{product-id}-manifest.json` — Detail lengkap
- `output/final/{product-id}-report.md` — Summary report

---

### 6. Notify User — Download Ready

Tampilkan ke user:

```
🎉 Video Affiliate Siap!
━━━━━━━━━━━━━━━━━━━━━━━

📹 Video: output/final/{product-id}-final.mp4
📋 Detail: output/final/{product-id}-manifest.json
📝 Report: output/final/{product-id}-report.md

📊 Summary:
- Durasi: 18 detik
- Format: MP4 (9:16, 1080p)
- Scene: 4 adegan
- Platform: TikTok, IG Reels, YT Shorts

💡 Tips:
1. Upload langsung ke TikTok/IG
2. Gunakan narasi di report sebagai caption
3. Taruh link affiliate di bio/deskripsi

Selamat! 🚀
```

## Troubleshooting

| Masalah | Solusi |
|---|---|
| Veo 3 API timeout | Cek koneksi, retry scene yang gagal |
| Gambar tidak terbaca | Pastikan format JPG/PNG/WebP |
| Video terlalu pendek | Tambah scene atau naikkan durasi per scene |
| Voiceover tidak sinkron | Adjust speaking rate di TTS config |
| ffmpeg error saat merge | Pastikan semua scene punya format & resolusi sama |
