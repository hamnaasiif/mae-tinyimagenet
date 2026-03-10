Masked Autoencoder (MAE) for Self-Supervised Image Representation Learning
Project Overview

This project implements a Masked Autoencoder (MAE) for self-supervised image representation learning using TinyImageNet.

The goal is to train a model that reconstructs images when 75% of the patches are masked. The model learns meaningful visual representations by predicting missing parts of images.

The architecture follows the asymmetric transformer-based encoder-decoder design proposed in the MAE paper.

Architecture

The system consists of two main components.

Encoder (Large Vision Transformer)

Configuration:

Parameter	Value
Model	ViT-Base (B/16)
Patch Size	16×16
Image Size	224×224
Hidden Dimension	768
Transformer Layers	12
Attention Heads	12
Parameters	~86M

Encoder behavior:

Accepts only 25% visible patches

Mask tokens are NOT passed to encoder

Adds positional embeddings

Produces latent representation for visible patches

Decoder (Lightweight Vision Transformer)

Configuration:

Parameter	Value
Model	ViT-Small (S/16)
Patch Size	16×16
Hidden Dimension	384
Transformer Layers	12
Attention Heads	6
Parameters	~22M

Decoder behavior:

Inputs:

Encoder latent tokens

Learnable mask tokens

Output:

Full sequence reconstruction

Pixel-level image reconstruction

Dataset

Dataset used:

TinyImageNet

Dataset link:

https://www.kaggle.com/datasets/akash2sharma/tiny-imagenet

Dataset statistics:

Split	Images
Train	100,000
Validation	10,000
Patchification & Masking

Each image is processed as follows:

Image size: 224 × 224

Patch size: 16 × 16

Total patches:

224 / 16 = 14
14 × 14 = 196 patches

Masking strategy:

Type	Count
Visible patches	49 (25%)
Masked patches	147 (75%)

The encoder receives only visible patches.

Training Setup

Loss Function

Mean Squared Error (MSE)

Loss is computed only on masked patches.

Visible patches are ignored.

Optimizer

AdamW

Learning Rate Scheduler

Cosine Learning Rate Scheduler

Training Techniques

To fit within Kaggle T4 GPUs:

Mixed Precision Training (torch.cuda.amp)

Batch size: 32–64

Weight decay

Gradient scaling

Model Statistics
Total Parameters: 107.5M

Training resumed from checkpoint:

Resuming from epoch 2
Best validation loss: 0.5184
Training epochs: 2 → 24
Training Results
Reconstruction Loss

Training and validation loss decrease steadily across epochs.

(Insert loss graph image here)

Reconstruction Examples

Example outputs:

Original → Masked → Reconstruction

(Insert reconstruction image here)

The model successfully reconstructs the missing image patches even when 75% of the input is masked.

Quantitative Evaluation

Evaluation metrics:

Metric	Score
PSNR	23.08 dB
SSIM	0.6663

These results show that the model learns meaningful visual representations from partially visible images.

Visualization

The project includes a visualization module that shows:

Original Image

Masked Input (75% removed)

Model Reconstruction

This helps qualitatively evaluate the model performance.

Gradio Web App

The project also includes a Gradio application.

Features:

Upload an image

Select masking ratio

View reconstructed output in real-time

Example workflow:

Input Image → Masking → MAE Reconstruction
How to Run
Install dependencies
pip install -r requirements.txt
Train Model

Run the notebook:

notebooks/mae_training.ipynb
Run the Web App
python app/gradio_app.py

Then open:

http://localhost:7860
Results Summary
Component	Value
Dataset	TinyImageNet
Mask Ratio	75%
Total Parameters	107.5M
PSNR	23.08 dB
SSIM	0.6663
Technologies Used

PyTorch

Vision Transformers

Self-Supervised Learning

Kaggle GPU (T4 ×2)

Gradio

Author

Hamna Asif, Hafsa Tanveer
Bachelor of Computer Science
FAST NUCES (CFD Campus)

