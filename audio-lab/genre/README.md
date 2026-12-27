# Music genre classification

[Audio Lab](../README.md) · [Open the notebook](gtzan.ipynb) · [Unit 4 exercise](https://huggingface.co/learn/audio-course/en/chapter4/hands_on)

A song can sound different in the intro, verse and outro. This experiment gives an [Audio Spectrogram Transformer](https://huggingface.co/MIT/ast-finetuned-audioset-10-10-0.4593) three chances to hear each track before assigning one genre.

## How a track gets one label

1. Index the GTZAN archive by genre and recording number. The index skips `jazz.00054`, leaving 999 recordings.
2. Split the recordings before making clips. The training set has 809 tracks, validation has 90 (nine per genre), and the test set has 100. Windows from any one recording stay together.
3. Extract ten-second windows from the beginning, middle and end. Convert each window into spectrogram features for AST.
4. Fine-tune the classifier and the last four transformer blocks. During evaluation, average the three sets of raw class scores, then take the highest-scoring genre.

The distinction matters when interpreting accuracy. The test loader contains **300 windows**, but the denominator for accuracy is **100 tracks**.

## Run in Colab

- Select a GPU runtime and upload your own copy of `genres.tar.gz` when prompted. The default path is `/content/genres.tar.gz`.
- To read the archive from Google Drive instead, set `USE_DRIVE = True` and place the file in `MyDrive`. The early upload and archive inspection cells assume the local path.
- Check the package imports first. The optional installation cell is commented out. If a version mismatch occurs, run the pinned installation before importing Transformers in a fresh session.
- Verify the split counts before training. The notebook is configured for 15 epochs with a batch size of four and four gradient accumulation steps.

## Evaluation

Use validation accuracy to select the checkpoint. Run the held-out evaluation after fixing the training settings. The notebook prepares a model card with the measured accuracy and leaves Hub publishing off by default.

The saved output confirms the GPU and imports. It contains no final test score.
