## Hem Chandra (Shraman) Padhalni

**AI Practice Head · Forward deployed architect · Technology leadership**

I architect enterprise AI systems end to end and build them for production, in Python, Rust, C# and C++.

Nearly three decades of engineering. I started in semiconductor test systems and digital signal processing, writing code close to the hardware, and worked across the whole stack from systems programming through middleware to UI. Today that full-stack depth goes into enterprise platforms and multi-agent systems. I sit between the architecture review and the pull request, and I stay until the client's own team can run what we built.

> Python authors, Rust runs. The model proposes, code decides.

| 29+ years | 14+ years | 15+ | 76x |
| :-- | :-- | :-- | :-- |
| building software that has to be right | semiconductor test systems and digital signal processing, close to the hardware | enterprise systems across ten industries | lower latency moving an agent runtime from Python to Rust |

---

### Projects

| Project | What it is |
| --- | --- |
| [**The Forward Deployed Engineer's Field Guide**](https://github.com/shramanpadhalni-web/forward-deployed-field-guide) | Lead it, build it, hand it over. The agent is a few weeks of work. Getting it into production inside a client's enterprise is the rest: discovery, architecture, identity and security, deployment, cost, evaluation, and handing over a system the client's own team can run. Written for the forward deployed role, whether you arrive at it as an engineer, an architect or an AI leader. |
| [**Quench**](https://github.com/shramanpadhalni-web/quench) | A determinism compiler for agent runtimes. It watches an agent repeat a task, proves the behaviour is deterministic, and compiles it into a signed artifact that runs with no model in the loop. Falls back to the live agent the moment inputs drift. |
| [**Python authors, Rust runs**](https://github.com/shramanpadhalni-web/python-authors-rust-runs) | A LangGraph agent whose hot path moves into Rust through PyO3. Property tests prove both paths return the same answers; the Rust path is 8.3x faster per request. |
| [**agent-gateway-rs**](https://github.com/shramanpadhalni-web/agent-gateway-rs) | An OpenAI-compatible AI gateway in Rust: per-key limits and budgets, PII redaction, a tool firewall, provider fallback and workload identity. Deploy recipes for AWS, Azure, GCP, on-premise and sovereign clouds, with signed releases and GitOps promotion. About 19x the throughput of the Python version at a twelfth of the memory. |
| [**RAG evaluation with DSPy and Ragas**](https://github.com/shramanpadhalni-web/RAG_Evaluation_ragas) | Prompt programming over prompt engineering, validated with synthetic test data. |
| [**Healthcare ontology and QA**](https://github.com/shramanpadhalni-web/OntologyAndQAHealth) | An ontology built in Protégé, queried with SPARQL, with a generative model on top. |

### How I build

- **Plan and run.** A stateless planner and a stateful executor that owns memory, retries and the audit trail.
- **Route before you reason.** Cache, schema and rules first; the cheapest model that passes evaluation for the rest.
- **Five questions before every tool call.** Who is asking, can it reach this, is it allowed, can we afford it, can it be undone.
- **Evals as release gates.** Confidence bounds, not averages, using the bit-error-rate statistics from my semiconductor test years.
- **Rust, verification-first.** Python to author, Rust for whatever is hot, security-critical or unattended, proven against production traffic before cut-over.
- **Retrieval pipelines that stay fresh.** One alert per failure mode, and a runbook for each alert.

### Stack

| Area | Tools |
| --- | --- |
| Languages | Python · Rust · C# · C++ |
| Agents and LLMs | LangGraph · LangChain · DSPy · MCP · A2A · Ragas · prompt caching · evals |
| Models | OpenAI · Azure OpenAI · AWS Bedrock · Google Vertex AI · self-hosted models (vLLM) |
| Low-code | Microsoft Power Platform · Copilot Studio · Power Automate · Dataverse · n8n |
| Knowledge and data | Ontologies (OWL, Protégé, SPARQL) · Neo4j · GraphRAG · Text-to-SQL · Postgres and PostGIS · Snowflake · Weaviate · FAISS · Redis · Elasticsearch · Airflow |
| Cloud | AWS · Azure · GCP · on-premise |
| Delivery and CI/CD | Docker · Kubernetes · Helm · KubeVela · Argo CD · GitOps · GitHub Actions |
| Rust runtime | Tokio · Axum · PyO3 · gRPC |
| Observability | OpenTelemetry · Prometheus · Grafana · Loki · Tempo |

### Path

Semiconductor test systems and DSP → Silicon Valley → chief technical architect → director of AI and ML → AI Practice Head. M.S. AI/ML (Liverpool John Moores University), PG Diploma (IIIT Bangalore), B.Tech (IET Lucknow).

### Elsewhere

[Portfolio](https://claude.ai/u/shraman-padhalni) · [Medium](https://medium.com/@shramanpadhalni) · [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/)

Hyderabad, India
