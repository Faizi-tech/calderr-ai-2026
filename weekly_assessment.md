# 📝 Weekly Assessment — Week 1
**CalderR Agentic AI Engineering Internship**  
Complete before Friday's standup. These test **conceptual clarity**, not memorisation.

---

## Instructions

Answer each question in the space provided. Aim for 2–4 sentences per conceptual question. For the technical question, include a real code example.

---

## Question 1 — Conceptual
**Explain the difference between a language model and an agent. What capabilities does an agent add?**

> **Your Answer:**
>
> A **language model** (like GPT-4 or llama-3) is a neural network that takes text input and generates text output in a single forward pass — it has no memory between calls and cannot take actions in the world.
>
> An **agent** wraps an LLM with additional capabilities:
> - **Memory** — it can recall prior conversation turns or store facts
> - **Tools** — it can call external APIs, search databases, run code
> - **Planning** — it decides *what to do next* rather than just responding
> - **Loops** — it can act, observe the result, and act again
>
> In short: an LLM is like a brain in a jar. An agent gives it hands, eyes, and the ability to take action in the world.

---

## Question 2 — Conceptual
**What is the 'context window' and why does it matter for agentic systems?**

> **Your Answer:**
>
> The **context window** is the maximum number of tokens (roughly, word-pieces) that an LLM can process in a single call. Everything the model knows about a conversation — user messages, AI responses, tool results, and the system prompt — must fit within this window. For example, `llama-3-8b` has an 8,192-token context window; GPT-4 Turbo supports up to 128,000 tokens.
>
> For **agentic systems** this creates a critical constraint:
> - Long conversations accumulate history that eventually exceeds the context window
> - Multi-step ReAct loops add Thought + Action + Observation for every step — this can grow quickly
> - Agents must use strategies like **summarisation memory** (compress old turns) or **vector memory** (retrieve only relevant history) to stay within limits
>
> Getting context management wrong is one of the most common causes of agent failure in production.

---

## Question 3 — Conceptual
**Describe the ReAct pattern. When would you use it versus a simple chain?**

> **Your Answer:**
>
> **ReAct** (Reasoning + Acting, Yao et al. 2022) is an agent pattern where the LLM interleaves three types of output in a loop:
> - **Thought** — the model reasons about what to do next
> - **Action** — the model calls a tool with specific arguments
> - **Observation** — the tool result is returned and appended to context
>
> This continues until the model produces a `FINAL_ANSWER`.
>
> **Use a simple chain** when: the task is deterministic, requires no external data, and can be solved in a single LLM call (e.g., "translate this text", "format this JSON").
>
> **Use ReAct** when: the task requires looking up real information, doing calculations, taking actions based on results, or when you don't know in advance how many steps are needed. The key signal is: *"the answer depends on information the model doesn't have in its training data."*

---

## Question 4 — Technical
**What is LCEL in LangChain? Write a 5-line example using the pipe operator.**

> **Your Answer:**
>
> **LCEL** (LangChain Expression Language) is a declarative way to compose LangChain components using the `|` (pipe) operator. Each component in a chain takes input and passes output to the next. This replaces the older `LLMChain` / `SequentialChain` classes and is more composable, streamable, and Pythonic.
>
> **5-line example:**
>
> ```python
> from langchain_groq import ChatGroq
> from langchain_core.prompts import ChatPromptTemplate
> from langchain_core.output_parsers import StrOutputParser
>
> # Build the chain using pipe operator: prompt | model | parser
> prompt  = ChatPromptTemplate.from_messages([("system", "You are a helpful assistant."),
>                                             ("human", "{question}")])
> llm     = ChatGroq(model="llama-3-8b-8192", groq_api_key="...")
> parser  = StrOutputParser()
>
> chain   = prompt | llm | parser          # LCEL pipe composition
> result  = chain.invoke({"question": "What is LCEL?"})
> ```
>
> The pipe operator means: format the prompt → send to LLM → parse the string output. Each `|` is equivalent to calling `.pipe()`.

---

## Question 5 — Technical
**Explain the role of temperature in LLM sampling. When would you set it to 0?**

> **Your Answer:**
>
> **Temperature** is a scalar that controls the randomness of the probability distribution over the next token during sampling:
> - `temperature = 0` → the model always picks the **highest-probability** token (fully deterministic, same input always produces same output)
> - `temperature = 0.7` → balanced creativity and coherence (good for most conversational tasks)
> - `temperature = 1.0` → sampling from the raw probability distribution
> - `temperature > 1.5` → very random, often incoherent
>
> **Set temperature to 0 when:**
> - You need **reproducible, testable** outputs (CI pipelines, unit tests)
> - The task is **structured** (generating JSON, SQL, code) where creativity is harmful
> - You're building an **evaluator or classifier** that must be consistent
> - Parsing the output programmatically (hallucinations from high temp break parsers)
>
> In the ReAct loop (Lab 1.2) we used `temperature=0.1` because we need the agent to reliably follow the `Thought: / Action:` format — high temperature would cause format violations.

---

## Question 6 — Design
**Design a simple agent architecture for a customer support chatbot. What tools would it need?**

> **Your Answer:**
>
> ### Architecture
>
> ```
> User Message
>     → Input Classifier (is this in scope?)
>         → Conversation Memory (retrieve recent history)
>             → ReAct Agent (LLM with tools)
>                 → Response Formatter
>                     → User Output
> ```
>
> ### Tools the Agent Needs
>
> | Tool | Purpose |
> |------|---------|
> | `search_knowledge_base(query)` | Look up FAQs, product docs, policies |
> | `lookup_order(order_id)` | Retrieve order status from database |
> | `create_ticket(issue, priority)` | Escalate complex issues to human agents |
> | `check_account(user_id)` | Retrieve subscription/account information |
> | `send_email(to, subject, body)` | Send confirmation emails |
>
> ### Key Design Decisions
>
> 1. **Domain guard** — classify input first; if outside support scope, redirect politely
> 2. **Session memory** — use `ConversationBufferMemory` or SQLite to persist per-session history
> 3. **Escalation path** — always provide a `create_ticket()` tool for issues the AI cannot resolve
> 4. **Structured outputs** — use Pydantic to validate all tool responses before the agent sees them
> 5. **Logging** — log every LLM call + tool result for audit and debugging

---

## ✅ Self-Assessment

Rate your understanding of each topic (1 = confused, 5 = confident):

| Topic | Your Rating |
|-------|------------|
| How LLMs work (transformers, tokenization, attention) | `/5` |
| Difference between LLMs and agents | `/5` |
| The ReAct pattern (Thought/Action/Observation) | `/5` |
| LangChain LCEL and chains | `/5` |
| Groq API usage | `/5` |
| Temperature and sampling parameters | `/5` |
| Prompt engineering techniques (zero-shot, few-shot, CoT) | `/5` |
| Python async + type hints + Pydantic | `/5` |

---

*Completed by: [Your Name]*  
*Date: 27 June 2026*  
*Week 1 — CalderR Agentic AI Engineering Internship*
