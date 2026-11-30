<div align="center">

# Hi, I'm Harveen Kaur 👋

**B.Tech CSE (AI/ML) | Amity University, Noida (2024–2028)**

I build AI engineering systems, multi-agent applications, RAG pipelines, and cloud-native software. My work focuses on **agentic AI, retrieval systems, backend engineering, and AWS cloud development**.

[LinkedIn](https://www.linkedin.com/in/harveen-k-ab8347355) · [GitHub Repositories](https://github.com/harveenkaur282-web?tab=repositories) · [AWS Portfolio](https://github.com/harveenkaur282-web/AWS_proof_of_work_portfolio)

</div>

---

## Featured Projects

These are the three projects I consider the strongest representation of my current engineering work.

### 1. [NovaMart — Multi-Agent E-commerce RAG](https://github.com/harveenkaur282-web/Multi-Agent-Ecommerce-RAG)

An AWS-based customer-support platform built with the Strands Agents SDK and Amazon Bedrock AgentCore. A central orchestrator routes requests to four specialist agents for inventory, policy retrieval, refunds, and customer communication. It combines parallel retrieval across three Bedrock Knowledge Bases with persistent DynamoDB workflow/session state.

- **Agent architecture:** orchestrator + four specialist agents, with Claude Haiku 4.5 routing and Claude Sonnet 4.5 workers.
- **AWS engineering:** Bedrock AgentCore Runtime, Memory and Guardrails; DynamoDB; S3/S3 Vectors; CloudWatch and X-Ray.
- **Reliability and governance:** layered guardrails, rate limiting, kill switch, audit logging, metrics, and adversarial checks.
- **Validation:** documented **120/120** all-task validation result, plus a **40/40** local Task 2 run.

**Stack:** Python, Strands Agents SDK, Amazon Bedrock, AgentCore, RAG, DynamoDB, S3, CloudWatch, X-Ray, CloudFormation, Streamlit.

### 2. [RepoMind AI](https://github.com/harveenkaur282-web/RepoMind-AI)

A local-first repository intelligence workspace that lets developers ingest a GitHub codebase and ask grounded questions about its code and documentation. It explores hybrid retrieval, neural reranking, local inference, and observable RAG evaluation.

- **Hybrid retrieval:** BM25 sparse search + dense vector search with PostgreSQL/pgvector.
- **Reranking and inference:** local ONNX embeddings and cross-encoder reranking, with Ollama and API-backed LLM provider options.
- **Engineering:** asynchronous FastAPI backend, Streamlit workspace, Docker Compose, PostgreSQL, Redis, migrations, and structured event tracking.
- **Evaluation:** offline datasets and benchmark scripts for inspecting retrieval quality rather than relying on unverified performance claims.

**Stack:** Python, RAG, FastAPI, Streamlit, PostgreSQL, pgvector, BM25, ONNX Runtime, Ollama, Docker.

### 3. [CloudCart — Cloud-Native Microservices Platform](https://github.com/harveenkaur282-web/cloud-native-microservices-app)

A containerized e-commerce platform designed around independently deployable services and a service-owned database architecture.

- **Services:** separate User, Product, Order, and Inventory FastAPI services behind an API Gateway.
- **Data architecture:** PostgreSQL database-per-service, including JSONB for flexible product catalog data.
- **Frontend and deployment:** Next.js dashboard, Docker Compose, Kubernetes/Minikube manifests, and NGINX Ingress.
- **DevOps:** GitHub Actions workflows for CI, security scanning, Kubernetes manifest validation, database checks, and release automation.

**Stack:** Python, FastAPI, Next.js, PostgreSQL, Docker, Kubernetes, NGINX Ingress, GitHub Actions.

---

## Cloud & AWS Engineering

| Project | Focus |
|---|---|
| [Customer Support AI Agent — Amazon Bedrock AgentCore](https://github.com/harveenkaur282-web/ai-support-agent) | Deployed agent for order tracking, refunds, policy RAG, cross-session memory, loyalty calculations, and browser access. Includes six end-to-end tests against the deployed agent. |
| [AWS Proof-of-Work Portfolio](https://github.com/harveenkaur282-web/AWS_proof_of_work_portfolio) | Dedicated collection of AWS infrastructure, serverless, deployment, and cloud-learning projects. |
| [S3 + CloudFront Website Hosting](https://github.com/harveenkaur282-web/Website-Hosting-with-Amazon-S3-and-CloudFront) | Private S3 origin, CloudFront delivery, HTTPS, and Origin Access Control. |
| [AWS Polly Text-to-Speech](https://github.com/harveenkaur282-web/aws-polly-text-to-speech) | Serverless text-to-speech workflow using AWS Lambda and Amazon Polly. |
| [EC2 Web App Setup](https://github.com/harveenkaur282-web/AWS_proof_of_work_portfolio) | Hands-on EC2 web application setup and deployment documentation. |

## Hackathons & Technical Challenges

| Project | Result / focus |
|---|---|
| [METEORA — National Weather Intelligence](https://github.com/Team-Cerevia/National-weather-intelligence) | Team-built weather-event intelligence platform for the India Meteorological Department problem statement at Smart India Hackathon. Correlates real-world reports and alerts into evidence-backed incidents for disaster-response operators. Detailed project and learning notes below. |
| [Off-Road Semantic Scene Segmentation](https://github.com/harveenkaur282-web/Semantic-Scene-Segmentation) | Duality AI challenge finalist, among 250+ participants/teams out of 900+. Fine-tuned SegFormer-B2 for pixel-level terrain segmentation; reported test mIoU: **0.5155**. |
| [Chihuahua vs Muffin — 3LC](https://github.com/harveenkaur282-web/Chihuahua-vs-Muffin-Classification-3LC) | Computer-vision classification using ResNet-18 and 3LC experiment tracking. |
| [Multi-Vehicle Detection — 3LC](https://github.com/harveenkaur282-web/3LC-Multi-Vehicle-detection-challenge) | Computer-vision challenge work focused on multi-vehicle detection. |

### METEORA — What I Explored and Learned

Working on METEORA gave me exposure to the engineering challenges behind a real-time, data-intensive intelligence platform. The core problem was not simply forecasting weather; it was reconciling noisy, incomplete, and sometimes conflicting reports from multiple sources into useful, traceable incident intelligence.

- **Multi-source ingestion:** explored pipelines for IMD CAP XML alerts, RSS/news feeds, social-media OSINT, Open-Meteo data, and citizen-submitted ground reports. Each source has different formats, reliability levels, and data-quality issues.
- **Streaming and asynchronous systems:** learned how Redis Streams and Pub/Sub can decouple incoming reports from downstream processing, alongside asynchronous Python services and WebSocket-based live updates.
- **NLP on noisy real-world text:** explored disaster-event classification across 12 categories, location/entity extraction, negation detection, language filtering, and multilingual sentence embeddings with ONNX Runtime.
- **Semantic + geospatial correlation:** learned to combine semantic similarity with time windows and Uber H3 Resolution 7 hexagonal indexing to group separate reports that may describe the same incident.
- **Evidence-based verification:** explored source-trust weighting, supporting and contradicting evidence, confidence scoring, provenance, and explicit states such as `SUPPORTED`, `CONTRADICTED`, `UNVERIFIED`, and `PENDING_REVIEW` rather than forcing every report into a true/false label.
- **Geospatial data engineering:** gained experience with the concepts behind PostgreSQL, PostGIS, and pgvector for incident persistence, spatial queries, and vector similarity retrieval.
- **Backend-to-frontend integration:** worked across the architecture involving FastAPI, Pydantic data contracts, real-time WebSockets, and a Next.js GIS command center using MapLibre/Leaflet.
- **Operational decision support:** explored how incident records become evidence panels, priority indicators, operator-facing AI assistance, and structured CSV/JSON Situation Reports (SITREPs) for response coordination.

**Why it was valuable:** this project brought together data engineering, NLP, vector search, geospatial computing, backend systems, and frontend visualization in one end-to-end problem. It strengthened my understanding of systems that preserve evidence, uncertainty, and source provenance instead of merely generating an answer.

**Stack:** Python 3.12, FastAPI, Pydantic, Redis Streams, PostgreSQL, PostGIS, pgvector, ONNX Runtime, tokenizers, Uber H3, Next.js 15, TypeScript, MapLibre GL, Leaflet, WebSockets, Docker, AWS EC2, Amazon S3, Pytest, Ruff.

## Additional Projects

- [Time-Series Stock Analysis](https://github.com/harveenkaur282-web/Data-Driven-Stock-Analysis-using-Time-Series-Models-on-StockGro) — NSE stock forecasting and comparison of statistical and deep-learning models, including ARIMA, Prophet, LSTM, GRU, and Transformers.
- [Fake Review / Product Review Sentiment Analysis](https://github.com/harveenkaur282-web/product-review-sentiment-analysis) — NLP classification and review analysis.

## Education & Professional Learning

- **B.Tech in Computer Science & Engineering (AI/ML)** — Amity University, Noida (2024–2028).
- **Udacity Future AWS Agent Engineer Nanodegree — Completed.** Hands-on agent engineering with Amazon Bedrock AgentCore, Strands Agents, tool integration, RAG, memory, deployment, and end-to-end testing. [Capstone project](https://github.com/harveenkaur282-web/ai-support-agent).
- [Amazon Bedrock Getting Started — AWS Skill Builder](https://skillbuilder.aws/learn/63KTRM86DQ/amazon-bedrock-getting-started/SC2Y3HMAUE).
- [Fundamentals of Generative AI — AWS Skill Builder](https://skillbuilder.aws/learn/FKXM21R555/fundamentals-of-generative-ai/ZFX96NREH4).

## Technical Skills

- **Languages:** Python, C++, SQL
- **AI/ML:** PyTorch, TensorFlow/Keras, scikit-learn, NumPy, pandas, computer vision, semantic segmentation
- **LLM & Agent Engineering:** RAG, embeddings, hybrid retrieval, reranking, evaluation, multi-agent orchestration, tool use, agent memory
- **Backend & Databases:** FastAPI, REST APIs, PostgreSQL, pgvector, DynamoDB, Neo4j, Redis, Streamlit
- **Web Technologies:** HTML, CSS
- **Cloud & DevOps:** AWS (EC2, S3, CloudFront, Lambda, IAM, DynamoDB, CloudWatch, Bedrock/AgentCore), Docker, Kubernetes, Linux, Git/GitHub, GitHub Actions

## Open-Source Contributions

<!-- OSS_CONTRIBUTIONS_START -->

## Open-Source Contributions

**[CinderPeak](https://github.com/SharonIV0x86/CinderPeak) (CinderPeak is a fast and efficient, open-source C++ graph library designed to handle directed, undirected, and mixed graphs with customizable vertex and edge types.)**

* [#195](https://github.com/SharonIV0x86/CinderPeak/pull/195): Increment 5: fix files producing warnings (#190)
* [#188](https://github.com/SharonIV0x86/CinderPeak/pull/188): Increment 3: fix warnings in files
* [#187](https://github.com/SharonIV0x86/CinderPeak/pull/187): fix(warnings): Increment 1. Fix Files producing warnings.

**[National-weather-intelligence](https://github.com/Team-Cerevia/National-weather-intelligence) (National Weather Big Data Analytics Platform: real-time weather-event fusion and verification )**

* [#4](https://github.com/Team-Cerevia/National-weather-intelligence/pull/4): docs: split Track D into Track D1 (Backend) & Track D2 (Frontend), ad…
* [#2](https://github.com/Team-Cerevia/National-weather-intelligence/pull/2): adding folders
* [#1](https://github.com/Team-Cerevia/National-weather-intelligence/pull/1): adding files for all feature branches+ weather contract they need to …

**[SOUL_SENSE_EXAM](https://github.com/nupurmadaan04/SOUL_SENSE_EXAM) (A questionnare that focuses on user's emotional health and store their results)**

* [#144](https://github.com/nupurmadaan04/SOUL_SENSE_EXAM/pull/144): Implement age-based randomized question selection with no-repeat logic

**[StudyPlan](https://github.com/Charushi06/StudyPlan)**

* [#50](https://github.com/Charushi06/StudyPlan/pull/50): feat: add lightweight NLP module for date extraction from raw text (closes #15) NSoC'26

**[VYOM](https://github.com/Th-Shivam/VYOM) (VYOM (Virtual Yet Omnipotent Machine) is a futuristic AI-powered personal assistant , inspired by J.A.R.V.I.S. from Iron Man.  Designed to simplify your digital life, VYOM uses advanced language models and browser automation to handle complex tasks with simple voice or text commands.)**

* [#42](https://github.com/Th-Shivam/VYOM/pull/42): Centralize configuration for model names and file paths, issue #33 


<!-- OSS_CONTRIBUTIONS_END -->

## GitHub Activity

<div align="center">

![GitHub Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=harveenkaur282-web&theme=minimal&hide_border=true)

</div>

---

<div align="center">

If you're building something in AI engineering, agentic systems, backend software, or cloud engineering, feel free to connect.

**[github.com/harveenkaur282-web](https://github.com/harveenkaur282-web)**

</div>
