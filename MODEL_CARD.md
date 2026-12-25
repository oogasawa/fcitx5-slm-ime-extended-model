# Model card: extended conversion model of fcitx5-slm-ime

A small character-level Transformer (encoder-decoder) that converts typed hiragana to
kanji-kana text with phrasal unit (bunsetsu) boundaries `|`. It reads the hiragana to convert together with the
text before the cursor, and it runs on a CPU. fcitx5-slm-ime 1.5 computes it with PyTorch in a conversion server
written in Java; fcitx5-slm-ime 2.5 computes it in C++ inside the engine.

## Model

| Model | Training text | Vocabulary | Parameters | Package for 1.5 | Package for 2.5 |
|---|---|---|---|---|---|
| extended (unofficial) | Japanese Wikipedia and FineWeb-2 | 18,497 | 72,568,385 | `fcitx5-slm-ime-model-extended-torchscript`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb) | `fcitx5-slm-ime-model-extended`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb), [rpm](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm) |

The parameters are the trained weights (the fixed table of position encodings, `pos_enc.pe`, is not counted).

The files of the model are on Hugging Face: https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2.

The standard model, which is installed with the program, is in the repository of the program: https://github.com/oogasawa/fcitx5-slm-ime.

## Files

| File | Used by | Content |
|---|---|---|
| `model.pt` | 1.5 | The model in the TorchScript format of PyTorch, written by `data-processing/src/main/python/export_torchscript.py`: the computation and the weights in one file. |
| `model.safetensors` | 2.5 | The weights in the safetensors format, written by `data-processing/src/main/python/export_weights.py`: a JSON header (the size of the model in `__metadata__`, and the `dtype`, `shape` and `data_offsets` of every tensor), then the tensors as little-endian float32. |
| `tokenizer.json` | 1.5 and 2.5 | The character vocabulary. |

A model package installs the weight file of its version and `tokenizer.json` in `/usr/share/slm-ime/model/`; one
model package is installed at a time.

## Input and output

Input: the last 100 characters before the cursor, a separator (`\x1f`, which the tokenizer turns into the `[SEP]`
token), the hiragana to convert, and the end-of-sequence token. The text before the cursor may be empty. Words of the
user dictionary come first, as `reading=word`, separated by a space and ended by the same separator. Output: the
kanji-kana text for the hiragana, with `|` between phrasal units (bunsetsu). Decoding is greedy.

## Training

- Data: pairs of a reading and kanji-kana text. Each row is a stretch of one sentence that starts and ends at phrasal
  unit (bunsetsu) boundaries, with the text before it as the context. The reading of every sentence and the phrasal
  unit boundaries were made by a large language model and checked against KANJIDIC2, JMdict and Sudachi; they were not
  written by hand. The language model was Qwen3.8 (`Qwen/Qwen3.8-Flash-Next`, run in the quantized form
  `Inferact/Qwen3.8-Flash-Next-NVFP4`; Qwen Community License 1.0).
- Amount: 90,309,096 training rows from the whole of the Japanese Wikipedia (dump of 2026-07-01) and eight samples of
  the Japanese part of FineWeb-2. The sentences of the benchmark tests are not in the training rows.
- Hints (words of a dictionary in front of the row, as `reading=word`, the form in which the user dictionary gives its
  words): up to 4 for a row.
- Settings: `d_model` 512, 8 heads, 6 encoder layers, 6 decoder layers, `d_ff` 2048, dropout 0.1, longest input 192
  characters; 8 epochs, 1,024 rows for a step, AdamW with a one-cycle learning rate up to 0.001. The model was
  trained on four B200 GPUs. The weights are those of the epoch with the lowest loss on the validation rows, the
  last one.
- The section "Train" of the `README.md` of https://github.com/oogasawa/fcitx5-slm-ime describes the programs
  of the steps.

## Accuracy

The share of sentences converted without any error (exact match), with greedy decoding, on benchmark test sentences:
36,116 from the Japanese Wikipedia and 41,787 from the Japanese part of FineWeb-2. The model is given the reading and
the text before the cursor. Strict scoring counts every different character as an error. Loose scoring also accepts
another way of writing the same words (okurigana, kana or kanji, character width, numerals and symbols).

| Model | Hints | Wikipedia, strict | Wikipedia, loose | FineWeb-2, strict | FineWeb-2, loose |
|---|---|---|---|---|---|
| standard | none | 80.6 % | 86.2 % | 70.3 % | 84.7 % |
| extended | none | 84.1 % | 89.8 % | 81.2 % | 93.2 % |
| extended | yes | 84.6 % | 90.3 % | 81.3 % | 93.2 % |

The hint table was the dictionary that made the hints of the training data (`hard_words2b_jmed.tsv`), with at most 4
hints for one conversion.

## License and attribution

The weights are released under the Creative Commons Attribution-ShareAlike 4.0 International license
(CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/). They were trained on text of the Japanese
Wikipedia (https://ja.wikipedia.org/), which is licensed under CC BY-SA 4.0 (the authors of the articles are listed
in the page histories of Wikipedia), and of the Japanese part of FineWeb-2
(https://huggingface.co/datasets/HuggingFaceFW/fineweb-2), which is licensed under ODC-By 1.0. The readings were
checked with KANJIDIC2 and JMdict (CC BY-SA 4.0, the Electronic Dictionary Research and Development Group) and Sudachi
(SudachiDict, Apache License 2.0).
