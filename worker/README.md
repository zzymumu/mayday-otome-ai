# Mayday Otome AI Worker

A multi-character chat endpoint for the independent Mayday otome AI game.

## Characters

- `monster`: 溫尚翊（怪獸）
- `ashin`: 陳信宏（阿信）
- `masa`: 蔡昇晏（瑪莎）
- `stone`: 石錦航（石頭）
- `kuanyou`: 劉冠佑（冠佑）

Each character is selected with `characterId` and receives a separate conversation history from the frontend. The personas are fictional fan-made interpretations, not the real people.

## Deployment

1. Create a separate Cloudflare Worker named `mayday-otome-ai`.
2. Set `DEEPSEEK_API_KEY` as a Cloudflare Worker secret. Never put it in the website or GitHub.
3. Add repository Actions secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
4. Pushes to `main` deploy this Worker automatically.

The worker allows the GitHub Pages origin `https://zzymumu.github.io`.
