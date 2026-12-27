# fcitx5-slm-ime-extended-model

The extended model of [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime), a Japanese kana-to-kanji input
method editor (IME) powered by a small language model (SLM): a character-level Transformer (encoder-decoder) that
converts hiragana into kanji-kana text, with about 72.6 million parameters. Like the standard model, it is small enough
to run on the CPU of an ordinary laptop or mini PC alone; no GPU is needed.

Conventional Japanese input methods cut the typed hiragana into words before they choose the kanji, but a correct cut
requires the meaning of the whole sentence, and the meaning requires a correct cut. fcitx5-slm-ime avoids this circular
dependency: the model reads the typed hiragana and writes the kanji-kana text together with the phrasal unit (bunsetsu)
boundaries in one pass, with no separate morphological analyzer.

The standard model, which is installed with the program, learned from a fifth of the Japanese Wikipedia. The text that
people type every day is not only text like that of an encyclopedia, and on the text of web pages the standard model
makes more errors than on Wikipedia.

The extended model learned from about 19 times as much data, made from all of the Japanese Wikipedia and from web pages.
It converts both kinds of text with fewer errors than the standard model, and is used in the same way.

This README follows the order of the [README of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#readme) and
has only what concerns the extended model. For everything else, read that README.

## Models

The model comes in two formats: `model.pt` (TorchScript) for version 1.5 of the program and `model.safetensors` for
version 2.5. A model package installs its weight file and `tokenizer.json` in `/usr/share/slm-ime/model/`; one model
package is installed at a time.

| | Standard model | Extended model |
|---|---|---|
| Training text | a fifth of the Japanese Wikipedia | all of the Japanese Wikipedia, and web pages (FineWeb-2) |
| Readings written by | Gemma 4 | Qwen3.8 |
| Training data | 4.8 million rows | 90.3 million rows |
| Parameters | 62.5 million | 72.6 million |
| Model file (`model.safetensors`) | 250 MB | 291 MB |
| Sentences that need no correction, Wikipedia | 81 % | 84 % |
| Sentences that need no correction, web pages | 70 % | 81 % |
| Package for 1.5 | `fcitx5-slm-ime-model-torchscript`: [deb](https://github.com/oogasawa/fcitx5-slm-ime/releases/download/v1.5.0/fcitx5-slm-ime-model-torchscript_1-1_all.deb) | `fcitx5-slm-ime-model-extended-torchscript`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb) |
| Package for 2.5 | `fcitx5-slm-ime-model`: [deb](https://github.com/oogasawa/fcitx5-slm-ime/releases/download/v2.5.1/fcitx5-slm-ime-model_1-1_all.deb), [rpm](https://github.com/oogasawa/fcitx5-slm-ime/releases/download/v2.5.1/fcitx5-slm-ime-model-1-1.fc44.noarch.rpm) | `fcitx5-slm-ime-model-extended`: [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb), [rpm](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm) |
| Model files | [Hugging Face](https://huggingface.co/oogasawa/fcitx5-slm-ime) | [Hugging Face](https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2) |

The packages of the extended model and their checksums (`SHA256SUMS`) are on
[GitHub Releases](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/tag/v1). Version 1.5 has Debian
packages only. See [MODEL_CARD.md](MODEL_CARD.md).

The two models are kept apart because of the license of the training data. The training data of the standard model are
[published](https://huggingface.co/datasets/oogasawa/fcitx5-slm-ime-training-data). Those of this model contain text
from web pages of third parties, which we cannot redistribute, so they are not published.

## Accuracy

The figures of this section were measured with the extended model, `fcitx5-slm-ime-model-extended`, with nothing in the
user dictionary.

The charts below compare six conversions of two kinds. Mozc and Anthy are traditional ones, which use a dictionary and
statistics of words. The others use a Transformer: the extended model and the standard model ("slm-ime" in the charts)
are encoder-decoder models, and zenz is a GPT-2 model. Zenzai is the conversion system of azooKey, which uses zenz
together with a dictionary.

The horizontal axis is the length of the reading in characters, from 20 characters. The vertical axis of the upper
charts is the average number of places to correct in a sentence (lower is better), and that of the lower charts is the
share of the sentences with nothing to correct (higher is better). A place to correct is a run of characters where the
output differs from the correct text. The charts on the left count every different character as an error (strict
scoring); those on the right also accept another way of writing the same words, such as a difference of okurigana or
of kana and kanji (loose scoring).

We used 36,116 examples from the Japanese Wikipedia, the same as those of the standard model, and 41,787 examples from
web pages (FineWeb-2). None of them was used for training the extended model. Mozc and Anthy are given the reading only;
the others are also given the text before the cursor.

Japanese Wikipedia:

![Accuracy on the Japanese Wikipedia by the length of the reading: extended model, Zenzai, zenz, standard model, Mozc and Anthy](docs/accuracy-wikipedia.svg)

Web pages (FineWeb-2):

![Accuracy on web pages by the length of the reading: extended model, Zenzai, zenz, standard model, Mozc and Anthy](docs/accuracy-fineweb2.svg)

## Install with the Debian packages

Install [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#install-with-the-debian-packages) first, and add
SLM IME to the input methods as in its [After installing](https://github.com/oogasawa/fcitx5-slm-ime#after-installing).
Then download the package of the extended model and install it.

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

The package takes the place of the model package of fcitx5-slm-ime, which is removed, and puts the model in the same
directory, `/usr/share/slm-ime/model`. fcitx5 still has the standard model in memory. Restart it:

```bash
fcitx5 -r -d
```

SLM IME now converts with the extended model. Nothing else has to be set: SLM IME stays among the input methods, and
the keys and the user dictionary stay as they are.

To go back to the standard model, download its package from the
[releases of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime/releases), install it, and restart fcitx5:

```bash
sudo apt install ./fcitx5-slm-ime-model_1-1_all.deb                # version 2.5
sudo apt install ./fcitx5-slm-ime-model-torchscript_1-1_all.deb    # version 1.5
fcitx5 -r -d
```

## Install with the RPM packages

Install [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#install-with-the-rpm-packages) first, and add SLM
IME to the input methods as in its [After installing](https://github.com/oogasawa/fcitx5-slm-ime#after-installing).
Then download the package of the extended model, exchange the model package for it, and restart fcitx5:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
sudo dnf swap fcitx5-slm-ime-model ./fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
fcitx5 -r -d
```

SLM IME now converts with the extended model. Nothing else has to be set: SLM IME stays among the input methods, and
the keys and the user dictionary stay as they are.

To go back to the standard model, download its package from the
[releases of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime/releases), and run:

```bash
sudo dnf swap fcitx5-slm-ime-model-extended ./fcitx5-slm-ime-model-1-1.fc44.noarch.rpm
fcitx5 -r -d
```

## Install from source

With an engine [built from source](https://github.com/oogasawa/fcitx5-slm-ime#install-from-source) and SLM IME added to
the input methods, put the two model files in `/usr/share/slm-ime/model` (or in the directory named by the environment
variable `SLM_IME_MODEL_DIR` of fcitx5), and restart fcitx5:

```bash
wget https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2/resolve/main/model.safetensors
wget https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2/resolve/main/tokenizer.json
sudo install -D -m 644 -t /usr/share/slm-ime/model model.safetensors tokenizer.json
fcitx5 -r -d
```

SLM IME now converts with the extended model. Nothing else has to be set: SLM IME stays among the input methods, and
the keys and the user dictionary stay as they are.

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

## Train

The programs are those of [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#train), whose section "Train"
explains every step. This section has the same steps and gives what they are for the extended model. The variables
`CORPUS_JAR`, `PAIRS_JAR`, `PROD_JAR`, `PLAN_JAR` and `PY` are set as in that section.

### 1. Take the sentences out of Wikipedia and FineWeb-2

```bash
# the prose paragraphs of the articles of the dump: one line "title TAB paragraph"
java -cp $CORPUS_JAR -Djdk.xml.maxGeneralEntitySizeLimit=0 -Djdk.xml.totalEntitySizeLimit=0 \
     com.github.oogasawa.slmime.dataprocessing.corpus.WikiTextExtractor \
     jawiki-20260701-pages-articles.xml.bz2 > jawiki_text.tsv
# chunk files wiki_<n>.tsv of 200 paragraphs each, one sentence per row
java -cp $CORPUS_JAR com.github.oogasawa.slmime.dataprocessing.corpus.WikiToChunks jawiki_text.tsv CHUNK_DIR 0 200
```

These are the commands of the standard model, on the same dump of the Japanese Wikipedia (2026-07-01). The extended
model uses all 50,586 chunks, not a fifth of them. It also uses 125,831 chunks of web pages: eight samples of the
Japanese part of FineWeb-2, taken one after another with this command:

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
run in the quantized form `Inferact/Qwen3.8-Flash-Next-NVFP4`), not by Gemma 4:

```bash
java -jar $PAIRS_JAR LLM_URL QWEN_MODEL WORKERS ORDER_FILE PAIRS_DIR
```

`LLM_URL` is the chat completions URL of an OpenAI-compatible server that serves this model, set up as you like, for
example with [vLLM](https://docs.vllm.ai/), and `QWEN_MODEL` is the name under which it serves the model. The command is
run once for the chunks of Wikipedia, giving `PAIRS_DIR`, and once for those of FineWeb-2, giving `FW_PAIRS_DIR`.

Qwen3.8 does not answer in place of the sentence, as Gemma 4 sometimes does. In about 0.06 % of the rows of Wikipedia,
however, it wrote the kanji-kana text in hiragana. These rows were not removed.

### 3. Correct the readings with dictionaries

```bash
curl -O https://www.edrdg.org/kanjidic/kanjidic2.xml.gz
java -cp $CORPUS_JAR com.github.oogasawa.slmime.dataprocessing.corpus.JmdictPairs jmdict_pairs.tsv
SUDACHI_DIC=$(python3 -c 'import os, sudachidict_full as d; print(os.path.join(os.path.dirname(d.__file__), "resources", "system.dic"))')
# Wikipedia
java --enable-native-access=ALL-UNNAMED -jar $PROD_JAR clean-readings PAIRS_DIR CLEAN_DIR \
     --kanjidic kanjidic2.xml.gz --jmdict jmdict_pairs.tsv --sudachi-dict $SUDACHI_DIC --workers 8
# FineWeb-2
java --enable-native-access=ALL-UNNAMED -jar $PROD_JAR clean-readings FW_PAIRS_DIR FW_CLEAN_DIR \
     --kanjidic kanjidic2.xml.gz --jmdict jmdict_pairs.tsv --sudachi-dict $SUDACHI_DIC --workers 8
```

The program and the dictionaries are those of the standard model. They correct the readings of both texts.

### 4. Set the test data apart

The test data are the same as those of the standard model, with one more set from FineWeb-2. The chunks of the test data
are left out. Of the other chunks, 1 % are the validation data, chosen by a hash of the file name, and the rest are the
training data. A sentence that is the same as a test sentence is removed from both.

```bash
# test-B: rows of the FineWeb-2 test chunks, with the lengths of the readings shared as in test-A
java -jar $PROD_JAR sample-by-length wikipedia-5M_test-A.tsv FW_TEST_DIR test-B.tsv --seed 20261216 --min-rows 10000
# the other chunks without the test sentences
java -jar $PROD_JAR drop-eval-sentences WIKI_TEST_DIR FW_TEST_DIR CLEAN_DIR FW_CLEAN_DIR SPLIT_DIR
```

`wikipedia-5M_test-A.tsv` is test-A of the [training data of the standard
model](https://huggingface.co/datasets/oogasawa/fcitx5-slm-ime-training-data). `WIKI_TEST_DIR` has the test chunks of
Wikipedia, chosen as in fcitx5-slm-ime, and `FW_TEST_DIR` has the 167 test chunks of FineWeb-2, `fw_0900000_pairs.tsv`
to `fw_0900166_pairs.tsv`, both after step 3.

### 5. Make the training rows

The rows are made as for the standard model: the last 100 characters of the text before the cursor, which is left empty
in 20 % of the rows, and a twin that stops inside the okurigana or particles of the last unit for 20 % of the training
rows. The extended model has one more kind of row (`--partial-start-percent 20`): another 20 % of the training rows
get a twin that starts inside the okurigana or particles of the unit before.

```bash
java -jar $PROD_JAR build-context-data SPLIT_DIR DATA_DIR --test-percent 0 --context-chars 100 --empty-percent 20 \
     --partial-end-percent 20 --partial-start-percent 20 --hiragana-source
# the rows of test-B, made in the same way; those of test-A are test.tsv of the standard model
jshell --class-path $PLAN_JAR - <<'EOF'
import com.github.oogasawa.slmime.dataprocessing.prod.buildcontextdata.ContextDataBuilder
import com.github.oogasawa.slmime.dataprocessing.plan.strategy.Strategy2
ContextDataBuilder.buildSplit(Path.of("test-B.tsv"), "test", Path.of("DATA_DIR/test-B.tsv"), Strategy2.contextOptions(),
                              System.out)
EOF
```

The extended model has 90,309,096 training rows and 770,771 validation rows.

### 6. Add the hints

The dictionary is the same table of hard words, `hard_words.tsv`, made for this step as in step 6 of
[Train](https://github.com/oogasawa/fcitx5-slm-ime#6-add-the-hints) of the standard model; only the
training uses it. A row gets every word whose reading, of 6 kana or more, is found in the reading of the row, also when
the answer does not have the word; at most 4 words. No other wrong words are added.

```bash
mkdir HINT_DIR
jshell --class-path $PLAN_JAR - <<'EOF'
import com.github.oogasawa.slmime.dataprocessing.plan.ops.HintRows
var words = HintRows.loadHardWords(Path.of("hard_words.tsv"), 3)
var hints = new HintRows(words, 6, 4, 192, 0)
hints.convertFile(Path.of("DATA_DIR/train.tsv"), Path.of("HINT_DIR/train.tsv"), true, 8)
hints.convertFile(Path.of("DATA_DIR/valid.tsv"), Path.of("HINT_DIR/valid.tsv"), true, 8)
hints.convertFile(Path.of("STANDARD_DATA_DIR/test.tsv"), Path.of("HINT_DIR/test-A.tsv"), false, 8)
hints.convertFile(Path.of("DATA_DIR/test-B.tsv"), Path.of("HINT_DIR/test-B.tsv"), false, 8)
EOF
```

`STANDARD_DATA_DIR` is `DATA_DIR` of the standard model. Unlike the standard model, no `tokenizer.json` is put in
`HINT_DIR`: `train.py` makes the vocabulary from the training rows with hints.

### 7. Train

```bash
torchrun --standalone --nproc_per_node=4 data-processing/src/main/python/train.py --data-dir HINT_DIR --run-name NAME \
         --epochs 8 --batch-size 1024 --lr 0.001 --d-model 512 --nhead 8 --enc-layers 6 --dec-layers 6 \
         --d-ff 2048 --dropout 0.1 --max-len 192 --amp tf32 --num-workers 6
```

The size of the Transformer, the number of rows in a step and the learning rate are those of the standard model. The
vocabulary is larger, 18,497 characters, and so the model has about 72.6 million parameters. It was trained on four B200
GPUs, for 8 epochs of about 3 hours 40 minutes each. The released model is that of the last epoch, which had the lowest
loss on the validation rows.

### 8. Export the model

`export_weights.py` writes `model.safetensors` for version 2.5, and `export_torchscript.py` writes `model.pt` for version
1.5, as for the standard model:

```bash
python3 $PY/export_weights.py checkpoints/NAME/best.pt MODEL_DIR/model.safetensors 100
python3 $PY/export_torchscript.py checkpoints/NAME/best.pt MODEL_DIR/model.pt 100
cp HINT_DIR/tokenizer.json MODEL_DIR/
```

`MODEL_DIR` is the model directory, as in fcitx5-slm-ime.

### 9. Evaluate

The section "Accuracy" gives the results on both sets of the test data. They are measured as for the standard model,
once for each set; for test-B:

```bash
python3 $PY/eval/greedy_check.py checkpoints/NAME HINT_DIR 1000000 8 HINT_DIR/test-B.tsv
python3 $PY/eval/greedy_check.py checkpoints/NAME HINT_DIR 1000000 8 DATA_DIR/test-B.tsv NAME.tsv
java --enable-native-access=ALL-UNNAMED -jar $PROD_JAR compare-systems cut DATA_DIR/test-B.tsv compared.tsv \
     NAME=NAME.tsv
```

For test-A, `HINT_DIR/test-A.tsv` and `STANDARD_DATA_DIR/test.tsv` take the places of the two files of test-B.

## License

The packaging files are licensed under the Apache License 2.0 (see `LICENSE`).

The trained model is licensed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0,
https://creativecommons.org/licenses/by-sa/4.0/, see `LICENSE-model.txt`). It is made from the text of the Japanese
Wikipedia (https://ja.wikipedia.org/, CC BY-SA 4.0) and of the Japanese part of FineWeb-2
(https://huggingface.co/datasets/HuggingFaceFW/fineweb-2, ODC-By 1.0). The readings and the phrasal unit (bunsetsu)
boundaries were made by an LLM, Qwen3.8 (`Qwen/Qwen3.8-Flash-Next`, Qwen Community License 1.0), and checked with
KANJIDIC2 and JMdict (CC BY-SA 4.0, the Electronic Dictionary Research and Development Group) and Sudachi (SudachiDict,
Apache License 2.0). The words of the hints in the training rows were taken from JMdict and from JMED-DICT mini (Nagai
et al., Journal of Natural Language Processing 33(1), 2026, https://doi.org/10.5715/jnlp.33.3).

## Related repositories and data

- [`fcitx5-slm-ime`](https://github.com/oogasawa/fcitx5-slm-ime): the program, with the standard model and the programs
  that train both models.
- [Trained model](https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2): the model files of the extended
  model on Hugging Face.
