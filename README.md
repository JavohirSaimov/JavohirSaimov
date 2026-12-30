<div align="center">

![Javohir Saimov — AI Engineering portfolio](assets/ai-engineering-banner.png)

**AI Engineering · Language Models · Deep Learning**

</div>

I build language models from first principles and document how they work, from tokenization and gradient calculations to GPU training, inference, and evaluation. My projects emphasize transparent implementations, reproducible experiments, and measurable results.

## Featured project

### [MicroGPT from Scratch](https://github.com/JavohirSaimov/microgpt-from-scratch)

A modern decoder-only Transformer built with PyTorch and trained from random initialization on an NVIDIA RTX 5060 Laptop GPU.

| Model size | Training targets | Validation perplexity |
| :---: | :---: | :---: |
| **13.78M** parameters | **6.14M** tokens | **12.33** |

- Implemented **RoPE, RMSNorm, SwiGLU**, causal multi-head attention, and byte-level BPE.
- Trained with BF16 mixed precision, AdamW, and a reproducible train/validation pipeline.
- Added KV-cached inference, full validation, Gradio playground, automated tests, and exported weights.

[![MicroGPT training and validation curves](https://raw.githubusercontent.com/JavohirSaimov/microgpt-from-scratch/main/benchmarks/modern-14m-training.png)](https://github.com/JavohirSaimov/microgpt-from-scratch#modern-14m-results)

[Source code](https://github.com/JavohirSaimov/microgpt-from-scratch) · [Architecture](https://github.com/JavohirSaimov/microgpt-from-scratch/blob/main/docs/architecture.md) · [Model card](https://github.com/JavohirSaimov/microgpt-from-scratch/blob/main/MODEL_CARD.md) · [Pretrained weights](https://github.com/JavohirSaimov/microgpt-from-scratch/releases/tag/v0.2.0)

## Foundations

### [Neural Network from Scratch](https://github.com/JavohirSaimov/neural-network-from-scratch)

A character-level neural network implemented manually in Python. Includes embeddings, dense layers, ReLU, softmax, cross-entropy, forward propagation, backpropagation, and gradient descent.

The project explores the mathematics behind neural networks as a foundation for modern deep learning.

## Technical focus

| Area | Tools and concepts |
| --- | --- |
| Programming &amp; ML | Python, PyTorch, NumPy |
| LLM architecture | Transformer blocks, attention, positional encoding, tokenization |
| Model training | CUDA, BF16, AdamW, checkpoints, learning-rate schedules |
| Evaluation &amp; inference | Cross-entropy, perplexity, sampling, KV cache, benchmarks |
| Engineering workflow | Git, GitHub Actions, pytest, Gradio, Matplotlib |

## Interests

- Small and efficient language models
- Transformer architecture and inference optimization
- Reproducible deep learning research and multilingual tokenization

<sub>Explore the repositories below for code, model artifacts, experiment logs, and implementation details.</sub>
