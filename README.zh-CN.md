# 有限样本下的细粒度物种识别

[English](README.md)

500 个外观相近的物种，每类只有 40 张训练图，图像分类模型能做到什么程度？本项目在 [iNaturalist 2021](https://github.com/visipedia/inat_comp/tree/master/2021) 的固定子集上，用同一套数据划分和评测流程，对比了手工特征、从零训练的 CNN 和 ImageNet 迁移学习。

UNSW COMP9517（计算机视觉）课程小组项目，2026 年。

## 结果

所有模型都在同一组 5,000 张测试图上评测（500 类，每类 10 张）。

**有限数据：2 万张训练图**

| 方法 | Top-1 | Top-5 | Macro-F1 |
| --- | ---: | ---: | ---: |
| HOG + 随机森林 | 1.38% | 5.26% | 0.89% |
| SIFT + BoVW + SVM | 2.94% | 8.02% | 2.26% |
| ResNet18 从零训练（100 轮，SGD） | 37.94% | 61.24% | 37.51% |
| ResNet18 预训练，冻结主干 | 53.88% | 76.68% | 53.55% |
| **ResNet18 预训练，全量微调** | **66.24%** | **85.82%** | **66.20%** |

**扩充数据：129,378 张训练图**（已去除损坏和重复图片，两个模型都训练 15 轮）

| 方法 | Top-1 | Top-5 | Macro-F1 |
| --- | ---: | ---: | ---: |
| ResNet18 从零训练 | 64.20% | 84.76% | 64.02% |
| **ResNet18 预训练，全量微调** | **81.58%** | **93.70%** | **81.53%** |

主要结论：

- **数据少时，预训练最关键。** 训练图增加到 6 倍以上后，预训练仍能让 Top-1 高出 17 个百分点。
- **数据增强不是越强越好。** 从零训练时，基础增强把 Top-1 从 22.62% 提高到 31.76%，更强的增强只有 31.44%（均为 30 轮）。
- **模糊是主要短板。** 在噪声、模糊、亮度、JPEG 压缩共 20 种退化条件下，微调模型始终最准，但最强的模糊会让 Top-1 从 66.24% 降到 9.02%。

局限：多数配置只训练了一个随机种子。2 万张和 12.9 万张的从零训练在优化器和轮数上也不同，两者的差距不能全部归因于数据量。

完整表格、消融实验和鲁棒性结果见 [`results/`](results)。

## 我负责的部分

这是 5 人小组项目，我（Kate Su，[@katesu7](https://github.com/katesu7)）负责：

- 从零训练 ResNet18 的完整流程：训练、预测，以及数据增强和优化器的对比实验（[`src/scratch/`](src/scratch)）；
- 把训练集从 2 万张扩充到约 12.9 万张：生成元数据、从官方压缩包中按需提取图片、图像质量扫描与去重（[`scripts/build_full_train_subset.py`](scripts/build_full_train_subset.py)、[`scripts/scan_dataset_quality.py`](scripts/scan_dataset_quality.py)、[说明](docs/full_train_subset.md)）。

基础数据划分、手工特征方法、迁移学习与 Grad-CAM、评测与鲁棒性框架由组员完成，详见[贡献者](https://github.com/katesu7/Fourleaf_9517_Project/graphs/contributors)和提交记录。

## 快速开始

需要 Python 3.11 和 [`uv`](https://docs.astral.sh/uv/)。

```bash
./scripts/bootstrap.sh
source .venv/bin/activate
./scripts/comp9517 check-environment
./scripts/comp9517 test
```

`./scripts/comp9517 --help` 会列出所有命令。训练命令、不依赖数据集的评测示例和目录结构见[英文说明](README.md#quick-start)。

仓库不包含图片和模型权重。iNaturalist 2021 数据集须遵守其自身的使用条款。
