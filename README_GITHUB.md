# GitHub repository setup · Ho-Voice-Bridge v0.16.1

**Developer and project owner:** Sunil Kumar Birua  
**Project platform / language initiative:** Ama Ho Bhasa  
**Copyright:** © 2026 Sunil Kumar Birua for original software; see `LICENSE` and `ASSET_AND_DATA_RIGHTS.md`.

1. Create a **public** repository named `ho-voice-bridge`.
2. Upload the contents of this project root (do not upload the parent build folder).
3. Keep `docker-compose.yml`, `Dockerfile`, `docker/nginx.conf`, `web/`, `app/`, and `ho-voice-pack/` at repository root.
4. Confirm the GitHub repository opens publicly in an incognito browser.
5. Paste the repository URL into the Round 2 submission form.

## Run locally

```bash
docker compose up --build
```

Open `http://localhost:3000`. The container serves the real web prototype and its bundled Ho pack/audio.

## Important content rights

This package includes 18 project-owner-supplied Ho recordings for prototype playback. The source code license does **not** automatically license the workbook, Ho language content, or recordings for separate reuse. Review `ASSET_AND_DATA_RIGHTS.md` before publishing. Do not include participant test records, private community recordings, personal contact details, secrets, or `.env` files.

The project is not pushed to GitHub automatically. Publish it from your account and then test the public URL.
