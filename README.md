# 五月天 · 乙女 AI 互动游戏

A standalone, mobile-first iPhone-inspired chat game for five fictionalized Mayday character personas.

## Project separation

- This repository is independent from `1128hbd`.
- It does not contain the November 28 birthday storyline, passcode flow, birthday call script, or birthday-specific save data.
- The original `1128hbd` repository is not modified.
- Phone UI components may be adapted as a starting point; character prompts, chat histories, relationship state, and settings are separate for each character.

## Planned characters

- 温尚翊（怪兽）
- 陈信宏（阿信）
- 蔡昇晏（玛莎）
- 石锦航（石头）
- 冠佑

These are fan-made fictional chat personas, not the real people.

## Deployment

GitHub Pages will serve the static frontend from the `main` branch root. The AI chat API will be deployed separately as a Cloudflare Worker. Secrets must remain in Cloudflare/GitHub Actions secrets and must never be committed to this repository.
