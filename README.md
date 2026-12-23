# Awesome LLM Cost Optimisation

A curated list of open source tools, data and papers for making large language models cheaper to run per useful result: caching, compression, distillation, quantisation, efficient serving and cost tracking.

Running an LLM application costs money on every request, either in API fees per token or in GPU time for a self-hosted model. Most of that spend can be cut without making answers worse. Repeated questions can be answered from a cache. Long prompts can be compressed. A task that a large model handles well can often be handed to a smaller, distilled or quantised model. A serving engine with better batching and memory use gets more answers out of the same GPU. None of this helps unless you can see what you spend, so the list also covers token counting, price data and cost tracking. A useful way to think about the goal is **goodput**: the number of *successful* answers per unit of cost or time, rather than raw tokens per second. Requests that fail, time out or need a retry are paid for but deliver nothing. This list collects open projects and papers that raise goodput or lower the cost of each good answer.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" or "(maintained by the list authors' affiliates)" are disclosed in [Disclosure](#disclosure). For gateways and routers that send each request to a cheaper model, see the companion list [Awesome LLM Gateways](https://github.com/goodput-dev/awesome-llm-gateways).

## Contents

- [Caching](#caching)
- [Prompt and context compression](#prompt-and-context-compression)
- [Distillation](#distillation)
- [Quantisation](#quantisation)
- [Efficient serving](#efficient-serving)
- [Token counting and price data](#token-counting-and-price-data)
- [Cost tracking and observability](#cost-tracking-and-observability)
- [Papers](#papers)
- [Related lists](#related-lists)

## Caching

- [EmbedCache](https://github.com/Skelf-Research/embedcache) - Rust library and REST API that generates text embeddings locally and caches the results so they are not recomputed (maintained by the list authors' affiliates).
- [GPTCache](https://github.com/zilliztech/GPTCache) - Semantic cache for LLM responses that returns a stored answer when a new query is similar enough to an earlier one.
- [LMCache](https://github.com/LMCache/LMCache) - KV cache layer for vLLM and SGLang that stores and reuses attention caches across requests and servers, cutting time to first token.
- [Mooncake](https://github.com/kvcache-ai/Mooncake) - KV-cache-centric serving architecture with a distributed KV cache store and transfer engine, used with vLLM and SGLang.
- [RedisVL](https://github.com/redis/redis-vl-python) - Python client for Redis as a vector database, including a semantic cache for LLM responses.

## Prompt and context compression

- [Claude Limit Saver](https://github.com/aaqilmohamedkt/claude-limit-saver) - Zero-dependency Rust CLI that compresses LLM prompts and context locally, estimates tokens, dedupes logs, compacts JSON, and tracks usage budgets, with no network or API key required.
- [KVPress](https://github.com/NVIDIA/kvpress) - Library of KV cache compression methods for Hugging Face transformers, for long contexts on less memory.
- [LLMLingua](https://github.com/microsoft/LLMLingua) - Prompt compression methods (LLMLingua, LongLLMLingua, LLMLingua-2) that remove low-information tokens before a prompt is sent to a model.

## Distillation

- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for programming language models whose optimisers can tune prompts or fine-tune a smaller model to replace a larger one.
- [lmdistill](https://github.com/goodput-dev/lmdistill) - Research framework that captures real LLM traffic, finds tasks worth distilling and tests whether a smaller model can take them over (maintained by the list authors).
- [TRL](https://github.com/huggingface/trl) - Hugging Face post-training library, including trainers for knowledge distillation such as generalised knowledge distillation (GKD).

## Quantisation

- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) - 8-bit and 4-bit quantisation for PyTorch models, used to run and fine-tune LLMs on less GPU memory.
- [GPTQModel](https://github.com/ModelCloud/GPTQModel) - Toolkit for quantising LLMs with GPTQ and related methods, with kernels for several hardware back ends.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ LLM inference with the GGUF format and many quantisation types, for running models on CPUs and small GPUs.
- [LLM Compressor](https://github.com/vllm-project/llm-compressor) - Library for quantising and sparsifying models into formats that vLLM serves efficiently.
- [Model Optimizer](https://github.com/NVIDIA/Model-Optimizer) - NVIDIA library of quantisation, pruning, distillation and speculative decoding techniques for compressing models before deployment.

## Efficient serving

- [Dynamo](https://github.com/ai-dynamo/dynamo) - Distributed inference framework with disaggregated prefill and decode, KV-cache-aware routing and GPU autoscaling.
- [EAGLE](https://github.com/SafeAILab/EAGLE) - Speculative decoding method that drafts several tokens with a small head and verifies them in one pass of the full model.
- [FlashInfer](https://github.com/flashinfer-ai/flashinfer) - Kernel library for LLM serving (attention, sampling, mixture-of-experts) used by several inference engines.
- [SGLang](https://github.com/sgl-project/sglang) - Serving framework for LLMs and multimodal models with prefix caching (RadixAttention), batching and structured output.
- [SkyPilot](https://github.com/skypilot-org/skypilot) - Runs AI workloads on whichever cloud or Kubernetes cluster has the cheapest available GPUs, with spot instance recovery.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA library for optimised LLM inference on NVIDIA GPUs, with in-flight batching, quantisation and speculative decoding.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM inference and serving engine with PagedAttention, continuous batching and prefix caching.

## Token counting and price data

- [genai-prices](https://github.com/pydantic/genai-prices) - Open database of LLM prices with libraries to calculate the cost of a request from its token usage.
- [tiktoken](https://github.com/openai/tiktoken) - Fast BPE tokeniser for OpenAI models, used to count tokens before a request is sent.
- [Tokenizers](https://github.com/huggingface/tokenizers) - Hugging Face tokeniser library in Rust with Python bindings, used to count tokens for open models.

## Cost tracking and observability

- [ccusage](https://github.com/ccusage/ccusage) - Command-line tool that reports token usage and cost for coding agents such as Claude Code from their local logs.
- [goodput](https://github.com/goodput-dev/goodput) - Command-line client for the Goodput router that reports cost per successful outcome for each workload and the receipt behind each routing decision (maintained by the list authors).
- [Langfuse](https://github.com/langfuse/langfuse) - LLM engineering platform with tracing, evaluations, prompt management and per-trace token and cost tracking.
- [LMStore](https://github.com/goodput-dev/lmstore) - Trace store for AI observability that ingests OpenTelemetry, Langfuse and LangSmith data, including token counts and coding-agent cost (maintained by the list authors).
- [OpenLIT](https://github.com/openlit/openlit) - OpenTelemetry-native observability for LLM applications and GPUs, with cost tracking per request and model.
- [OpenLLMetry](https://github.com/traceloop/openllmetry) - OpenTelemetry instrumentation for LLM providers and frameworks that records token usage on every call.
- [Opik](https://github.com/comet-ml/opik) - Platform for tracing, evaluating and monitoring LLM applications, with token and cost tracking per trace.
- [ringlet](https://github.com/tokenshore/ringlet) - Command-line manager for coding agents with per-profile token and cost analytics (maintained by the list authors' affiliates).

## Papers

- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) - Paper behind vLLM showing how paged KV cache memory raises serving throughput.
- [Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192) - Paper introducing speculative decoding, which speeds up generation without changing the output distribution.
- [FrugalGPT](https://arxiv.org/abs/2305.05176) - Paper on cutting LLM API cost with prompt adaptation, model approximation and model cascades.
- [LLMLingua](https://arxiv.org/abs/2310.05736) - Paper on compressing prompts with a small language model while keeping task performance.

## Related lists

- [Awesome LLM Cost](https://github.com/ankitvirdi4/awesome-llm-cost) - Tools, libraries, papers and patterns for reducing the cost of running LLMs in production.
- [Awesome LLM Inference](https://github.com/xlite-dev/Awesome-LLM-Inference) - Papers with code on LLM inference efficiency, such as attention kernels, KV cache and quantisation.
- [Awesome LLMOps](https://github.com/tensorchord/Awesome-LLMOps) - Broad list of tools for building and running LLM applications.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by goodput-dev, which also maintains this list. Entries marked "(maintained by the list authors' affiliates)" are maintained by organisations run by the same people. All of them are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
