# FaceGuard — CyberAI Security Assessment (ELE8100)

Coursework submission for **ELE8100 CyberAI** by **Trun Raj Pal** (Student ID: 40498374).

This repository contains two Jupyter notebooks that build and evaluate **FaceGuard**, a CNN-based face recognition system, then perform a full **Red Team / Blue Team** security assessment on it.

## Overview

| Notebook | Focus |
|----------|-------|
| [`CW1_TrunRajPal.ipynb`](CW1_TrunRajPal.ipynb) | Design, train, and evaluate the FaceGuard CNN; implement access control via `check_access` |
| [`CW2_TrunRajPal.ipynb`](CW2_TrunRajPal.ipynb) | Red Team attacks (model stealing, FGSM/PGD, transferability) and Blue Team defence (adversarial training) |

### CW1 — Face Recognition System

- **Task 1:** Design and justify the `FaceGuardCNN` architecture (3 conv blocks + FC head, 40-class output)
- **Task 2:** Train on the Augmented Olivetti Faces dataset; evaluate on a held-out test set
- **Task 3:** Implement `check_access` for identity-based access control with an authorised ID whitelist

**Result:** 98.25% test accuracy on 40 identity classes.

### CW2 — Security Assessment

- **Task 1:** Rebuild and persist the victim model (`faceguard_victim.pth`)
- **Task 2 (Red Team):** Black-box model stealing via label queries → train `ProxyCNN` surrogate (99.25% test accuracy)
- **Task 3 (Red Team):** White-box FGSM and PGD adversarial attacks on the proxy; targeted CEO impersonation attack
- **Task 4 (Red Team):** Transferability — proxy-crafted perturbations evaluated directly on the victim
- **Task 5 (Blue Team):** PGD-based adversarial training to produce `Robust_FaceGuard`; robustness verification

## Dataset

Images are downloaded automatically at runtime via [KaggleHub](https://github.com/Kaggle/kagglehub):

- **Dataset:** [Olivetti Faces Augmented](https://www.kaggle.com/datasets/martininf1n1ty/olivetti-faces-augmented-dataset) (`martininf1n1ty/olivetti-faces-augmented-dataset`)
- **Size:** 2,000 grayscale images (64×64), 40 classes
- **Split:** 80% train / 10% validation / 20% test (stratified)

## Requirements

- Python 3.9+
- PyTorch (MPS / CUDA / CPU supported)
- NumPy, Matplotlib, scikit-learn, kagglehub

Install dependencies:

```bash
pip install torch numpy matplotlib scikit-learn kagglehub jupyter
```

> **Note:** KaggleHub may require Kaggle API credentials for first-time dataset download. See the [Kaggle API documentation](https://github.com/Kaggle/kaggle-api).

## Usage

1. Clone this repository.
2. Open the desired notebook in Jupyter Lab / Jupyter Notebook / VS Code.
3. Run cells sequentially from top to bottom.

```bash
jupyter notebook CW1_TrunRajPal.ipynb   # Build FaceGuard
jupyter notebook CW2_TrunRajPal.ipynb   # Security assessment
```

CW2 assumes the same environment setup as CW1 and retrains the victim model from scratch within the notebook. Running CW2 will also save model weights (e.g. `faceguard_victim.pth`) in the working directory.

## Architecture

**FaceGuardCNN** (victim model):

```
Input (1×64×64)
  → Conv(32) → ReLU → MaxPool
  → Conv(64) → ReLU → MaxPool
  → Conv(128) → ReLU → MaxPool
  → Flatten → FC(512) → Dropout(0.4) → ReLU → FC(40)
```

**ProxyCNN** (stolen surrogate — deliberately different architecture with BatchNorm and wider channels) is used for white-box attack crafting in CW2.

## Key Results (CW2)

| Stage | Metric |
|-------|--------|
| Victim (FaceGuard) | 98.25% clean test accuracy |
| Proxy (stolen) | 99.25% clean test accuracy via 1,600 black-box label queries |
| Adversarial attacks | PGD reduces proxy accuracy to ~0% at ε ≥ 0.05 |
| Transferability | Proxy-crafted attacks successfully fool the victim |
| Adversarial training | Robust accuracy improved ~7× at ε = 0.05 with no clean accuracy cost |

## Project Structure

```
.
├── CW1_TrunRajPal.ipynb    # Coursework 1 — CNN design, training, access control
├── CW2_TrunRajPal.ipynb    # Coursework 2 — Red/Blue team security assessment
└── README.md
```

## AI Usage Declaration

Both notebooks include a declaration on the use of AI-assisted tools (ChatGPT in CW1; Claude in CW2) for guidance, debugging, and coursework support. All architectural decisions, analyses, and interpretations are the author's own work.

## Author

**Trun Raj Pal** — Student ID: 40498374  
Module: ELE8100 CyberAI

## License

Academic coursework submission. Contact the author before reuse or redistribution.
