# Flowers Transfer Learning

Jupyter Notebook project to explore the concepts of transfer learning using a dataset of 102 species of flowers

## Dataset

**Oxford 102 Flowers**
- 8,189 images across **102 flower categories**
- Split: Train / Validation / Test
- Loaded directly via `torchvision.datasets.Flowers102`

## Models

| Model | Backbone | Unfrozen Layers |
|---|---|---|
| ResNet50 | Residual Networks | None (frozen) |
| DenseNet121 | Densely Connected CNNs | None (frozen) |
| EfficientNet-B0 | Compound Scaled CNNs | None (frozen) |
| ResNet50-FT | Residual Networks | `layer4` |
| EfficientNet-B0-FT | Compound Scaled CNNs | `features[6–8]` |

## Results

| Model | Test Accuracy |
|---|---|
| DenseNet121 | 81.67% |
| ResNet50 | 81.43% |
| EfficientNet-B0 | 83.82% |
| ResNet50-FT | 89.82% |
| EfficientNet-B0-FT | 86.78% |

## Requirements

python
torch
torchvision
matplotlib
numpy
jupyter