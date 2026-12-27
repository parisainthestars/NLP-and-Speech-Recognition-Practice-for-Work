# Audio Lab

Four notebooks from my work on the [Hugging Face Audio Course](https://huggingface.co/learn/audio-course/en/). The first classifies music by genre. The next two explore opposite directions of speech processing, turning speech into text and text into speech. The last builds a small app that takes a voice recording and speaks the translation in Spanish.

## Projects

| Unit | Project | Input → output | Notebook |
| --- | --- | --- | --- |
| 4 | [Music genre classification](genre/) | GTZAN recording → one of ten genres | [GTZAN](genre/gtzan.ipynb) |
| 5 | [Speech recognition](transcription/) | Spoken banking request → English transcript | [Whisper](transcription/whisper.ipynb) |
| 6 | [Speech synthesis](synthesis/) | English sentence → waveform | [SpeechT5](synthesis/speecht5.ipynb) |
| 7 | [Speech translation](translation/) | Short voice clip → spoken Spanish | [Translator](translation/translator.ipynb) |

## What the runs show

- **Genre classification** uses three windows per recording. The notebook includes the scoring code, but the saved run ends before a test accuracy is reported.
- **Whisper Tiny** reached **31.11% normalized word error rate** on 113 US English recordings. The same recordings were used to select the checkpoint.
- **SpeechT5** reached a **validation loss of 0.3919** after two epochs. The notebook includes audio from the original and fine-tuned models reading the same sentence.
- **Speech translation** generated a Gradio app and its deployment files. The saved run stops before a live prediction. This app uses its own pretrained models, so it can run independently of the two training notebooks.

## Running a notebook

1. Choose a notebook above. In [Google Colab](https://colab.research.google.com/), choose **File → Open notebook → Upload** and select the downloaded notebook.
2. Start a fresh runtime for each project. Choose a GPU such as a T4 for Units 4–6. Unit 7 prepares an app for a CPU Space.
3. Read the project instructions before running the setup cells. Unit 4 needs a local audio archive. Units 5 and 6 download their data. Unit 7 downloads the models when the app starts.
4. Run the cells in sequence and copy any outputs you want to keep out of Colab's temporary storage.

> **Before running all cells**  
> For local experiments, set `PUBLISH = False` in the Whisper and SpeechT5 notebooks. The saved copies have publishing enabled and ask for confirmation before uploading. Keep access tokens out of notebook source and saved outputs.

The repository contains the notebooks and their saved outputs. Datasets, model weights and generated app files are obtained or created when you run the relevant notebook.
