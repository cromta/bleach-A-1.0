# BleachVibesEclipse AI Model (BVE AI)

This repository contains the BleachVibesEclipse AI model, a fine-tuned language model designed specifically for Bleach-style NPC roleplay inside the BleachVibesEclipse Minecraft mod.

## Model Overview

Name: BVE-TinyLlama-1.1B-BleachRoleplay-Q4KM
Format: GGUF (Q4_K_M quantization)
Size: approximately 0.6–0.7 GB
Context size: 4096 tokens

Capabilities:

* Bleach-style dialogue (Shinigami, Hollow, Zanpakuto spirits)
* NPC roleplay conversations
* Quest generation and interactions
* Immersive world reactions for players
* Fast local inference for Minecraft mod usage

## Requirements

Recommended system requirements for smooth usage:

Minimum: 8 GB RAM
Recommended: 12–16 GB RAM
CPU inference supported (GPU not required)

## Integration

This model is designed to be used with the BleachVibesEclipse Minecraft mod.

The mod can automatically download this model and run it locally using a llama.cpp-based backend.

## Base Model

This model is a fine-tuned derivative of:

TinyLlama 1.1B
https://huggingface.co/TinyLlama/TinyLlama-1.1B

TinyLlama is licensed under the Apache License 2.0.

## Training

The model was fine-tuned using custom datasets focused on:

* Bleach-inspired world logic
* Anime-style dialogue patterns
* NPC behavior and responses
* Roleplay scenarios for game interaction

All training data used was either original content, synthetic/generated content, or general instruction-style data. No copyrighted scripts or direct anime dialogue were used.

## Files

bleach_ai.Q4_K_M.gguf — main model file for inference

## License

This project is released under the Apache License 2.0.

Because it is derived from TinyLlama, it follows the same license.

You are free to use the model commercially, modify it, and distribute it as long as you follow the Apache 2.0 license terms.

## Disclaimer

This project is inspired by the Bleach universe, but it is a fan-made project and is not affiliated with or endorsed by the official Bleach franchise or its creators.

## Author

Created by Cromta / CromtaTech

Part of the BleachVibesEclipse project ecosystem.

## Support

If you enjoy the mod or AI system, you can support development by following the project, sharing it, or contributing ideas and improvements.
