---
name: product-analyzer
description: Menganalisa deskripsi dan gambar produk untuk menghasilkan product brief dan narasi marketing affiliate
metadata:
  openclaw:
    requires:
      capabilities:
        - vision
---

# Product Analyzer

Skill ini menganalisa input user berupa deskripsi dan gambar produk, kemudian menghasilkan:
1. **Product Brief** — analisis terstruktur dalam format JSON
2. **Narasi Marketing** — script narasi bahasa Indonesia untuk video affiliate

## Kapan Skill Ini Digunakan

Gunakan skill ini ketika user memberikan deskripsi produk dan/atau gambar produk untuk dibuat video affiliate-nya. Ini adalah langkah pertama dalam workflow `generate-affiliate-video`.

## Langkah-langkah

### Step 1: Validasi Input

Pastikan user sudah memberikan minimal:
- [x] Deskripsi produk (teks) ATAU gambar produk
- [ ] Opsional: harga, link affiliate, kategori, target audience

Jika deskripsi tidak ada tapi gambar ada, ekstrak informasi produk dari gambar.

### Step 2: Analisa Produk

Dari deskripsi dan gambar, ekstrak informasi berikut:

```json
{
  "product_id": "slug-nama-produk-YYYYMMDD",
  "product_name": "Nama produk",
  "category": "Kategori (skincare/fashion/gadget/food/dll)",
  "price": "Harga jika tersedia",
  "key_features": [
    "Fitur utama 1",
    "Fitur utama 2",
    "Fitur utama 3"
  ],
  "usp": "Unique Selling Proposition — apa yang membedakan produk ini",
  "target_audience": {
    "demographics": "Usia, gender, lokasi",
    "psychographics": "Minat, gaya hidup, pain points"
  },
  "visual_analysis": {
    "dominant_colors": ["#hex1", "#hex2"],
    "product_shape": "Deskripsi bentuk produk",
    "usage_context": "Bagaimana produk digunakan (dari gambar)",
    "mood": "Mood visual: modern/natural/luxury/playful/dll"
  },
  "pain_points_solved": [
    "Masalah 1 yang diselesaikan produk",
    "Masalah 2 yang diselesaikan produk"
  ],
  "affiliate_link": "URL jika tersedia",
  "additional_info": "Informasi tambahan dari user"
}
```

### Step 3: Generate Narasi Marketing

Buat narasi marketing dalam bahasa Indonesia dengan struktur:

#### Hook (3 detik pertama)
- Pertanyaan provokatif ATAU statistik mengejutkan ATAU problem statement
- Harus membuat penonton berhenti scroll
- Contoh: "Masih pakai skincare yang bikin muka breakout? 😱"

#### Body (10-15 detik)
- Perkenalkan produk sebagai solusi
- Highlight 2-3 fitur utama dengan manfaatnya
- Gunakan bahasa natural, bukan bahasa iklan kaku
- Sisipkan social proof jika ada (rating, jumlah terjual)

#### Call-to-Action (3-5 detik)
- Ajakan yang jelas dan spesifik
- Buat urgency yang jujur
- Arahkan ke link affiliate
- Contoh: "Klik link di bio sebelum promonya habis! 🔥"

### Step 4: Simpan Output

Simpan product brief ke: `output/analysis/{product-id}-brief.json`
Simpan narasi ke: `output/narration/{product-id}-narration.md`

## Output Format

Setelah selesai, tampilkan summary ke user:
1. Nama produk dan kategori
2. USP yang teridentifikasi
3. Preview narasi (hook + body + CTA)
4. Konfirmasi untuk lanjut ke tahap pembuatan JSON prompt Veo 3
