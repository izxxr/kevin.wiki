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

## Speech-to-text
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

## Wake Up Mechanism
Wake up mechanism is required for assistants that intend to use speech mode i.e. use speech for commands.

Wake mechanism could be a wake word such as "Hey Siri", "Hey Google", etc. or simply a hotkey. Kevin provides
support for both.

In this example, we are going to use `kevin.waker.HotkeyWaker` waker with the hotkey `CTRL + /` that wakes the
assistant:

```python
assistant = kevin.Kevin(
    waker=kevin.waker.HotkeyWaker("ctrl+/"), ...
)
```

For wake word based wake mechanism, see [Wakeword Detection using Porcupine](https://github.com/izxxr/kevin/wiki/Wakeword-Detection-using-Porcupine) page.

***

Once the waker and STT provider are set, the assistant will be able to recognize commands through voice. As an example, here is the same example as shown in getting started page with STT and TTS providers set:

```python
import kevin
import webbrowser  # for looking up on Google

inference = kevin.inference.HuggingFaceInferenceBackend(
  "Qwen/Qwen3-4B-Instruct-2507",  # recommended model for most use cases
  token="<hugging-face-access-token>"  # put generated hugging face access token here
)

stt = kevin.stt.FasterWhisperSTT("tiny.en", whisper_model_options={"compute_type": "int8"})
tts = kevin.tts.PiperTTS("en_US-danny-low.onnx")  # ! put path to downloaded voice
waker = kevin.waker.Waker("ctrl+/")


assistant = kevin.Kevin(inference=inference, stt=stt, tts=tts, waker=waker)

# Tool is an action that assistant can perform. The class docstring is the description of
# tool that assistant uses to understand when to call the tool. 'topic' is a string parameter
# for this tool that will be extracted from user prompt by assistant.
# For example, if I say "What are volcanoes?" This tool will be called with topic="volcanoes"
@assistant.tool
class LookupGoogle(kevin.tools.Function):
    """Lookup a term, person, place, or any applicable concept on Google."""

    topic: str

    def callback(self, ast):
        webbrowser.open(f"https://google.com/search?q={self.topic}")

assistant.start()
```
