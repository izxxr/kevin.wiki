Kevin provides hotword detection through the Porcupine wake word detection engine. Porcupine is an offline wake word detection engine that provides efficient and quick recognition of pre-defined wake words such as "Hey siri", "Hey google", etc. and also supports easily defining custom wake words.

To start, login to https://console.picovoice.ai/ and copy the access token.

Install the `pvporcupine` library:

```
pip install pvporcupine
```

You can now enable hotword detection through `PorcupineWaker` by providing your access key and the wake word to use. In this case, we are using "Hey siri" wake word:

```python
waker = kevin.waker.PorcupineWaker(
    access_key="porcupine-access-key",  # put access key from porcupine console here
    keywords=["hey siri"],  # uses the pre-defined hey siri wake word
)
assistant = kevin.Kevin(..., waker=waker)
```

See Porcupine documentation to see how to train a model for custom wake words.