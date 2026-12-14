# DroidLLM

DroidLLM is an on-device LLM app for Android. It runs a language model entirely on your phone — no server, no account, and no internet connection needed for chatting.

This build ships with the **2B PQ2 model** (Ternary-Bonsai-2-2B), which runs fast on-device with high token speed. Inference uses only the **PrismML Core** on **ARM64 NEON**.

## Performance ⚡

Decode speed on a phone (tokens per second):

| Model | Where | Decode |
| --- | --- | --- |
| Ternary-Bonsai-2-2B (PQ2) | DroidLLM (this app) | **32 tok/s** 🚀 |
| Ternary-Bonsai-2-2B (PQ2) | Galaxy S25 Ultra — DroidLLM (previous version, user-measured) | **56 tok/s** 🚀 |
| Qwen 3.5 2B | On mobile | 8 tok/s |

**DroidLLM is 4× faster than Qwen 3.5 2B on mobile — that's 300% faster! 🔥**


## Install

1. Go to the [Releases page](https://github.com/mbeigi88/DroidLLM-apk/releases) and download the latest APK.
2. Open the APK on your Android phone and install it. (You may need to allow installing apps from your browser or file manager.)

## Get the model

1. Open DroidLLM.
2. Go to **Model Store**.
3. Download the **2B PQ2** model.

## Use it

Open the **Playground** tab and start chatting. Everything runs locally on your device.

You can also load your own GGUF models with **Import GGUF** in the Runtime tab.

## Screenshots

### Playground

![Playground](docs/screenshots/playground.png)

### Parameters

![Parameters](docs/screenshots/parameters.png)

### Model Store

Screenshot coming soon.

### Runtime

![Runtime](docs/screenshots/runtime.png)

### Server

![Server](docs/screenshots/server.png)

### Telemetry

![Telemetry](docs/screenshots/telemetry.png)

### Diagnostics

Screenshot coming soon.

---

For developers: this repo also hosts the model catalog (`models.json`) that the app fetches to list available models.

## Contact 📬

Questions or feedback? Reach out:

📧 robamad1396@gmail.com
