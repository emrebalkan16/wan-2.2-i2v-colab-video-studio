**English** · [Türkçe](./README.tr.md)

# Wan 2.2 I2V-A14B · Video Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/wan-2.2-i2v-colab-video-studio/blob/main/wan_video_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Engine Diffusers](https://img.shields.io/badge/Engine-Diffusers-087F8C)
![Weights BF16](https://img.shields.io/badge/Weights-BF16-6750cc)
![Video MP4 · 16 fps](https://img.shields.io/badge/Video-MP4%20%C2%B7%2016%20fps-A43421)

Pick a photo on your phone, describe the motion and get a short MP4. The Turkish web interface runs [Wan2.2-I2V-A14B](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B-Diffusers) on your Colab GPU with Diffusers.

<p align="center">
  <img src="./docs/flow-en.svg" width="280" alt="Photo and prompt · ngrok · FastAPI · Wan 2.2 I2V-A14B · BF16 · FFmpeg · H.264 · MP4 · 16 fps">
</p>

[![Sample: a still photo of two people on an Istanbul rooftop turned into a 5-second clip](./docs/sample.jpg)](https://emrebalkan16.github.io/#video)

*[Watch the samples](https://emrebalkan16.github.io/#video): two AI-generated photos, an Istanbul rooftop and a sunrise over Cappadocia, each turned into 5 seconds at 480p in about 7 min 43 s on an RTX PRO 6000 Blackwell. The people are not real.*

> Use only photos you own or have permission to use. Do not depict real people in situations they did not take part in. Label the videos as AI-generated. Photos and prompts travel through ngrok to your Colab runtime.

## Quick start

1. [Open the notebook](./wan_video_studio.ipynb) with the Colab badge. Choose an **RTX PRO 6000 Blackwell 96 GB** runtime. The two 14B experts and the text encoder take about 64 GB in BF16, so the notebook requires 72 GiB of free VRAM. On smaller GPUs set `OFFLOAD = True` in step 1, which is much slower.
2. Make sure the runtime has about 135 GB of free disk. The pinned weights are stored in FP32 on Hugging Face (117.5 GiB) and converted to BF16 while loading.
3. Add the following Colab Secrets and grant notebook access.

| Secret | Value |
| --- | --- |
| NGROK_TOKEN | [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |
| VIDEO_PASSWORD | Login password, at least 12 characters |
| VIDEO_USERNAME | Optional login name, defaults to admin |
| VIDEO_API_KEY | Optional for the web app. Set a random key of at least 32 characters for API clients. |
| HF_TOKEN | Optional [Hugging Face token](https://huggingface.co/settings/tokens) for faster downloads |

4. Select **Run all** with STOP disabled. Step 4 downloads the model and prints progress. Step 8 opens HTTPS and displays a QR code. Keep the runtime connected.
5. Scan the code and sign in. Choose a photo, describe the motion, pick 3, 5 or 8 seconds, 480p or 720p and the shape (16:9 landscape, 9:16 portrait or as in the photo), then confirm permission. The page shows progress and the remaining time. If you reload the page or switch back to the tab, it continues following the job. Closing the tab loses the progress view, but the job keeps running on the server.

Describe motion and camera movement rather than the scene, for example "The camera slowly pushes in while her hair moves in the wind." The model was trained mainly with English and Chinese prompts.

## Session controls

Run `studio_status()` for job counters and GPU memory and `logs()` for the server log. To close the tunnel and server and free the GPU, run `stop_studio()` or set `STOP = True` and run only step 10. The weights stay on disk, so steps 7–8 restart the studio without downloading again. Reset STOP before Run all. Clear outputs, including the QR code, before sharing the notebook.

## API

Copy [.env.example](.env.example) to .env on your computer and set the public URL without a trailing slash and the same API key as in Colab. Install `requests` and `python-dotenv`.

```python
import os, time, requests
from pathlib import Path
from dotenv import load_dotenv

load_dotenv(".env")
base = os.environ["VIDEO_BASE_URL"].rstrip("/")
headers = {"Authorization": "Bearer " + os.environ["VIDEO_API_KEY"],
           "ngrok-skip-browser-warning": "1"}
with open("photo.jpg", "rb") as image:
    r = requests.post(base + "/v1/video/generate", headers=headers, timeout=120,
        files={"image": image},
        data={"prompt": "The camera slowly pushes in while the leaves sway in the wind.",
              "quality": "480p", "seconds": "5", "shape": "16:9", "consent": "yes"})
r.raise_for_status()
job = base + "/v1/jobs/" + r.json()["id"]
while True:
    time.sleep(10)
    r = requests.get(job, headers=headers, timeout=30)
    r.raise_for_status()
    state = r.json()
    if state["state"] == "error":
        raise RuntimeError(state["message"])
    if state["state"] == "done":
        break
    print(state["state"], state.get("step", 0), "/", state["steps"])
r = requests.get(job, headers=headers, params={"download": "true"}, timeout=120)
r.raise_for_status()
Path("output.mp4").write_bytes(r.content)
```

Optional fields: `seed` (0–2147483647) repeats a result. `DELETE /v1/jobs/{id}` cancels a queued or running job. Authenticated clients can read `GET /v1/stats`.

## Limits and troubleshooting

- Photos: JPEG, PNG or WEBP, up to 15 MB, at least 256 px on the short side and an aspect ratio up to 2.5:1. Phone rotation (EXIF) is applied. The prompt is 1–800 characters.
- Output: 3 seconds (49 frames), 5 seconds (81 frames) or 8 seconds (129 frames) at 16 fps, H.264 MP4. Wan 2.2 was trained on 81-frame clips, so 8 seconds is experimental: motion may repeat or quality may drop. `shape` is `16:9` (default), `9:16` or `auto`. 16:9 and 9:16 crop the photo from the center to 832×480 or 1280×720 (portrait: 480×832 or 720×1280), the sizes Wan 2.2 was trained on. `auto` keeps the photo's aspect ratio at about the same pixel area, rounded to multiples of 16. 40 steps, guidance 3.5 and the official negative prompt are used.
- Measured on an RTX PRO 6000 Blackwell (96 GB) at 480p with 40 steps: 5 seconds in 7 min 43 s (about 11.5 s per step) and 8 seconds in 15 min 7 s (about 22.7 s per step). 720p takes considerably longer.
- One GPU worker renders one video at a time. Up to 4 jobs can be active or queued, and each browser session or API key can have one. Retry after completion if you receive HTTP 429.
- Finished videos can be downloaded for 30 minutes. The last 8 results are kept in memory. Browser sessions last 6 hours.
- If startup fails, read `logs()`. Check free VRAM and disk in step 2. The model and libraries are pinned: Diffusers 0.43.0, Transformers 5.27.1 and PyTorch 2.11.0 with CUDA 12.8.

The model is licensed under Apache 2.0 by Wan-AI.
