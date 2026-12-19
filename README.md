# SH Avatar Studio
Standalone portrait preparation for SH Scoreline. It does not change the main Scoring Heroes app.

## What is free
- **Local oil-style finish:** Render applies a Sharp filter to a real headshot and exports a 512×512 PNG. No external inference, model download, provider key, or Gemini billing. The filter preserves the source kit; it is not a generative re-render or 3D model.
- **Direct Crop & Import (No AI Generation):** Check **Input is a 4×4 sheet**, then enable Direct Crop. Use a square sheet with no gutters (2048×2048 preferred). The device slices 15 row-major tiles into 512×512 PNGs and skips the bottom-right cell. Compare the preview grids, select a tile, search the player, and review the exact ID. Download the PNG or commit that reviewed tile. No sheet or crop is uploaded to an image provider.
- **Optional remote editing:** Off by default. Hugging Face Inference Providers are not guaranteed free and may require purchased credits. Only enable `HF_INFERENCE_ENABLED=true` if account costs/credits are acceptable, set `HF_TOKEN`, and opt in per photo. The optional Apache-2.0 Qwen Image Edit model is routed through fal and falls back to the local filter if unavailable. It is not required for either free mode.

## Render
Deploy the private repo as a standalone Node web service using the root `render.yaml`, with health check `/health`.
- `STUDIO_ACCESS_CODE`: private login code (24+ characters). Required for the server roster, processing, or GitHub export. It is not an AI API key.
- `GITHUB_TOKEN`: optional fine-grained token for `ashscoreline-alt/sh-scoreline` with Contents read/write. The app requires an exact roster ID, visual review, and separate overwrite consent before a GitHub commit.
- `HF_TOKEN`: optional. Leave unset for free-only operation.
- No Gemini environment variables are read. Render Free can spin down after inactivity.

The app sends the login code only to the pinned Studio origin, holds it in memory, and packages no server credentials. GitHub Actions builds a signed debug APK. Set the non-secret Actions variable `STUDIO_API_URL` to your Studio HTTPS origin to build the hosted app; without it the Android app supports bundled-roster direct-crop download. A source bundle build locally: unzip, enter the project, `npm ci`, `npm test`, `npm run android:sync`.

## Prompt composer
- **Text only:** Send a visual prompt with **Generate concept**. The official, keyless Pollinations Classic route uses Sana (not the authenticated FLUX route), with a shared per-IP limit. Explicit consent is required before the text leaves Studio. Results are fictional and download-only.
- **Photo or photo + prompt:** Local by default. Style chips set the look, and recognized terms apply lighting and optional color tint to the lower part of the portrait. This is not generative replacement of jerseys or backgrounds. To use optional Gemini for richer visual edits, the operator may set `GEMINI_API_KEY` and `GEMINI_IMAGE_ENABLED=true`, then opt in per request. Charges can apply, so leave both disabled for free-only use.
- **Sheet:** Direct 4×4 crops bypass both text and image providers. Before/after grids still contain exactly 15 usable PNGs.

## Continuous multi-sheet queue
From Gallery, select multiple square 4×4 sheets. Studio queues them in selection order and defaults multi-file input to Direct Crop. Use Previous and Next to move between sheets; the app keeps only the current sheet decoded. Add more at any time. Each sheet gives exactly 15 PNGs. Confirm the player for each tile individually; submitted tiles are marked for the current session. The queue is in memory and resets if the app closes. Studio does not impose a daily sheet or local-photo cap. Pollinations still rate-limits free text generation.
