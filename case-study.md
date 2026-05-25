# Ife — AI Pre-Sales Chatbot
## System Architecture, Reasoning & Case Study

**Built for:** Praise Idowu — AI Engineer & Automation Specialist  
**Stack:** n8n · Groq(LLama-instruct) · PostgreSQL (Neon) · Custom Frontend  
**Purpose:** Qualify and capture leads 24/7 without manual effort

![Chatbot Workflow](chat-bot-workflow.png)

---

## 1. Overview

Ife is a pre-sales AI chatbot deployed on Praise's portfolio website. Its single job: engage visitors, detect genuine interest, surface a connect form at the right moment, and ensure Praise receives qualified leads directly — so she can reach out to them.

This document captures the full reasoning behind every architectural decision: what we tried, what failed, what we chose, and why. It is the source of truth for anyone extending or maintaining this system.

---

## 2. Why n8n

### What n8n is
n8n is a low-code workflow automation platform. It lets you visually connect nodes — triggers, logic, API calls, database operations — without writing a full application. It is the fastest path from idea to running system for solo builders and small teams.

### Why we chose it
- Praise already uses n8n for client automation work — it's a known environment
- Native PostgreSQL node with built-in chat memory (n8n_chat_histories)
- Built-in AI Agent node with Groq support
- Webhook trigger handles the chat API with minimal setup
- Deployable immediately — no infrastructure to provision

### What n8n does not give you
This is important to state clearly upfront.

**No built-in summarisation.** LangChain and LangGraph ship with ConversationSummaryMemory, ConversationSummaryBufferMemory, and token-aware trimming. These automatically compress conversation history when it grows too large. n8n has none of this. The context window management is entirely manual.

**No native observability.** LangSmith integrates natively with LangChain — every trace, token count, and chain step is automatically logged. n8n has no equivalent. Integrating Langfuse (the closest alternative) requires workarounds: either a community node (`n8n-nodes-llm-langfuse`) that wraps the LLM call, or routing calls through a LiteLLM proxy. Neither gives you full workflow-level traces — only LLM call logs.

**No framework abstractions.** Things LangChain handles with one line (memory type, retriever, chain type) require manual implementation in n8n Code nodes.

The tradeoff: n8n is faster to set up and easier to debug visually. LangChain gives you more power but demands more engineering. For Ife's scope — a focused pre-sales bot for a solo freelancer — n8n is the right call.

---

## 3. What We Tried and Why It Failed

### Attempt 1: Chat Summarisation (Borrowing from Langgraph)

Langgraph's ConversationSummaryMemory works like this:

Conversation grows
        ↓
Token threshold exceeded
        ↓
Summarization node runs
        ↓
Old messages → summarized
        ↓
Old messages removed/replaced
        ↓
Summary stored in graph state
        ↓
Future prompts include:
    - summary
    - latest messages

We attempted to replicate this in n8n:
Method 1:
It was complicated and very slow. Before getting to the agent, several conditionals and postgres call.

Method 2:
```
Turn N ends
→ n8n fires summarisation HTTP request to Groq
→ Groq returns compressed summary
→ n8n writes summary to Neon DB (session_id, summary)
→ Next turn: fetch summary, inject into system prompt
```

**Why it failed:**

The summarisation call added a second LLM round trip on every message. Combined with the Postgres read/write and the main Groq response, each turn had:
- 1 DB read (fetch summary)
- 1 Groq call (Ife's response)
- 1 Groq call (summariser)
- 1 DB write (save new summary)

Response time jumped to 4–8 seconds per message in testing. For a chat interface, anything above 3 seconds loses users. Speed was non-negotiable. We dropped this approach entirely.

There was also a correctness problem: the summariser is lossy. A user saying "I'm Sarah, I run a logistics company and need help automating our onboarding" might be compressed to "user mentioned their name and a need." The name could be dropped. The specifics could be flattened. For a bot whose entire job is to make the conversation feel human, lossy memory is a fundamental failure.

### Attempt 2: Redis for Session State

Redis — sub-millisecond reads, TTL-based session expiry, no schema.

Skipped it - will explore it later.

### Attempt 3: Full LangGraph Agentic Workflow

LangGraph's StateGraph with checkpointing handles everything automatically — memory, state, branching, interruption for human-in-the-loop. We considered rewriting Ife in Python using LangGraph.

**Why we didn't:**

- Praise's current infrastructure is n8n — adding a Python service means another deployment, another thing to maintain, another failure point
- The scope doesn't warrant it. Ife is not a multi-step autonomous agent. It is a conversation bot with one decision: when to show the connect button.
- The visual debuggability of n8n (you can watch each node fire in real time) is genuinely valuable when testing prompt changes

LangGraph is the right answer if Ife ever becomes more complex — multi-agent routing, autonomous follow-up sequences, CRM integration with branching logic. It is not the right answer for the current scope.

---

## 4. Articles and Research That Shaped This System

**Anthropic — Building Effective Agents**  
https://www.anthropic.com/engineering/building-effective-agents  
Core insight applied: "The most successful implementations weren't using complex frameworks. They were building with simple, composable patterns." This validated Method 3 (raw context window, no summariser) and the decision to stay in n8n rather than reach for LangGraph prematurely.

**Anthropic — Writing Effective Tools for Agents**  
https://www.anthropic.com/engineering/writing-tools-for-agents  
Shaped how the `show_connect_button` signal is designed: a single, clearly-named, unambiguous output field. Also informed the principle of making tools "ergonomic for the agent" — Groq outputs a JSON field, n8n handles the rest. Groq is not responsible for knowing how the frontend renders a button.

**Anthropic — Context Engineering (System Prompts)**  
https://platform.Groq.com/docs/en/build-with-Groq/context-editing  
Guided the condensing of the system prompt from ~700 words to ~320. Key principles applied: put the most important instruction first, eliminate redundancy, use the system prompt for rules not facts (facts go in the KB), keep format scannable.

**Spurnow — How Chatbots Qualify Leads**  
https://www.spurnow.com/en/blogs/how-do-chatbots-qualify-leads  
Informed the intent signal model (BANT-lite): detect need, commitment language, and timeline signals rather than asking for info upfront. Progressive profiling insight: one conversational question outperforms ten form fields.

**Drift / Intercom production patterns (general research)**  
Informed the "form inside chat" UX decision — Studely AI's pattern of showing a connect button that surfaces a form, rather than sharing a booking link, converts better and feels less transactional. The key insight: the bot surfaces the form at the right moment, and Praise reaches out to the lead — not the other way around.

**n8n Community — Langfuse Integration**  
https://github.com/orgs/langfuse/discussions/4397  
Confirmed that n8n has no native OpenTelemetry support. Informed the decision to use the community node `n8n-nodes-llm-langfuse` for monitoring rather than LangSmith.

---

## 5. How We Built This

### 5.1 The System Prompt

The system prompt went through three iterations.

**V1** was too long (~700 words). It repeated the connect button logic three times across three sections. It explained things Groq already knows. It used prose where a list would be clearer.

**V2** (current) is ~320 words following Anthropic's context engineering principles:
- Identity and purpose in the first 3 lines — most important instruction first
- Session state injected immediately after identity — Groq sees it before any rules
- One job stated in one sentence
- Rules as a flat scannable list — not nested headers
- The JSON output format stated once, exactly, with no ambiguity
- Removed everything Groq doesn't need to be told (be professional, don't be rude)

### 5.2 Context Memory: Method 3

After comparing three approaches, we chose **Method 3: context window of 10 turns, no summariser**.

| | Method 1 | Method 2 | Method 3 ✓ |
|---|---|---|---|
| Context window | 0 turns | 2 turns | 10 turns |
| Summary tool | Yes (every turn) | Yes (every turn) | No |
| LLM calls per turn | 2 | 2 | 1 |
| DB calls per turn | 2 | 2 | 1 |
| Speed | Slowest | Slow | Fastest |
| Memory fidelity | Lossy | Partial | Full |
| Complexity | High | High | Low |

**The decisive factor was speed.** A slow response causes users to leave. We cannot trade response speed for token savings at this scale — the cost difference between 10 turns of context vs. a 200-token summary is fractions of a cent per conversation. The user experience cost of a 5-second response is immeasurable.

**The secondary factor was fidelity.** Summaries lose specifics — names, exact phrasing, tone. These are exactly the things that make a pre-sales conversation feel human. We cannot afford to lose them.

10 turns covers the complete lifecycle of most Ife conversations (typical sessions are 6–12 turns). The full session history is preserved without compression.

**The 40-word output limit** compounds this correctly. Shorter responses mean less output tokens, lower latency, and the conversation stays focused. Guardrails on the input side (length limits, rule-based and model-based safety filters) keep the input side clean.

**500 words input limit*

### 5.3 The Connect Button Flow

The connect form flow works as follows:

```
Intent signal detected
        ↓
Ife responds with JSON: { output: "...", show_connect_button: true }
        ↓
n8n parses response, passes show_connect_button flag to frontend
        ↓
Frontend renders "Talk to Praise" button below the message
        ↓
User clicks → frontend renders inline form (no API call)
Fields: name*, email*, what do you need*, company (optional)
        ↓
User submits → frontend POSTs to /ife-lead webhook
        ↓
n8n saves to leads table, marks lead_saved = true
n8n sends email notification to Praise
        ↓
n8n returns: { output: "Thanks! Praise will be in touch with you soon." }
        ↓
Praise reaches out to the lead directly
```

**Why a form instead of a booking link:**  
The booking link pattern puts friction on the user (they must navigate, pick a time, complete a form). The form-inside-chat pattern keeps the user in the conversation, pre-qualifies them, and lets Praise initiate contact — which signals professionalism and control.

### 5.4 The Knowledge Base

The KB contains 12 documents covering: Praise's background, services, typical projects, tools, selected work, results/metrics, testimonials, backend development detail, AI systems detail, workflow automation detail, why hire Praise, and FAQs.

**What is not in the KB:** behavior rules, lead capture instructions, tone guidelines. These belong in the system prompt — instructions the agent always follows. The KB is for facts the agent retrieves when asked.

### 5.5 Typical Questions Users Ask

Based on the conversation patterns designed for, users typically ask:

**About services:** "Do you do RAG pipelines?", "Can you automate my support tickets?", "Do you build APIs?", "What's the difference between your AI chatbot and workflow automation services?"

**About fit:** "I'm in logistics — is that something you work with?", "Can you integrate with our existing CRM?", "Do you work with startups?"

**About past work:** "What have you built before?", "How did you reduce ticket resolution time?", "Can I see examples?"

**About process:** "How does a project with you start?", "How long does it take?", "Do you work alone or with a team?"

**Lead signals:** "We're struggling with X", "I need something like Y", "How much does this cost?", "How do we get started?"

---

## 6. Bottlenecks and Tradeoffs

### Bottleneck 1: n8n Response Latency
**Problem:** n8n adds overhead on every turn — workflow execution, node traversal, DB read, system prompt build, Groq API call, response parse, DB write. In testing, total round-trip is 2–4 seconds.  
**Tradeoff accepted:** This is within acceptable range for a chat interface (under 3 seconds for most turns). Eliminated the summariser to keep this acceptable.  
**Mitigation:** Postgres indexed on session_id. System prompt built in a single Code node. No unnecessary nodes in the hot path.

### Bottleneck 2: n8n Has No Native Observability
**Problem:** You cannot trace what Groq received, what it returned, and why it behaved a certain way — natively in n8n.  
**Tradeoff accepted:** We use the community node `n8n-nodes-llm-langfuse` for LLM call tracing, and rely on n8n's built-in execution logs for workflow-level debugging. This gives partial visibility, not full traces.  
**Mitigation:** See Section 7 (Monitoring).

### Bottleneck 3: Context Window Is Fixed at 10
**Problem:** If a user has an unusually long session (15+ turns), early turns fall out of context. The system prompt state injection (NAME, NEED) partially compensates but does not preserve all conversation detail.  
**Tradeoff accepted:** For Ife's use case, long sessions are rare. The connect button typically appears within 3–6 turns. If it hasn't appeared by turn 10, the user is likely browsing, not buying.  
**Mitigation:** If long sessions become common (visible in logs), add a hybrid: keep 10 raw turns + generate a summary only when turns exceed 10, triggered once rather than every turn.

### Bottleneck 4: Groq Can Miss the Intent Signal
**Problem:** Groq may not output `show_connect_button: true` at exactly the right moment — it may be early (pushy) or late (missed lead).  
**Tradeoff accepted:** Groq is non-deterministic. We cannot guarantee perfect timing on every conversation.  
**Mitigation:** The eval workflow (LLM-as-judge, 15 test cases across 13 categories) tests intent detection systematically. The system prompt intent signals are specific and ordered. The 40-word output limit keeps responses focused and reduces hallucination risk.

### Bottleneck 5: No Cross-Session Memory
**Problem:** A user who returns in a new session is treated as a stranger. Ife has no memory of previous conversations.  
**Tradeoff accepted:** Cross-session memory requires matching users across sessions (email or fingerprinting) and a separate long-term memory store. The complexity and privacy implications are not worth it for the current scope.  
**Mitigation:** The returning user fallback in the system prompt handles this gracefully: Ife acknowledges it doesn't have the previous chat and re-engages naturally.

---

## 7. Monitoring

### The Main Options

**Langfuse** is the recommended monitoring tool for this stack. It is open-source, self-hostable, and integrates with n8n through two paths:

**Path 1 — Community node (recommended):**  
Install `n8n-nodes-llm-langfuse` (by diwberg on GitHub). This wraps the LLM call and automatically sends traces to Langfuse — inputs, outputs, token counts, latency. Setup: install the community node, add Langfuse credentials (public key, secret key, base URL), replace the standard Groq node with the Langfuse-wrapped version.

**Path 2 — LiteLLM proxy:**  
Route all Groq API calls through LiteLLM with Langfuse as the callback. LiteLLM acts as a middleware layer — n8n sends requests to LiteLLM, LiteLLM forwards to Groq and logs to Langfuse. More infrastructure to manage but gives more control.

**What Langfuse gives you:**
- Every LLM call traced: input prompt, output, token count, latency, cost
- Session grouping (pass session_id as metadata)
- Prompt versioning (fetch prompts from Langfuse instead of hardcoding in n8n)
- LLM-as-judge evaluations (similar to the eval workflow we built)
- Dashboard: p50/p95 latency, token spend over time, error rate

**Important limitation:** Langfuse traces LLM calls, not n8n workflow steps. You won't see "Code node took 50ms" or "Postgres node took 120ms" in Langfuse — only the Groq call itself. For workflow-level tracing, use n8n's built-in execution logs.

**LangSmith** is the alternative. It is tightly integrated with LangChain but works with direct API calls too via the LangSmith SDK. It does not have a native n8n node. To use it, you'd send traces manually via HTTP Request nodes after each Groq call — workable but not clean.

**Recommendation:** Use Langfuse via the community node. It's the only path that gives you LLM observability inside n8n without significant additional infrastructure.

---

## 8. When to Use n8n vs. Write Code

### Use n8n when:
- Speed of setup matters more than architectural perfection
- The workflow is well-defined with predictable branching
- You need to connect existing tools (Postgres, email, Slack, CRMs) without writing API clients
- You want visual debugging — watching nodes fire in real time is genuinely useful
- The team knows n8n and doesn't have bandwidth to maintain a Python service

### Move to code (LangChain / LangGraph / direct API) when:
- You need built-in memory management (summarisation, token-aware trimming)
- You need full observability with LangSmith — traces, chain steps, tool calls
- The agent needs to make dynamic decisions about which tools to call (true agentic behaviour)
- You need multi-agent orchestration (orchestrator + worker agents)
- Response latency is critical and n8n's execution overhead is measurable
- The system needs to handle high concurrency (100+ simultaneous sessions)
- You want fine-grained control over retry logic, error handling, and fallbacks

### The honest assessment for Ife:
n8n is the right tool now. If Ife grows — more services, multi-step qualification, CRM sync, follow-up sequences — rewrite the core agent in Python with LangGraph. Keep n8n for the surrounding automation (email notifications, lead routing, Slack alerts). That hybrid is the most maintainable long-term architecture.

---

## 9. What This Second Sentence Means

From the FAQ:

> **"Does Praise work alone or with a team?"**  
> Praise works as an independent specialist. For projects that need additional resources, she coordinates accordingly.

The first sentence is clear. The second — "she coordinates accordingly" — is vague and should be rewritten.

**What it means:** If a project is large enough to need more people (a frontend developer, a designer, a second engineer), Praise brings in the right people herself. The client doesn't need to manage multiple contractors — Praise handles coordination.

**Better wording for the KB:**
> Praise works independently. For larger projects that need additional skills — a frontend developer, designer, or specialist — she brings in trusted collaborators and manages them directly. The client works with Praise, not a rotating cast of contractors.

---

## 10. System Architecture Summary

```
FRONTEND (Praise's portfolio site)
├── Chat widget (custom JS/React)
│   ├── Session ID generation (UUID on open)
│   ├── Example prompt buttons (static, frontend only)
│   ├── Message send → POST /ife-chat
│   ├── Renders show_connect_button flag → "Talk to Praise" button
│   ├── Button click → inline form (frontend only, no API call)
│   └── Form submit → POST /ife-lead
│
N8N WORKFLOWS
├── /ife-chat (main conversation)
│   ├── Webhook trigger
│   ├── Postgres: UPSERT session (ife_sessions table)
│   ├── Code: build dynamic system prompt (inject NAME, NEED)
│   ├── AI Agent: Groq Sonnet (n8n Postgres memory, 10-turn window)
│   ├── Code: parse response, extract show_connect_button flag
│   └── Respond to webhook: { output, show_connect_button }
│
└── /ife-lead (form submission)
    ├── Webhook trigger
    ├── Postgres: INSERT into leads table
    ├── Postgres: UPDATE ife_sessions SET lead_saved = true
    ├── Email: notify Praise (name, email, need, company)
    └── Respond: { output: "Thanks! Praise will be in touch with you soon." }
│
POSTGRES (Neon DB)
├── n8n_chat_histories (auto-managed by n8n, 10-turn window)
├── ife_sessions (session_id, name, need, lead_saved, last_active)
└── leads (session_id, name, email, company, need, created_at)
│
MONITORING
└── Langfuse (via community node n8n-nodes-llm-langfuse)
    ├── LLM call traces (input, output, tokens, latency)
    ├── Session grouping by session_id
    └── Prompt versioning (optional — pull system prompt from Langfuse)
│
RAG (Knowledge Base)
└── Vector DB: 12 documents (bio, services, projects, results, FAQs)
    Retrieved per turn based on user query similarity
```

