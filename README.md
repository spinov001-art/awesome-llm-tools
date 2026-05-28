# Awesome LLM Tools 2026

A curated list of tools, frameworks, and resources for building with Large Language Models. Focus on **practical, production-ready tools** — not research papers.

> 🚀 **Need custom LLM integration or AI solutions?** Get a production-grade tool in 48 hours — $250 flat rate. [Get a free quote →](mailto:spinov001@gmail.com) | [Browse 78+ scrapers →](https://apify.com/knotless_cadence)

---

## Contents

- [Inference](#inference)
- [Quantization](#quantization)
- [RAG & Vector DBs](#rag--vector-databases)
- [Prompt Engineering](#prompt-engineering)
- [Monitoring & Observability](#monitoring--observability)
- [Fine-Tuning](#fine-tuning)
- [Deployment](#deployment)
- [Cost Optimization](#cost-optimization)
- [Testing](#testing)

---

## Inference

| Tool | What It Does | Language |
|------|-------------|----------|
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput LLM serving | Python |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Run LLMs on CPU/GPU with quantization | C++ |
| [Ollama](https://ollama.ai) | Run LLMs locally with one command | Go |
| [TGI](https://github.com/huggingface/text-generation-inference) | HuggingFace inference server | Rust |
| [LiteLLM](https://github.com/BerriAI/litellm) | Unified API for 100+ LLM providers | Python |
| [SGLang](https://github.com/sgl-project/sglang) | Fast structured generation | Python |

## Quantization

| Tool | Technique | Best For |
|------|-----------|----------|
| [AutoGPTQ](https://github.com/AutoGPTQ/AutoGPTQ) | GPTQ quantization | GPU inference |
| [AutoAWQ](https://github.com/casper-hansen/AutoAWQ) | AWQ quantization | GPU inference |
| [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) | 4/8-bit quantization | Training + inference |
| [GGUF](https://github.com/ggml-org/ggml) | CPU-friendly format | Local deployment |
| TurboQuant (Google) | Extreme 2-bit compression | Coming soon |

**Related:** [Google's TurboQuant can compress models 16x](https://github.com/spinov001-art)
**Related:** [Google's TurboQuant can compress models 16x](https://github.com/spinov001-art/awesome-llm-tools)

## RAG & Vector Databases

| Tool | Type | Free Tier |
|------|------|-----------|
| [ChromaDB](https://github.com/chroma-core/chroma) | Embedded vector DB | Open source |
| [Qdrant](https://qdrant.tech) | Vector search engine | 1GB free |
| [Pinecone](https://pinecone.io) | Managed vector DB | Free tier |
| [Weaviate](https://weaviate.io) | Vector + hybrid search | Open source |
| [pgvector](https://github.com/pgvector/pgvector) | PostgreSQL extension | Open source |
| [LlamaIndex](https://llamaindex.ai) | RAG framework | Open source |
| [LangChain](https://langchain.com) | LLM application framework | Open source |

## Prompt Engineering

| Tool | What It Does |
|------|-------------|
| [DSPy](https://github.com/stanfordnlp/dspy) | Programmatic prompt optimization |
| [Guidance](https://github.com/guidance-ai/guidance) | Structured LLM output |
| [LMQL](https://lmql.ai) | Query language for LLMs |
| [Outlines](https://github.com/dottxt-ai/outlines) | Structured text generation |
| [Instructor](https://github.com/jxnl/instructor) | Structured output from LLMs |

## Monitoring & Observability

| Tool | Focus |
|------|-------|
| [Langfuse](https://langfuse.com) | LLM observability & analytics |
| [Helicone](https://helicone.ai) | LLM proxy with logging |
| [Portkey](https://portkey.ai) | AI gateway + observability |
| [Weights & Biases](https://wandb.ai) | ML experiment tracking |
| [Honeybadger](https://honeybadger.io) | Error monitoring (works with LLM apps) |
| [traceAI](https://github.com/future-agi/traceAI) | OpenTelemetry-native tracing for LLM and agent apps with 50+ framework integrations |
| [ai-evaluation](https://github.com/future-agi/ai-evaluation) | LLM evaluation framework with 50+ metrics, LLM-as-Judge, and guardrail scanners (jailbreak, PII, injection) |

## Fine-Tuning

| Tool | What It Does |
|------|-------------|
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) | Easy fine-tuning framework |
| [Unsloth](https://github.com/unslothai/unsloth) | 2x faster fine-tuning |
| [PEFT](https://github.com/huggingface/peft) | Parameter-efficient fine-tuning |
| [TRL](https://github.com/huggingface/trl) | RLHF training |
| [MLX](https://github.com/ml-explore/mlx) | Apple Silicon ML framework |

## Deployment

| Platform | Best For | Pricing |
|----------|----------|---------|
| [Modal](https://modal.com) | Serverless GPU | Pay per second |
| [Replicate](https://replicate.com) | Run models via API | Pay per prediction |
| [RunPod](https://runpod.io) | GPU cloud | From $0.20/hr |
| [Together AI](https://together.ai) | Inference API | Pay per token |
| [Groq](https://groq.com) | Ultra-fast inference | Free tier |
| [Cerebras](https://cerebras.ai) | Fastest inference | API access |

## Cost Optimization

| Strategy | Savings | Effort |
|----------|---------|--------|
| Response caching | 30-50% | Low |
| Smart model routing | 40-60% | Medium |
| Prompt compression | 20-30% | Low |
| Quantization | 50-75% | Medium |
| Batch processing | 30-40% | Low |

**Related:** [The Real Cost of Running an LLM in Production](https://github.com/spinov001-art)
**Related:** [The Real Cost of Running an LLM in Production](https://github.com/spinov001-art/awesome-llm-tools)

## Testing

| Tool | What It Does |
|------|-------------|
| [Promptfoo](https://promptfoo.dev) | LLM output testing & evaluation |
| [DeepEval](https://github.com/confident-ai/deepeval) | Unit testing for LLM apps |
| [Ragas](https://github.com/explodinggradients/ragas) | RAG evaluation framework |
| [Giskard](https://giskard.ai) | ML testing & quality |

---

## Contributing

Know a tool that's missing? Open an issue or PR!

## Related Resources

- [Free API Directory](https://github.com/spinov001-art/free-api-directory) — 100+ free APIs
- [Python HTTP Benchmark](https://github.com/spinov001-art/python-http-benchmark) — HTTP client comparison
- [Web Scraping Cheatsheet](https://github.com/spinov001-art/web-scraping-cheatsheet)
- [Portfolio](https://github.com/spinov001-art)
- [All Projects on GitHub](https://github.com/spinov001-art)

## License

MIT

## Need Custom AI/Scraping Solutions?

I build production-grade scrapers and AI data pipelines. 78+ tools on [Apify Store](https://apify.com/knotless_cadence).

📧 **[spinov001@gmail.com](mailto:spinov001@gmail.com)** — $250 flat rate, 48h delivery. Describe your data need, get a **free quote within 2 hours**.

---

*Curated by [spinov001-art](https://github.com/spinov001-art). Updated April 2026.*
