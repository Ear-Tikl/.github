# EarTikl

EarTikl is a generative-music prototype. Its player browses a MongoDB-backed catalog and plays stored media URLs. A separate Flask API turns text prompts into WAVs using Meta's pretrained MusicGen and uploads them to Cloudinary. The public repositories show the player and catalog integration and a separate generation path. The player and generator still disagree on the route and response format, so generated tracks do not flow into the player or catalog through the checked-in code.

## Where to start

Start with the [Flask MusicGen API](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server) for the prompt-to-audio path. For catalog browsing and playback, read the [player setup](https://github.com/Ear-Tikl/tiklr-next-custom-player) alongside the [Spring API setup](https://github.com/Ear-Tikl/tklr-backend-spring). Catalog browsing can be explored without a GPU.

| Repository | Role |
| --- | --- |
| [tiklr-next-custom-player](https://github.com/Ear-Tikl/tiklr-next-custom-player) | Next.js catalog browser and audio player with an unfinished generation request. |
| [tklr-backend-spring](https://github.com/Ear-Tikl/tklr-backend-spring) | Spring Boot API for tracks, artists, and user records in MongoDB. |
| [tiklr-musicgen-flask-server](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server) | Text-to-music API with Transformers and AudioCraft implementations of MusicGen. |
| [Sagemaker-studio-AudioCraft](https://github.com/Ear-Tikl/Sagemaker-studio-AudioCraft) | Standalone notebooks for a Flask/ngrok demo and asynchronous MusicGen inference on SageMaker. |
| [WavCraft](https://github.com/Ear-Tikl/WavCraft) | Downstream copy of the [WavCraft research project](https://github.com/JinhuaLiang/WavCraft) for LLM-directed audio generation and editing. |

## Data flow in the public code

```mermaid
flowchart LR
    Player["Next.js player"] -->|Catalog requests| Catalog["Spring Boot API"]
    Catalog -->|Track, artist and user records| Mongo["MongoDB"]
    Player -->|Plays track src URL| Media["Media host"]
    Caller["Direct HTTP caller"] -->|Prompt list| Flask["Flask API with MusicGen"]
    Flask -->|Uploads WAV files| Cloudinary["Cloudinary"]
    Flask -->|Returns audio URLs| Caller
    Player -.->|Attempted generation, contract mismatch| Flask
```

The relevant contracts are in the player's [GetMusics.ts](https://github.com/Ear-Tikl/tiklr-next-custom-player/blob/main/services/server/musics/GetMusics.ts), Spring's [MusicController.java](https://github.com/Ear-Tikl/tklr-backend-spring/blob/main/src/main/java/ai/eartikle/backend/controller/MusicController.java), and Flask's [routes.py](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server/blob/main/app/routes.py).

The public repositories document inference with existing weights. They do not establish original model training, systematic audio-quality evaluation, or a working hosted prompt-to-playback demo.
