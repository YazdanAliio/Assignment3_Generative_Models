# Deep Learning Assignment 3 – Creative Deep Generative Models

## Student Information
- Name: Chaudhry Yazdan Ali Haider
- Program: BS \ CS
- Course: Deep Learning
-reg id: 55027



## Project Overview
This project implements deep generative models for image synthesis using Generative Adversarial Networks (GANs). A baseline GAN and an improved Conditional GAN (cGAN) were developed and evaluated on the FashionMNIST dataset.

## Models Implemented
- Baseline GAN
- Conditional GAN with class label conditioning

## Dataset
- FashionMNIST
- 28×28 grayscale images
- 10 fashion categories

## Tools & Libraries
- Python
- PyTorch
- torchvision
- matplotlib
- numpy
- pytorch-fid

## How to Run the Project
1. Open the notebook `Assignment3_Conditional_GAN_FashionMNIST.ipynb`
2. Run all cells from top to bottom
3. Generated images will be saved in `real_images/` and `fake_images/`
4. FID score will be printed after evaluation

## Results
- Conditional GAN produces more coherent and class-consistent images
- Latent space interpolation shows smooth transitions
- Achieved FID score: 235.36

## Creative Extension
The Conditional GAN enables class-conditioned image generation, allowing controlled synthesis of specific fashion categories. This approach can be used for data augmentation and dataset balancing.

## Acknowledgment
Claude AI was used as a secondary assistant for explanation refinement and architectural validation. All implementation and experimentation were performed independently.
