# droidLLM Market — public model catalog

Serverless model market for the PrismNode / droidLLM Android app. There is no
server here: this repo is just a catalog file, and the app fetches it
anonymously from `raw.githubusercontent.com`. Model binaries live on
Hugging Face (or, if you prefer, as release assets in this repo).

- Catalog (what the app fetches):
  `https://raw.githubusercontent.com/mbeigi88/droidLLM-market/main/models.json`
- App repo (private): `mbeigi88/droidLLM` — a copy of the catalog lives at
  `docs/market/models.json` as the versioned source of truth.

## How to publish a new model (3 steps, no app update needed)

1. **Upload the `.gguf` file** — to Hugging Face (recommended; the file
   stays public there), or attach it to a GitHub Release in this repo.
2. **Add one entry to `models.json`** with:
   - `id` — stable, lowercase, e.g. `ternary-bonsai-2-2b-pq2_0`
   - `name`, `description` — shown in the app's Market screen
   - `size_bytes` — exact file size in bytes
   - `sha256` — SHA-256 of the file (Hugging Face shows it as the LFS
     `oid` on the file page / API; for a release asset, run
     `sha256sum file.gguf`). The app verifies the download against it
     and deletes the file on mismatch. If you really cannot provide one,
     set `sha256` to `null` and the app verifies by size only.
   - `download_url` — direct link to the file (HF `resolve` URL or
     release-asset URL)
   - `quantization` — e.g. `PQ2_0`, `Q4_K_M` (must match the file)
   - `engine` — `prism` (ternary Bonsai formats) or `standard`
     (upstream llama.cpp formats)
   - `accel` — `cpu` (NEON CPU path), `neon`, or `opencl`
     (standard models only; ternary models have no GPU kernels, so they
     always fall back to CPU). `vulkan` is not accepted — Vulkan was
     removed from the app.
   - `n_ctx` — context length the model should load with (e.g. `2048`)
   - `min_app_version` — e.g. `1.0`
   - `recommended` — `true` for the one model new users should pick
   - `note` — optional short line shown under the model
3. **Commit + push.** The app picks the new entry up on its next catalog
   refresh (Market screen → refresh button). Nothing else to deploy.

## Catalog schema (version 1)

```json
{
  "version": 1,
  "updated_at": "2026-12-04",
  "catalog_url": "https://raw.githubusercontent.com/mbeigi88/droidLLM-market/main/models.json",
  "models": [
    {
      "id": "ternary-bonsai-2-2b-pq2_0",
      "name": "Ternary-Bonsai-2-2B — PQ2_0",
      "description": "...",
      "size_bytes": 517312992,
      "sha256": "d5f01a4e...",
      "download_url": "https://huggingface.co/.../Ternary-Bonsai-2-2B-PQ2_0.gguf?download=true",
      "quantization": "PQ2_0",
      "engine": "prism",
      "accel": "cpu",
      "n_ctx": 2048,
      "min_app_version": "1.0",
      "recommended": true,
      "note": "..."
    }
  ]
}
```

Unknown `engine`/`accel` values fall back safely in the app (engine from
the quantization, accel to CPU) — a typo can never crash a user's load.
