## Hem Chandra (Shraman) Padhalni

**AI Practice Head · Forward deployed architect · Technology leadership**

I architect enterprise AI systems end to end and build them for production, in Python, Rust, C# and C++.

29+ years of engineering, starting in semiconductor test systems and digital signal processing, full stack and close to the hardware. Today I run an AI practice and work forward deployed. I sit with the client, design the system, write the hard parts myself, and stay until their team can run it.

> Python authors, Rust runs. The model proposes, code decides.

| 29+ years | 14+ years | 15+ | 5+ | 76x |
| :-- | :-- | :-- | :-- | :-- |
| building software that has to be right | semiconductor test systems and digital signal processing, close to the hardware | enterprise systems across ten industries | filed US patents in AI and LLM applications | lower latency moving an agent runtime from Python to Rust |

---

### Projects

| Project | What it is |
| --- | --- |
| [**The Forward Deployed Engineer's Field Guide**](https://github.com/shramanpadhalni-web/forward-deployed-field-guide) | Lead it, build it, hand it over. The agent is a few weeks of work. Getting it into production inside a client's enterprise is the rest: discovery, architecture, identity and security, deployment, cost, evaluation, and handing over a system the client's own team can run. Written for the forward deployed role, whether you arrive at it as an engineer, an architect or an AI leader. |
| [**Call2Claim**](https://github.com/shramanpadhalni-web/call2claim) | Report a car accident by voice, and the claim is open before you hang up. A natural call that you can interrupt, a tow truck ordered from another company's agent (A2A), and a team of agents (Google ADK) that checks the claim through ten MCP servers. Rules decide about cover and money, and only a person releases a payment. The voice, the hearing and the language model run on one laptop. Rust, Python, Gemma, Whisper, Qwen3-TTS, PostgreSQL. All data is invented. [Hear a whole call](https://github.com/shramanpadhalni-web/call2claim/blob/main/docs/media/demo.mp4). |
| [**Ticket2Knowledge**](https://github.com/shramanpadhalni-web/ticket2knowledge) | An AI-powered ETL pipeline that turns closed support tickets into answers with proof. It masks private data before any model sees it, checks each sentence against the ticket, and serves people, AI assistants (MCP) and other agents (A2A). None of 2,012 planted private strings got through, and no ticket was lost when workers were killed. Go, Rust in WebAssembly, PostgreSQL with pgvector, Weaviate, Google ADK, Pub/Sub, OpenTelemetry. Tested locally with invented tickets: with a real model, Gemma, 85 of 86 records named the right cause. |
| [**Undertone**](https://github.com/shramanpadhalni-web/undertone) | Hears a data center fault before the alarm limits do. Physics and signal processing work out what each cooling sensor should show right now, and name the part that is going wrong. On a simulated plant it found and named all 700 faults, with no false alarm in 1,000 healthy days. A gateway in the building speaks Modbus, BACnet and OPC UA and keeps working when the link to the cloud is cut. [Try it in your browser](https://shramanpadhalni-web.github.io/undertone/docs/demo/). |
| [**Shuntyard**](https://github.com/shramanpadhalni-web/shuntyard) | A control layer for multi-agent systems. Ask company data a question in plain words and get a number you can check: the model never writes SQL, and rights are enforced in code. A new agent version gets 10% of the conversations and goes back by itself if the evidence says it is worse. Budgets, crash recovery, OpenTelemetry traces and signed releases included. In a sealed test with a small model it got 185 of 246 questions right, against 90 when the same model wrote the SQL. |
| [**Quench**](https://github.com/shramanpadhalni-web/quench) | A determinism compiler for agent runtimes. It watches an agent repeat a task, proves the behaviour is deterministic, and compiles it into a signed artifact that runs with no model in the loop. Falls back to the live agent the moment inputs drift. |
| [**Python authors, Rust runs**](https://github.com/shramanpadhalni-web/python-authors-rust-runs) | A LangGraph agent whose hot path moves into Rust through PyO3. Property tests prove both paths return the same answers; the Rust path is 8.3x faster per request. |
| [**agent-gateway-rs**](https://github.com/shramanpadhalni-web/agent-gateway-rs) | An OpenAI-compatible AI gateway in Rust: per-key limits and budgets, PII redaction, a tool firewall, provider fallback and workload identity. Deploy recipes for AWS, Azure, GCP, on-premise and sovereign clouds, with signed releases and GitOps promotion. About 19x the throughput of the Python version at a twelfth of the memory. |
| [**RAG evaluation with DSPy and Ragas**](https://github.com/shramanpadhalni-web/RAG_Evaluation_ragas) | Prompt programming over prompt engineering, validated with synthetic test data. |
| [**Healthcare ontology and QA**](https://github.com/shramanpadhalni-web/OntologyAndQAHealth) | An ontology built in Protégé, queried with SPARQL, with a generative model on top. |

### How I lead

- **Scope it, then ship it.** I scope the work with the client and I'm still there when it goes live. Estimates come from the people who will build it.
- **One platform, many use cases.** A small core team owns the platform, the guardrails and the release gates. Business teams own the use cases.
- **Guardrails are architecture.** Identity, audit trail, data residency and model risk are designed in on day one, not added before go-live.
- **Architects still write code.** Engineers grow by owning a piece of production end to end. I teach in design reviews and pull requests, not slides.
- **Every engagement leaves a kit.** Reference architecture, delivery templates and an eval harness, so the next team starts ahead.

### How I build

On the client's ground, from the first meeting to handover:

1. **Discover.** Sit with the people who do the work. Map the workflow, the data, who owns the risk, and what "good" looks like in numbers.
2. **Architect for their estate.** Their identity, network, data rules and budget, not a clean slate. Write down each decision and the options I turned down.
3. **Prove it small.** A thin slice on real data in weeks, with an eval set from day one. If it doesn't beat today's process, we stop.
4. **Build the hard parts myself.** Tool permissions, routing, the eval harness, the hot path. Python where it changes weekly, Rust where it runs hot or unattended.
5. **Ship on evidence.** A release goes out when the confidence bound passes, not when the demo looks good. Cost and latency are tested like features.
6. **Deploy into their stack.** Their cloud or on-premise, their CI/CD, their monitoring. Traces, budgets and rollback are in place before go-live.
7. **Build the team with the system.** Each engineer, mine and the client's, owns a piece. I pair on the risky parts and review every design.
8. **Hand over.** Runbooks, dashboards and on-call alongside their engineers. Done means they run it without me.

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

[Portfolio](https://claude.ai/u/shraman-padhalni) for the guides and write-ups · [Medium](https://medium.com/@shramanpadhalni) for essays · [LinkedIn](https://www.linkedin.com/in/hemchandrapadhalni/) for the career story

Hyderabad, India
