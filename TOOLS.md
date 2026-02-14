# Tools — Konvensi Penggunaan

## Pemrosesan Gambar

- Terima format: JPG, PNG, WebP
- Analisa gambar menggunakan vision capability dari LLM
- Ekstrak: warna dominan, komposisi, konteks produk, mood visual
- Simpan hasil analisa di `output/analysis/` sebagai JSON

## Penyimpanan Output

### Struktur Folder Output
```
output/
├── analysis/                 # Hasil analisa produk
│   └── {product-id}-brief.json
├── prompts/                  # JSON prompt Veo 3
│   └── {product-id}-scenes.json
├── narration/                # Script narasi
│   └── {product-id}-narration.md
├── videos/                   # Video hasil generate
│   ├── {product-id}-scene-01.mp4
│   ├── {product-id}-scene-02.mp4
│   └── ...
├── voiceover/                # Audio voiceover
│   ├── {product-id}-vo-01.mp3
│   └── ...
└── final/                    # Paket download final
    ├── {product-id}-final.mp4
    └── {product-id}-manifest.json
```

### Naming Convention
- `{product-id}` = slug dari nama produk + timestamp (e.g., `serum-vitamin-c-20260214`)
- Scene numbering: 2 digit, mulai dari 01
- Semua lowercase, separator dash (-)

## API Calls

### Veo 3 API
- Endpoint: Gemini API / Vertex AI
- Kirim satu scene per request
- Timeout: 120 detik per scene
- Retry: maksimal 2 kali jika gagal
- Simpan response termasuk error ke log

### LLM untuk Analisa
- Gunakan model dengan vision capability (Gemini, Claude, GPT-4o)
- System prompt sudah didefinisikan di SOUL.md
- Temperature: 0.7 untuk narasi, 0.3 untuk JSON prompt

## Validasi

- Validasi JSON prompt menggunakan schema di `skills/veo3-prompt-builder/schema/`
- Validasi narasi: minimal 3 paragraf (hook, body, CTA)
- Validasi scene count: minimal 3
