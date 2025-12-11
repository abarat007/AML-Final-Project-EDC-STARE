# EfficientNet-B3 Transfer Learning for Fundus Eye Disease Classification

This project explores how different transfer-learning strategies with EfficientNet-B3 affect performance on eye-disease classification from retinal fundus images. We first train a baseline CNN and a two-stage EfficientNet-B3 model on the **Eye Diseases Classification (EDC)** dataset (4-way multi-class: normal, cataract, glaucoma, diabetic retinopathy). We then transfer EfficientNet-B3 to the much smaller **STARE** dataset (multi-label) under three different protocols and compare them to a simple prevalence-random baseline.

## Project Goals

- Validate a simple CNN and an EfficientNet-B3 baseline on the EDC dataset.  
- Implement **two-stage training** for EfficientNet-B3:
  - **Stage 1:** freeze the backbone, train only the new head with a higher learning rate.
  - **Stage 2:** unfreeze the backbone, fine-tune the entire model with a lower learning rate.
- Study transfer to STARE with three EfficientNet-B3 variants:
  1. **Experiment 1 – EfficientNet-B3 trained directly on STARE** (ImageNet → STARE).
  2. **Experiment 2 – Fundus-finetuned backbone transfer** (use EDC-finetuned backbone + new STARE head).
  3. **Experiment 3 – Backbone + hidden layer transfer** (reuse EDC backbone + hidden layer, train new classifier).
- Compare all models to a **prevalence-random baseline** using macro-F1, micro-F1, and samples-F1.

## Key Results (STARE)

| Model / Experiment                                | Macro F1 | Micro F1 | Samples F1 |
|---------------------------------------------------|----------|----------|------------|
| Prevalence-random baseline                        | 0.15     | 0.18     | 0.11       |
| (1) EfficientNet-B3 trained directly on STARE     | **0.34** | **0.40** | **0.37**   |
| (2) Fundus-finetuned backbone transfer            | 0.27     | 0.29     | 0.29       |
| (3) Backbone + hidden layer transfer (new head)   | 0.19     | 0.30     | 0.22       |

Main takeaway: in this small-data regime, **training EfficientNet-B3 directly on STARE with two-stage fine-tuning outperforms the variants that reuse EDC-finetuned weights**, despite the extra fundus pre-training.


## Acknowledgements

- Eye Diseases Classification dataset (Kaggle).  
- STARE retinal image database.  
- EfficientNet-B3 architecture (Tan & Le, ICML 2019).
