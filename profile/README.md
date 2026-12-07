# EarTikl

[![MusicGen model card](https://img.shields.io/badge/Hugging%20Face-MusicGen-ffcc4d?logo=huggingface&logoColor=black)](https://huggingface.co/facebook/musicgen-small)
[![Player licence](https://img.shields.io/github/license/Ear-Tikl/tiklr-next-custom-player?label=player%20license)](https://github.com/Ear-Tikl/tiklr-next-custom-player/blob/main/LICENSE)

EarTikl is our prototype for making music from text. Send *slow jazz piano with brushed drums* to the [MusicGen API](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server) to get a link to a clip. The web player uses its own catalog for now.

## Start here

| If you want to… | Go to… |
| --- | --- |
| Make a clip from a prompt | [MusicGen API](https://github.com/Ear-Tikl/tiklr-musicgen-flask-server) |
| Browse and play catalog tracks | [Next.js player](https://github.com/Ear-Tikl/tiklr-next-custom-player) and its [Spring catalog API](https://github.com/Ear-Tikl/tklr-backend-spring) |
| See how we tried running MusicGen in the cloud | [SageMaker and ngrok notebooks](https://github.com/Ear-Tikl/Sagemaker-studio-AudioCraft) |
| Explore audio editing with an LLM | [Our copy of WavCraft](https://github.com/Ear-Tikl/WavCraft), based on [Jinhua Liang and collaborators’ research](https://github.com/JinhuaLiang/WavCraft) |

## How the pieces fit

```mermaid
flowchart LR
    Player["Web player"] --> Catalog["Spring catalog API"]
    Catalog --> MongoDB["MongoDB"]
    Player -->|Plays track URL| Host["Audio host"]
    Prompt["Text prompt"] --> MusicGen["Flask and MusicGen"]
    MusicGen -->|Uploads WAV| Cloudinary
    Player -.->|Work in progress| MusicGen
```
