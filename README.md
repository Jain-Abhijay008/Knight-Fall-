# Knight Fall

![Knight Fall Banner](public/knight-fall-banner.png)

Project overview and custom Knight Fall documentation will be updated here.

---

## Upstream Import and Configuration Record

This project uses [stealthwhizz/Jasoos](https://github.com/stealthwhizz/Jasoos) as an initial inspiration and baseline. To keep the root directory clean without losing track of anything, the sections below record the omitted upstream files, the environment variable template, and the upstream license notice.

### 1. Upstream Files and Hidden Folders Not Imported
The following optional agent docs, workflows, and branding files from `stealthwhizz/Jasoos` were intentionally omitted:

- **Hidden Folders Omitted:**
  - `.github/` - Upstream GitHub workflows and repository config
  - `.agents/skills/vercel-react-best-practices/` - Upstream AI agent React/Next.js skill rules
- **Root Files Omitted:**
  - `AGENTS.md` - Upstream AI coding agent conventions and team message board
  - `CLAUDE.md` - Upstream Claude Code instructions
  - `AI_USAGE.md` - Upstream hackathon AI usage documentation
  - `skills-lock.json` - Lockfile for `.agents/skills`
  - `.env.example` - Recorded inline in Section 2 below for now
  - `LICENSE` - Recorded inline in Section 3 below until standalone licensing is finalized
- **Branding Replaced:**
  - Removed `jasoos-banner.png` and `public/jasoos-banner.png` and replaced with `public/knight-fall-banner.png`

---

### 2. Environment Variables Template (`.env.example` Record)
Create a `.env.local` file in the root directory using this placeholder template:

```ini
# Copy to .env.local. Never commit real values.
# Only NEXT_PUBLIC_* variables reach the browser; everything below is server-only.

# 0G Private Computer (OpenAI-compatible Router). Keys from pc.0g.ai > Dashboard > API Keys.
ZG_COMPUTE_BASE_URL=https://router-api.0g.ai/v1
# Inference key (sk-...)
ZG_COMPUTE_API_KEY=
# IDs from GET https://router-api.0g.ai/v1/models (no auth). Defaults picked for JSON + vision support.
ZG_IMAGE_MODEL=bytedance/seedream-5.0-flash
ZG_VISION_MODEL=qwen3-vl-plus
ZG_CHAT_MODEL=0gm-1.0-35b-a3b
# Set on to restore reasoning on 0gm text calls (slower).
ZG_CHAT_THINKING=off

# Arkiv testnet "rabdi"
ARKIV_RPC_URL=
ARKIV_CHAIN_ID=7794095
# Server-only. A funded rabdi key (https://hub.arkiv.network/faucet). Empty = in-memory stand-in.
ARKIV_SIGNER_KEY=
# Free key from https://hub.arkiv.network/access-keys. Empty = public, heavily rate-limited RPC.
ARKIV_ACCESS_KEY=
ARKIV_PROJECT_ID=ethjasoos

# World ID (developer portal)
WORLD_APP_ID=
WORLD_ACTION_ID=create-world
WORLD_RP_ID=
# Server-only. Signs the rp_context the widget needs; never expose it to the browser.
WORLD_RP_SIGNING_KEY=
# staging = web simulator (https://simulator.worldcoin.org)
# sandbox = World ID Sandbox test app on a phone (turn off its attestation enforcement in the
#           Developer Portal > World ID Sandbox, or World answers 403 integrity_verification_failed)
# production = real World App
WORLD_ENVIRONMENT=staging
# Signs the session cookie. Required in production; dev uses a fixed secret when empty.
SESSION_SECRET=

# Worlds each player may create. 0 = creation off (gallery only).
FREE_GAME_LIMIT=3
# Comma-separated player ids that skip FREE_GAME_LIMIT.
UNLIMITED_PLAYERS=
# Where generated images are saved (served by /api/assets).
ASSET_DIR=.data/assets
# Play-session timer in seconds.
NEXT_PUBLIC_SESSION_TIME_LIMIT_SEC=300

# Sarvam Bulbul v3 NPC voices (https://sarvam.ai). Empty = silent NPCs.
SARVAM_API_KEY=
SARVAM_TTS_MODEL=bulbul:v3
SARVAM_TTS_LANGUAGE=en-IN

# PostHog analytics. Empty token = no events.
NEXT_PUBLIC_POSTHOG_PROJECT_TOKEN=
NEXT_PUBLIC_POSTHOG_HOST=
```

---

### 3. Upstream License Record (`LICENSE`)
The upstream baseline project (`stealthwhizz/Jasoos`) is distributed under the **MIT License**. Its original license notice is preserved below as a record:

```text
MIT License

Copyright (c) 2026 The Jasoos team (Amogh Sunil, Suraj, Kishore)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
