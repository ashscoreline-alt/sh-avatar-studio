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
