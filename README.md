# NI-MVI Semestral Work — CAFA 5 Protein Function Prediction

> **Course:** NI-MVI — Machine Learning for Bioinformatics  
> **FIT CTU Prague** · Academic Year 2023/2024  
> **Author:** Ondřej Černý (cernyo14)

---

## Overview

This project tackles the [CAFA 5 Protein Function Prediction](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction) Kaggle competition. The goal is to predict the **Gene Ontology (GO) terms** of a set of proteins — essentially classifying what each protein does biologically. Since a single protein can have multiple functions, this is a **multi-label classification problem** across 1,500 selected GO terms spanning three aspects: Molecular Function (MF), Biological Process (BP), and Cellular Component (CC).

Two neural network architectures are trained on pre-computed protein embeddings: a **Multi-Layer Perceptron (MLP)** and a **1D Convolutional Neural Network (1D CNN)**. Hyperparameters are optimized using the Optuna framework.

> The input data is not included in this repository due to file size constraints. The notebook is therefore non-executable without downloading the data from Kaggle, but all cell outputs are pre-run and visible.

---

## Repository Structure

```
CAFA-5/
├── cafa-5-protein-function-multiple-embedds__1_.ipynb  # Main notebook (outputs included)
└── report.pdf                                          # Full project report
```

---

## Methodology

### Data and Labels
The training set maps protein IDs (`EntryID`) to their annotated GO terms. Out of 40,000+ possible terms, the top **1,500 most frequent** are selected as prediction targets (the competition maximum). Each protein is represented as a binary label vector of length 1,500.

### Protein Embeddings
Rather than working with raw amino acid sequences, three pre-computed transformer-based embeddings are evaluated as input features:

| Embedding | Model | Dimension |
|---|---|---|
| ProtT5 | T5 transformer (Rost Lab) | 1024 |
| ProtBERT | BERT-based protein LM (Rost Lab) | 1024 |
| EMS-2 | ESM-2 protein language model | 1280 |

**ProtT5** yielded the best results and was used for the final submission.

### Model Architectures
Both models share a normalized input layer (size = embedding dimension) and a sigmoid output layer of size 1,500. Binary Cross-Entropy is used as the loss function.

- **MLP:** Multiple fully-connected linear layers with batch normalization and dropout after each layer.
- **1D CNN:** Two convolutional layers each followed by a pooling layer (kernel size = stride = 2), then one hidden linear layer before the output.

### Hyperparameter Optimization
Hyperparameters were tuned using **Optuna** (90 trials for MLP, 40 trials for 1D CNN) within Kaggle's 12-hour session limit. Grid search was also attempted for the MLP but covered fewer combinations.

**Best MLP configuration:** 3 layers × 900 units, ReLU, Adam, batch size 64, dropout 0.1, lr 0.001  
**Best 1D CNN configuration:** Conv channels 8→21, kernel 5, 671 hidden units, GELU/ReLU, Adam+AMSGrad, batch 128, lr 0.005

---

## Results and Limitations

| Model | Binary Accuracy | Kaggle F-measure |
|---|---|---|
| MLP (ProtT5) | 0.9826 | 0.498 |
| 1D CNN (ProtT5) | 0.9819 | — |
| Best competitor (reference) | — | 0.651 |

While binary accuracy is high, the weighted F-measure of 0.498 reflects the difficulty of correctly ranking rare GO terms. The main limiting factors were computational resources (12-hour Kaggle session cap) and the relatively simple "vanilla" architectures. More promising directions include embedding amino acids individually and using RNN or Transformer architectures over the sequence, applying LoRA fine-tuning of a protein language model, or using a KNN similarity approach directly in embedding space.

---

## Getting Started

The notebook requires the competition datasets from Kaggle. Download the following and place them in the working directory:
- `train_terms.tsv` — protein-to-GO-term annotations
- Protein embedding files (ProtT5 / ProtBERT / EMS-2) from the linked Kaggle datasets
- `train_ids.npy` and `train_embeds.npy`

```bash
pip install torch pandas numpy optuna scikit-learn jupyterlab
jupyter lab cafa-5-protein-function-multiple-embedds__1_.ipynb
```

For a full description of the approach and results, see `report.pdf`.
