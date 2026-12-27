# Speech recognition

[Audio Lab](../README.md) · [Open the notebook](whisper.ipynb) · [Saved model on Hugging Face](https://huggingface.co/prisaaa/whisper-tiny-finetuned-minds14-en-us-7e6c34b6)

How well can a small speech recognizer transcribe banking requests? This notebook fine-tunes [Whisper Tiny](https://huggingface.co/openai/whisper-tiny) on the US English subset of [MInDS-14](https://huggingface.co/datasets/PolyAI/minds14). The target is the caller's wording, even when two callers express the same intent.

## Recorded results

| Scoring method | Word error rate |
| --- | ---: |
| Normalized with Whisper's BasicTextNormalizer | **31.11%** |
| Original spelling, case and punctuation | 34.11% |

Both scores come from the same checkpoint and recordings. Keeping the original text raises the measured error rate by **3.00 percentage points**. The reference and prediction table in the notebook helps distinguish formatting differences from missing or substituted words.

## Training and evaluation

The notebook keeps the dataset in its original order. It uses the first 450 clips for training and the remaining 113 for checkpoint selection and evaluation. The scores therefore describe this validation split. An independent test set would be needed to estimate performance on new speakers or other domains.

Audio is converted to mono, resampled to 16 kHz and padded or truncated to 30 seconds. Training runs for six epochs with a peak learning rate of `1e-5` and an effective batch size of 16. The saved run restored `checkpoint-145` using normalized word error rate.

## Reproduce the run

1. Start a fresh Colab GPU runtime. Set `PUBLISH = False` in the publishing cell to keep the run local.
2. Run the setup and data cells. Confirm that the downloaded US English split contains 563 examples.
3. Run training, then generate transcripts again with the restored checkpoint. Inspect both WER values and the example predictions.
4. Keep the model, processor, model card and `eval_results.json` from the run directory under `/content/whisper-minds14-<run_id>/`.

The JSON file stores WER as a fraction. Multiply by 100 to compare it with the percentages above.
