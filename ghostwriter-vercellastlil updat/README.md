# Ghostwriter

Drop a beat, it finds the BPM, then writes lyrics fitted to the tempo. Pick up to six artists to blend styles.

## Deploy on Vercel

1. Get a free API key at https://aistudio.google.com/apikey (Google Gemini, no card needed).
   Prefer Claude instead? Use a key from https://console.anthropic.com (paid) and set `ANTHROPIC_API_KEY` in step 3.
2. Put this folder in a GitHub repo, then import it at https://vercel.com/new (no build settings needed).
   Or from this folder run: `npx vercel`
3. In Vercel go to Project, Settings, Environment Variables. Add:
   - `GEMINI_API_KEY` = your free key (used first if set)
   - `GEMINI_MODEL` = optional, defaults to `gemini-3.5-flash`. If it errors, pick a current free Flash model in AI Studio.
   - `ANTHROPIC_API_KEY` / `ANTHROPIC_MODEL` = optional paid alternative
4. Redeploy. Open your URL, drop a beat.

## If /api/lyrics gives a 404 (or you don’t want a server)

The page can run with no server function at all. Open the site, drop a beat, and when it asks, paste a free Gemini key. It is saved in that browser only, you enter it once, and the page calls Google directly. Good for personal use. Use "Change key" under the lyrics to swap it.

## Train it with lyrics

In the page, open **Train**, pick an artist, paste a few of their lyrics, and press Learn style. It reads them once and saves a short style profile (cadence, rhyme habits, slang, themes) in your browser, then uses it whenever you pick that artist. Paste more any time to sharpen it. This is style learning, not model training, and the lyrics it writes are always new. Training needs your Gemini key saved in the browser, and the pasted lyrics are sent to Google to be analyzed.

## Files

- `index.html` is the whole front end. BPM detection runs in the browser; audio never uploads.
- `api/lyrics.js` is the server function. It holds your key, builds the prompt, and streams the result.

## Customize

- Artist style notes and beat styles live at the top of `api/lyrics.js`. Add or edit entries there, and add the artist name to the `ARTISTS` list in `index.html`.

## Protect your bill

On the free tier, anyone with your URL can use up your daily limit, and Google may use free-tier prompts to improve its products. With a paid key, anyone with your URL can spend your credits. The function has a basic per-instance rate limit. For more:
- Turn on Vercel Firewall rate limiting for `/api/lyrics`.
- Set a monthly spend limit in the Anthropic console.
- Or add a password check in `api/lyrics.js`.
