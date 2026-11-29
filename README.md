 <div align="center">

# 🚀 AI DecisionOS

### 🧠 Intelligent AI Decision Routing & Context Optimization

**A Local-First AI Decision Intelligence Platform**

Optimize Context • Route Smarter • Decide Confidently

<br/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-black?style=for-the-badge)](https://ollama.com/)

<br/>

**An intelligent orchestration layer between AI models, machine learning, and human decision-making.**

</div>

---

## 📊 Dashboard at a Glance

AI DecisionOS provides a centralized dashboard to monitor AI decisions, provider usage, context optimization, and system performance.

| Dashboard Metric | What It Tracks |
|:---:|:---|
| 📈 **Total Requests** | Total processed decisions and provider-wise usage |
| ⚡ **Average Latency** | Measured end-to-end decision pipeline latency |
| 🧠 **Token Reduction** | Average reduction in context tokens |
| 💰 **Estimated Savings** | Estimated savings based on configurable token pricing |
| 👥 **Human Review Queue** | Low-confidence decisions awaiting human review |

<div align="center">

**Live Analytics • Provider Monitoring • Decision Intelligence**

</div>

> All dashboard metrics are dynamically calculated from stored application data. No fabricated performance figures or predefined success metrics.

---

## 💡 What is AI DecisionOS?

AI DecisionOS is a local-first AI decision platform that intelligently processes incoming requests, optimizes context, selects appropriate AI providers, and evaluates decision confidence.

Rather than sending every request to a large language model, the system combines lightweight machine learning with local LLM capabilities to create an efficient decision pipeline.

### ⚙️ Core Intelligence

- **Jev Decision Engine** — ML-based structured decision processing.
- **Ollama Integration** — Local LLM reasoning for complex tasks.
- **Smart AI Router** — Task-based provider selection and fallback.
- **Context Optimizer** — TF-IDF relevance filtering and redundancy removal.
- **Confidence Evaluation** — Automatic decisions or human escalation.
- **Benchmark Engine** — Provider and context optimization comparisons.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧠 Intelligent AI Routing
- Hybrid AI provider architecture
- Task-based routing
- Confidence-aware escalation
- Automatic provider fallback

</td>
<td width="50%">

### ⚡ Context Optimization
- TF-IDF relevance scoring
- Duplicate sentence removal
- Token budget enforcement
- Context compression

</td>
</tr>
<tr>
<td width="50%">

### 📊 Benchmark Analytics
- Jev vs Ollama comparison
- Raw vs optimized context
- Average and P95 latency
- Throughput and accuracy

</td>
<td width="50%">

### 👥 Human-in-the-Loop
- Low-confidence detection
- Review queue management
- Reviewer decision submission
- Persistent decision history

</td>
</tr>
</table>

### 📈 Analytics & Monitoring

- Provider usage visualization
- Confidence distribution charts
- Real-time dashboard refresh
- Decision history tracking
- Benchmark result monitoring
- Provider health status

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["📥 Incoming Request"] --> B["Flask REST API"]
    B --> C["Context Optimizer"]
    C --> D["Intelligent AI Router"]

    D --> E["Jev ML Engine"]
    D --> F["Ollama Local LLM"]

    E --> G["Confidence Evaluation"]
    F --> G

    G --> H{"Confidence Check"}

    H -->|High Confidence| I["Automatic Decision"]
    H -->|Low Confidence| J["Human Review"]

    I --> K["PostgreSQL"]
    J --> K

    K --> L["React Analytics Dashboard"]
```

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI & Charts | CSS, Recharts |
| Backend | Python, Flask |
| Machine Learning | Scikit-learn, TF-IDF |
| AI Integration | Jev, Ollama |
| Database | PostgreSQL, SQLite |
| API Architecture | REST API |
| Testing | Pytest |
| Containerization | Docker, Docker Compose |

---

## 🔀 How Intelligent Routing Works

AI DecisionOS uses a hybrid decision architecture.

| Scenario | Processing |
|---|---|
| Structured task | Jev ML Engine |
| Complex task | Ollama LLM |
| Low Jev confidence | Escalation to Ollama |
| Ollama unavailable | Jev fallback |
| Low-confidence outcome | Human Review Queue |

The routing engine uses configurable thresholds to determine when a decision can be processed automatically and when additional reasoning or human intervention is needed.

---

## 🧠 Context Optimization Pipeline

The context optimizer reduces unnecessary information before AI processing.

```text
Original Context
       │
       ▼
Approximate Token Counting
       │
       ▼
Duplicate Sentence Removal
       │
       ▼
TF-IDF Relevance Scoring
       │
       ▼
Token Budget Enforcement
       │
       ▼
Optimized Context
       │
       ▼
AI Decision Engine
```

**Optimization techniques:**

- Deterministic offline token counting.
- Sentence-level redundancy removal.
- TF-IDF cosine similarity.
- Query-based relevance ranking.
- Configurable token budgets.
- Estimated token savings.

---

## 📊 Benchmarking & Evaluation

The built-in benchmark engine compares AI providers under different context-processing configurations.

| Evaluation | Description |
|---|---|
| ⏱️ Average Latency | Average processing time |
| 📉 P95 Latency | 95th-percentile processing latency |
| 🚀 Throughput | Requests processed per second |
| 🎯 Accuracy | Classification accuracy against supplied labels |
| 🧠 Confidence | Average provider confidence |
| ✂️ Token Reduction | Reduction in context token count |
| 💵 Estimated Cost | Estimated token-based processing cost |

### Benchmark Configurations

- Jev + Raw Context
- Jev + Optimized Context
- Ollama + Raw Context
- Ollama + Optimized Context

Benchmark results are generated through actual timed pipeline executions. Availability of Ollama determines whether its benchmark configurations can run.

---

## 📂 Project Structure

```text
AI-DecisionOS/
│
├── frontend/
│   └── src/
│       ├── api/
│       ├── components/
│       │   ├── OverviewCards.tsx
│       │   ├── BenchmarkResults.tsx
│       │   ├── DecisionHistory.tsx
│       │   ├── ReviewQueue.tsx
│       │   ├── ProviderUsageChart.tsx
│       │   └── ConfidenceDistribution.tsx
│       ├── pages/
│       │   └── Dashboard.tsx
│       └── styles/
│
├── backend/
│   ├── api/
│   ├── data/
│   ├── models/
│   ├── providers/
│   ├── repositories/
│   ├── schemas/
│   ├── services/
│   ├── tests/
│   ├── utils/
│   ├── app.py
│   ├── wsgi.py
│   └── requirements.txt
│
├── docker-compose.yml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- PostgreSQL (or SQLite for local development)
- Ollama (optional)
- Git

### 1. Clone Repository

```bash
git clone https://github.com/YOUR-USERNAME/AI-DecisionOS.git

cd AI-DecisionOS
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment:

**Windows**

```powershell
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables:

```powershell
copy .env.example .env
```

Start the backend:

```bash
python wsgi.py
```

Backend: `http://localhost:5000`

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend

npm install

npm run dev
```

Frontend: `http://localhost:5173`

### 4. Configure Ollama (Optional)

Install Ollama:

https://ollama.com/

Download the configured model:

```bash
ollama pull llama3.2
```

Start the Ollama service:

```bash
ollama serve
```

---

## 🐳 Docker Deployment

Run the complete application stack from the project root:

```bash
docker compose up --build
```

Download the model after starting the services:

```bash
docker compose exec ollama ollama pull llama3.2
```

| Service | Local Address |
|---|---|
| Frontend | `http://localhost:4173` |
| Backend | `http://localhost:5000` |
| PostgreSQL | `localhost:5432` |
| Ollama | `http://localhost:11434` |

---

## 🔌 REST API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Provider health |
| POST | `/api/decisions` | Create a decision |
| GET | `/api/decisions` | Decision history |
| GET | `/api/decisions/<id>` | Decision details |
| GET | `/api/review/queue` | Pending reviews |
| POST | `/api/review/<id>/resolve` | Resolve a review |
| GET | `/api/dashboard/summary` | Dashboard analytics |
| POST | `/api/benchmarks/run` | Execute benchmark |
| GET | `/api/benchmarks` | Benchmark history |
| GET | `/api/benchmarks/<id>` | Benchmark details |

---

## 🧪 Testing & Benchmark Execution

Run backend tests:

```bash
cd backend

pytest tests/ -v
```

Run benchmark:

```bash
python run_benchmark.py
```

Run without Ollama:

```bash
python run_benchmark.py --no-ollama
```

---

## 🔮 Future Enhancements

- Advanced multi-provider orchestration.
- Improved confidence calibration.
- Expanded domain-specific ML datasets.
- Enhanced decision explainability.
- Authentication and role-based access control.
- Advanced analytics and monitoring.
- More comprehensive benchmark evaluation.

---

## ⚠️ Engineering Notes

- Token counts are deterministic approximations, not model-specific BPE counts.
- Ollama confidence is heuristic rather than calibrated probability.
- Estimated dollar savings depend on configurable token pricing.
- The bundled benchmark dataset is intended for demonstration, not statistically conclusive evaluation.
- Production deployment requires additional security, authentication, and validation.

---

## 👨‍💻 Built By

<div align="center">

### Aditya Jayant Ahirrao

**Computer Engineering | AI/ML | Generative AI | Python**

Building practical AI systems through machine learning, intelligent automation, and local-first AI engineering.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Aditya728--ace-181717?style=for-the-badge&logo=github)](https://github.com/Aditya728-ace)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/aditya-ahirrao-733b6026b/)

---

**⭐ If you find this project interesting, consider giving it a star!**

*Designed to make AI decisions smarter, faster, and more accountable.*

</div>
