---
name: veo3-prompt-builder
description: Mengubah product brief menjadi JSON prompt terstruktur untuk Google Veo 3 video generation dengan minimal 3 adegan
metadata:
  openclaw:
    requires:
      capabilities:
        - text-generation
---

# Veo 3 Prompt Builder

Skill ini mengubah product brief (output dari `product-analyzer`) menjadi JSON prompt terstruktur yang siap digunakan oleh Google Veo 3 untuk generate video affiliate. Setiap video harus memiliki **minimal 3 adegan (scene)**.

## Kapan Skill Ini Digunakan

Gunakan setelah `product-analyzer` menghasilkan product brief dan narasi. Ini adalah langkah kedua dalam workflow `generate-affiliate-video`.

## Langkah-langkah

### Step 1: Baca Product Brief

Load file `output/analysis/{product-id}-brief.json` dan `output/narration/{product-id}-narration.md`.

### Step 2: Rancang Scene Structure

Setiap video affiliate terdiri dari minimal 3 scene, idealnya 4-5 scene:

| Scene | Tipe | Durasi | Tujuan |
|---|---|---|---|
| 1 | **Hook** | 2-4 detik | Grab attention, stop the scroll |
| 2 | **Product Reveal** | 4-6 detik | Showcase produk, beauty shot |
| 3 | **Benefit Demo** | 4-6 detik | Tunjukkan manfaat / cara pakai |
| 4 | **Social Proof** | 3-4 detik | Testimoni / rating (opsional) |
| 5 | **CTA** | 3-4 detik | Call-to-action, branding |

### Step 3: Build JSON Prompt per Scene

Untuk setiap scene, buat JSON dengan struktur berikut:

```json
{
  "scene_number": 1,
  "scene_type": "hook",
  "prompt": "Deskripsi visual cinematic dalam bahasa Inggris yang detail",
  "negative_prompt": "blurry, low-resolution, text overlay, watermark",
  "style": "cinematic / modern / lifestyle / minimal",
  "camera": {
    "movement": "dolly-in / tracking / static / pan",
    "angle": "eye-level / low-angle / overhead / close-up",
    "lens": "35mm / 50mm / 85mm / macro"
  },
  "lighting": "Deskripsi pencahayaan: natural, studio, golden hour, neon, dll",
  "environment": "Deskripsi setting/lokasi scene",
  "motion": "Deskripsi gerakan objek/subjek dalam scene",
  "audio": {
    "music": "Deskripsi musik latar: upbeat, ambient, energetic, dll",
    "sound_effects": "Efek suara jika ada",
    "voiceover_script": "Script voiceover bahasa Indonesia untuk scene ini"
  },
  "elements": ["objek/item yang WAJIB muncul di scene"],
  "ending": "Deskripsi bagaimana scene berakhir / transisi ke scene berikutnya",
  "duration": 4,
  "aspect_ratio": "9:16",
  "resolution": "1080p",
  "keywords": ["tag1", "tag2", "tag3"]
}
```

### Step 4: Panduan Prompt per Tipe Scene

#### Scene 1 — Hook
- Visual yang dramatic dan eye-catching
- Camera: dynamic movement (dolly-in, whip pan)
- Pace: cepat, energetic
- Voiceover: pertanyaan provokatif atau problem statement
- Contoh prompt: "Extreme close-up of a woman touching her face with visible skin imperfections, dramatic lighting, shallow depth of field, the camera slowly pulls back revealing frustration"

#### Scene 2 — Product Reveal
- Beauty shot produk dengan pencahayaan premium
- Camera: slow motion, rotating shot, macro detail
- Pace: pelan, elegant
- Voiceover: perkenalkan produk sebagai solusi
- Contoh prompt: "Luxurious product bottle floating against a clean gradient background, soft studio lighting with subtle reflections, camera slowly rotating around the product, particles of light floating"

#### Scene 3 — Benefit Demo
- Tunjukkan produk sedang digunakan
- Camera: medium shot, steady
- Pace: natural, informative
- Voiceover: jelaskan manfaat utama
- Contoh prompt: "A happy young woman applying serum to her face in a bright, modern bathroom, natural morning light streaming through the window, showing the smooth texture of the product"

#### Scene 4 — Social Proof (opsional)
- Visual testimonial, rating stars, before-after
- Camera: static atau slow zoom
- Voiceover: social proof data

#### Scene 5 — CTA
- Branding shot, produk + logo
- Camera: static beauty shot atau slow pull-out
- Voiceover: ajakan beli + link affiliate
- Contoh prompt: "Product packaging elegantly placed on a marble surface with soft bokeh background, warm golden lighting, minimal and premium aesthetic, the scene gradually brightens"

### Step 5: Compile & Validate

1. Gabungkan semua scene dalam satu JSON wrapper:

```json
{
  "product_id": "slug-produk-id",
  "product_name": "Nama Produk",
  "total_scenes": 4,
  "total_duration_estimate": 18,
  "aspect_ratio": "9:16",
  "scenes": [ ...array of scene objects... ],
  "metadata": {
    "created_at": "ISO timestamp",
    "narration_language": "id",
    "prompt_language": "en",
    "target_platform": "tiktok/reels/shorts"
  }
}
```

2. Validasi dengan schema di `schema/veo3-scene.schema.json`
3. Pastikan total durasi antara 15-45 detik
4. Pastikan setiap scene punya voiceover_script

### Step 6: Simpan Output

Simpan ke: `output/prompts/{product-id}-scenes.json`

## Output ke User

Tampilkan ke user:
1. Jumlah scene yang dibuat
2. Estimasi total durasi video
3. Preview singkat setiap scene (tipe + prompt summary)
4. Minta approval sebelum lanjut ke video generation
