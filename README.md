<div align="center">

# 🏎️ OpenPitwall
## Enterprise F1 AI Strategy Engine

<br/>

*"The Pitwall Runs on Math. Ours Runs on Machine Learning."*

<br/>

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep_LSTM-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_RAG-FF6B35?style=for-the-badge)](https://www.trychroma.com)
[![LLaMA3](https://img.shields.io/badge/LLaMA_3-AI_Engineer-2C2C2C?style=for-the-badge)](https://ollama.com)

<br/>

> **An open-source-inspired, enterprise-grade Formula 1 race strategy platform.**
> Predicts tire degradation cliffs, auto-generates race strategy reports, and provides
> context-aware AI decisions — all running at **10Hz**, **locally**, with **zero cloud dependency.**

</div>

---

## 🎯 What Problem Does This Solve?

In modern F1, the difference between **P1 and P3** is often a single correct pit call made 3 laps earlier than your competitor. Strategy teams at top constructors use proprietary systems worth millions to forecast tire degradation, undercut windows, and compound selection.

**OpenPitwall democratizes that intelligence.**

It is a full-stack, production-grade analytics platform that combines:
- **Deep Learning** to predict tire cliff drop-offs *before they happen*
- **RAG AI** that reads historical race documents to add strategic memory
- **Real-time telemetry** streaming to a professional race cockpit UI

---

## ⚡ Core Capabilities

<table>
<tr>
<td width="50%">

### 🧠 Deep Predictive Network
A **Stacked 2-Layer LSTM** with Multi-Head Attention, Batch Normalization, and Dropout.

- Predicts tire pace delta **1 lap ahead**
- Compound-weighted degradation coefficients
- Real-time Confidence Score output
- Cliff detection threshold: `>0.8s` drop = Pit Flag

</td>
<td width="50%">

### 📚 RAG Knowledge Base
A local **ChromaDB Vector Database** that ingests unstructured documents.

- Upload FIA rulebooks, race reports, setup sheets
- HuggingFace `all-MiniLM-L6-v2` embeddings
- AI retrieves historical context before every strategy call
- *"In 2022 at Monza on Lap 18, the undercut was decisive..."*

</td>
</tr>
<tr>
<td width="50%">

### 📡 Real-Time Telemetry Engine
A **FastAPI WebSocket** multiplexer broadcasting at 10Hz.

- FastF1 historical data ingestion
- Custom CSV / JSON / XLSX data upload API
- Structured lap-by-lap SQLite persistence
- Live tire temp, RPM, engine temp, fuel load

</td>
<td width="50%">

### 📄 AI Race Strategy Report
**One click** generates a full post-race debrief.

- LLaMA 3 Chief Strategist analysis
- What went well, what failed, why
- RAG-augmented historical comparisons
- Instant **PDF export** for team debriefs

</td>
</tr>
</table>

---

## 🏗️ System Architecture

```mermaid
graph TD
    %% Structured Pipeline
    A[FastF1 External API / Live CAN Bus] -->|Telemetry Stream| B(FastAPI Data Ingestion)
    B -->|Cleaned Laps| C{PyTorch LSTM Inference}
    B -->|Lap Times| D[(SQLite Data Warehouse)]
    
    %% Unstructured Pipeline (RAG)
    U1[Historical PDFs / Rulebooks] --> U2[Recursive Text Splitter]
    U2 -->|Embeddings| U3[(ChromaDB Vector Store)]
    
    %% AI Fusion
    C -->|Pace & Cliff Metrics| E[Local LLM Race Engineer]
    U3 -->|Retrieved Historical Context| E
    
    C -->|Predicted Drop-off| F(WebSocket Multiplexer)
    E -->|Context-Aware Strategy Call| F
    
    %% Frontend
    F -->|10Hz JSON Payload| G[Next.js Frontend]
```

---

## 📊 Prediction Inputs — What the Model Reads

| Feature | Description | Weight |
|---|---|---|
| `Rolling Avg Lap Time` | 3-lap window of sector times (seconds) | Primary |
| `Tyre Life` | Laps completed on current compound | Critical |
| `Compound Index` | Soft=2 / Medium=1 / Hard=0 | Modifier |
| `Degradation Coefficient` | `TyreLife × CompoundPenalty` | Computed |
| `Pace Delta` | Current lap vs. stint best | Trigger |

**Output:** Predicted next-lap drop-off (seconds) + Confidence Score (%)

---

## 🖥️ The Cockpit UI

The dashboard is designed to look and feel like a professional F1 pitwall display:

- **Dark telemetry cockpit** aesthetic with real-time animated gauges
- **Fixed ETL Console** — data streams in without disrupting layout
- **AI Strategy Terminal** — radio-style strategy calls in real time
- **Pace Forecasting Chart** — LSTM look-ahead visualized vs. actual
- **Knowledge Base Tab** — drag-and-drop PDF vectorization interface

---

## 🔬 Technology Stack

| Layer | Technology |
|---|---|
| **Neural Network** | PyTorch — Stacked LSTM + MultiHead Attention + BatchNorm |
| **AI Strategy Engine** | LangChain + Ollama LLaMA 3 (fully local) |
| **Vector Database** | ChromaDB + HuggingFace Sentence Transformers |
| **API Backend** | FastAPI + Uvicorn ASGI (async, non-blocking) |
| **Data Source** | FastF1 (official F1 telemetry data library) |
| **Frontend** | Next.js 14 + Tailwind CSS + Framer Motion + Recharts |
| **PDF Export** | jsPDF + html2canvas (client-side, no server needed) |
| **Database** | SQLite via SQLAlchemy ORM |

---

## 🤝 Interested in Collaboration?

This project is **under active development** as a professional-grade motorsport analytics platform.

If you are from an **F1, F2, MotoGP, or endurance racing team** and want to explore how this system could enhance your data science or strategy engineering workflow — I would love to connect.

**📬 Get in touch:** [GitHub Profile](https://github.com/littleDataChamp)

> *Source code is maintained in a private repository to protect proprietary IP.*
> *Architecture documentation, model specifications, and API contracts available on request.*

---

<div align="center">

**Built with passion for motorsport, mathematics, and machine learning.**

*Star ⭐ this repo if you think AI belongs on the pitwall.*

</div>
