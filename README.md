# ML Backend for an AI Video Localization Platform

> A Python service that translates text, documents, subtitles and media, and produces dubbed audio and video by orchestrating multiple AI providers.

**Period:** Jul 2023 – Nov 2026 · **Role:** Backend / ML Engineer · **Team:** Product engineering team

## Overview

Localizing video and documents for new markets involves many steps: transcription, translation, voice synthesis and media assembly. Each step depends on different third-party AI services and different file formats. This system is the machine-learning backend of a video-localization platform. It takes content in one language and produces it in another while preserving structure and timing.

The service accepts requests over HTTP and also consumes jobs from a message queue. For text and documents it chooses a translation provider and applies user glossaries. For media it transcribes speech, translates it, synthesizes speech in the target language and re-muxes the new audio into the original media.

## My contribution

- Built a common interface over several translation and voice providers, with provider selection per request
- Implemented queue-driven processing for long-running dubbing jobs and batched translation calls to cut provider round trips
- Built the FFmpeg-based timing and audio-fitting logic, with pytest suites and GitHub Actions CI/CD

## Architecture

The system is an asynchronous Python web service with a background queue worker in the same process. Both entry points call a shared layer of translation managers for media, documents and text. These managers coordinate machine-translation providers, text-to-speech providers and local media processing. Object storage holds media and results, a relational database holds transcripts and glossaries, and an error-tracking and chat integration handles alerts.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_client["Platform backend / API clients"]
    end
    subgraph sg2["Backend"]
        n_api["HTTP API service"]
        n_consumer["Queue consumer"]
        n_mgr["Translation managers (media, document, text)"]
        n_ffmpeg["Media processing (FFmpeg)"]
    end
    subgraph sg3["Data"]
        n_sqs[/"Cloud job queue"/]
        n_s3[("Object storage")]
        n_db[("Relational database")]
    end
    subgraph sg5["External services"]
        n_mt{{"Machine translation / LLM providers"}}
        n_tts{{"Text-to-speech providers"}}
        n_mon{{"Error tracking and chat alerts"}}
    end
    n_client -->|HTTP requests| n_api
    n_client -->|enqueue jobs| n_sqs
    n_sqs -->|poll messages| n_consumer
    n_consumer -->|run jobs| n_mgr
    n_api -->|invoke| n_mgr
    n_mgr -->|translate| n_mt
    n_mgr -->|synthesize speech| n_tts
    n_mgr -->|adjust and mix audio/video| n_ffmpeg
    n_mgr -->|read/write media| n_s3
    n_mgr -->|transcripts, glossaries| n_db
    n_api -->|errors and alerts| n_mon
```

### How it works

1. The platform's backend either calls the HTTP API directly or enqueues a job on a cloud queue.
2. In production-like environments, a consumer started with the application polls the queue and dispatches each job to the matching manager.
3. The manager reads inputs from object storage. For media, it transcribes the audio and translates the transcript with the selected provider and the user's glossary.
4. It synthesizes target-language speech with a text-to-speech provider and maps speakers to voices.
5. Media tooling adjusts audio speed and pitch so the new speech fits the original timing. It then concatenates segments and mixes the result into the video.
6. Outputs are written back to storage. Errors are reported to monitoring and chat.

## Key capabilities

**Text and documents**
- Text translation through several machine-translation and LLM providers, with batching and context-aware LLM translation.
- Translation of office documents, PDFs, XLIFF and subtitle files while preserving their structure.
- Source-language identification.
- Glossary-aware translation.
- LLM-based paraphrasing of text and transcripts.

**Media localization**
- End-to-end dubbing pipeline: transcription, translation, speech synthesis and re-assembly.
- Multi-provider text-to-speech with speaker and voice mapping.
- Audio speed adjustment, pitch shifting and segment concatenation to match the original timing.
- Regeneration of individual transcript segments or whole media, plus segment splitting for reprocessing.
- Handling of stream stop events and streamed content.

**Platform**
- Asynchronous object-storage layer with upload, download, folder sync and batch operations.
- Queue-based background job consumption.

## Engineering highlights

- **Provider orchestration:** a common interface over several translation and voice vendors, with provider selection per request.
- **Asynchronous I/O:** an async web framework and async cloud SDK for storage and queue access.
- **Queue-driven processing:** long-running jobs are decoupled from request handling through a message queue and an in-process consumer.
- **Batching:** a wrapper batches text translation calls to reduce provider round trips.
- **Media processing:** timing and audio-fitting logic built on FFmpeg.
- **Testing and quality:** pytest suites for services such as glossaries, regeneration and segment splitting, with a linter and pre-commit hooks.
- **CI/CD:** GitHub Actions workflows run tests and deploy containerized builds.
- **Observability:** error tracking and chat alerts.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web framework | FastAPI, Uvicorn |
| Messaging | AWS SQS |
| Storage | AWS S3, aioboto3 |
| Translation and LLM | OpenAI GPT, DeepL, Google Translate |
| Text-to-speech | ElevenLabs, PlayHT |
| Media | FFmpeg |
| Infrastructure | Docker, AWS Elastic Beanstalk |
| CI/CD | GitHub Actions |
| Observability | Sentry, Slack |
| Testing and tooling | pytest, Ruff, pre-commit |

## About this repository

The source code for this system is proprietary and is not included; this repository contains only this case study.
