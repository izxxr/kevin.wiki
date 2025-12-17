# KEVIN
> Acronym for **K**nowledgeable **E**ngine for **V**irtual and **I**ntelligent **N**avigation

> Under active development! There may be bugs. Please [open an issue](https://github.com/izxxr/kevin/issues) if
> you encounter one.

`kevin` is a Python library for building simple virtual assistants.

**Features:**

- Built-in support for [FasterWhisper](https://github.com/SYSTRAN/faster-whisper) (STT), [Porcupine](https://github.com/Picovoice/porcupine) (hotword detection),
  [Piper](https://github.com/OHF-Voice/piper1-gpl) (TTS), [HF `InferenceClient`](https://huggingface.co/docs/huggingface_hub/en/package_reference/inference_client) (LLM inference)
- Flexible interface to use other providers for STT, TTS, hotword detection, and LLM inference
- Pydantic based declarative tools definition interface (native support for [function calling](https://huggingface.co/docs/hugs/main/en/guides/function-calling))
- Sensible pre-defined defaults and system prompts yet fully customizable
- Plugins support for modularized tools definitions
- Type annotated and well documented API