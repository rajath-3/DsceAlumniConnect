# Studio-ILIOS Masterclass: The Agentic Stack

## Lesson 1: Stateful RAG (Retrieval-Augmented Generation)

### The Problem
Standard RAG is **stateless**. If a user asks "What's the best treatment?" the system searches its database, finds an answer, and returns it. If the user asks a follow-up, the system has forgotten the previous context unless the entire history is sent back (which is expensive and slow).

### The Stateful Solution
We implement a **Context-Aware Memory System**.
1. **The State Object**: A persistent JSON object stored in Redis. It tracks:
   - **User Intent**: What is the user trying to achieve *right now*?
   - **Entity Memory**: Facts learned during the chat (e.g., "User is a 24-year-old female").
   - **Retrieval State**: What documents have already been searched to avoid repetition.
2. **Dynamic Prompting**: The system "injects" this state into every new query. 
   - *Stateless Query*: "Search for skin rash treatments."
   - *Stateful Query*: "Search for skin rash treatments *specifically for a patient allergic to Penicillin* (retrieved from state)."

---

## Lesson 2: A2A - Agent-to-Agent Orchestration

### The "Swarm" Architecture
Instead of one large "God Model," we use a network of specialized agents.
- **Orchestrator Agent**: The brain. It plans the execution path.
- **Specialist Agents**:
    - **Data Agent**: High-performance SQL/NoSQL retrieval.
    - **Reasoning Agent**: Focused purely on logical deduction (Chain-of-Thought).
    - **Validator Agent**: A "critic" that checks the reasoning agent's output for hallucinations.
- **Communication (The Handshake)**: Agents talk via a standardized protocol (usually JSON-based). The Orchestrator passes a "Task Object" to a Worker, and the Worker returns an "Observation."

---

## Lesson 3: Google ADK (Agent Development Kit) & Tool Calling

### What is an ADK?
It's a framework (like a SDK for AI) that standardizes how agents interact with the real world (files, APIs, hardware).

### Tool Calling (Function Calling)
- **The Protocol**: The LLM is trained to recognize when it needs a tool. Instead of saying "I will check the data," it outputs a structured command.
- **The Execution Loop**:
    1. **Plan**: LLM decides it needs tool `X`.
    2. **Call**: LLM outputs tool arguments.
    3. **Execute**: The **Nervous System** (Your Backend) runs the actual code.
    4. **Observe**: The result is fed back into the LLM's context.

---

## Lesson 4: Grounding & Safety in High-Stakes Environments

### Hallucination Checks (The "Anti-Slop" Layer)
In Healthcare/Finance, a 1% error rate is unacceptable. 
- **Knowledge Grounding**: The model is strictly forbidden from using its internal training data if a conflicting fact is found in the provided context.
- **Fact Verification Loop**: 
    - The AI generates an answer.
    - A secondary, smaller model (the "Checker") compares every sentence in the answer against the retrieved documents.
    - If a sentence has no supporting evidence, it is deleted or flagged.
- **Source Citations**: The UI must display *where* the information came from (e.g., "Based on Dr. Smith's report from 2025...").

---

## Lesson 5: The Systems Edge (Go/C++ for AI)

### Why it matters for Studio-ILIOS
They asked for high-performance integration. 
- **Latency**: Python is slow. In a real-time "Reasoning Engine," every millisecond matters. 
- **Concurrency**: Go's **Goroutines** allow you to trigger 10 different agent searches in parallel and merge them in real-time.
- **Memory Management**: In C++, you can optimize how the "Context Window" is stored in memory, reducing the cost of long-running sessions.

---
**Prepared by Whiskey (Architect)** 🥃
