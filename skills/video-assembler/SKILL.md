---
name: video-assembler
description: Mengorkestrasi proses generate video dan voiceover melalui Veo 3 API, tracking progress per scene
metadata:
  openclaw:
    requires:
      bins:
        - curl
      capabilities:
        - shell
---

# Video Assembler

Skill ini mengorkestrasi proses generate video melalui Google Veo 3 API. Mengirim setiap scene prompt secara berurutan, generate voiceover, dan tracking progress.

## Kapan Skill Ini Digunakan

Gunakan setelah user meng-approve JSON prompt dari `veo3-prompt-builder`. Ini adalah langkah ketiga dalam workflow `generate-affiliate-video`.

## Prerequisites

- File JSON prompt tersedia di `output/prompts/{product-id}-scenes.json`
- API key Veo 3 sudah dikonfigurasi (`GOOGLE_API_KEY` env var)
- User sudah approved scene prompts

## Langkah-langkah

### Step 1: Load Scene Prompts

```bash
# Load dan validasi JSON prompt
cat output/prompts/{product-id}-scenes.json | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f'Product: {data[\"product_name\"]}')
print(f'Scenes: {data[\"total_scenes\"]}')
print(f'Duration: {data[\"total_duration_estimate\"]}s')
for s in data['scenes']:
    print(f'  Scene {s[\"scene_number\"]}: {s[\"scene_type\"]} ({s[\"duration\"]}s)')
"
```

### Step 2: Generate Video per Scene

Untuk setiap scene, kirim request ke Veo 3 API:

```bash
# Generate video untuk satu scene
curl -X POST \
  "https://generativelanguage.googleapis.com/v1beta/models/veo-3.0-generate-preview:predictLongRunning" \
  -H "x-goog-api-key: ${GOOGLE_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [{
      "prompt": "'"${SCENE_PROMPT}"'"
    }],
    "parameters": {
      "aspectRatio": "9:16",
      "duration": '${SCENE_DURATION}',
      "negativePrompt": "'"${NEGATIVE_PROMPT}"'",
      "sampleCount": 1,
      "includeRaiReason": true
    }
  }'
```

**Proses per scene:**
1. Kirim request ke Veo 3 API
2. Terima operation ID (long-running operation)
3. Poll status sampai selesai (timeout: 120 detik)
4. Download video hasil ke `output/videos/{product-id}-scene-{NN}.mp4`
5. Log status ke console

### Step 3: Generate Voiceover per Scene

Untuk setiap scene, generate voiceover dari `voiceover_script`:

```bash
# Generate voiceover menggunakan text-to-speech
curl -X POST \
  "https://texttospeech.googleapis.com/v1/text:synthesize" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "input": { "text": "'"${VOICEOVER_SCRIPT}"'" },
    "voice": {
      "languageCode": "id-ID",
      "name": "id-ID-Wavenet-A",
      "ssmlGender": "FEMALE"
    },
    "audioConfig": {
      "audioEncoding": "MP3",
      "speakingRate": 1.0,
      "pitch": 0
    }
  }'
```

Simpan audio ke: `output/voiceover/{product-id}-vo-{NN}.mp3`

### Step 4: Track Progress

Tampilkan progress ke user secara real-time:

```
🎬 Video Generation Progress
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scene 1/4 [Hook]        ✅ Complete (4s)
Scene 2/4 [Product]     ⏳ Generating...
Scene 3/4 [Benefit]     ⬜ Pending
Scene 4/4 [CTA]         ⬜ Pending
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Voiceover 1/4           ✅ Complete
Voiceover 2/4           ⬜ Pending
Voiceover 3/4           ⬜ Pending
Voiceover 4/4           ⬜ Pending
```

### Step 5: Error Handling

Jika scene gagal di-generate:
1. Log error detail ke `output/logs/{product-id}-errors.json`
2. Retry otomatis (max 2 kali)
3. Jika masih gagal setelah retry:
   - Simpan JSON prompt scene yang gagal
   - Laporkan ke user scene mana yang gagal
   - Tanyakan apakah ingin skip atau retry manual

### Step 6: Compile Metadata

Setelah semua scene selesai, buat metadata file:

```json
{
  "product_id": "product-id",
  "generation_status": "complete",
  "scenes_generated": 4,
  "scenes_failed": 0,
  "video_files": [
    "output/videos/product-id-scene-01.mp4",
    "output/videos/product-id-scene-02.mp4"
  ],
  "voiceover_files": [
    "output/voiceover/product-id-vo-01.mp3",
    "output/voiceover/product-id-vo-02.mp3"
  ],
  "total_duration": 18,
  "generated_at": "ISO timestamp"
}
```

Simpan ke: `output/videos/{product-id}-metadata.json`

## Output

Setelah selesai, laporkan ke user:
1. ✅ Jumlah scene berhasil di-generate
2. ❌ Jumlah scene yang gagal (jika ada)
3. 📁 Lokasi file video dan voiceover
4. ⏱️ Total durasi video
5. Tanyakan apakah ingin lanjut ke packaging
