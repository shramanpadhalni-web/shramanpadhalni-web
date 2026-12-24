## Hem Chandra (Shraman) Padhalni

**AI Practice Head · Forward deployed architect · Technology leadership**

I architect enterprise AI systems end to end and build them for production, in Python, Rust, C# and C++.

Nearly three decades of engineering. I started in semiconductor test systems and digital signal processing, writing code close to the hardware, and worked across the whole stack from systems programming through middleware to UI. Today that full-stack depth goes into enterprise platforms and multi-agent systems. I sit between the architecture review and the pull request, and I stay until the client's own team can run what we built.

> Python authors, Rust runs. The model proposes, code decides.

| 29+ years | 14+ years | 15+ | 5+ | 76x |
| :-- | :-- | :-- | :-- | :-- |
| building software that has to be right | semiconductor test systems and digital signal processing, close to the hardware | enterprise systems across ten industries | filed US patents in AI and LLM applications | lower latency moving an agent runtime from Python to Rust |

---

### Projects

| Project | What it is |
| --- | --- |
| [**The Forward Deployed Engineer's Field Guide**](https://github.com/shramanpadhalni-web/forward-deployed-field-guide) | Lead it, build it, hand it over. The agent is a few weeks of work. Getting it into production inside a client's enterprise is the rest: discovery, architecture, identity and security, deployment, cost, evaluation, and handing over a system the client's own team can run. Written for the forward deployed role, whether you arrive at it as an engineer, an architect or an AI leader. |
| [**Undertone**](https://github.com/shramanpadhalni-web/undertone) | Hears a data center fault before the alarm limits do. Physics and signal processing work out what each cooling sensor should show right now, and name the part that is going wrong. On a simulated plant it found and named all 700 faults, with one false alarm in 200 healthy days. A gateway in the building speaks Modbus, BACnet and OPC UA and keeps working when the link to the cloud is cut. [Try it in your browser](https://shramanpadhalni-web.github.io/undertone/docs/demo/). |
| [**Shuntyard**](https://github.com/shramanpadhalni-web/shuntyard) | A control layer for multi-agent systems. Ask company data a question in plain words and get a number you can check: the model never writes SQL, and rights are enforced in code. A new agent version gets 10% of the conversations and goes back by itself if the evidence says it is worse. Budgets, crash recovery, OpenTelemetry traces and signed releases included. In a sealed test with a small model it got 185 of 246 questions right, against 90 when the same model wrote the SQL. |
| [**Quench**](https://github.com/shramanpadhalni-web/quench) | A determinism compiler for agent runtimes. It watches an agent repeat a task, proves the behaviour is deterministic, and compiles it into a signed artifact that runs with no model in the loop. Falls back to the live agent the moment inputs drift. |
| [**Python authors, Rust runs**](https://github.com/shramanpadhalni-web/python-authors-rust-runs) | A LangGraph agent whose hot path moves into Rust through PyO3. Property tests prove both paths return the same answers; the Rust path is 8.3x faster per request. |
| [**agent-gateway-rs**](https://github.com/shramanpadhalni-web/agent-gateway-rs) | An OpenAI-compatible AI gateway in Rust: per-key limits and budgets, PII redaction, a tool firewall, provider fallback and workload identity. Deploy recipes for AWS, Azure, GCP, on-premise and sovereign clouds, with signed releases and GitOps promotion. About 19x the throughput of the Python version at a twelfth of the memory. |
| [**RAG evaluation with DSPy and Ragas**](https://github.com/shramanpadhalni-web/RAG_Evaluation_ragas) | Prompt programming over prompt engineering, validated with synthetic test data. |
| [**Healthcare ontology and QA**](https://github.com/shramanpadhalni-web/OntologyAndQAHealth) | An ontology built in Protégé, queried with SPARQL, with a generative model on top. |

### How I lead

- **A practice, not a project list.** Every engagement leaves behind a reference architecture, a delivery kit and an evaluation harness, so the next team starts where the last one finished.
- **An AI CoE that ships.** A small central team owns the platform, the guardrails and the release gates. Business teams own the use cases. Every idea moves through gates from idea to pilot to production, with cost and risk visible at each one.
- **Advise before you architect.** Start from the client's workflow, data and risk owner. Prove value with the cheapest thing that works, and say no early to use cases that won't survive production.
- **One thread from pre-sales to production.** Whoever scopes the work is in the room when it ships. Estimates, architecture and the delivery plan come from the same people.
- **Grow engineers by giving them a system.** Each engineer owns something in production end to end. Design reviews are where the teaching happens. Architects still write code.
- **Governance built in, not bolted on.** Audit trails, data residency, model risk and responsible-AI checks are part of the architecture from day one.
- **Hand over, don't hang on.** Runbooks, evaluations, dashboards and a trained client team. It's a success when they run it without us.

### How I build

- **Plan and run.** A stateless planner and a stateful executor that owns memory, retries and the audit trail.
- **Route before you reason.** Cache, schema and rules first, then the cheapest model that passes evaluation.
- **Evals as release gates.** Confidence bounds, not averages, using the bit-error-rate statistics from my semiconductor test years.
- **Rust, verification-first.** Python to author, Rust for whatever is hot, security-critical or unattended, proven against production traffic before cut-over.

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
