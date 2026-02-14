---
name: download-packager
description: Mengemas video, voiceover, narasi, dan metadata produk menjadi paket download lengkap untuk user
metadata:
  openclaw:
    requires:
      bins:
        - ffmpeg
      capabilities:
        - shell
---

# Download Packager

Skill ini mengemas semua output (video, voiceover, narasi, metadata) menjadi paket download yang rapi dan lengkap untuk user.

## Kapan Skill Ini Digunakan

Gunakan setelah `video-assembler` berhasil generate semua video dan voiceover. Ini adalah langkah terakhir dalam workflow `generate-affiliate-video`.

## Prerequisites

- Semua video scene tersedia di `output/videos/`
- Semua voiceover tersedia di `output/voiceover/`
- Narasi tersedia di `output/narration/`
- Metadata generasi tersedia di `output/videos/{product-id}-metadata.json`
- `ffmpeg` terinstall untuk merging video

## Langkah-langkah

### Step 1: Merge Video Scenes

Gabungkan semua scene menjadi satu video final:

```bash
# Buat file list untuk ffmpeg
echo "file 'output/videos/{product-id}-scene-01.mp4'" > /tmp/scene-list.txt
echo "file 'output/videos/{product-id}-scene-02.mp4'" >> /tmp/scene-list.txt
echo "file 'output/videos/{product-id}-scene-03.mp4'" >> /tmp/scene-list.txt
# ... dst untuk semua scene

# Merge semua scene
ffmpeg -f concat -safe 0 -i /tmp/scene-list.txt \
  -c copy \
  output/final/{product-id}-video-only.mp4
```

### Step 2: Merge Voiceover Audio

Gabungkan semua voiceover menjadi satu track audio:

```bash
# Merge voiceover
ffmpeg -i "concat:output/voiceover/{product-id}-vo-01.mp3|output/voiceover/{product-id}-vo-02.mp3|output/voiceover/{product-id}-vo-03.mp3" \
  -acodec copy \
  output/final/{product-id}-voiceover-full.mp3
```

### Step 3: Combine Video + Voiceover

Gabungkan video dan voiceover menjadi final video:

```bash
# Combine video + audio overlay
ffmpeg -i output/final/{product-id}-video-only.mp4 \
  -i output/final/{product-id}-voiceover-full.mp3 \
  -c:v copy \
  -c:a aac \
  -map 0:v:0 \
  -map 1:a:0 \
  -shortest \
  output/final/{product-id}-final.mp4
```

### Step 4: Create Manifest

Buat file manifest JSON dengan semua detail:

```json
{
  "product": {
    "id": "product-id",
    "name": "Nama Produk",
    "category": "Kategori",
    "price": "Harga",
    "affiliate_link": "https://..."
  },
  "video": {
    "final_file": "output/final/{product-id}-final.mp4",
    "duration_seconds": 18,
    "aspect_ratio": "9:16",
    "resolution": "1080p",
    "scenes_count": 4,
    "platform_ready": ["tiktok", "instagram_reels", "youtube_shorts"]
  },
  "narration": {
    "language": "id",
    "script_file": "output/narration/{product-id}-narration.md",
    "hook": "Teks hook...",
    "cta": "Teks CTA..."
  },
  "individual_files": {
    "scenes": [
      "output/videos/{product-id}-scene-01.mp4",
      "output/videos/{product-id}-scene-02.mp4",
      "output/videos/{product-id}-scene-03.mp4",
      "output/videos/{product-id}-scene-04.mp4"
    ],
    "voiceover": [
      "output/voiceover/{product-id}-vo-01.mp3",
      "output/voiceover/{product-id}-vo-02.mp3",
      "output/voiceover/{product-id}-vo-03.mp3",
      "output/voiceover/{product-id}-vo-04.mp3"
    ]
  },
  "generation_info": {
    "created_at": "ISO timestamp",
    "model": "veo-3.0-generate-preview",
    "voiceover_model": "google-tts-wavenet",
    "total_api_calls": 8
  }
}
```

Simpan ke: `output/final/{product-id}-manifest.json`

### Step 5: Generate Summary Report

Buat summary report dalam Markdown:

```markdown
# 🎬 Video Affiliate — {Nama Produk}

## Detail Produk
- **Nama**: ...
- **Kategori**: ...
- **Harga**: ...
- **Link Affiliate**: ...

## Video
- **Durasi**: 18 detik
- **Format**: MP4 (9:16)
- **Scene**: 4 adegan
- **Platform**: TikTok, Instagram Reels, YouTube Shorts

## Narasi
> Hook: "..."
> CTA: "..."

## File Download
- 📹 Video Final: `{product-id}-final.mp4`
- 📄 Manifest: `{product-id}-manifest.json`
- 📝 Narasi: `{product-id}-narration.md`

## Cara Penggunaan
1. Upload video ke platform pilihan
2. Copy narasi untuk caption
3. Tambahkan link affiliate di bio/deskripsi
```

Simpan ke: `output/final/{product-id}-report.md`

### Step 6: Notify User

Tampilkan ke user:
1. ✅ Video affiliate siap didownload
2. 📁 Lokasi folder: `output/final/`
3. 📋 Summary report
4. 💡 Tips penggunaan di platform sosial media
