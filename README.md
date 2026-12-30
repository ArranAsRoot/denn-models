# Denn language models

Speech models that Denn downloads when you turn on narration for a language.

These are [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) models by [Kyutai](https://kyutai.org), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes made: converted from safetensors to GGUF (bf16) for [audio.cpp](https://github.com/0xShug0/audio.cpp). The models were not retrained. Kyutai is not affiliated with Denn and does not endorse it.

| File | Language | Original model |
|---|---|---|
| pocket-tts-english-bf16.gguf | English | english_2026-10_wer_rl |
| pocket-tts-dutch-bf16.gguf | Dutch | dutch |
| pocket-tts-spanish-bf16.gguf | Spanish | spanish |

## Use

Kyutai's rules for Pocket TTS also apply to these files; read them on the [original model page](https://huggingface.co/kyutai/pocket-tts). In short: do not imitate a person's voice without their explicit and lawful consent, do not present generated speech as a genuine recording of a person or event, and do not use the models for deception, harassment or other unlawful or harmful purposes.
