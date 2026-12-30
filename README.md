# Fine-grained species recognition with limited data

[中文说明](README.zh-CN.md)

How far can an image classifier get on 500 visually similar species with only 40 training images per class? This project compares hand-crafted features, a CNN trained from scratch and ImageNet transfer learning on a fixed subset of [iNaturalist 2021](https://github.com/visipedia/inat_comp/tree/master/2021), under one data split and one evaluation pipeline.

Group project for UNSW COMP9517 (Computer Vision), 2026.

## Results

All models are scored on the same 5,000 test images (500 classes, 10 per class).

**Limited data: 20,000 training images**

| Method | Top-1 | Top-5 | Macro-F1 |
| --- | ---: | ---: | ---: |
| HOG + Random Forest | 1.38% | 5.26% | 0.89% |
| SIFT + BoVW + SVM | 2.94% | 8.02% | 2.26% |
| ResNet18 from scratch (100 epochs, SGD) | 37.94% | 61.24% | 37.51% |
| ResNet18 pretrained, frozen backbone | 53.88% | 76.68% | 53.55% |
| **ResNet18 pretrained, fine-tuned** | **66.24%** | **85.82%** | **66.20%** |

**Expanded data: 129,378 training images** (after removing corrupt and duplicate images; both models trained for 15 epochs)

| Method | Top-1 | Top-5 | Macro-F1 |
| --- | ---: | ---: | ---: |
| ResNet18 from scratch | 64.20% | 84.76% | 64.02% |
| **ResNet18 pretrained, fine-tuned** | **81.58%** | **93.70%** | **81.53%** |

What we learned:

- **Pretraining matters most when data is scarce**, and still adds 17 points of Top-1 accuracy with more than six times the training images.
- **More augmentation is not always better.** For the scratch model, basic augmentation raised Top-1 from 22.62% to 31.76%; the stronger policy gave 31.44% (30 epochs each).
- **Blur is the main weakness.** The fine-tuned model stays the most accurate under all 20 degradation settings (noise, blur, brightness, JPEG), but the strongest blur cuts its Top-1 from 66.24% to 9.02%.

Limits: most configurations were trained with one random seed. The scratch runs on 20,000 and 129,378 images also differ in optimizer and epochs, so the gap between them is not a pure effect of data size.

Full tables, ablations and robustness results are in [`results/`](results).

## My part

I (Kate Su, [@katesu7](https://github.com/katesu7)) worked on this in a group of five. My work:

- the from-scratch ResNet18 pipeline: training, prediction, and the augmentation and optimizer experiments ([`src/scratch/`](src/scratch));
- the training-set expansion from 20,000 to about 129,000 images: metadata, selective extraction from the official archive, and the image quality and duplicate scan ([`scripts/build_full_train_subset.py`](scripts/build_full_train_subset.py), [`scripts/scan_dataset_quality.py`](scripts/scan_dataset_quality.py), [notes](docs/full_train_subset.md)).

The base dataset split, hand-crafted features, transfer learning and Grad-CAM, and the evaluation and robustness framework were built by my teammates. See the [contributors](https://github.com/katesu7/Fourleaf_9517_Project/graphs/contributors) and commit history.

## Quick start

Python 3.11 and [`uv`](https://docs.astral.sh/uv/) are required.

```bash
./scripts/bootstrap.sh
source .venv/bin/activate
./scripts/comp9517 check-environment
./scripts/comp9517 test
```

Without `uv`: `python3.11 -m venv .venv && source .venv/bin/activate && pip install -r requirements-dev.txt`.

The evaluation demo runs without the dataset or a trained model:

```bash
./scripts/comp9517 evaluate \
  --predictions demo/evaluation_mvp/input/predictions.csv \
  --scores demo/evaluation_mvp/input/scores.npz \
  --runtime demo/evaluation_mvp/input/runtime.json \
  --classes demo/evaluation_mvp/input/idx_to_class.json \
  --output tmp/demo-evaluation \
  --expected-num-classes 3
```

To train the from-scratch model, put the iNaturalist images under `data/raw/`, then run:

```bash
./scripts/comp9517 train-scratch \
  --method-name resnet18_scratch_basic_aug \
  --transform-type basic_aug \
  --train-csv data/metadata/train.csv \
  --val-csv data/metadata/val.csv \
  --output-dir outputs/scratch/resnet18_scratch_basic_aug \
  --epochs 30 --batch-size 64 --seed 9517 --device cuda --amp
```

`./scripts/comp9517 --help` lists every command.

- [Command reference](docs/commands.md)
- [Transfer-learning workflow](docs/transfer_learning.md)
- [Expanding the training set](docs/full_train_subset.md)

## Repository layout

```text
src/data/         datasets, transforms, sampling
src/traditional/  HOG + Random Forest, SIFT + BoVW + SVM
src/scratch/      ResNet18 from scratch
src/transfer/     transfer learning, Grad-CAM
src/evaluation/   metrics, method comparison, robustness
scripts/          data preparation and experiment runners
configs/          experiment settings
data/metadata/    fixed splits and class mapping (no images)
results/          final result tables
demo/             small evaluation example
tests/            automated tests
```

Images and model weights are not included. iNaturalist 2021 is subject to its own terms of use.
