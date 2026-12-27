# 25. ML training & inference

Fine-tuning, TRL, PyTorch Lightning, GPU inference serving.

**109 unique / 115 files** · [back to index](../SKILLS.md)

## post — 8

| skill | description |
|---|---|
| [`post-training-grpo-rl-training`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-grpo-rl-training/SKILL.md) | Expert guidance for GRPO/RL fine-tuning with TRL for reasoning and task-specific model training |
| [`post-training-miles`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-miles/SKILL.md) | Provides guidance for enterprise-grade RL training using miles, a production-ready fork of slime. Use when training large MoE models with FP8/INT4, ne |
| [`post-training-openrlhf`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-openrlhf/SKILL.md) | High-performance RLHF framework with Ray+vLLM acceleration. Use for PPO, GRPO, RLOO, DPO training of large models (7B-70B+). Built on Ray, vLLM, ZeRO- |
| [`post-training-simpo`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-simpo/SKILL.md) | Simple Preference Optimization for LLM alignment. Reference-free alternative to DPO with better performance (+6.4 points on AlpacaEval 2.0). No refere |
| [`post-training-slime`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-slime/SKILL.md) | Provides guidance for LLM post-training with RL using slime, a Megatron+SGLang framework. Use when training GLM models, implementing custom data gener |
| [`post-training-torchforge`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-torchforge/SKILL.md) | Provides guidance for PyTorch-native agentic RL using torchforge, Meta's library separating infra from algorithms. Use when you want clean RL abstract |
| [`post-training-trl-fine-tuning`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-trl-fine-tuning/SKILL.md) | Fine-tune LLMs using reinforcement learning with TRL - SFT for instruction tuning, DPO for preference alignment, PPO/GRPO for reward optimization, and |
| [`post-training-verl`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/post-training-verl/SKILL.md) | Provides guidance for training LLMs with reinforcement learning using verl (Volcano Engine RL). Use when implementing RLHF, GRPO, PPO, or other RL alg |

## distributed — 7

| skill | description |
|---|---|
| [`distributed-kv-caching`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/agent-toolkit-for-aws/skills/skills/specialized-skills/database-skills/distributed-kv-caching/SKILL.md) | Sets up a shared L2 KV cache for self-hosted LLM inference on Amazon ElastiCache for Valkey, so GPU servers load prefill KV state over EFA RDMA instea |
| [`distributed-training-accelerate`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-accelerate/SKILL.md) | Simplest distributed training API. 4 lines to add distributed support to any PyTorch script. Unified API for DeepSpeed/FSDP/Megatron/DDP. Automatic de |
| [`distributed-training-deepspeed`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-deepspeed/SKILL.md) | Expert guidance for distributed training with DeepSpeed - ZeRO optimization stages, pipeline parallelism, FP16/BF16/FP8, 1-bit Adam, sparse attention |
| [`distributed-training-megatron-core`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-megatron-core/SKILL.md) | Trains large language models (2B-462B parameters) using NVIDIA Megatron-Core with advanced parallelism strategies. Use when training models >1B parame |
| [`distributed-training-pytorch-fsdp`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-pytorch-fsdp/SKILL.md) | Expert guidance for Fully Sharded Data Parallel training with PyTorch FSDP - parameter sharding, mixed precision, CPU offloading, FSDP2 |
| [`distributed-training-pytorch-lightning`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-pytorch-lightning/SKILL.md) | High-level PyTorch framework with Trainer class, automatic distributed training (DDP/FSDP/DeepSpeed), callbacks system, and minimal boilerplate. Scale |
| [`distributed-training-ray-train`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/distributed-training-ray-train/SKILL.md) | Distributed training orchestration across clusters. Scales PyTorch/TensorFlow/HuggingFace from laptop to 1000s of nodes. Built-in hyperparameter tunin |

## emerging — 6

| skill | description |
|---|---|
| [`emerging-techniques-knowledge-distillation`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-knowledge-distillation/SKILL.md) | Compress large language models using knowledge distillation from teacher to student models. Use when deploying smaller models with retained performanc |
| [`emerging-techniques-long-context`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-long-context/SKILL.md) | Extend context windows of transformer models using RoPE, YaRN, ALiBi, and position interpolation techniques. Use when processing long documents (32k-1 |
| [`emerging-techniques-model-merging`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-model-merging/SKILL.md) | Merge multiple fine-tuned models using mergekit to combine capabilities without retraining. Use when creating specialized models by blending domain-sp |
| [`emerging-techniques-model-pruning`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-model-pruning/SKILL.md) | Reduce LLM size and accelerate inference using pruning techniques like Wanda and SparseGPT. Use when compressing models without retraining, achieving  |
| [`emerging-techniques-moe-training`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-moe-training/SKILL.md) | Train Mixture of Experts (MoE) models using DeepSpeed or HuggingFace. Use when training large-scale models with limited compute (5× cost reduction vs  |
| [`emerging-techniques-speculative-decoding`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/emerging-techniques-speculative-decoding/SKILL.md) | Accelerate LLM inference using speculative decoding, Medusa multiple heads, and lookahead decoding techniques. Use when optimizing inference speed (1. |

## optimization — 6

| skill | description |
|---|---|
| [`optimization-awq`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-awq/SKILL.md) | Activation-aware weight quantization for 4-bit LLM compression with 3x speedup and minimal accuracy loss. Use when deploying large models (7B-70B) on  |
| [`optimization-bitsandbytes`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-bitsandbytes/SKILL.md) | Quantizes LLMs to 8-bit or 4-bit for 50-75% memory reduction with minimal accuracy loss. Use when GPU memory is limited, need to fit larger models, or |
| [`optimization-flash-attention`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-flash-attention/SKILL.md) | Optimizes transformer attention with Flash Attention for 2-4x speedup and 10-20x memory reduction. Use when training/running transformers with long se |
| [`optimization-gguf`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-gguf/SKILL.md) | GGUF format and llama.cpp quantization for efficient CPU/GPU inference. Use when deploying models on consumer hardware, Apple Silicon, or when needing |
| [`optimization-gptq`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-gptq/SKILL.md) | Post-training 4-bit quantization for LLMs with minimal accuracy loss. Use for deploying large models (70B, 405B) on consumer GPUs, when you need 4× me |
| [`optimization-hqq`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/optimization-hqq/SKILL.md) | Half-Quadratic Quantization for LLMs without calibration data. Use when quantizing models to 4/3/2-bit precision without needing calibration datasets, |

## model — 5

| skill | description |
|---|---|
| [`model-architecture-litgpt`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/model-architecture-litgpt/SKILL.md) | Implements and trains LLMs using Lightning AI's LitGPT with 20+ pretrained architectures (Llama, Gemma, Phi, Qwen, Mistral). Use when need clean model |
| [`model-architecture-mamba`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/model-architecture-mamba/SKILL.md) | State-space model with O(n) complexity vs Transformers' O(n²). 5× faster inference, million-token sequences, no KV cache. Selective SSM with hardware- |
| [`model-architecture-nanogpt`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/model-architecture-nanogpt/SKILL.md) | Educational GPT implementation in ~300 lines. Reproduces GPT-2 (124M) on OpenWebText. Clean, hackable code for learning transformers. By Andrej Karpat |
| [`model-architecture-rwkv`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/model-architecture-rwkv/SKILL.md) | RNN+Transformer hybrid with O(n) inference. Linear time, infinite context, no KV cache. Train like GPT (parallel), infer like RNN (sequential). Linux  |
| [`model-architecture-torchtitan`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/model-architecture-torchtitan/SKILL.md) | Provides PyTorch-native distributed LLM pretraining using torchtitan with 4D parallelism (FSDP2, TP, PP, CP). Use when pretraining Llama 3.1, DeepSeek |

## fine — 4

| skill | description |
|---|---|
| [`fine-tuning-axolotl`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/fine-tuning-axolotl/SKILL.md) | Expert guidance for fine-tuning LLMs with Axolotl - YAML configs, 100+ models, LoRA/QLoRA, DPO/KTO/ORPO/GRPO, multimodal support |
| [`fine-tuning-llama-factory`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/fine-tuning-llama-factory/SKILL.md) | Expert guidance for fine-tuning LLMs with LLaMA-Factory - WebUI no-code, 100+ models, 2/3/4/5/6/8-bit QLoRA, multimodal support |
| [`fine-tuning-peft`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/fine-tuning-peft/SKILL.md) | Parameter-efficient fine-tuning for LLMs using LoRA, QLoRA, and 25+ methods. Use when fine-tuning large models (7B-70B) with limited GPU memory, when  |
| [`fine-tuning-unsloth`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/fine-tuning-unsloth/SKILL.md) | Expert guidance for fast fine-tuning with Unsloth - 2-5x faster training, 50-80% less memory, LoRA/QLoRA optimization |

## inference — 4

| skill | description |
|---|---|
| [`inference-serving-llama-cpp`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/inference-serving-llama-cpp/SKILL.md) | Runs LLM inference on CPU, Apple Silicon, and consumer GPUs without NVIDIA hardware. Use for edge deployment, M1/M2/M3 Macs, AMD/Intel GPUs, or when C |
| [`inference-serving-sglang`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/inference-serving-sglang/SKILL.md) | Fast structured generation and serving for LLMs with RadixAttention prefix caching. Use for JSON/regex outputs, constrained decoding, agentic workflow |
| [`inference-serving-tensorrt-llm`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/inference-serving-tensorrt-llm/SKILL.md) | Optimizes LLM inference with NVIDIA TensorRT for maximum throughput and lowest latency. Use for production deployment on NVIDIA GPUs (A100/H100), when |
| [`inference-serving-vllm`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/inference-serving-vllm/SKILL.md) | Serves LLMs with high throughput using vLLM's PagedAttention and continuous batching. Use when deploying production LLM APIs, optimizing inference lat |

## mechanistic — 4

| skill | description |
|---|---|
| [`mechanistic-interpretability-nnsight`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mechanistic-interpretability-nnsight/SKILL.md) | Provides guidance for interpreting and manipulating neural network internals using nnsight with optional NDIF remote execution. Use when needing to ru |
| [`mechanistic-interpretability-pyvene`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mechanistic-interpretability-pyvene/SKILL.md) | Provides guidance for performing causal interventions on PyTorch models using pyvene's declarative intervention framework. Use when conducting causal  |
| [`mechanistic-interpretability-saelens`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mechanistic-interpretability-saelens/SKILL.md) | Provides guidance for training and analyzing Sparse Autoencoders (SAEs) using SAELens to decompose neural network activations into interpretable featu |
| [`mechanistic-interpretability-transformer-lens`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mechanistic-interpretability-transformer-lens/SKILL.md) | Provides guidance for mechanistic interpretability research using TransformerLens to inspect and manipulate transformer internals via HookPoints and a |

## multimodal — 4

| skill | description |
|---|---|
| [`multimodal-blip-2`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/multimodal-blip-2/SKILL.md) | Vision-language pre-training framework bridging frozen image encoders and LLMs. Use when you need image captioning, visual question answering, image-t |
| [`multimodal-clip`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/multimodal-clip/SKILL.md) | OpenAI's model connecting vision and language. Enables zero-shot image classification, image-text matching, and cross-modal retrieval. Trained on 400M |
| [`multimodal-llava`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/multimodal-llava/SKILL.md) | Large Language and Vision Assistant. Enables visual instruction tuning and image-based conversations. Combines CLIP vision encoder with Vicuna/LLaMA l |
| [`multimodal-whisper`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/multimodal-whisper/SKILL.md) | OpenAI's general-purpose speech recognition model. Supports 99 languages, transcription, translation to English, and language identification. Six mode |

## evaluation — 3

| skill | description |
|---|---|
| [`evaluation-bigcode-evaluation-harness`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/evaluation-bigcode-evaluation-harness/SKILL.md) | Evaluates code generation models across HumanEval, MBPP, MultiPL-E, and 15+ benchmarks with pass@k metrics. Use when benchmarking code models, compari |
| [`evaluation-lm-evaluation-harness`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/evaluation-lm-evaluation-harness/SKILL.md) | Evaluates LLMs across 60+ academic benchmarks (MMLU, HumanEval, GSM8K, TruthfulQA, HellaSwag). Use when benchmarking model quality, comparing models,  |
| [`evaluation-nemo-evaluator`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/evaluation-nemo-evaluator/SKILL.md) | Evaluates LLMs across 100+ benchmarks from 18+ harnesses (MMLU, HumanEval, GSM8K, safety, VLM) with multi-backend execution. Use when needing scalable |

## infrastructure — 3

| skill | description |
|---|---|
| [`infrastructure-lambda-labs`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/infrastructure-lambda-labs/SKILL.md) | Reserved and on-demand GPU cloud instances for ML training and inference. Use when you need dedicated GPU instances with simple SSH access, persistent |
| [`infrastructure-modal`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/infrastructure-modal/SKILL.md) | Serverless GPU cloud platform for running ML workloads. Use when you need on-demand GPU access without infrastructure management, deploying ML models  |
| [`infrastructure-skypilot`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/infrastructure-skypilot/SKILL.md) | Multi-cloud orchestration for ML workloads with automatic cost optimization. Use when you need to run training or batch jobs across multiple clouds, l |

## mlops — 3

| skill | description |
|---|---|
| [`mlops-mlflow`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mlops-mlflow/SKILL.md) | Track ML experiments, manage model registry with versioning, deploy models to production, and reproduce experiments with MLflow - framework-agnostic M |
| [`mlops-tensorboard`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mlops-tensorboard/SKILL.md) | Visualize training metrics, debug models with histograms, compare experiments, visualize model graphs, and profile performance with TensorBoard - Goog |
| [`mlops-weights-and-biases`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/mlops-weights-and-biases/SKILL.md) | Track ML experiments with automatic logging, visualize training in real-time, optimize hyperparameters with sweeps, and manage model registry with W&B |

## transformers — 3

| skill | description |
|---|---|
| [`transformers`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/transformers/SKILL.md) | This skill should be used when working with pre-trained transformer models for natural language processing, computer vision, audio, or multimodal task |
| [`transformers`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/transformers/SKILL.md) | Hugging Face Transformers for loading Hub models, running pipeline inference, text generation, and Trainer fine-tuning on NLP, vision, audio, and mult |
| [`transformers-js`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/transformers-js/SKILL.md) | Use Transformers.js to run state-of-the-art machine learning models directly in JavaScript/TypeScript. Supports NLP (text classification, translation, |

## mle — 3

| skill | description |
|---|---|
| [`mle-workflow`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/.agents/skills/mle-workflow/SKILL.md) | Production machine-learning engineering workflow for data contracts, reproducible training, model evaluation, deployment, monitoring, and rollback. Us |
| [`mle-workflow`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/.kiro/skills/mle-workflow/SKILL.md) | Production machine-learning engineering workflow for data contracts, reproducible training, model evaluation, deployment, monitoring, and rollback. Us |
| [`mle-workflow`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/pi/core/skills/mle-workflow/SKILL.md) ×3 | Production machine-learning engineering workflow for data contracts, reproducible training, model evaluation, deployment, monitoring, and rollback. Us |

## other — 46

| skill | description |
|---|---|
| [`aeon`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/aeon/SKILL.md) | This skill should be used for time series machine learning tasks including classification, regression, clustering, forecasting, anomaly detection, seg |
| [`aeon`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/aeon/SKILL.md) | This skill should be used for time series machine learning tasks including classification, regression, clustering, forecasting, anomaly detection, seg |
| [`cirq`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/cirq/SKILL.md) | Google quantum computing framework. Use when targeting Google Quantum AI hardware, designing noise-aware circuits, or running quantum characterization |
| [`cost-aware-llm-pipeline`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/pi/core/skills/cost-aware-llm-pipeline/SKILL.md) ×2 | Cost optimization patterns for LLM API usage — model routing by task complexity, budget tracking, retry logic, and prompt caching. Use when LLM spend  |
| [`data-processing-nemo-curator`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/data-processing-nemo-curator/SKILL.md) | GPU-accelerated data curation for LLM training. Supports text/image/video/audio. Features fuzzy deduplication (16× faster), quality filtering (30+ heu |
| [`data-processing-ray-data`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/data-processing-ray-data/SKILL.md) | Scalable data processing for ML workloads. Streaming execution across CPU/GPU, supports Parquet/CSV/JSON/images. Integrates with Ray Train, PyTorch, T |
| [`deep-research-notebooklm`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/deep-research-notebooklm/SKILL.md) | Deep research skill powered by NotebookLM MCP. Conducts structured multi-source research (market analysis, competitive intel, trend analysis, prospect |
| [`foundation-models-on-device`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/pi/core/skills/foundation-models-on-device/SKILL.md) ×2 | Apple FoundationModels framework for on-device LLM — text generation, guided generation with @Generable, tool calling, and snapshot streaming in iOS 2 |
| [`hf-mem`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/hf-mem/SKILL.md) | Estimate the GPU memory needed to run a Hugging Face model (weights, KV cache and inference overhead) and whether it fits on given GPUs, without downl |
| [`huggingface-trackio`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/huggingface-trackio/SKILL.md) | Track and visualize ML training experiments with Trackio. Use when logging metrics during training (Python API), firing alerts for training diagnostic |
| [`huggingface-vision-trainer`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/huggingface-vision-trainer/SKILL.md) | Trains and fine-tunes vision models for object detection (D-FINE, RT-DETR v2, DETR, YOLOS), image classification (timm models — MobileNetV3, MobileViT |
| [`ito-training`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/skills/ito-training/SKILL.md) | Inspect the availability of ML training on a completed Itô compute booking and, when the canonical backend becomes available, hand off an explicitly c |
| [`langfuse`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/langfuse/SKILL.md) | Expert in Langfuse - the open-source LLM observability platform. Covers tracing, prompt management, evaluation, datasets, and integration with LangCha |
| [`llm-council`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/dair-academy-plugins/skills/plugins/llm-council/skills/llm-council/SKILL.md) | Orchestrate multiple open-weight LLMs via Fireworks AI to deliberate on queries. Models respond individually, rank each other's responses, then a Chai |
| [`ml-adoption-playbook`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/pi/core/skills/ml-adoption-playbook/SKILL.md) ×2 | End-to-end methodology for AI agents and software engineers to add machine learning algorithms to existing non-ML codebases. Covers problem framing, d |
| [`nmrglue`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/nmrglue/SKILL.md) | Processes calibrated one-dimensional complex NMR free-induction decays with nmrglue into phased spectra, peak candidates, and signed integration regio |
| [`nowait`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/productivity/nowait/SKILL.md) | Implements the NOWAIT technique for efficient reasoning in R1-style LLMs. Use when optimizing inference of reasoning models (QwQ, DeepSeek-R1, Phi4-Re |
| [`observability-langsmith`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/observability-langsmith/SKILL.md) | LLM observability platform for tracing, evaluation, and monitoring. Use when debugging LLM applications, evaluating model outputs against datasets, mo |
| [`observability-phoenix`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/observability-phoenix/SKILL.md) | Open-source AI observability platform for LLM tracing, evaluation, and monitoring. Use when debugging LLM applications with detailed traces, running e |
| [`optimize-for-gpu`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/optimize-for-gpu/SKILL.md) | GPU-accelerates scientific Python on NVIDIA hardware and verifies that the result is correct and faster. Use for CUDA/GPU optimization; CPU-bound NumP |
| [`pennylane`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/pennylane/SKILL.md) | Cross-platform Python library for quantum computing, quantum machine learning, and quantum chemistry. Enables building and training quantum circuits w |
| [`pennylane`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/pennylane/SKILL.md) | Builds and differentiates PennyLane quantum circuits, hybrid PyTorch or JAX models, molecular VQE and QAOA workflows. Use for variational quantum algo |
| [`prompt-engineering-outlines`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/prompt-engineering-outlines/SKILL.md) | Guarantee valid JSON/XML/code structure during generation, use Pydantic models for type-safe outputs, support local models (Transformers, vLLM), and m |
| [`pudu-task-telemetry`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/development/pudu-task-telemetry/SKILL.md) | Measure local AI task latency, token usage, errors and verified outcomes using Pudu AI hardware evidence and installed Ollama models. Use when compari |
| [`pufferlib`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/pufferlib/SKILL.md) | This skill should be used when working with reinforcement learning tasks including high-performance RL training, custom environment development, vecto |
| [`pufferlib`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/pufferlib/SKILL.md) | Version-aware guidance for PufferLib reinforcement-learning environments, vectorization, policies, PuffeRL training, evaluation, and safe checkpoint r |
| [`pytorch-lightning`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/pytorch-lightning/SKILL.md) | Deep learning framework (PyTorch Lightning). Organize PyTorch code into LightningModules, configure Trainers for multi-GPU/TPU, implement data pipelin |
| [`pytorch-lightning`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/pytorch-lightning/SKILL.md) | Deep learning framework (PyTorch Lightning / lightning package). Organize PyTorch code into LightningModules, configure Trainers for multi-GPU/TPU, im |
| [`rag-faiss`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/rag-faiss/SKILL.md) | Facebook's library for efficient similarity search and clustering of dense vectors. Supports billions of vectors, GPU acceleration, and various index  |
| [`rag-sentence-transformers`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/rag-sentence-transformers/SKILL.md) | Framework for state-of-the-art sentence, text, and image embeddings. Provides 5000+ pre-trained models for semantic similarity, clustering, and retrie |
| [`regex-vs-llm-structured-text`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/everything-claude-code/skills/pi/core/skills/regex-vs-llm-structured-text/SKILL.md) ×2 | Decision framework for parsing structured text (quizzes, forms, invoices, receipts, tables) with a hybrid regex-first pipeline — regex extraction hand |
| [`safety-alignment-llamaguard`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/safety-alignment-llamaguard/SKILL.md) | Meta's 7-8B specialized moderation model for LLM input/output filtering. 6 safety categories - violence/hate, sexual content, weapons, substances, sel |
| [`safety-alignment-nemo-guardrails`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/safety-alignment-nemo-guardrails/SKILL.md) | NVIDIA's runtime safety framework for LLM applications. Features jailbreak detection, input/output validation, fact-checking, hallucination detection, |
| [`scikit-learn`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/scikit-learn/SKILL.md) | Machine learning in Python with scikit-learn. Use when working with supervised learning (classification, regression), unsupervised learning (clusterin |
| [`scikit-learn`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/scikit-learn/SKILL.md) | Supports machine learning in Python with scikit-learn. Applies when working with supervised learning (classification, regression), unsupervised learni |
| [`self-hosted-llm-batch-inference`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/agent-toolkit-for-aws/skills/plugins/aws-startup-advisor/skills/self-hosted-llm-batch-inference/SKILL.md) | This skill should be used when a startup without a dedicated ML platform team needs recurring, latency-tolerant offline inference for a self-hosted 1B |
| [`shap`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/shap/SKILL.md) | Model interpretability and explainability using SHAP (SHapley Additive exPlanations). Use this skill when explaining machine learning model prediction |
| [`stable-baselines3`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/stable-baselines3/SKILL.md) | Use this skill for reinforcement learning tasks including training RL agents (PPO, SAC, DQN, TD3, DDPG, A2C, etc.), creating custom Gym environments,  |
| [`stable-baselines3`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/stable-baselines3/SKILL.md) | Trains and evaluates single-agent reinforcement learning with Stable Baselines3 (PPO, SAC, DQN, TD3, DDPG, A2C), Gymnasium custom environments, vector |
| [`timesfm-forecasting`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/timesfm-forecasting/SKILL.md) | Performs zero-shot time-series forecasting with Google's TimesFM, including regular-grid CSV preparation, quantile forecasts, XReg covariates, and hel |
| [`tokenization-huggingface-tokenizers`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/tokenization-huggingface-tokenizers/SKILL.md) | Fast tokenizers optimized for research and production. Rust-based implementation tokenizes 1GB in <20 seconds. Supports BPE, WordPiece, and Unigram al |
| [`tokenization-sentencepiece`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/ai-research/tokenization-sentencepiece/SKILL.md) | Language-independent tokenizer treating text as raw Unicode. Supports BPE and Unigram algorithms. Fast (50k sentences/sec), lightweight (6MB memory),  |
| [`train-sentence-transformers`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/train-sentence-transformers/SKILL.md) | Train or fine-tune sentence-transformers models across `SentenceTransformer` (bi-encoder, dense or static embedding model for retrieval, similarity, c |
| [`trl-training`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/huggingface-skills/skills/skills/trl-training/SKILL.md) | Post-train LLMs with TRL (Transformers Reinforcement Learning) — SFT, DPO, GRPO, KTO, and reward-model training. Use when writing or debugging trainin |
| [`umap-learn`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-code-templates/skills/cli-tool/components/skills/scientific/umap-learn/SKILL.md) | UMAP dimensionality reduction. Fast nonlinear manifold learning for 2D/3D visualization, clustering preprocessing (HDBSCAN), supervised/parametric UMA |
| [`umap-learn`](https://github.com/rchuvilev/vaidelots/blob/main/vibecoding_tg/claude-scientific-skills/skills/skills/umap-learn/SKILL.md) | Applies UMAP-learn to nonlinear dimensionality reduction, 2D/3D embeddings, clustering preprocessing, supervised or semi-supervised UMAP, DensMAP, Ali |

