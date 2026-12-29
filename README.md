# Speech models for Hyper-0x ADE

Backup copies of the speech models you can choose for voice typing in [Hyper-0x ADE](https://app.hyper0x.org). The app downloads a model from Hugging Face first and uses these copies if that fails.

Each file is an unchanged copy. It is taken from one fixed revision and stored only if its size and SHA-256 match. The app checks both again before it uses a model.

| Model | Languages | Size | Made by | License |
|---|---|---|---|---|
| [Moonshine Tiny](https://huggingface.co/moonshine-ai/moonshine-streaming-tiny) | English | 50 MB | Moonshine AI | [MIT](licences/moonshine-LICENSE.txt) |
| [Moonshine Small](https://huggingface.co/moonshine-ai/moonshine-streaming-small) | English | 199 MB | Moonshine AI | [MIT](licences/moonshine-LICENSE.txt) |
| [Moonshine Medium](https://huggingface.co/moonshine-ai/moonshine-streaming-medium) | English | 296 MB | Moonshine AI | [MIT](licences/moonshine-LICENSE.txt) |
| [Whisper Base](https://huggingface.co/openai/whisper-base) | 99 languages | 85 MB | OpenAI | [Apache 2.0](licences/apache-2.0.txt) |
| [Cohere Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | 14 languages | 528 MB | Cohere and Cohere Labs | [Apache 2.0](licences/apache-2.0.txt) |
| [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | 25 languages | 740 MB | NVIDIA | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) European | English, Spanish, Italian, Portuguese | 32 MB | Telegram Messenger | [Apache 2.0](licences/apache-2.0.txt) |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) Hindi | Hindi, Marathi, Urdu | 32 MB | Telegram Messenger | [Apache 2.0](licences/apache-2.0.txt) |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) South Indian | Tamil, Telugu, Kannada, Malayalam | 39 MB | Telegram Messenger | [Apache 2.0](licences/apache-2.0.txt) |

The TinyASR files are the original ones; their makers trained them mainly on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, CC BY 3.0). The other models were converted to the GGUF format and reduced to 8-bit (Q8_0) by [handy-computer](https://huggingface.co/handy-computer), who make [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp), the engine that runs those. The models belong to their makers, who do not endorse this project.

[models.tsv](models.tsv) lists the exact revision, size and SHA-256 of every file. Each release also has a `SHA256SUMS` file:

```
sha256sum --check SHA256SUMS
```
