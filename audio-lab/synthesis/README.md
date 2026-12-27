# Speech synthesis

[Audio Lab](../README.md) · [Open the notebook](speecht5.ipynb) · [Saved model on Hugging Face](https://huggingface.co/prisaaa/speecht5-ljspeech-en-e7791666)

The notebook compares [SpeechT5](https://huggingface.co/microsoft/speecht5_tts) before and after fine-tuning on [LJSpeech](https://huggingface.co/datasets/keithito/lj_speech). Both models read the same sentence.

> The morning sun shines through the open window.

In the saved run, the original recording lasts **1.79 seconds** and the fine-tuned one **2.56 seconds**. Open section 6 to compare the pacing, the clarity of word endings and whether both versions include every word. Duration alone cannot tell us which sounds more natural.

## From text to audio

SpeechT5 predicts a spectrogram from the input text. A separate [HiFi-GAN vocoder](https://huggingface.co/microsoft/speecht5_hifigan) converts the spectrogram into a 16 kHz waveform. The notebook uses a fixed, all-zero speaker vector during training and synthesis. This is a single-speaker experiment.

The run used the first four of eight Parquet shards. Of 6,552 recordings, 17 were excluded during preprocessing. The training split contains 6,208 clips (11.35 hours) and validation contains 327 clips (0.60 hours).

| Epoch | Training loss | Validation loss |
| ---: | ---: | ---: |
| 1 | 0.4446 | 0.3957 |
| 2 | 0.4130 | **0.3919** |

The second epoch had the lowest validation loss. The comparison cell reloads that checkpoint from disk.

## Run in Colab

1. Select a fresh GPU runtime. For a local run set `PUBLISH = False`. Set `DOWNLOAD_BACKUP = False` if you want to skip the automatic backup download.
2. Keep `N_FILES = 4` to match the saved experiment. A smaller value is useful for checking the workflow on a shorter run.
3. Run the baseline audio cell before training. Keep `SENTENCE` unchanged for the comparison.
4. After training, review `training_history.json` in `/content/speecht5-ljspeech-<run_id>/` and listen to `/content/speech-demo-<run_id>.wav`.

The Hub upload is optional. Save a copy of any local checkpoints you want to keep before ending the session.
