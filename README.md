# 🎬 OpenClaw Affiliate Video Agent

Sistem otomatis untuk membuat video affiliate dari deskripsi + gambar produk menggunakan **OpenClaw** dan **Google Veo 3**.

## ✨ Fitur

- 🔍 **Analisa Produk Otomatis** — Ekstrak fitur, USP, target audience dari deskripsi & gambar
- 📝 **Narasi Marketing** — Generate narasi bahasa Indonesia yang persuasif & natural
- 🎬 **JSON Prompt Veo 3** — Build prompt terstruktur untuk video generation (min. 3 scene)
- 🎥 **Video + Voiceover** — Orkestrasi generate video & voiceover per scene
- 📦 **Paket Download** — Merge video + voiceover, manifest, & summary report

## 📁 Struktur

```
├── AGENTS.md                           # Core agent rules
├── SOUL.md                             # Personality: copywriter Indonesia
├── TOOLS.md                            # Tool conventions & output structure
├── openclaw.json                       # Config: model, API, settings
├── skills/
│   ├── product-analyzer/SKILL.md       # Analisa produk → brief + narasi
│   ├── veo3-prompt-builder/
│   │   ├── SKILL.md                    # Brief → JSON prompt Veo 3
│   │   └── schema/veo3-scene.schema.json
│   ├── video-assembler/SKILL.md        # Generate video + voiceover
│   └── download-packager/SKILL.md      # Package final output
├── workflows/
│   └── generate-affiliate-video.md     # Workflow end-to-end
└── examples/
    ├── input-product.json              # Contoh input
    └── output-veo3-prompt.json         # Contoh output (4 scenes)
```

## 🚀 Instalasi

### 1. Clone ke workspace OpenClaw

```bash
cd ~/.openclaw/workspace
git clone https://github.com/123boko/openclaw-affiliate-video-agent.git affiliate-video-agent
```

### 2. Set API Key

```bash
export GOOGLE_API_KEY="your-google-api-key"
```

### 3. Install ffmpeg (untuk merge video)

```bash
brew install ffmpeg
```

## 📋 Cara Penggunaan

1. Jalankan workflow `generate-affiliate-video` di OpenClaw
2. Input deskripsi produk + gambar
3. Review narasi & JSON prompt yang di-generate
4. Approve → video di-generate otomatis
5. Download paket video final

## 🎬 Workflow

```
📥 Input (deskripsi + gambar)
    ↓
🔍 Product Analyzer → Brief + Narasi
    ↓
🎬 Veo 3 Prompt Builder → JSON Prompt (3+ scenes)
    ↓
👤 User Approval
    ↓
🎥 Video Assembler → Generate Video + Voiceover
    ↓
📦 Download Packager → Video Final + Manifest + Report
    ↓
✅ Download Ready!
```

## ⚙️ Konfigurasi

Edit `openclaw.json` untuk menyesuaikan:
- Model LLM (`gemini-2.5-flash`, `claude-sonnet-4-20250514`, dll.)
- Aspek rasio video (`9:16`, `16:9`, `1:1`)
- Jumlah scene (min 3, max 6)
- Bahasa narasi & prompt

## 📄 Lisensi

MIT
