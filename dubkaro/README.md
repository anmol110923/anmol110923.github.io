# DubKaro (prototype v0.1)

Hindi reel in, Tamil / Telugu / Bengali (and 6 more) reels out.
One HTML file. Your own Gemini key. Everything except the AI calls runs in your browser.

## Run it (2 minutes)
1. Save `index.html` in a folder.
2. In that folder run one of these:
   - `npx serve .`  (then open the link it prints)
   - `python3 -m http.server 8080`  (then open http://localhost:8080)
   Opening the file directly also usually works in Chrome, but a local server is more reliable.
3. Use **Chrome on a laptop**. Paste your Gemini key (aistudio.google.com/apikey), tap **Load my models**.
4. Drop a reel, tick languages, hit **Dub it**.

## What happens
1. Browser pulls the audio out of the video (16 kHz mono WAV).
2. Gemini transcribes it into short timed lines (or Deepgram nova-3 if you pick it).
3. Gemini translates each line into casual spoken Tamil/Telugu/Bengali, told to keep the same speaking length.
4. Gemini TTS voices each line. Lines that run long get re-voiced faster, then sped up (max 1.3x by default) to fit their slot.
5. Web Audio places each line at its timestamp (optionally with the original audio underneath), MediaRecorder records video + new audio.
6. You get: dubbed video, dub audio (.wav), subtitles (.srt), plus an ffmpeg command for a lossless MP4.

You can edit the transcript and translations in the table and re-run just step 2 or 3.

## Known limits
- No lip-sync. Add-ons that would do it: sync.so lipsync-2 API, HeyGen / Rask video translate, or LatentSync / MuseTalk on a rented GPU. Feed them the dub .wav this makes.
- Gemini timestamps are approximate. Fix them in the table, or use Deepgram for tighter timing (Deepgram may block direct browser calls; if so, stay on Gemini).
- Original background music isn't kept separately. The "keep original audio" slider keeps the whole original track (Hindi voice included) quietly underneath. Clean music-only needs vocal separation (Demucs) on a server.
- In-browser render runs in real time and re-encodes the video. For best quality use the ffmpeg command.
- The key is stored only in your browser's localStorage. Don't host this publicly with your key baked in.

## Models
Defaults: `gemini-flash-latest` for text, `gemini-3.8-flash-tts` for voice. If your key doesn't have those, **Load my models** fills the lists from your account. The voice call tries the current TTS request format and falls back to the older one automatically.

## Deploy

GitHub Pages, served from `dubkaro/` in the `anmol110923.github.io` repo. There is no build step, and every push to `main` redeploys.

Live: https://anmol110923.github.io/dubkaro/

Each visitor enters their own Gemini key, which stays in their browser and is sent only to Google.
