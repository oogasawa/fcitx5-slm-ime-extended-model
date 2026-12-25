# fcitx5-slm-ime-extended-model

This model converts more accurately than the standard model of
[fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime), a Japanese kana-to-kanji input method editor (IME) powered
by a small language model (SLM). It was trained on about 19 times as much data, and is only about 16 % larger. You use
it in the same way as the standard model.

| | Standard model | Extended model |
|---|---|---|
| Training text | a fifth of the Japanese Wikipedia | all of the Japanese Wikipedia, and web pages (FineWeb-2) |
| Training data | 4.8 million rows | 90.3 million rows |
| Parameters | 62.5 million | 72.6 million |
| Model file (`model.safetensors`) | 250 MB | 291 MB |
| Sentences that need no correction, Wikipedia | 81 % | 84 % |
| Sentences that need no correction, web pages | 70 % | 81 % |

The two models are kept apart because of the license of the training data. The training data of the standard model are
[published](https://huggingface.co/datasets/oogasawa/fcitx5-slm-ime-training-data). Those of this model contain text
from web pages of third parties, which we cannot redistribute, so they are not published.

This README has the same sections as the [README of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#readme)
and gives what is particular to the extended model; for the details, read that README.

## User dictionary

The user dictionary is part of the program and works in the same way with the extended model.
See [User dictionary](https://github.com/oogasawa/fcitx5-slm-ime#user-dictionary) in the README of fcitx5-slm-ime.

## How it works

The engine is the same; only the files in `/usr/share/slm-ime/model` are different.
See [How it works](https://github.com/oogasawa/fcitx5-slm-ime#how-it-works) in the README of fcitx5-slm-ime.

## Models

The model comes in two formats: `model.pt` (TorchScript) for version 1.5 of the program and `model.safetensors` for
version 2.5. A model package installs its weight file and `tokenizer.json` in `/usr/share/slm-ime/model/`; one model
package is installed at a time.

| Model | Training text | Readings written by | Package for 1.5 | Package for 2.5 | Model files |
|---|---|---|---|---|---|
| extended | Japanese Wikipedia and FineWeb-2 | Qwen3.8 | `fcitx5-slm-ime-model-extended-torchscript`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb) | `fcitx5-slm-ime-model-extended`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb), [rpm](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm) | [Hugging Face](https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2) |

The packages and their checksums (`SHA256SUMS`) are on
[GitHub Releases](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/tag/v1). Version 1.5 has Debian
packages only. See [MODEL_CARD.md](MODEL_CARD.md).

## Accuracy

The extended model converts more sentences without an error than Zenzai, the neural conversion of azooKey, and than the
standard model, Mozc and Anthy: 84 % of the sentences of the Japanese Wikipedia (Zenzai 81 %, standard model 81 %,
Mozc 51 %, Anthy 44 %) and 81 % of the sentences of web pages (Zenzai 78 %, standard model 70 %, Mozc 67 %, Anthy 48 %).

The test data are 36,116 examples from the Japanese Wikipedia and 41,787 from web pages (FineWeb-2) that were not used
for training the extended model. The figures are the share of examples converted without an error, with nothing in the
user dictionary.

| Test text | Scoring | Extended | Zenzai | zenz alone | Standard | Mozc | Anthy |
|---|---|---|---|---|---|---|---|
| Wikipedia | strict | 84.1 % | 80.6 % | 77.1 % | 80.6 % | 50.5 % | 44.4 % |
| Wikipedia | loose | 89.8 % | 87.0 % | 87.5 % | 86.2 % | 69.9 % | 57.8 % |
| FineWeb-2 | strict | 81.2 % | 78.3 % | 77.4 % | 70.3 % | 66.6 % | 48.1 % |
| FineWeb-2 | loose | 93.2 % | 92.0 % | 91.5 % | 84.7 % | 84.9 % | 72.1 % |

Strict and loose scoring are explained in [Accuracy](https://github.com/oogasawa/fcitx5-slm-ime#accuracy) in the README
of fcitx5-slm-ime.

Zenzai is [AzooKeyKanaKanjiConverter](https://github.com/azooKey/AzooKeyKanaKanjiConverter) (commit `fddde10`) with its
dictionary and the model zenz-v3.2-small (`zenz-v3.2-small-Q5_K_M.gguf`), with an inference limit of 10. "zenz alone" is
the same model without the dictionary, with greedy decoding. Mozc and Anthy are given the reading only; the others are
also given the text before the cursor. Zenzai crashed on two sentences of Wikipedia, which are counted as errors.

By the length of the reading, with strict scoring, on Wikipedia:

| Reading | Extended | Zenzai | Standard | Mozc | Anthy |
|---|---|---|---|---|---|
| 20 to 29 kana | 82.1 % | 77.7 % | 77.8 % | 37.3 % | 27.8 % |
| 30 to 39 kana | 76.0 % | 70.6 % | 70.4 % | 26.5 % | 17.0 % |
| 40 to 49 kana | 71.7 % | 65.6 % | 63.6 % | 18.0 % | 9.8 % |
| 50 to 59 kana | 66.9 % | 59.9 % | 59.8 % | 13.4 % | 6.0 % |
| 60 kana or more | 54.5 % | 46.4 % | 44.3 % | 8.5 % | 3.2 % |

On FineWeb-2:

| Reading | Extended | Zenzai | Standard | Mozc | Anthy |
|---|---|---|---|---|---|
| 20 to 29 kana | 75.8 % | 72.6 % | 61.3 % | 55.8 % | 32.3 % |
| 30 to 39 kana | 68.1 % | 62.8 % | 53.1 % | 44.9 % | 20.9 % |
| 40 to 49 kana | 64.2 % | 59.1 % | 45.8 % | 36.7 % | 13.4 % |
| 50 to 59 kana | 59.2 % | 51.4 % | 39.1 % | 29.3 % | 10.0 % |
| 60 kana or more | 50.8 % | 46.4 % | 31.0 % | 23.0 % | 5.3 % |

## Speed

The model is computed on the CPU alone. The times in the README of fcitx5-slm-ime are those of the standard model.
See [Speed](https://github.com/oogasawa/fcitx5-slm-ime#speed) in the README of fcitx5-slm-ime.

## Integration of Anthy for the alternative kanji

Anthy supplies the alternative kanji, and the extended model puts them in order.
See [Integration of Anthy for the alternative kanji](https://github.com/oogasawa/fcitx5-slm-ime#integration-of-anthy-for-the-alternative-kanji) in the README of fcitx5-slm-ime.

## Install with the Debian packages

Install [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#install-with-the-debian-packages) first. Then
install the package of the extended model over the standard one, and restart fcitx5.

For version 2.5:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb
sudo dpkg -i fcitx5-slm-ime-model-extended_1-1_all.deb
```

For version 1.5:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb
sudo dpkg -i fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb
```

To go back to the standard model, download its package from the
[releases of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime/releases), install it, and restart fcitx5:

```bash
sudo apt install ./fcitx5-slm-ime-model_1-1_all.deb                # version 2.5
sudo apt install ./fcitx5-slm-ime-model-torchscript_1-1_all.deb    # version 1.5
```

## Install with the RPM packages

Install [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#install-with-the-rpm-packages) first. Then exchange
the model package, and restart fcitx5:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
sudo dnf swap fcitx5-slm-ime-model ./fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
```

To go back to the standard model, download its package from the
[releases of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime/releases), and restart fcitx5 after this command:

```bash
sudo dnf swap fcitx5-slm-ime-model-extended ./fcitx5-slm-ime-model-1-1.fc44.noarch.rpm
```

## Install from source

With an engine [built from source](https://github.com/oogasawa/fcitx5-slm-ime#install-from-source), put the two model
files in `/usr/share/slm-ime/model` (or in the directory named by the environment variable `SLM_IME_MODEL_DIR` of
fcitx5), and restart fcitx5:

```bash
wget https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2/resolve/main/model.safetensors
wget https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2/resolve/main/tokenizer.json
sudo install -D -m 644 -t /usr/share/slm-ime/model model.safetensors tokenizer.json
```

## Make a release

`packaging/` has the files that the packages are made from. `MODEL_DIR` is the absolute path of a directory with
`model.safetensors`, `model.pt` and `tokenizer.json`, from Hugging Face or from step 8 of "Train".

```bash
export MODEL_DIR=/path/to/model
(cd packaging/extended && dpkg-buildpackage -b -us -uc)               # deb for 2.5
(cd packaging/extended-torchscript && dpkg-buildpackage -b -us -uc)   # deb for 1.5

mkdir -p ~/rpmbuild/SOURCES                                           # rpm for 2.5
tar -C "$MODEL_DIR" -czf ~/rpmbuild/SOURCES/fcitx5-slm-ime-model-extended-1.tar.gz model.safetensors tokenizer.json
cp LICENSE-model.txt MODEL_CARD.md ~/rpmbuild/SOURCES/
rpmbuild -bb packaging/extended/fcitx5-slm-ime-model-extended.spec
```

## Keys

The keys are those of the program.
See [Keys](https://github.com/oogasawa/fcitx5-slm-ime#keys) in the README of fcitx5-slm-ime.

## Train

The programs are those of [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#train), whose section "Train"
explains every step. This section has the same steps and gives what they are for the extended model. The variables
`CORPUS_JAR` and `PROD_JAR` are set as in that section.

### 1. Take the sentences out of Wikipedia and FineWeb-2

From the same dump of the Japanese Wikipedia (2026-07-01), the extended model uses all 50,586 chunks, not a fifth of
them. It also uses 125,831 chunks of web pages: eight samples of the Japanese part of FineWeb-2, taken one after another
with this command:

```bash
java --enable-native-access=ALL-UNNAMED -jar $PROD_JAR select-pages chunks SAMPLE_DIR \
     --revision af9c13333eb981300149d5ca60a8e9d659b276b9 --seed SEED --first-chunk FIRST_CHUNK \
     --row-groups-per-file ROW_GROUPS --target-sentences SENTENCES --exclude EXCLUDE_DIR
```

| Sample | `SEED` | `FIRST_CHUNK` | `ROW_GROUPS` | `SENTENCES` |
|---|---|---|---|---|
| 1 | 1 | 0 | 4 | 3300000 |
| 2 | 2 | 10000 | 3 | 3300000 |
| 3 | 3 | 20000 | 3 | 3300000 |
| 4 | 4 | 60000 | 12 | 1000000000 |
| 5 | 5 | 80000 | 12 | 1000000000 |
| 6 | 6 | 100000 | 12 | 1000000000 |
| 7 | 7 | 120000 | 12 | 1000000000 |
| 8 | 8 | 140000 | 12 | 1000000000 |

`EXCLUDE_DIR` has the chunks and the joined `provenance.tsv` of the samples taken before, so that no page and no sentence
is in two samples. The first sample is taken without `--exclude`.

### 2. Have a language model write the readings

The readings and the phrasal unit (bunsetsu) boundaries of all chunks were written by Qwen3.8 (`Qwen/Qwen3.8-Flash-Next`,
run in the quantized form `Inferact/Qwen3.8-Flash-Next-NVFP4`), not by Gemma 4.

### 3. Correct the readings with dictionaries

The same program with the same dictionaries (`clean-readings`) corrects the readings of both texts.

### 4. Set the test data apart

The test data are the same as those of the standard model, with one more set from FineWeb-2. The chunks of the test data
are left out. Of the other chunks, 1 % are the validation data, chosen by a hash of the file name, and the rest are the
training data. A sentence that is the same as a test sentence is removed from both.

### 5. Make the training rows

The rows are made as for the standard model: the last 100 characters of the text before the cursor, which is left empty
in 20 % of the rows, and a twin that stops inside the okurigana or particles of the last unit for 20 % of the training
rows. The extended model has one more kind of row (`--partial-start-percent 20`): another 20 % of the training rows
get a twin that starts inside the okurigana or particles of the unit before.

The extended model has 90,309,096 training rows and 770,771 validation rows.

### 6. Add the hints

The dictionary is the same table of hard words. A row gets every word whose reading, of 6 kana or more, is found in the
reading of the row, also when the answer does not have the word; at most 4 words. No other wrong words are added.

### 7. Train

```bash
torchrun --standalone --nproc_per_node=4 data-processing/src/main/python/train.py --data-dir DATA_DIR --run-name NAME \
         --epochs 8 --batch-size 1024 --lr 0.001 --d-model 512 --nhead 8 --enc-layers 6 --dec-layers 6 \
         --d-ff 2048 --dropout 0.1 --max-len 192 --amp tf32 --num-workers 6
```

The size of the Transformer, the number of rows in a step and the learning rate are those of the standard model. The
vocabulary is larger, 18,497 characters, and so the model has about 72.6 million parameters. It was trained on four B200
GPUs, for 8 epochs of about 3 hours 40 minutes each. The released model is that of the last epoch, which had the lowest
loss on the validation rows.

### 8. Export the model

`export_weights.py` writes `model.safetensors` for version 2.5, and `export_torchscript.py` writes `model.pt` for version
1.5, as for the standard model.

### 9. Evaluate

The section "Accuracy" gives the results on both sets of the test data.

## Version 1 and version 2

The extended model has a package for version 1.5 and one for version 2.5 of the program.
See [Version 1 and version 2](https://github.com/oogasawa/fcitx5-slm-ime#version-1-and-version-2) in the README of fcitx5-slm-ime.

## License

The packaging files are licensed under the Apache License 2.0 (see `LICENSE`).

The trained model is licensed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0,
https://creativecommons.org/licenses/by-sa/4.0/, see `LICENSE-model.txt`). It is made from the text of the Japanese
Wikipedia (https://ja.wikipedia.org/, CC BY-SA 4.0) and of the Japanese part of FineWeb-2
(https://huggingface.co/datasets/HuggingFaceFW/fineweb-2, ODC-By 1.0). The readings and the phrasal unit (bunsetsu)
boundaries were made by an LLM, Qwen3.8 (`Qwen/Qwen3.8-Flash-Next`, Qwen Community License 1.0), and checked with
KANJIDIC2 and JMdict (CC BY-SA 4.0, the Electronic Dictionary Research and Development Group) and Sudachi (SudachiDict,
Apache License 2.0). The table of hard words is made from JMdict (CC BY-SA 4.0) and the Manbyo dictionary of NAIST
(CC BY 4.0, https://sociocom.naist.jp/manbyou-dic/).

## Related repositories and data

- [`fcitx5-slm-ime`](https://github.com/oogasawa/fcitx5-slm-ime): the program, with the standard model and the programs
  that train both models.
- [Trained model](https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2): the model files of the extended
  model on Hugging Face.
