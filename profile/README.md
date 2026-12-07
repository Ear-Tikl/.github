# EarTikl

[![MusicGen model card](https://img.shields.io/badge/Hugging%20Face-MusicGen-ffcc4d?logo=huggingface&logoColor=black)](https://huggingface.co/facebook/musicgen-small)
[![Player licence](https://img.shields.io/github/license/Ear-Tikl/tiklr-next-custom-player?label=player%20license)](https://github.com/Ear-Tikl/tiklr-next-custom-player/blob/main/LICENSE)

EarTikl is our prototype for making music from text and playing it on the web. Give the MusicGen API a prompt like *slow jazz piano with brushed drums* and it sends back a link to a clip. There’s also a browser player where you can search the catalog, play a track, or add it to a playlist.

## Try it locally

**To make a clip**, start with the [MusicGen API](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server). The README has a five-second request you can try with your own Cloudinary account. Flask runs Meta’s pretrained MusicGen, writes a WAV, and uploads it so you can open the returned link in a browser.

**To browse the catalog**, run the [Spring API](https://github.com/Ear-Tikl/tklr-backend-spring) with a local MongoDB instance, then start the [Next.js player](https://github.com/Ear-Tikl/tiklr-next-custom-player). Add a sample track with an audio URL you can play and search for it by name. This path works without downloading model weights.

## How the pieces fit

```mermaid
flowchart LR
    Browser["Next.js player"] -->|Browse and search| Spring["Spring catalog API"]
    Spring <-->|Track and user records| MongoDB["MongoDB"]
    Browser -->|Play track URL| Media["Audio host"]
    Client["API caller"] -->|Text prompt| Flask["Flask and MusicGen"]
    Flask -->|Upload WAV| Cloudinary["Cloudinary"]
    Flask -->|Return clip URLs| Client
    Browser -.->|Generation request| Flask
```

The dotted line is the player’s generation request. The [player already sends prompts](https://github.com/Ear-Tikl/tiklr-next-custom-player/blob/main/services/server/musics/GetMusics.ts). To play the result in the app, it needs the right Flask URL and a way to turn the [returned links](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server/blob/main/app/routes.py) into track entries.

## Repositories

| Repository | Where to look |
| --- | --- |
| [MusicGen API](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server) | The Flask routes and two ways to run the same MusicGen model family, through Transformers or AudioCraft. |
| [Next.js player](https://github.com/Ear-Tikl/tiklr-next-custom-player) | The catalog search and browser audio controls, plus playlists, favorites, and recent tracks. |
| [Spring catalog API](https://github.com/Ear-Tikl/tklr-backend-spring) | The endpoints that read and write track, artist, and user records in MongoDB. |
| [SageMaker and ngrok notebooks](https://github.com/Ear-Tikl/Sagemaker-studio-AudioCraft) | Two experiments that run on their own. One opens a Flask server from Jupyter. The other submits a MusicGen job to SageMaker and picks up the WAVs from S3. |
| [WavCraft](https://github.com/Ear-Tikl/WavCraft) | Our copy of [Jinhua Liang and collaborators’ research project](https://github.com/JinhuaLiang/WavCraft). Its chat CLI uses an LLM to call audio tools for tasks such as adding a sound to a recording. |
