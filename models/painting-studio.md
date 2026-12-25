# Painting Studio: models

Painting Studio turns still pictures into "living paintings": real depth, layered parallax camera moves,
light, weather, film looks and transitions, rendered to MP4.

It uses four **free, open models**. The installer downloads each one from its official page, so you
never need to find them yourself. They all run on the **CPU**, so no graphics card is needed.

| What it does in the Studio | Model | Size | Licence | Official page |
|---|---|---|---|---|
| Depth (what is near, what is far) | Depth Anything V2 Small | 100 MB | Apache-2.0 | [depth-anything/Depth-Anything-V2-Small-hf](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf) |
| Cut out people and objects | BiRefNet lite (via rembg) | 224 MB | MIT | [rembg releases](https://github.com/danielgatis/rembg/releases/tag/v0.0.0) |
| Fill the hole behind a cut-out | LaMa (ONNX) | 198 MB | Apache-2.0 | [Carve/LaMa-ONNX](https://huggingface.co/Carve/LaMa-ONNX) |
| Click-to-cut (point at what you want) | MobileSAM (ONNX encoder + decoder) | 43 MB | MIT | [Acly/MobileSAM](https://huggingface.co/Acly/MobileSAM) |

Total: about **560 MB** of models, plus about 1 GB for Python and the AI engine (PyTorch for CPU).

## Install

1. Buy a licence on the [tools page](https://pa1potluri.github.io/tools/) (UPI), and you get your key and the setup link.
2. Run **Painting Studio Setup.exe**. No admin rights are needed. It:
   - sets up its own Python (nothing is changed on your system Python),
   - downloads PyTorch for CPU and the libraries,
   - downloads the four models above and checks every file's size,
   - adds Painting Studio to the Start menu and the desktop.
3. Open Painting Studio and type your email and key once.

Your pictures go in `Documents\PKP Studio\Painting Studio` (or open any folder from the page).
Depth maps, layers and renders are saved next to your pictures.

## If you want to download the models by hand

Put them here, inside the install folder (default `%LOCALAPPDATA%\Programs\PKP Studio\Painting Studio`):

```
models\rembg\models\birefnet-general-lite\birefnet-general-lite.onnx
models\lama\lama_fp32.onnx
models\sam\mobile_sam_image_encoder.onnx
models\sam\sam_mask_decoder_multi.onnx
models\huggingface\   (the depth model is fetched here automatically on first use)
```

Running setup again repairs anything missing; files that are already complete are skipped.

## Requirements

Windows 10 or 11, 8 GB RAM (16 GB is better for large pictures), about 2 GB of free disk, and an
internet connection for the first setup only. After that it works fully offline.
