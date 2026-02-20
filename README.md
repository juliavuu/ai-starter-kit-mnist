# AI Starter Kit – MNIST (PyTorch + W&B)

This repository contains a small, reproducible baseline project to train an MNIST digit classifier in **PyTorch**, track experiments with **Weights & 
Biases (W&B)**, and tune hyperparameters using **W&B Sweeps**.

## Dataset
- **MNIST** handwritten digits (0–9), grayscale images, 28×28 pixels  
- Standard split: ~60k train / ~10k test

## Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Results (best run)
Best hyperparameters (via W&B sweep):
- lr = 1e-3 (0.001)
- batch-size = 64
- epochs = 3

Final run metrics:
- test_acc = 0.9780
- test_loss = 0.07046

W&B project: https://wandb.ai/julia_vz/ai-starter-kit-mnist  
Best run: https://wandb.ai/julia_vz/ai-starter-kit-mnist/runs/smv23jsi 


