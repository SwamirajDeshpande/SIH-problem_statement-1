# 🏗️ PAIMANA Sentinel AI
### AI-Powered Predictive Analytics & Early Warning System for Infrastructure Project Monitoring

**PAIMANA Sentinel AI** is an intelligent infrastructure monitoring and decision-support platform developed as part of the **Smart India Hackathon (SIH)**. It leverages Machine Learning and predictive analytics to identify potential project delays, forecast cost overruns, and generate explainable risk scores for central-sector infrastructure projects.

The platform helps decision-makers identify high-risk projects early, understand the reasons behind potential delays, and explore corrective actions through an interactive What-if Simulator.

---

##  Key Features

| Module | Description |
|---|---|
| 📊 **Command Center** | Interactive dashboard displaying project KPIs, risk distribution, geographical risk mapping, and priority projects. |
| 🎯 **Risk Radar** | Visualizes delay probability against cost-overrun risk for infrastructure projects. |
| 🏗️ **Project Intelligence** | Provides project-wise risk scores, delay reasons, cost-overrun causes, predictions, and SHAP-based explanations. |
| 🚨 **Early Warning System** | Generates rule-based alerts with severity levels and acknowledgement and resolution workflows. |
| 📈 **Analytics** | Ministry, sector, and state-level benchmarking with detailed delay-reason analysis. |
| 💰 **Cost Intelligence** | Tracks cost escalation, sector-wise expenditure, and forecast cost exposure. |
| 🔮 **What-if Simulator** | Allows users to modify project progress, expenditure, and milestone recovery to evaluate potential outcomes. |
| 🤖 **AI Assistant** | Answers project-related questions using database-grounded information and an optional local LLM. |
| 📄 **PDF Reports** | Generates portfolio-level and individual project reports. |
| ⚙️ **Settings** | Displays system health, dataset information, model status, and theme preferences. |

---

## 🧠 Machine Learning & AI

The project integrates predictive models and explainable AI techniques to support infrastructure monitoring.

- **XGBoost:** Used for predicting project delays and cost overruns.
- **Scikit-learn:** Supports machine learning workflows and preprocessing.
- **SHAP:** Explains individual project predictions through risk-driving factors.
- **Risk Scoring Engine:** Combines multiple indicators into a unified project risk score.
- **Ollama + Llama 3.2:** Optional local language model for AI-assisted question answering.

### Project Risk Score

The system calculates a weighted risk score using four parameters:

| Parameter | Weight |
|---|---:|
| Delay Probability | 50% |
| Cost-Overrun Probability | 25% |
| Progress Gap | 15% |
| Spending/Progress Mismatch | 10% |

**Risk Classification:**

- Low: ≤ 30
- Medium: 31–60
- High: 61–80
- Critical: Above 80

*Note: These weights are prototype decision-support assumptions, not official government risk classifications.*

---

## 🏛️ System Architecture

The platform follows a modular architecture connecting the dataset, machine learning pipeline, backend services, database, and interactive frontend.

<img src="System Architecture -SIH.png" alt="System Architecture" width="800" style="border-radius: 8px; border: 1px solid #ddd; margin: 20px 0;"/>

flowchart TD
    %% Styling
    classDef default fill:#e6f2ff,stroke:#c2dcf7,stroke-width:1px,color:#0f3866,rx:8,ry:8;
    classDef db fill:#e6f2ff,stroke:#c2dcf7,stroke-width:1px,color:#0f3866;

    %% Nodes
    A("Project Dataset<br/>MoSPI PAIMANA + Synthetic<br/>Data")
    B("Data Preprocessing<br/>Feature Engineering")
    C("Machine Learning Models<br/>XGBoost Delay & Cost")
    D("Risk Analysis<br/>Risk Score + SHAP")
    DB[("SQLite Database")]

    E("FastAPI Backend<br/>REST APIs & Services")
    F("React Frontend<br/>Interactive Dashboard")

    G1("Command Center & Risk Radar")
    G2("Project Intelligence & Analytics")
    G3("Early Warning Alerts")
    G4("What-if Simulator")
    G5("AI Assistant")
    G6("Local Answer Engine /<br/>Optional Ollama LLM")
    G7("PDF Reports")

    %% Data & ML Pipeline
    A --> B
    B --> C
    C --> D
    D --> DB

    %% Backend <-> DB & Frontend
    DB <--> E
    E <--> F

    %% Frontend Features
    F --> G1
    F --> G2
    F --> G3
    F --> G4
    F --> G5
    G5 --> G6
    F --> G7

    %% Feature Calls to Backend
    G4 --> E
    G6 --> E
    G7 --> E

    class DB db
```[cite: 8]

Just paste that entire block (including the ```` ```mermaid ```` and ```` ``` ```` tags) into your `README.md` file, commit it, and GitHub will automatically render it as an interactive SVG diagram.
---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite, TypeScript |
| Styling | Tailwind CSS 4 |
| Visualization | Recharts, Leaflet |
| Backend | Python, FastAPI |
| Database | SQLite, SQLAlchemy |
| Machine Learning | XGBoost, Scikit-learn |
| Explainable AI | SHAP |
| AI Assistant | Ollama, Llama 3.2 |
| PDF Generation | ReportLab |
| Development Tools | Git, GitHub, VS Code |

---

## 📂 Project Structure

```text
PAIMANA-Sentinel-AI/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── services/
│   │   ├── ml/
│   │   ├── database/
│   │   └── utils/
│   ├── reports/
│   ├── paimana.db
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── api/
│   │   ├── hooks/
│   │   └── theme/
│   └── package.json
│
├── ml/
│   ├── features.py
│   ├── training/
│   └── models/
│
├── data/
│   ├── projects.csv
│   ├── projects_with_reason_and_source-v2.csv
│   └── build_dataset.py
│
├── docs/
│   └── PAIMANA_Sentinel_AI_Backend_API_Specification.md
│
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.13+
- Node.js 20+
- npm
- Git

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd PAIMANA-Sentinel-AI
```

### 2. Setup Backend

```bash
cd backend

python -m venv venv

.\venv\Scripts\activate

pip install -r requirements.txt

uvicorn app.main:app --reload
```

Backend API:

- API: http://127.0.0.1:8000
- Interactive API Documentation: http://127.0.0.1:8000/docs
- Health Check: http://127.0.0.1:8000/api/health

### 3. Setup Frontend

Open a new terminal:

```bash
cd frontend

npm install

npm run dev
```

Frontend: http://localhost:5173

The API base URL is configured through the frontend `.env` file:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

### 4. Optional: Configure Local AI Assistant

The AI Assistant works with a built-in database-grounded answer engine. For enhanced natural-language responses, you can optionally install Ollama.

1. Install Ollama from https://ollama.com
2. Download the Llama 3.2 model:

```bash
ollama pull llama3.2
```

The backend automatically detects the local Ollama service.

---

## 📊 Dataset & Data Processing

The project uses infrastructure project records sourced from the **MoSPI PAIMANA Flash Report (July 2026)**.

- 1,800 real project records.
- 1,800 synthetic records derived from real project data.
- Total dataset: 3,600 records.

The dataset includes project information, financial indicators, progress metrics, and additional reason-and-source information.

### Data Transparency

The platform distinguishes between verified, observed, inferred, anomalous, and synthetic information through provenance labels.

- **Verified – Official Record:** Information from official project records.
- **Observed:** Information reported in the MoSPI PAIMANA Flash Report.
- **Observed Anomaly:** Data-quality issues requiring verification.
- **Inferred:** Reasons derived from project performance metrics.
- **Synthetic:** Modeled project records.

The platform also identifies modeled historical trends and distinguishes them from actual reported project values.

---

## 🔍 What Makes This Project Different?

- Combines delay prediction and cost-overrun prediction in one platform.
- Provides explainable project-level risk assessments using SHAP.
- Includes source-aware delay and cost-overrun reason analysis.
- Offers interactive What-if simulations for evaluating possible interventions.
- Provides an early-warning mechanism for identifying critical projects.
- Supports locally hosted AI assistance without requiring paid AI APIs.
- Maintains transparency by distinguishing official, observed, inferred, and synthetic information.

---

## 🔐 Privacy & Deployment

- Uses a local SQLite database.
- Supports locally hosted AI through Ollama.
- Does not require paid external AI APIs.
- Keeps generated PDF reports within the backend reports directory.
- Uses database-grounded information for assistant responses.

---

## ⚠️ Important Notes & Limitations

- Predictions are model-based estimates and should not be interpreted as guaranteed outcomes.
- The risk score weights are prototype decision-support parameters.
- Historical trend and progress series are modeled because the source dataset represents a single monthly snapshot.
- Synthetic records are clearly distinguished from real project records.
- SHAP explanations indicate model drivers and do not independently establish actual project causation.

---

## 🎯 Project Objective

To transform traditional infrastructure project monitoring into a proactive, data-driven process through predictive analytics, explainable AI, and intelligent early-warning mechanisms.

**PAIMANA Sentinel AI aims to help decision-makers move from identifying project problems after they occur to anticipating risks before they escalate.**

---
## 👨‍💻 Author

Swamiraj Deshpande

Student | Computer Science and Engineering (AI & ML) at VIT Pune

## 👨‍💻 Developed For

**Smart India Hackathon (SIH)**

### PAIMANA Sentinel AI
*Predict. Monitor. Alert. Act.*

---

## 📜 License

This project is developed for educational, research, and hackathon purposes. A specific open-source license should be added to the repository before distributing it under an open-source license.

⭐ If you find this project interesting, consider starring the repository.
