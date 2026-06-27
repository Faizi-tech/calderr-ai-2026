# 🤖 Intelligent CLI Assistant

**Project 1-I-A | Intermediate | CalderR Agentic AI Engineering Internship — Week 1**

A terminal-based AI assistant powered by the **Groq API** (llama-3-8b-8192) with conversation memory, domain personas, and a beautiful Rich terminal UI.

---

## 🏗️ Architecture

```
User CLI Input
    → LangChain LCEL ChatPromptTemplate (system + history + question)
        → ChatGroq (llama-3-8b-8192)
            → StrOutputParser
                → Rich Console Panel Output
                    → ConversationBufferMemory (HumanMessage + AIMessage)
```

## ✨ Features

| Feature | Details |
|---------|---------|
| **LLM** | Groq API — `llama-3-8b-8192` (free tier) |
| **Framework** | LangChain LCEL (`prompt \| llm \| parser`) |
| **Memory** | `ConversationBufferMemory` — unlimited turns |
| **Personas** | Programming · Cooking · History |
| **Commands** | `/clear` `/topic [name]` `/status` `/help` `/exit` |
| **Token Display** | Shows prompt + completion + total tokens per response |
| **UI** | Rich library panels, tables, spinners |

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- A free [Groq API key](https://console.groq.com)
- No Docker required

### 1. Clone & Set Up Environment

```bash
git clone <repo-url>
cd calderr-ai-2026

# Create virtual environment (if not already created)
python -m venv .venv
.venv\Scripts\activate  # Windows
# source .venv/bin/activate  # Mac/Linux
```

### 2. Install Dependencies

```bash
pip install langchain langchain-groq langchain-core python-dotenv rich
```

### 3. Configure API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get your free API key at: [console.groq.com](https://console.groq.com)

### 4. Run the Notebook

Open `intelligent_cli.ipynb` in Jupyter or VS Code and run all cells in order.

---

## 💬 Example Conversations

### Example 1 — Programming Domain (Multi-turn Memory)

```
[PROGRAMMING] You: What is a context window in LLMs?

🤖 Programming Expert — Turn 1
┌───────────────────────────────────────────────────────────────┐
│ A context window is the maximum amount of text (measured      │
│ in tokens) that an LLM can process at one time. For example,  │
│ llama-3-8b has an 8,192 token context window...               │
└───────────────────────────────────────────────────────────────┘
📊 Token Usage:  Prompt: 87  |  Completion: 243  |  Total: 330

[PROGRAMMING] You: How does that affect agent design?

🤖 Programming Expert — Turn 2
┌───────────────────────────────────────────────────────────────┐
│ Building on our discussion of context windows — for agentic   │
│ systems, the limited context window means you must...          │
└───────────────────────────────────────────────────────────────┘
```

### Example 2 — Topic Switching

```
[PROGRAMMING] You: /topic cooking
✅ Switched to: Cooking Expert
   Conversation history cleared for new topic.

[COOKING] You: How do I make a perfect risotto?
🤖 Cooking Expert — Turn 1
┌───────────────────────────────────────────────────────────────┐
│ A perfect risotto requires the 'mantecatura' technique...      │
└───────────────────────────────────────────────────────────────┘
```

### Example 3 — Status & Clear Commands

```
[HISTORY] You: /status
📊 Status
┌──────────────────────────────┐
│ Current Persona: History     │
│ Conversation Turns: 7        │
│ Messages in Memory: 14       │
│ Model: llama-3-8b-8192 (Groq)│
└──────────────────────────────┘

[HISTORY] You: /clear
✅ Conversation history cleared!
   Starting fresh — all previous messages removed.
```

---

## 🔧 Key Implementation Details

### Why LCEL Instead of LLMChain?

The original notebook used the deprecated `LLMChain` from `langchain.chains`. This project uses **LangChain Expression Language (LCEL)**:

```python
# ❌ Old (deprecated — causes ModuleNotFoundError with langchain>=1.0)
from langchain.chains import LLMChain
chain = LLMChain(llm=llm, prompt=prompt, memory=memory)

# ✅ New (LCEL — modern pipe-based composition)
chain = prompt | llm | StrOutputParser()
response = chain.invoke({"chat_history": history, "question": user_input})
```

### Why Groq Instead of Ollama?

The PDF requirement specifies **Groq API** (not local Ollama). Groq is:
- Free tier available at [console.groq.com](https://console.groq.com)
- Much faster inference (LPU hardware)
- No local GPU required
- No Docker/Ollama installation needed

---

## 📁 File Structure

```
calderr-ai-2026/
├── intelligent_cli.ipynb    # This project (1-I-A)
├── .env                     # Your GROQ_API_KEY (not committed)
├── .gitignore               # Excludes .env and .venv
└── README_intermediate.md   # This file
```

## ✅ Evaluation Criteria

| Criterion | Status |
|-----------|--------|
| Conversation history works across 10+ turns | ✅ |
| Handles errors gracefully (try/except on all LLM calls) | ✅ |
| README clearly documents setup | ✅ |
| Code is clean and uses type hints | ✅ |
| Uses Groq API (per PDF spec) | ✅ |
| Uses modern LCEL (not deprecated LLMChain) | ✅ |
| `/clear` resets memory | ✅ |
| `/topic` switches domain persona | ✅ |
| Token usage displayed per response | ✅ |
| Rich library for formatted output | ✅ |

---

## 📚 Skills Demonstrated

- **LangChain LCEL** — modern `prompt | llm | parser` chains
- **Groq API** integration with `langchain-groq`
- **Conversation Memory** — `HumanMessage` / `AIMessage` history
- **Prompt Engineering** — domain-specific system prompts
- **Rich Terminal UI** — panels, tables, spinners, styled text
- **Python CLI design** — command parsing, loop patterns
- **Error handling** — graceful API failure recovery
- **python-dotenv** — secure API key management
