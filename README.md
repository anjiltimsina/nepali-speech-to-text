# Nepali Speech-to-Text Experiments with Whisper

Experiments toward a voice assistant that understands spoken Nepali, including speech that mixes Nepali and English. I compared ways of running OpenAI's Whisper models in Google Colab and drafted a voice medical assistant around the idea.

**These notebooks use pretrained models. I did not train or fine-tune a speech model here.** Accuracy has not been measured yet.

## Notebooks

| Notebook | Model | What it does | Status |
|---|---|---|---|
| `01_whisper_medium_nepali.ipynb` | `openai/whisper-medium` | Upload audio and transcribe it | Model and upload tool load |
| `02_whisper_base_nepali.ipynb` | `openai/whisper-base` (74M parameters) | Same tool with a smaller, lighter model | Model and upload tool load |
| `03_whisper_small_nepali_finetuned.ipynb` | [`Dragneel/whisper-small-nepali`](https://huggingface.co/Dragneel/whisper-small-nepali), fine-tuned by someone else | Tries a Nepali model, then a faster version with `faster-whisper` | Unfinished, see below |
| `04_voice_medical_assistant.ipynb` | Google speech recognition, Gemini, Google text-to-speech | Speak, get an answer, hear it read back in Nepali or English | Code drafted, not run successfully |

## How the transcription tool works

```
Upload any audio file
→ ffmpeg converts it to 16 kHz mono
→ check the length and volume, and warn if it is too quiet
→ play it back in the notebook
→ Whisper transcribes it twice:
     1. told that the language is Nepali
     2. left to detect the language itself
→ compare the two results and check for Nepali script
```

I run it twice because people often mix Nepali and English in one sentence, such as "I have fever and खोकी लागेको छ". Forcing Nepali may handle the English part badly, so both versions are shown.

## Problems I ran into

- **The fine-tuned model needed extra settings.** I wrote a step that replaces its generation settings with those from `openai/whisper-small`, so that Nepali could be forced. I stopped that run before the model finished loading, so the step is untested.
- **`faster-whisper` could not open the model.** It failed with `Unable to open file 'model.bin'`. `faster-whisper` needs models in CTranslate2 format, and this one is published in the Hugging Face Transformers format. Converting it first should fix this.
- **The voice assistant needs a microphone.** Colab runs on a remote machine, so the recording code has to run on a local computer or record through the browser.

## Limitations and next steps

- No transcripts are saved in these notebooks, and no word error rate (WER) was measured. The WER figures printed in notebook 02 are rough expectations, not results.
- Next:
  1. Record a small test set of Nepali and mixed speech with correct transcripts.
  2. Measure WER and speed for each model on the same clips.
  3. Convert the fine-tuned model to CTranslate2 and test it with `faster-whisper`.
  4. Fine-tune Whisper on Nepali speech, such as the OpenSLR Nepali data.
  5. Connect the best model to the voice assistant and add clear medical safety messages.

## Run it

1. Open a notebook in Google Colab. A GPU is recommended for 01 and required for the last part of 03.
2. In 01 and 02, run the first cell, restart the runtime, then run the second cell.
3. Click the upload button and choose an audio file.
4. Notebooks 03 and 04 need your own Hugging Face token and Gemini API key. The original keys were removed. Notebook 04 also needs Google Cloud credentials for text-to-speech.

> The voice assistant is an experiment. It is not medical advice.

**Built with:** Python, Whisper, Hugging Face Transformers, faster-whisper, PyTorch, FFmpeg, Gemini API, ipywidgets
