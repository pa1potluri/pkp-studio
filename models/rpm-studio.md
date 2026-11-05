# RPM Studio: models and release plan (coming)

RPM Studio is an offline song maker: write or speak an idea → lyrics → AI song → your own trained
voice → finished, remastered mix with lyric subtitles. It is the biggest PKP Studio tool and needs an
NVIDIA graphics card.

Every model below is free. As with the other tools, the installer will download each one from its
official page; nothing is hidden or re-hosted.

## Models

| Step in RPM Studio | Model | Size (approx.) | Licence | Official page |
|---|---|---|---|---|
| Song generation (music + singing) | ACE-Step 1.5 | 10 GB | MIT | [ACE-Step/Ace-Step1.5](https://huggingface.co/ACE-Step/Ace-Step1.5), ComfyUI files: [Comfy-Org/ACE-Step-1.5](https://huggingface.co/Comfy-Org/ACE-Step-1.5) |
| Songwriter (idea → lyrics, style, tempo) | Qwen3-4B-Instruct-2507 (4-bit) | 3 GB | Apache-2.0 | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| Speech to text (sing or speak your idea) | Whisper large-v3-turbo | 1.6 GB | MIT | [openai/whisper-large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) |
| Split vocals and music | Demucs (htdemucs) | 80 MB | MIT | [facebookresearch/demucs](https://github.com/facebookresearch/demucs) |
| Cleaner vocal split | Mel-Band RoFormer (Kim FT2 bleedless) | 900 MB | not stated: ask the author first | [pcunwa/Kim-Mel-Band-Roformer-FT](https://huggingface.co/pcunwa/Kim-Mel-Band-Roformer-FT) |
| Train and use your own voice | Applio (RVC) + its pretrained models | 1 GB | MIT | [IAHispano/Applio](https://huggingface.co/IAHispano/Applio) |
| Singing voice conversion (alternative) | Seed-VC | 1.5 GB | GPL-3.0: separate download only | [Plachta/Seed-VC](https://huggingface.co/Plachta/Seed-VC) |
| Spoken intro in Indian languages | IndicF5 | 1.4 GB | MIT, requires accepting terms on Hugging Face | [ai4bharat/IndicF5](https://huggingface.co/ai4bharat/IndicF5) |

ComfyUI (GPL-3.0) is used to run ACE-Step. It stays a separate, free install that RPM Studio connects to.

## Plan

1. **Clean the tool.** Every path becomes relative to the install folder; projects go in
   `Documents\PKP Studio\RPM Studio`. Remove personal voices, test songs and helper folders (the
   working copy is 10 GB today; the app itself should be under 50 MB).
2. **Pick the core set.** The first release ships ACE-Step + Qwen songwriter + Whisper + Demucs +
   Applio. RoFormer is added only after its author confirms its use is allowed. Seed-VC and IndicF5
   are optional downloads with their own terms.
3. **Installer.** Same approach as Style Track: its own Python, PyTorch for NVIDIA (CUDA 12.8),
   then a model downloader with a checklist (core models ticked, optional ones not), file-size checks,
   resume on a broken connection, and a "where are my models" button.
4. **Voice training guide.** A short in-app guide for recording 10 to 20 minutes of clean singing,
   with the built-in voice report that checks each recording before training.
5. **Test on a clean PC.** Install from scratch, then make one song end to end in English and Telugu
   before anything is sold.
6. **Release.** A licence key like the other tools, with a demo song made entirely in RPM Studio on the tools page.

## Requirements (planned)

Windows 10 or 11, NVIDIA GPU with 8 GB or more (12 GB recommended), 16 GB RAM, about 25 GB of free disk.
