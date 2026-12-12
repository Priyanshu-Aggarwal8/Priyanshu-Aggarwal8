<div align="center">

# Hi, I'm Priyanshu Aggarwal

**AI Systems, GPU Inference & Enterprise Backend Engineer**

Building hardware-agnostic GPU inference runtimes in **Rust + WGSL (`wgpu`)**, autonomous **Multi-Agent AI** orchestration, and scalable **FastAPI / Cloud-Native** backend architectures.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priyanshu-aggarwal-72063124a/)
[![GitHub](https://img.shields.io/badge/GitHub-Priyanshu--Aggarwal8-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Priyanshu-Aggarwal8)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/priyanshu_aggarwal8/)
[![Flagship](https://img.shields.io/badge/EmbedRoute-v3.0.0-blue?style=for-the-badge)](https://github.com/Priyanshu-Aggarwal8/EmbedRoute)

</div>

---

## What I'm Building

- **Hardware-Agnostic GPU Compute (`EmbedRoute`):** Writing zero-CUDA Transformer inference, `GQA`, `PagedAttention`, group-wise `INT4`/`INT8` quantization, and semantic routing engines in **Rust + WGSL (`Vulkan` / `Metal` / `DX12`)**.
- **AI & Integration Engineering at Infosys:** Designing production-grade **Agentic AI** automation platforms using **Google ADK, Python, FastAPI, AsyncIO**, and custom tool-calling workflows.
- **Multi-Agent & RAG Systems:** Architecting hierarchical **Planner, Executor, Verifier & Retrieval** agent pipelines paired with semantic caching and low-latency vector retrieval.
- **Enterprise Cloud & Integration:** Shipping containerized services across **AWS, Azure, Docker, Kubernetes, Helm**, and **SAP CPI** enterprise workflows.

---

## Featured Open-Source & Engineering Projects

### [EmbedRoute (`v3.0.0`)](https://github.com/Priyanshu-Aggarwal8/EmbedRoute) — Hardware-Agnostic GPU Transformer Inference & Semantic Routing Server
> Pure **Rust + WGSL (`wgpu`)** inference gateway targeting NVIDIA, AMD, Apple Silicon, Intel, DX12, and CPU Lavapipe Vulkan without CUDA lock-in or Python runtimes.

- Built `25` cross-compiled **WGSL compute shaders** validated via `naga` across **SPIR-V, MSL, and HLSL** with strict CPU differential parity (`<= 1e-4` `f32` tolerance).
- Implemented **Grouped-Query Attention (`GQA`)**, ragged `cu_seqlens` varlen FlashAttention, **vLLM-style `PagedAttention`** (`reshape_and_cache.wgsl` + `PagedBlockAllocator::fork_prefix`), and `F32` / `F16` / hardware `SHADER_F16` / `I8` (`4x`) / group-wise **`I4` (`8x`)** linear kernels.
- Exposed OpenAI-compatible HTTP (`axum`: `/v1/embeddings`, `/v1/rerank`, `/v1/route`, `/v1/chat/completions` SSE, hot `/v1/models/load`) + HTTP/2 gRPC (`tonic`: binary Protobuf & streaming `EmbedStream`) with Prometheus metrics and async **OTLP** tracing.
- Verified `31.8x` speedup (`17.53 ms` vs `556.57 ms` CPU on `768`-dim `6L` `I8Packed`), `6.82x` faster lookup via spherical K-Means `IVF` (`4,096` utterances), and automated cross-platform GitHub Release binaries (Linux/macOS/Windows).

### Mnemos — Multi-Agent Enterprise AI Orchestration Platform
- Distributed workflow execution built with **Google ADK, Python AsyncIO, and FastAPI**.
- Hierarchical **Planner, Executor, Verifier & Retrieval** agents backed by hybrid RAG pipelines, contextual memory, and Redis semantic caching.

### [Industrial IQ](https://github.com/Priyanshu-Aggarwal8/industrial-iq) — Dealership Performance Intelligence & Analytics Platform
- Full-stack operational analytics platform engineered with **TypeScript** for structured KPI visibility and business decision support.

### FoodVision — Vision Transformer Image Classification
- PyTorch + Vision Transformer (**ViT**) computer vision pipeline reaching **96% classification accuracy** with Hugging Face model tooling.

### Smart Task Automation
- Asynchronous microservices using **Spring Boot & RabbitMQ** integrated with Hugging Face NLP pipelines for automated scheduling.

---

## Tech Stack

| Domain | Technologies |
| --- | --- |
| **Systems & GPU Compute** | Rust, `wgpu`, WGSL (`Vulkan` / `Metal` / `DX12`), `naga`, `Safetensors`, `PagedAttention`, `INT4`/`INT8` Quantization |
| **AI & Agentic Frameworks** | Google ADK, PyTorch, LangChain, Multi-Agent Systems, Hybrid RAG, Hugging Face |
| **Backend & APIs** | Python, FastAPI, AsyncIO, Django, Axum, Tonic (gRPC / Protobuf), Spring Boot, TypeScript, C++, SQL |
| **Cloud, Data & Integration** | AWS, Azure (ADF), Docker, Kubernetes, Helm, Redis, PostgreSQL, MySQL, MongoDB, RabbitMQ, SAP CPI |

---

## Experience & Education

### Infosys — Digital Specialist Engineer (AI & Integration) *(Aug 2025 – Present | Hyderabad, India)*
- Engineered an AI automation platform for **SAP CPI iFlow and workflow creation**, cutting development and configuration effort by **50%**.
- Architected production **Agentic AI** services using Google ADK, FastAPI, AsyncIO, Clean Architecture, Redis caching, and PostgreSQL.
- Built CI/CD pipelines, telemetry/observability layers, and Kubernetes/AWS deployment workflows.

### AiRo Digital Labs — Data Engineer Intern *(Oct 2024 – Mar 2025 | Gurugram, India)*
- Built ETL/ELT pipelines with **Azure Data Factory & Python** alongside interactive Power BI executive dashboards and AI-assisted reporting.

### Certifications & Education
- **Certifications:** Claude Certified Architect Foundations · Google Enterprise Agent Development Badge (Google ADK Master) · AWS Certified Cloud Practitioner · Microsoft Certified: Azure Fundamentals (AZ-900) · Infosys Certified ML Engineer · Deep Learning with PyTorch
- **Inderprastha Engineering College** — B.Tech in Computer Science & Engineering (`CGPA: 7.7 / 10`, Graduated Aug 2025)
