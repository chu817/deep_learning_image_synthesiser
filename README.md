# Text-to-Image Synthesizer (VAE + GAN + Stable Diffusion)

This project implements a reproducible text-to-image pipeline built around Stable Diffusion, with explicit modules for:
- VAE-based latent encoding/decoding and latent-space experimentation
- GAN-based experiments for realism/stylization (optional, pluggable)
- Personalization/fine-tuning using a small dataset of my own images with hand-written captions

The goal is to generate high-quality images from text prompts and then adapt generations toward a target identity/style using a small curated dataset.

## Features
- Text-to-image generation with reproducible inference settings (seed, steps, scheduler, CFG)
- VAE latent workflow (encode/decode, latent inspection and edits)
- GAN module for realism/stylization experiments (optional)
- Personalization/fine-tuning on custom images + captions
- Colab-friendly notebooks and optional local scripts
- Output saving with prompt/config metadata for experiment tracking

## Tech Stack
- Python, PyTorch
- Hugging Face Diffusers, Transformers, Accelerate
- CUDA (Google Colab or local GPU)
