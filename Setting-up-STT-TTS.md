Kevin provides built-in support for basic speech-to-text and text-to-speech providers for building assistants with voice based commands and responses. This page covers how to implement STT (speech-to-text), hotword detection, and TTS (text-to-speech) into the assistant.

## Text-to-speech
For text-to-speech, Kevin provides support for text-to-speech through [Piper](https://github.com/OHF-Voice/piper1-gpl). Install the `piper-tts`
library:

```
pip install piper-tts
```

We need to download the voice that our assistant will use. You can test different voices from [here](https://rhasspy.github.io/piper-samples) and
download the desired one from [here](https://huggingface.co/rhasspy/piper-voices/tree/main) or using the following command (in this case, downloading the `en_US-danny-low` voice):

```
python -m piper.download_voices en_US-danny-low
```

You can now use `PiperTTS` provider and pass it through `tts` to the assistant while providing the path to downloaded voice:

```python
tts = kevin.tts.PiperTTS("/path/to/downloaded/voice")
assistant = kevin.Kevin(inference=..., tts=tts)
```

The assistant's responses will now be processed through text-to-speech provider.

## Setting up STT

### Hotword Detection through Porcupine
Hotword, wake word, or trigger words are words that are used to wake the assistant to make it listen to command such as "Hey Siri", "Hey Google", etc.

Kevin provides hotword detection through the Porcupine wake word detection engine. Porcupine is an offline wake word detection engine that provides efficient and quick recognition of pre-defined wake words such as "Hey siri", "Hey google", etc. and also supports easily defining custom wake words.

To start, login to https://console.picovoice.ai/ and copy the access token.

Install the `pvporcupine` library:

```
pip install pvporcupine
```

You can now enable hotword detection through `PorcupineHotwordDetector` by providing your access key and the wake word to use. In this case, we are using "Hey siri" wake word:

```python
hotword_detector = kevin.hotwords.PorcupineHotwordDetector(
    access_key="porcupine-access-key",  # put access key from porcupine console here
    keywords=["hey siri"],  # uses the pre-defined hey siri wake word
)
assistant = kevin.Kevin(..., hotword_detector=hotword_detector)
```

See Porcupine documentation to see how to train a model for custom wake words.

### STT Provider
For speech recognition for assistant commands, Kevin provides `faster-whisper` support. To start, install the faster-whisper library:

```
pip install faster-whisper
```

You can now use the `FasterWhisperSTT` provider providing the model name i.e. `tiny.en` in this case:

```python
stt = kevin.stt.FasterWhisperSTT("tiny.en", whisper_model_options={"compute_type": "int8"})
assistant = kevin.Kevin(stt=stt)
```

It may take a few seconds for your assistant to start the first time you enable STT as the speech recognition model is automatically downloaded and cached.

In this example, we are using the `tiny.en` model which is great for testing as it offers low latency and fair accuracy. You may use other better FasterWhisper models as per your use case. Simply change the model name and it will automatically be downloaded. We specify `"compute_type": "int8"` for quantization which lowers the model's resource usage on low end systems.


***

Once the hotword detector and STT provider are set, the assistant will be able to recognize commands through voice.