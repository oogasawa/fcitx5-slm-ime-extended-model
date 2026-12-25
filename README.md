# fcitx5-slm-ime-extended-model

The extended conversion model of [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime), a Japanese
kana-to-kanji input method for fcitx5. It is an unofficial model that takes the place of the standard model installed
with the program.

| | Extended model | Standard model |
|---|---|---|
| Training text | Japanese Wikipedia and FineWeb-2 (web pages) | Japanese Wikipedia |
| Training rows | 90,309,096 | 4,776,020 |
| Parameters | 72.6 million | 62.5 million |
| Sentences of Wikipedia converted without an error | 84.1 % | 80.6 % |
| Sentences of web pages converted without an error | 81.2 % | 70.3 % |

The accuracy is that of strict scoring, without hints; [MODEL_CARD.md](MODEL_CARD.md) explains how it was measured.

## Download

| For | Package | File |
|---|---|---|
| fcitx5-slm-ime 2.5, Ubuntu and Debian | `fcitx5-slm-ime-model-extended` | [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb) |
| fcitx5-slm-ime 2.5, Fedora 44 | `fcitx5-slm-ime-model-extended` | [rpm](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm) |
| fcitx5-slm-ime 1.5, Ubuntu and Debian | `fcitx5-slm-ime-model-extended-torchscript` | [deb](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb) |

The checksums are in
[SHA256SUMS](https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/SHA256SUMS). The model files
alone (`model.safetensors`, `model.pt` and `tokenizer.json`) are on
[Hugging Face](https://huggingface.co/oogasawa/fcitx5-slm-ime-wikipedia-fineweb2).

## Install

Install [fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime) first. Then install the package of the extended
model, which removes that of the standard model, and restart fcitx5.

Version 2.5 on Ubuntu and Debian:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended_1-1_all.deb
sudo dpkg -i fcitx5-slm-ime-model-extended_1-1_all.deb
```

Version 2.5 on Fedora:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
sudo dnf swap fcitx5-slm-ime-model ./fcitx5-slm-ime-model-extended-1-1.fc44.noarch.rpm
```

Version 1.5 on Ubuntu and Debian:

```bash
wget https://github.com/oogasawa/fcitx5-slm-ime-extended-model/releases/download/v1/fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb
sudo dpkg -i fcitx5-slm-ime-model-extended-torchscript_1-1_all.deb
```

## Go back to the standard model

Download the package of the standard model from the
[releases of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime/releases), install it, and restart fcitx5:

```bash
sudo apt install ./fcitx5-slm-ime-model_1-1_all.deb                                          # 2.5, Ubuntu and Debian
sudo dnf swap fcitx5-slm-ime-model-extended ./fcitx5-slm-ime-model-1-1.fc44.noarch.rpm       # 2.5, Fedora
sudo apt install ./fcitx5-slm-ime-model-torchscript_1-1_all.deb                              # 1.5, Ubuntu and Debian
```

## Train

The model goes through the steps of the section "Train" in the
[README of fcitx5-slm-ime](https://github.com/oogasawa/fcitx5-slm-ime#train), which has the programs, with these
differences from the standard model:

- **Text**: all chunks of the same Wikipedia dump, and eight samples of the Japanese part of FineWeb-2, taken with the
  operation `select-pages` of `data-processing/prod`.
- **Readings**: written by Qwen3.8 (`Qwen/Qwen3.8-Flash-Next`, run in the quantized form
  `Inferact/Qwen3.8-Flash-Next-NVFP4`), not by Gemma 4.
- **Rows**: 90,309,096 training rows and 770,771 validation rows. The vocabulary is 18,497 characters.
- **Hints**: every word of the dictionary whose reading, of 6 kana or more, is found in the reading of the row, also
  when the answer does not have the word; at most 4 for a row. No other wrong words are added.
- **Training**: on four B200 GPUs, 8 epochs of about 3 hours 40 minutes each, with the same number of layers, number of
  rows in a step and learning rate.

## Make the packages

`packaging/` has the files that the packages are made from. `MODEL_DIR` is a directory with the model files of Hugging
Face.

```bash
(cd packaging/extended && MODEL_DIR=MODEL_DIR dpkg-buildpackage -b -us -uc)               # deb for 2.5
(cd packaging/extended-torchscript && MODEL_DIR=MODEL_DIR dpkg-buildpackage -b -us -uc)   # deb for 1.5

mkdir -p ~/rpmbuild/SOURCES                                                               # rpm for 2.5
tar -C MODEL_DIR -czf ~/rpmbuild/SOURCES/fcitx5-slm-ime-model-extended-1.tar.gz model.safetensors tokenizer.json
cp LICENSE-model.txt MODEL_CARD.md ~/rpmbuild/SOURCES/
rpmbuild -bb packaging/extended/fcitx5-slm-ime-model-extended.spec
```

## License

The model is licensed under the Creative Commons Attribution-ShareAlike 4.0 International license (CC BY-SA 4.0, see
`LICENSE-model.txt`). It was trained on text of the [Japanese Wikipedia](https://ja.wikipedia.org/) (CC BY-SA 4.0) and
of the Japanese part of [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) (ODC-By 1.0). The readings
were written by Qwen3.8 (Qwen Community License 1.0) and checked with KANJIDIC2 and JMdict (CC BY-SA 4.0, the Electronic
Dictionary Research and Development Group) and Sudachi (SudachiDict, Apache License 2.0).

The packaging files are licensed under the Apache License 2.0 (see `LICENSE`).
