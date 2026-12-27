# Speech translation

[Audio Lab](../README.md) · [Open the notebook](translator.ipynb) · [Original course template](https://huggingface.co/spaces/course-demos/speech-to-speech-translation)

**Listen in Spanish** is a Gradio app that turns a short voice recording into spoken Spanish. Record a sentence or upload an audio file between 0.4 and 30 seconds long. The app returns a WAV file in a synthetic Spanish voice.

## Why English appears in the middle

| Stage | Model | Output |
| --- | --- | --- |
| Recognize and translate speech | [Whisper Base](https://huggingface.co/openai/whisper-base) | English text |
| Translate the text | [Marian](https://huggingface.co/Helsinki-NLP/opus-mt-en-es) | Spanish text |
| Synthesize speech | [Spanish MMS](https://huggingface.co/facebook/mms-tts-spa) | Spanish audio |

Whisper's translation mode produces English. Marian then translates that text into Spanish. An error early in the process can survive both later stages, so a fluent recording can still convey the wrong meaning. Names and numbers are useful details to check when listening.

## Build and test

1. Open the notebook in Colab and run sections 1–2. The notebook generates `app.py`, `requirements.txt`, `packages.txt` and a Space-specific `README.md` under `/content/unit7_spanish_app/`.
2. Review the generated files. Leave `PUBLISH = False` to stop here. The app uses pretrained checkpoints and needs no training run from another folder.
3. To deploy a **public** Hugging Face Space, enable publishing in section 3 and follow the private token prompt. To test an existing Space instead, enter its `owner/space-name` in `MANUAL_ID` in section 4.
4. Once the Space is ready, section 5 sends the template's `example.wav` to `/predict` and checks the returned audio. Listen to the result to assess the translation.

## Run status and use

The saved notebook confirms that the app files were generated. Publishing was disabled, so the live endpoint was not tested. The runtime error visible at the end came from the separate course assessment service.

Use non-sensitive recordings for public demos. The Spanish MMS voice is intended here for noncommercial educational use. Review the linked model terms before redistributing the app.
