# Nepali Speech-to-Text Experiments with Whisper

Experiments toward a voice assistant that understands spoken Nepali, including speech that mixes Nepali and English. I compared ways of running OpenAI's Whisper models in Google Colab and drafted a voice medical assistant around the idea.

**Main finding:** Whisper Large gave clean, readable Nepali but was far too slow for real-time use on my setup. The smaller models were faster, but their Nepali was not reliable enough.

All models here are pretrained. I tested and compared them; I did not train or fine-tune a speech model.

## Notebooks

| Notebook | Model | What it does |
|---|---|---|
| `01_whisper_medium_nepali.ipynb` | `openai/whisper-medium` | Upload audio and transcribe it |
| `02_whisper_base_nepali.ipynb` | `openai/whisper-base` (74M parameters) | Same tool with a smaller, lighter model |
| `03_whisper_small_nepali_finetuned.ipynb` | [`Dragneel/whisper-small-nepali`](https://huggingface.co/Dragneel/whisper-small-nepali), fine-tuned by someone else | Tries a Nepali model, then a faster version with `faster-whisper` |
| `04_voice_medical_assistant.ipynb` | Google speech recognition, Gemini, Google text-to-speech | Speak, get an answer, hear it read back in Nepali or English |

## What I found

I tested the models on Nepali, English and mixed speech, using a Google Colab T4 GPU.

| Model | Nepali output | Speed | Verdict |
|---|---|---|---|
| **Whisper Large** (v1, v2, v3) | Clean and easy to read, even with mixed Nepali and English | Extremely slow | Best quality |
| **Whisper Medium** | Understandable Nepali, but many errors; needs cleanup | A little faster than Large | Usable only with cleanup |
| **`Dragneel/whisper-small-nepali`** | A little better than Whisper Small, but far behind Medium | Not recorded | Not good enough |
| **Whisper Small** | Did not recognize Nepali; wrote Arabic-looking text instead | Fast, but still not fast enough | Not usable for Nepali |

### Short clip (about 30 seconds of Nepali)

Whisper Large took around 5 minutes to process it. The text was readable with almost no cleanup.

### Long clip (about 5 minutes)

| Model | Approximate WER | What happened |
|---|---|---|
| **Whisper Large** | **about 5%** | Very good transcript, but took more than 15 minutes |
| Whisper Medium | about 50% | Found the Nepali text, with many mistakes |
| `Dragneel/whisper-small-nepali` | Not estimated | Recognized the language as Nepali, but the text was random and mixed with other languages |

WER (word error rate) is the share of words that are wrong, so lower is better. These are approximate figures from my own tests, not a formal benchmark.

### Cleaning up the text with a language model

Medium's output had to be corrected by a second model. Strong models such as GPT-5 and Gemini 3 Flash could recover proper Nepali from it. Small language models could not.

### Conclusion

- **Quality and speed pull in opposite directions.** Only Large was accurate enough for Nepali, and it was the slowest.
- **Real-time transcription was not possible with these resources.** Processing took several times longer than the audio itself.
- **A practical pipeline needs two steps:** a large speech model, then a strong language model to clean up the text. Some word errors still remain.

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

## Limitations and next steps

- The saved notebooks cover Medium, Base and the fine-tuned Small model. My runs with Whisper Large and the original Whisper Small, and the transcripts, are not saved here.
- The figures printed by notebook 02 about WER after fine-tuning are rough expectations, not results.
- Next:
  1. Build a small test set of Nepali and mixed speech with correct transcripts, and save every output.
  2. Measure exact WER and speed for each model on the same clips.
  3. Convert the fine-tuned model to CTranslate2 and test it with `faster-whisper`.
  4. Try Whisper Large with `faster-whisper` to cut the processing time.
  5. Fine-tune Whisper on Nepali speech, such as the OpenSLR Nepali data.
  6. Connect the best model to the voice assistant and add clear medical safety messages.

## Run it

1. Open a notebook in Google Colab. A GPU is recommended for 01 and required for the last part of 03.
2. In 01 and 02, run the first cell, restart the runtime, then run the second cell.
3. Click the upload button and choose an audio file.
4. Notebooks 03 and 04 need your own Hugging Face token and Gemini API key. The original keys were removed. Notebook 04 also needs Google Cloud credentials for text-to-speech.

> The voice assistant is an experiment. It is not medical advice.

**Built with:** Python, Whisper, Hugging Face Transformers, faster-whisper, PyTorch, FFmpeg, Gemini API, ipywidgets
