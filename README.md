<div align="center">

# Hi, I'm Priyanshu Aggarwal

**AI Systems, GPU Inference & Enterprise Backend Engineer**

Building hardware-agnostic GPU inference runtimes in **Rust + WGSL (`wgpu`)**, autonomous **Multi-Agent AI** orchestration, and scalable **FastAPI / Spring Boot / Cloud-Native** backend architectures.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/priyanshu-aggarwal-72063124a/)
[![GitHub](https://img.shields.io/badge/GitHub-Priyanshu--Aggarwal8-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Priyanshu-Aggarwal8)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/priyanshu_aggarwal8/)
[![Flagship](https://img.shields.io/badge/EmbedRoute-v3.0.0-blue?style=for-the-badge)](https://github.com/Priyanshu-Aggarwal8/EmbedRoute)

</div>

---

## What I'm Building

- **Hardware-Agnostic GPU Compute (`EmbedRoute`):** Writing zero-CUDA Transformer inference, `GQA`, `PagedAttention`, group-wise `INT4`/`INT8` quantization, and semantic routing engines in **Rust + WGSL (`Vulkan` / `Metal` / `DX12`)**.
- **AI & Integration Engineering at Infosys:** Designing production-grade **Agentic AI** automation platforms using **Google ADK, Python, FastAPI, AsyncIO**, and custom tool-calling workflows.
- **Autonomous Generative AI & Multi-Agent Systems:** Architecting hierarchical **Planner, Executor, Verifier & Retrieval** agent workflows paired with vector RAG, MCP integration, and Redis caching.
- **Enterprise Cloud & Integration:** Shipping containerized services across **AWS, Azure, Docker, Kubernetes, Helm**, and **SAP CPI** enterprise workflows.

---

## Featured Open-Source Projects

### 1. [EmbedRoute (`v3.0.0`)](https://github.com/Priyanshu-Aggarwal8/EmbedRoute) — Hardware-Agnostic GPU Transformer Inference & Semantic Routing Server
> Pure **Rust + WGSL (`wgpu`)** inference gateway targeting NVIDIA, AMD, Apple Silicon, Intel, DX12, and CPU Lavapipe Vulkan without CUDA lock-in or Python runtimes.

- Built `25` cross-compiled **WGSL compute shaders** validated via `naga` across **SPIR-V, MSL, and HLSL** with strict CPU differential parity (`<= 1e-4` `f32` tolerance).
- Implemented **Grouped-Query Attention (`GQA`)**, ragged `cu_seqlens` varlen FlashAttention, **vLLM-style `PagedAttention`** (`reshape_and_cache.wgsl` + `PagedBlockAllocator::fork_prefix`), and `F32` / `F16` / hardware `SHADER_F16` / `I8` (`4x`) / group-wise **`I4` (`8x`)** linear kernels.
- Exposed OpenAI-compatible HTTP (`axum`: `/v1/embeddings`, `/v1/rerank`, `/v1/route`, `/v1/chat/completions` SSE, hot `/v1/models/load`) + HTTP/2 gRPC (`tonic`: binary Protobuf & streaming `EmbedStream`) with Prometheus metrics and async **OTLP** tracing.
- Verified `31.8x` speedup (`17.53 ms` vs `556.57 ms` CPU on `768`-dim `6L` `I8Packed`), `6.82x` faster lookup via spherical K-Means `IVF` (`4,096` utterances), and automated cross-platform GitHub Release binaries (Linux/macOS/Windows).

### 2. [Builder 3D](https://github.com/Priyanshu-Aggarwal8/Builder3D) — Generative AI BIM & Architectural Engineering Platform
> Autonomous OpenBIM architectural studio rendering real-time Three.js LOD 100–500 models with non-destructive conversational mutations.

- Engineered a **Principal AI Architect Meta-Agent** (`Python / FastAPI / Google Gemini`) driving incremental OpenBIM state-graph mutations without resetting prior structural design context.
- Built an interactive **React + TypeScript + Three.js** 3D canvas supporting PBR materials, procedural 2BHK/3BHK suite zoning, MEP engineering layers (LOD 500), orbital drone tours, and ISO `IFC4` / `OBJ` / JSON export.

### 3. [Enterprise AI Agent Platform](https://github.com/Priyanshu-Aggarwal8/enterprise-ai) — Multi-Agent Workspace, RAG & MCP Server Hub
> Full-stack enterprise agentic orchestration platform pairing an Angular 17 UI with FastAPI, PostgreSQL/pgvector, Redis, and Docker/Kubernetes tooling.

- Built extensible AI agent orchestration supporting custom sandboxed tools, document vector indexing & RAG search, real-time WebSocket agent chat, RBAC security, and **Model Context Protocol (MCP)** integration.

### 4. [JarvisScheduler](https://github.com/Priyanshu-Aggarwal8/JarvisScheduler) — NLP Task Automation & Distributed Reminder Engine
> Intelligent asynchronous scheduling backend built with Java 17, Spring Boot, Quartz Scheduler, RabbitMQ, MySQL, and HuggingFace NLP.

- Parses natural-language task dates into durable Quartz schedules backed by RabbitMQ event queues and HuggingFace AI productivity tips.

### 5. [InfluencerAI](https://github.com/Priyanshu-Aggarwal8/InfluencerAI) — AI Creator-Brand Matching & Campaign SaaS
> Creator marketplace built with React, TypeScript, Supabase, and Google AI Studio featuring tag-based creator matching, contract automation, and campaign workflows.

---

## Tech Stack

| Domain | Technologies |
| --- | --- |
| **Systems & GPU Compute** | Rust, `wgpu`, WGSL (`Vulkan` / `Metal` / `DX12`), `naga`, `Safetensors`, `PagedAttention`, `INT4`/`INT8` Quantization |
| **AI & Agentic Frameworks** | Google ADK, PyTorch, Hugging Face, Multi-Agent Systems, Hybrid RAG, Model Context Protocol (MCP) |
| **Backend & Frontend** | Python, FastAPI, AsyncIO, Django, Axum, Tonic (gRPC / Protobuf), Java, Spring Boot, Angular, React, TypeScript, Three.js |
| **Cloud, Data & Integration** | AWS, Azure (ADF), Docker, Kubernetes, Helm, Redis, PostgreSQL (`pgvector`), MySQL, Supabase, RabbitMQ, Quartz, SAP CPI |

---

## Experience & Education

### Infosys — Digital Specialist Engineer (AI & Integration) *(Aug 2025 – Present | Hyderabad, India)*
- Engineered an AI automation platform for **SAP CPI iFlow and workflow creation**, cutting development and configuration effort by **50%**.
- Architected production **Agentic AI** services (`Mnemos` pattern) using Google ADK, FastAPI, AsyncIO, Clean Architecture, Redis caching, and PostgreSQL.
- Built CI/CD pipelines, telemetry/observability layers, and Kubernetes/AWS deployment workflows.

### AiRo Digital Labs — Data Engineer Intern *(Oct 2024 – Mar 2025 | Gurugram, India)*
- Built ETL/ELT pipelines with **Azure Data Factory & Python** alongside interactive Power BI executive dashboards and AI-assisted reporting.

### Certifications & Education
- **Certifications:** Claude Certified Architect Foundations · Google Enterprise Agent Development Badge (Google ADK Master) · AWS Certified Cloud Practitioner · Microsoft Certified: Azure Fundamentals (AZ-900) · Infosys Certified ML Engineer · Deep Learning with PyTorch
- **Inderprastha Engineering College** — B.Tech in Computer Science & Engineering (`CGPA: 7.7 / 10`, Graduated Aug 2025)
