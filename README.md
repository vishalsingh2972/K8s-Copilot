# ⎈ K8s Copilot

*Your event-driven, AI-powered internal telemetry pipeline for diagnosing and fixing Kubernetes clusters in real-time.*

---

## 🌟 Overview

**K8s Copilot** is an intelligent, asynchronous troubleshooting engine designed to eliminate the operational friction of manual incident response. Instead of forcing DevOps engineers to dig through endless rows of raw terminal logs and run dozens of disjointed `kubectl` commands during a high-severity outage, K8s Copilot intercepts cluster anomalies, correlates system state, and pipes them directly into advanced Large Language Models via OpenRouter.

The system bypasses typical HTTP gateway timeouts by utilizing an event-driven design, delivering **Root Cause Analysis**, **Fix Recommendations**, and executable **Remediation Scripts** directly to a real-time streaming dashboard.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart TD
    A["☸️ User Initiates Cluster Investigation"]

    subgraph Cluster_Ingestion ["🔍 Subprocess Inspection Engine"]
        B["📋 pod_inspector.py<br/>Current State & Restarts"]
        C["📝 events_analyzer.py<br/>Time-Filtered Cluster Events"]
        D["🌐 network_inspector.py<br/>Selectors & Service Mismatches"]
    end

    subgraph Async_Pipeline ["🌊 Streaming & AI Core"]
        E["⚡ FastAPI Yield Generator<br/>Server-Sent Events (SSE)"]
        F["🧠 OpenRouter (Gemini 2.5 Flash)<br/>Deterministic JSON Analysis"]
        G["🛠️ Fallback & Fencing Parser<br/>Graceful Handling of Markdown/JSON"]
    end

    subgraph Data_Security ["🗄️ Persistence & Isolation"]
        H["🔐 InsForge Session Proxy<br/>Authentication & Middleware"]
        I["🗃️ InsForge BaaS Ledger<br/>PostgreSQL + RLS Isolation"]
    end

    subgraph Deliverables ["🎨 Next.js Live Dashboard"]
        J["📊 Investigation Timeline"]
        K["🚨 Severity Tier Card"]
        L["🧠 Root Cause Breakdowns"]
        M["💻 Copyable Kubectl Fixes"]
    end

    A --> B & C & D
    B & C & D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K & L & M

```

---

## 🎥 Demo Video

See K8s Copilot capture live cluster failures and generate root-cause fixes instantly:

[(View Live Demo on X)](https://x.com/vishalsingh2972/status/2065684282203644147?s=20)

---

## 📝 Technical Deep Dive & Blog

Read the engineering design document covering the operational decisions behind the telemetry pipeline:

[Read the Deep Dive Document](https://docs.google.com/document/d/1uOwlQk6d7ZD5ZJ4lWFOYHA4dUwRsCN5Z/edit?usp=sharing)

---

## 📌 Project Architecture & Rationale

When an engineer flags a namespace or context for verification, the system triggers a telemetry compilation pipeline:

1. **Context-Isolated Ingestion:** Executes isolated `kubectl` subprocess layers rather than generic SDK scripts, inheriting active system RBAC properties naturally.
2. **Telemetry Compaction:** Raw cluster outputs are stripped of boilerplate metadata, structured into unified representations, and packaged for rapid inference.
3. **Strict JSON Parsing Post-Flight:** Raw outputs from the LLM pass through a boundary-fencing parser. If the model introduces unexpected markdown syntax or code wraps, the parser sanitizes the response payload on the fly before persisting it.
4. **Asynchronous Streaming UI:** Real-time diagnostics are pushed via Server-Sent Events (SSE). The user watches live inspection updates step-by-step (`Pods` ──> `Logs` ──> `Events` ──> `Network` ──> `Diagnosis`) instead of staring at a locked loading spinner.

---

## 👩‍💻 Real-World Example: Triaging an Incident

> An on-call engineer gets page-alerted at 3:00 AM regarding a broken order processing backend service. Instead of spending 20 minutes copying logs and tracing Kubernetes network selectors manually:
> **Scenario A (Service Mismatch):** The engineer triggers a scan via K8s Copilot. The backend streams through pods, active logs, and service definitions. Within seconds, the dashboard flags a `Service Mismatch` irregularity: a new deployment changed its label from `app: order-processor` to `app: order-v2`, but the load balancer service was never updated. K8s Copilot delivers the diagnostic breakdown along with a single `kubectl patch` command to apply instantly.
> **Scenario B (Stale Event Mitigation):** In standard environments, old warning logs from cluster restarts generate endless noise. K8s Copilot's filtering engine isolates events outside a tight 5-minute recency window, ensuring the generated diagnosis points straight to the current failure vector rather than historical cluster drift.

---

## 🛠️ Tech Stack & Engineering Rationale

| Layer | Technology | Engineering Selection Reason |
| --- | --- | --- |
| **Frontend Platform** | **Next.js 14+** | Formulates the live streaming panels and dashboard view via client-side SSE streams. |
| **Styling Engine** | **Tailwind CSS** | Simplifies complex terminal and telemetry logs into digestible layouts. |
| **API Framework** | **FastAPI (Python)** | High-throughput asynchronous orchestration framework utilizing native `yield` generators. |
| **BaaS Infrastructure** | **InsForge** | Zero-infra database management providing instant PostgreSQL, PostgREST API generation, and secure Row Level Security (RLS). |
| **AI Engine Pipeline** | **OpenRouter (Gemini 2.5 Flash)** | Ultra-fast inference latency coupled with broad tokens-per-second processing capabilities. |
| **Deployment Engine** | **Docker Compose** | Bundles frontend components and backend microservices while safely mapping host system contexts. |

---

## 📋 Telephony & State Machine Logic

* **`CONTEXT_DISCOVERED`**: Scans user `kubeconfig` pathways to identify available host environments.
* **`INSPECTION_INITIALIZED`**: Launches parallel internal subprocess routines across active pods.
* **`TELEMETRY_FILTERED`**: Filters events strictly by a 5-minute window to eliminate historical noise.
* **`LLM_PAYLOAD_DISPATCHED`**: Pushes clean metrics into OpenRouter using highly structured system templates.
* **`FENCE_SANITIZED`**: Intercepts unexpected JSON syntax or markdown wrappers before structural parsing.
* **`LEDGER_PERSISTED`**: Syncs diagnosis records down to the secure InsForge database.
* **`STREAM_RESOLVED`**: Pushes final UI state changes across the open Server-Sent Events gateway.

---

## 🚀 What I Learned from this Project

* **Architecting Multi-Modal Pipelines:** Building K8s Copilot highlighted the complex balance of stitching asynchronous subprocess outputs to cloud-hosted inference layers without letting webhooks or gateways time out.
* **Managing Structural LLM Output:** Taming structured data requires more than a simple system prompt. I designed a reliable, custom multi-tier parsing engine to handle unexpected markdown enclosures elegantly.
* **Handling High-Density Telemetry Noise:** Working directly with live cluster event loops forced me to find creative ways to handle data clutter. Implementing strict time-based windows proved essential to keep the AI focused on current problems instead of historical noise.
* **Event-Driven UI Streaming:** Building native Python generator pipelines for streaming diagnostics significantly improved my understanding of performance under pressure, transforming what would be a sluggish 15-second wait into an active, clear step-by-step dashboard.

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your machine:

* **Docker & Docker Compose**
* **Kubectl** (configured with access to a cluster like Kind, Minikube, EKS, etc.)
* **Node.js v18+**

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/vishalsingh2972/K8s-Copilot.git
cd K8s-Copilot

```

### 2️⃣ Configure Environment Variables

```bash
cp backend/.env.example backend/.env

```

Edit `backend/.env` with your variables:

```env
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxx
OPENROUTER_MODEL=google/gemini-2.5-flash
KUBECONFIG_PATH=~/.kube/config
INSFORGE_URL=https://your-app.region.insforge.app
INSFORGE_ANON_KEY=ik_xxxxxxxxxxxxxxxx

```

### 3️⃣ Synchronize Database Models

Execute the underlying data structures straight against your InsForge instance:

```bash
npx -y @insforge/cli@latest db query "$(cat backend/schema.sql)"

```

### 4️⃣ Fire Up the Stack

```bash
docker-compose up -d

```

* **Backend Endpoint:** `http://localhost:8000`
* **Health Check:** `http://localhost:8000/health`

### 5️⃣ Run Frontend Dev Server

```bash
cd frontend
npm install
npm run dev

```

* **Dashboard Control Panel:** `http://localhost:3000`

---

## 🔌 API Summary

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | ❌ | Verification heartbeat |
| `GET` | `/clusters` | ✅ | Discovers available active target contexts |
| `POST` | `/investigate` | ✅ | Launches diagnostic tasks and processes downstream SSE pipelines |
| `GET` | `/investigations` | ✅ | Extracts the log history matching active user contexts |
| `DELETE` | `/investigations/{id}` | ✅ | Clears specific diagnostic run historical records |

---

## 🤝 Contributing

Contributions are always welcome. Feel free to open an issue or submit a pull request on the repository's [issues page](https://github.com/vishalsingh2972/K8s-Copilot/issues).

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---

*Built with ❤️ for DevOps Engineers everywhere.*