# Multimodal Text-to-Image Generation using CLIP-Guided WGAN

## Overview
This project implements a multimodal generative system for text-to-image synthesis by combining a Wasserstein GAN (WGAN) with CLIP-based semantic alignment. The system leverages pretrained CLIP embeddings to guide the generator, ensuring semantic consistency between textual prompts and generated images.

The model is designed to learn joint representations across text and image modalities, enabling controlled image generation conditioned on natural language input.

## Features
- **CLIP-Guided Generation:** Uses CLIP embeddings to align generated images with textual prompts.
- **Wasserstein GAN (WGAN):** Employs WGAN for stable adversarial training.
- **Exponential Moving Average (EMA):** Applies EMA to generator weights for improved training stability and image quality.
- **Transfer Learning:** Leverages pretrained CLIP models for semantic guidance.
- **Multimodal Learning:** Learns joint representations of text and image data.
- **End-to-End PyTorch Implementation:** Supports architecture tuning and loss balancing for optimized convergence.

## Technologies
- PyTorch
- GANs (WGAN)
- CLIP
- Multimodal Learning
- Transfer Learning
- Computer Vision

## References
Wasserstein GAN
CLIP: Connecting Text and Images
PyTorch Documentation