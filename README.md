## 👋 About Me

- 🎓 **3rd-Year B.Tech in AI Engineering** @ G.H. Raisoni College of Engineering, Nagpur — CGPA **8.52/10**, expected graduation **2028**
- 💼 **Proteus Arc — Machine Learning Head Intern** (6 Oct 2026 – 6 Jan 2027): Leading practical ML & AI engineering workflows, dataset/model evaluation, EEG research readiness, and research-to-production pipelines
- 📚 **Intellipaat × IIT Indore — AI & Data Science Program** (Nov 2025 – Dec 2026): Structured training in machine learning, data science, and applied AI systems
- 📜 **Credentials:** [10+ Certifications Portal](#-certifications-portal) (jumps straight to the bottom portal)
- 🌐 **Profiles:** [Portfolio](https://sai-chintamani-portfolio.vercel.app/index.html) · [GitHub](https://github.com/saichintamani) · [LinkedIn](https://www.linkedin.com/in/sai-chintamani) · [Kaggle](https://www.kaggle.com/saichintamaniai) · [Credly](https://www.credly.com/badges/85b5785e-778a-4478-9905-a2c883e79f89/whatsapp)
- 🌱 **GSoC 2027 Preparation:** Active open-source contribution track focused on **Computer Vision** and **Python** (preparation goal, not yet selected)

---

## 🧰 Tech Stack & Architecture Flow
```mermaid
flowchart LR
  classDef core fill:#0D1117,stroke:#FF6B00,stroke-width:3px,color:#FFFFFF,font-weight:bold
  classDef pillar fill:#1A1A2E,stroke:#FF6B00,stroke-width:2px,color:#FFFFFF
  classDef fund fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#E2E8F0
  classDef ship fill:#064E3B,stroke:#34D399,stroke-width:2px,color:#ECFDF5

  subgraph Era1["2024–2025 · AI Fundamentals"]
    direction TB
    F1["ML & Stats<br/>NumPy · Pandas · Classical ML"]:::fund
    F2["NLP & Retrieval<br/>TF-IDF · SVD · LSA · Word2Vec"]:::fund
    F3["Data & Storage<br/>SQL · MySQL · MongoDB · EDA"]:::fund
  end

  CORE(["⚡ Sai Chintamani<br/>AI Systems Evolution"]):::core

  subgraph Era2["Core Engineering & Audit"]
    direction TB
    MCP["MCP Semantic Search<br/>From-Scratch Retrieval"]:::pillar
    AIDP["AIDP<br/>Leakage & Mechanistic Audit"]:::pillar
    AEOS["AEOS<br/>AI-Oriented System"]:::pillar
  end

  subgraph Era3["Shipped AI Applications"]
    direction TB
    LUMINA["🌕 LUMINA<br/>Vision · Boids · A* · NavCam"]:::ship
    AGENTS["MediReach · Samvaad · PrepMind<br/>Multi-Agent · Voice · EdTech"]:::ship
  end

  F1 --> CORE
  F2 --> CORE
  F3 --> CORE
  CORE ==> MCP
  CORE ==> AIDP
  CORE ==> AEOS
  MCP --> LUMINA
  AIDP --> AGENTS
  AEOS --> LUMINA

  CORE(["⚡ Sai Chintamani<br/>B.Tech AI · GHRCE Nagpur<br/>CGPA 8.52/10 · 2028"]):::core

  subgraph Systems["🛠️ Agentic & Audit Systems"]
    direction TB
    MCP["MCP Semantic Search<br/>TF-IDF · SVD · LSA · Word2Vec"]:::pillar
    AUDIT["AIDP & Proteus Arc<br/>Leakage Audit · T-GCN · ML Lead"]:::pillar
    AEOS["AEOS Runtime<br/>AI-Oriented System"]:::pillar
  end

  subgraph Shipped["🚀 Live Builds & Impact"]
    direction TB
    LUMINA["🌕 LUMINA<br/>64 Boids · A* · NavCam"]:::ship
    APPS["MediReach · PrepMind · Samvaad<br/>Next.js · FastAPI · Gemini · GPT-4o"]:::ship
  end

  CV --> CORE
  DATA --> CORE
  CORE ==> MCP
  CORE ==> AUDIT
  CORE ==> AEOS
  MCP --> LUMINA
  AUDIT --> APPS
  AEOS --> LUMINA
