## Installation
Kevin can be installed using pip. It is not currently available on PyPi and has to be installed through Git:

```sh
pip install "kevin[default] @ git+https://github.com/izxxr/kevin.git"
```

We are including `default` dependencies that installs the libraries required for using
the built-in providers including:

- `faster-whisper` and `SpeechRecognition` for speech recognition
- `piper-tts` for text to speech
- `huggingface_hub` for LLM response generation
- `pvporcupine` for wake word detection.

## Quickstart

### Hugging Face API Key
Kevin provides built-in support for [Hugging Face Inference Client](https://huggingface.co/docs/huggingface_hub/en/package_reference/inference_client) which allows accessing models and generating responses from LLMs.

In order to use the inference client, API key is required. Create an account on
[Hugging Face](https://huggingface.co) and navigate to https://huggingface.co/settings/tokens/new?tokenType=fineGrained

Tick **"Make calls to Inference Providers"** checkbox and create the token. Copy the access token and store
it somewhere safe.

### Usage
Below is the example quickstart code with basic functionality of Google lookup.

```python
import kevin
import webbrowser  # for looking up on Google

inference = kevin.inference.HuggingFaceInferenceBackend(
  "Qwen/Qwen3-4B-Instruct-2507",  # recommended model for most use cases
  token="<hugging-face-access-token>"  # put generated hugging face access token here
)

assistant = kevin.Kevin(inference=inference)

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

Run the code and try prompt such as "what are volcanoes?" or "look up benefits of apples."

### Inference Backend and LLMs
`HuggingFaceInferenceBackend` interacts with the hugging face inference API for generating LLM responses.

You may use any LLM of your choice, but **it must support [tools and function calling](https://huggingface.co/docs/hugs/main/en/guides/function-calling)**. [`Qwen/Qwen3-4B-Instruct-2507`](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) is extremely reliable for most tasks and [`SmolLM3-3B`](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) is good for smaller tasks or testing purposes.

### Speech Recognition and Speaking Assistants
The example shown above is a text mode based assistant. For integrating speech recognition for prompts and
text to speech for assistant's responses, see `stt`, `hotword_detector`, and `tts` parameters details in
`kevin.Kevin()` docstring.
