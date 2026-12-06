# Clippy

AI video platform: turn long videos into 9:16 shorts, generate UGC-style videos with AI actors, and prepare YouTube titles, descriptions and thumbnails.

Clippy is built on the MIT-licensed OpenShorts project. See [NOTICE.md](NOTICE.md).

## What is in this repository today

| Area | What exists |
|------|-------------|
| Clip generator | YouTube URL or upload, faster-whisper transcription, PySceneDetect, Gemini moment detection, FFmpeg cutting, MediaPipe/YOLOv8 vertical reframing |
| Subtitles, hooks, effects | Word-level subtitles burned in with FFmpeg, AI hook overlays, Gemini-generated FFmpeg effects |
| Dubbing | ElevenLabs dubbing (bring your own key) |
| AI Shorts (UGC) | Script, actor, voice, talking-head video, b-roll, final composite (fal.ai and ElevenLabs keys required) |
| YouTube Studio | Title ideas, descriptions with chapters, thumbnail generator |
| Publishing | Upload-Post integration for TikTok, Instagram Reels and YouTube |
| Gallery | Public gallery and per-video SEO pages served by the backend |

## Not built yet

Accounts (Supabase Auth), billing (Stripe), hashed API keys, usage metering, Autopilot scheduling, the multi-page public site (platform, use-case, comparison and tools pages), and the dedicated pricing page. See the project roadmap in the conversation that produced this repo.

## Run it

```bash
docker compose up --build
```

- Dashboard: http://localhost:5175
- Backend: http://localhost:8000

Open **Settings** in the dashboard and add your API keys. Keys are encrypted in the browser and sent to the backend per request; they are not stored server-side.

### Frontend only

```bash
cd dashboard
npm install
npm run dev
npm run build
```

### Backend only

```bash
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

## Configuration

| Variable | Purpose |
|----------|---------|
| `SITE_URL` | Public base URL used in gallery and SEO links (default `https://clippy.example`) |
| `MAX_CONCURRENT_JOBS` | Concurrent processing limit (default 5) |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_S3_BUCKET`, `AWS_S3_PUBLIC_BUCKET` | Optional S3 backup and public gallery |
| `VITE_API_URL` | Frontend API base URL override |
| `VITE_ENCRYPTION_KEY` | Salt for client-side key encryption. Change it in production |

Replace the placeholder domain `clippy.example` in `dashboard/index.html`, `dashboard/public/sitemap.xml` and `dashboard/public/robots.txt` with your real domain.

## Using other people's videos

Only process videos you own or have permission to use. Reposting someone else's content without permission is copyright infringement.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
