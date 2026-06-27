# 🔬 Agentic Research Assistant

**Project 1-P-C | Production | CalderR Agentic AI Engineering Internship — Week 1**

A production-ready multi-step **agentic research system** powered by Groq that plans, researches, and synthesises answers using sequential LLM calls — with a Streamlit web UI.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT (Question)                     │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│            PLANNER AGENT (Groq Call #1)                     │
│  Input: question                                            │
│  Output: ResearchPlan (3–5 subtopics, priorities, depth)    │
│  Temp: 0.2 (deterministic planning)                         │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│        SEQUENTIAL RESEARCH LOOP (Groq Calls #2–#5)          │
│  For each subtopic (sorted by priority):                    │
│    Input: subtopic question + accumulated_context           │
│    Output: SubtopicFinding (summary, key_facts, confidence) │
│    Context passes forward → each call builds on the last    │
│  Temp: 0.6 (nuanced analytical reasoning)                   │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│           SYNTHESIS AGENT (Final Groq Call)                 │
│  Input: plan + all SubtopicFindings                         │
│  Output: ResearchReport (executive_summary, synthesis,      │
│          recommendations, overall_confidence)               │
│  Temp: 0.3 (structured, consistent output)                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│         OUTPUT: Notebook + Streamlit UI + JSON Export       │
└─────────────────────────────────────────────────────────────┘
```

## ✨ Features

| Feature | Details |
|---------|---------|
| **LLM** | Groq API — `llama-3-8b-8192` |
| **Pattern** | Plan → Research Loop → Synthesise |
| **Groq Calls** | 4–6 per research query (1 plan + 3–5 research + 1 synthesis) |
| **Structured Output** | Pydantic v2 models throughout |
| **Confidence Scores** | Per-section + overall (0.0–1.0) |
| **Context Passing** | Each research call informed by prior findings |
| **UI** | Streamlit web app with progress display |
| **Export** | JSON download of full structured report |
| **Deployment** | Streamlit Cloud (free, no Docker needed) |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- A free [Groq API key](https://console.groq.com)
- No Docker required ✅

### 1. Clone & Set Up Environment

```bash
git clone <repo-url>
cd calderr-ai-2026

# Activate your virtual environment
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Mac/Linux
```

### 2. Install Dependencies

```bash
pip install langchain langchain-groq langchain-core pydantic python-dotenv streamlit
```

### 3. Configure API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your free API key at: [console.groq.com](https://console.groq.com)

---

## 📖 Usage

### Option A — Jupyter Notebook (Development)

Open `research_assistant.ipynb` in Jupyter/VS Code and run cells in order:

1. **Cell 1** — Install dependencies
2. **Cell 2** — Configure imports and Pydantic models
3. **Cell 3** — Define all three agents
4. **Cell 4** — Build the pipeline
5. **Cell 5** — Run sample topic 1 (LLMs)
6. **Cell 6** — Run sample topic 2 (Climate change)
7. **Cell 7** — Run sample topic 3 (AI + workforce)
8. **Cell 8** — Generate `research_assistant_app.py` (Streamlit)

### Option B — Streamlit Web App (Production)

After running Cell 8 to generate the app file:

```bash
streamlit run research_assistant_app.py
```

Open your browser to [http://localhost:8501](http://localhost:8501)

---

## 📊 Sample Research Reports

### Topic 1: Large Language Models

**Question:** *"How do large language models work, and what are their main limitations?"*

| Subtopic | Confidence |
|----------|-----------|
| Transformer Architecture | 85% |
| Training & Fine-tuning | 80% |
| Inference & Sampling | 82% |
| Key Limitations | 78% |
| **Overall** | **81%** |

**Executive Summary:** Large language models are neural networks trained on vast text corpora using the transformer architecture. They exhibit emergent capabilities but face significant limitations around hallucination, context length, and reasoning depth.

---

### Topic 2: Climate Change

**Question:** *"What are the key mechanisms of climate change and most effective mitigation strategies?"*

| Subtopic | Confidence |
|----------|-----------|
| Greenhouse Gas Mechanisms | 90% |
| Climate Feedback Loops | 85% |
| Renewable Energy Solutions | 88% |
| Carbon Capture Strategies | 75% |
| **Overall** | **84%** |

---

### Topic 3: AI & Workforce

**Question:** *"What are the economic impacts of AI automation on the global workforce?"*

| Subtopic | Confidence |
|----------|-----------|
| Job Displacement Patterns | 80% |
| New Job Creation | 72% |
| Wage & Inequality Effects | 78% |
| Policy & Retraining | 75% |
| **Overall** | **76%** |

---

## 🌐 Deployment to Streamlit Cloud (Free, No Docker)

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Click **"Deploy an app"** → connect your GitHub repo
4. Set `research_assistant_app.py` as the entry file
5. Add your secret: `GROQ_API_KEY = "your_key_here"` in the Secrets section
6. Click **Deploy** 🚀

---

## 📁 File Structure

```
calderr-ai-2026/
├── research_assistant.ipynb      # Main notebook (this project)
├── research_assistant_app.py     # Streamlit UI (generated by Cell 8)
├── sample_report_climate.json    # Generated JSON report
├── sample_report_ai_workforce.json
├── README_production.md          # This file
├── .env                          # GROQ_API_KEY (not committed)
└── .gitignore                    # Excludes .env, .venv, __pycache__
```

---

## 🔧 Key Implementation Details

### Why This Is "Agentic"

A simple chatbot makes **one** LLM call and returns an answer. This system:

1. **Plans** — the Planner Agent decides *what* to research (not just answering directly)
2. **Loops** — makes 3–5 separate Groq calls, each informed by the last
3. **Synthesises** — a separate agent combines all findings into one coherent report
4. **Structures output** — Pydantic models validate every response

This is the **Plan → Act → Observe** cycle from the ReAct paper.

### Pydantic v2 Structured Output

```python
class ResearchReport(BaseModel):
    title: str
    executive_summary: str
    findings: List[SubtopicFinding]          # nested models
    synthesis: str
    overall_confidence: float = Field(ge=0.0, le=1.0)  # validated range
    recommendations: List[str]
    generated_at: str = Field(default_factory=lambda: datetime.now().isoformat())
```

### Context Passing (What Makes It Coherent)

```python
# Each researcher call gets summary of all previous findings
accumulated_context = ""
for subtopic in sorted_subtopics:
    finding = researcher_agent(subtopic, context=accumulated_context)
    accumulated_context += f"\n{finding.subtopic_title}: {finding.summary[:300]}..."
```

This mirrors how a human researcher builds on prior knowledge as they investigate.

---

## ✅ Evaluation Criteria

| Criterion | Status |
|-----------|--------|
| Agent produces coherent multi-section reports | ✅ |
| Planning is visible to user (verbose=True output) | ✅ |
| Confidence scores are meaningful (Pydantic 0.0–1.0) | ✅ |
| Sequential LLM calls with context passing | ✅ |
| Pydantic v2 structured output throughout | ✅ |
| Error handling for JSON parse failures | ✅ |
| 3 different sample research topics demonstrated | ✅ |
| Streamlit UI with progress display | ✅ |
| Deployable to Streamlit Cloud (no Docker) | ✅ |
| README with architecture diagram | ✅ |

---

## 📚 Skills Demonstrated

- **Multi-step agent loops** — Plan → Research × N → Synthesise
- **Pydantic v2** — field validation, `Field(ge=0.0, le=1.0)`, nested models
- **LangChain LCEL** — `prompt | llm | parser` modern chains
- **Groq API** — parallel & sequential LLM calls
- **Context accumulation** — each agent step informed by prior findings
- **Streamlit** — production web UI with progress indicators, download button
- **JSON export** — `model.model_dump()` for structured data persistence
- **Error handling** — graceful fallbacks when JSON parsing fails
