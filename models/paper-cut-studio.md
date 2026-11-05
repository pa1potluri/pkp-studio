# Paper Cut Studio: models

Paper Cut Studio animates layered paper-cut pictures (floating, swaying, flickering layers, camera
moves, snow) with a live preview and sliders, then renders MP4.

Animating your own layer folders needs **no AI model at all**. One free model is used for the
optional **"one picture → layers"** button, which cuts the subject out of a single picture:

| What it does | Model | Size | Licence | Official page |
|---|---|---|---|---|
| Cut the subject out of a picture | ISNet general-use (via rembg) | 170 MB | Apache-2.0 | [rembg releases](https://github.com/danielgatis/rembg/releases/tag/v0.0.0) |

The installer downloads it for you and checks its size.

Typing what you want ("moon rises slowly, trees sway, slow push in") works with built-in phrase
rules. If [Ollama](https://ollama.com) is running on your PC, longer free-form descriptions are
understood too; it is optional.

## Install

1. Buy a licence on the [tools page](https://pa1potluri.github.io/tools/) (UPI), and you get your key and the setup link.
2. Run **Paper Cut Studio Setup.exe** (no admin rights, no graphics card needed). It sets up its own
   Python, downloads the libraries (~300 MB) and the cut-out model, and adds Start menu and desktop icons.
3. Open Paper Cut Studio and type your email and key once.

By hand: the model goes in `models\rembg\isnet-general-use.onnx` inside the install folder.

## Requirements

Windows 10 or 11, 8 GB RAM, about 1 GB of free disk, and internet for the first setup only.
