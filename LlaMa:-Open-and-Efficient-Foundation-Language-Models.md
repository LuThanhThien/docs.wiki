## Summary
- Llama 1.0 open-sourced model trained on public dataset with state-of-the-art performance, relatively comparitive with other close-source models (e.g. GPT-3 175B, Chinchilla-70B, PaLM-540B)
- Proved "[Chinchilla Scaling Law](https://arxiv.org/pdf/2203.15556)" that: The best performances are not achieved by the largest models, but by smaller models trained on more data, names bracket are models the architecture inspired from:
- Modifications of Transformer architecture:
  1. Pre-norm [GPT3]: improve training stability, use [RMSNorm ](https://arxiv.org/pdf/1910.07467)
  2. SwiGLU activation [PaLM]: improve performance, replace ReLU by [SwiGLU](https://arxiv.org/pdf/2002.05202)
  3. Rotary Embedding [GPTNeo]: replace absolute positional embedding by [RoPE](https://arxiv.org/pdf/2104.09864)
- Efficient implementation:
  1. Reduce memory usage and runtime: casual multi-head attention, not storing attention weight and not computing key/query scores that are masked
  2. Improve training efficiency: reduced recomputed activations during backwarding with checkpointing (https://arxiv.org/pdf/2205.05198)
- Main results:
  1. Zero-shot: textual description of task + test example, model generates the answers.
  2. Few-shot: textual description of task + test example + few answers of example tasks (1 to 64), model generates the answers.
  - Common sense reasoning: Llama-13B outperforms GPT-3 despite 10x smaller
 - Future works: finetuning these models on instructions lead to promising results