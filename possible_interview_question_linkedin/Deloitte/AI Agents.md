### **AI Agents**

1. What is an AI agent?
2. What is the difference between an LLM and an AI agent?
3. What is the difference between RAG and Agentic RAG?
4. What is tool calling?
5. What is function calling?
6. What is agent orchestration?
7. What is multi-agent architecture?
8. What is shared memory between agents?
9. What is the ReAct framework?
10. What is planning and reasoning in agents?
11. What is the difference between autonomous and deterministic agents?
12. How do agents communicate with each other?
13. What is human-in-the-loop?
14. How do you prevent infinite agent loops?
15. How do you handle agent failures?







# **AI Agents – Deloitte Applied AI Engineer II Interview Preparation**

For an Applied AI Engineer role, you should understand more than definitions. Interviewers will expect you to explain **how agents work internally, how they use tools, how they make decisions, how they collaborate, and how you make them reliable in production.**

I'll cover all 15 questions with:

- Interview-ready answers
- Practical examples
- Technical details
- Architecture and implementation considerations
- Likely follow-up questions

## **1. What is an AI agent?**

An **AI agent** is a system that uses an AI model to understand a goal, make decisions, use tools, and perform actions to achieve that goal.

Unlike a traditional chatbot that primarily generates text, an AI agent can interact with external systems and execute multi-step workflows.

**Example: Financial research agent**

Suppose a user asks:

"Analyze Reliance Industries and prepare a financial report."

The agent might:

1. Understand the user's objective.
2. Search for company information.
3. Retrieve financial statements from a database.
4. Analyze revenue and profit trends.
5. Calculate financial ratios using Python.
6. Generate a report.
7. Return the final analysis.

**Basic AI agent architecture**

**User Goal**

"Analyze this company"

**LLM – Reasoning and Decision Making**

**Memory**

Context

**Tools**

APIs, DB

**Planning**

Next steps

**Execute → Observe → Evaluate → Repeat**

**Final Response / Completed Action**

**Key components:**

| Component     | Responsibility                    |
| ------------- | --------------------------------- |
| LLM           | Reasoning and decision-making     |
| Tools         | External actions and integrations |
| Memory        | Retaining relevant context        |
| Planning      | Breaking goals into steps         |
| Observation   | Understanding tool results        |
| Orchestration | Managing execution                |

**Interview answer:**

"An AI agent is an LLM-powered system that can perceive a task, reason about it, select appropriate tools, execute actions, observe results, and iteratively work toward a defined objective."

## **2. What is the difference between an LLM and an AI agent?**

An LLM is a model. An AI agent is a system built around a model.

| LLM                                        | AI Agent                                |
| ------------------------------------------ | --------------------------------------- |
| Generates text                             | Achieves goals through actions          |
| Responds to prompts                        | Can execute multi-step workflows        |
| Usually processes a request at a time      | Maintains execution state               |
| Doesn't inherently access external systems | Can use APIs, databases and tools       |
| No built-in workflow orchestration         | Can have planning and orchestration     |
| Stateless by default                       | Can use short-term and long-term memory |

**Example:**

User: "What is the weather in Bangalore?"

- LLM: Explains what weather means or answers from its existing knowledge.
- AI agent: Calls a weather API, retrieves current weather and provides an answer.

The agent uses the LLM as its reasoning engine, but also has tools and an execution loop.

**Important interview point:**

An LLM does not automatically become an agent simply because it supports tool calling. An agent needs an execution mechanism, state management, and a way to observe and respond to action results.

## **3. What is the difference between RAG and Agentic RAG?**

This is an important question for GenAI interviews.

### **Traditional RAG**

RAG stands for Retrieval-Augmented Generation.

It retrieves relevant information from an external knowledge source and provides that information to an LLM to generate a grounded response.

**Workflow:**

1. User submits a question.
2. Convert the question into an embedding.
3. Search the vector database.
4. Retrieve relevant document chunks.
5. Pass retrieved context to the LLM.
6. Generate the answer.

[Demo: applying retrieval-augmented generation with open tools](https://images.openai.com/static-rsc-4/NgoA5-MkESKiEgRmOzvgDfAgO_K_z9DcEsWi-x8pLg6YlA5zRiJNNCHACs7By2b-MGcxcFxVL6K9QXPmAqThFKbUgtUl2nhZWMUoXAa0egaxTpQd0ufaCtLlfxSUIueIIka_chfpHt7T_GfYfpWaG_WaEDHPJTmsOfeXaFclVs8?purpose=inline)

[nebius.com](https://nebius.com/blog/posts/building-apps-on-top-of-llm/demo-rag-with-open-tools?utm_source=chatgpt.com)

Example:

"Explain our company's leave policy."

The RAG system retrieves the relevant HR policy document and generates an answer.

### **Agentic RAG**

Agentic RAG uses an agent to make decisions about the retrieval and reasoning process.

Instead of following one fixed retrieval pipeline, the agent can decide:

- Whether retrieval is needed.
- Which knowledge source to search.
- Which search query to use.
- Whether to search again.
- Whether to call an external API.
- Whether retrieved information is sufficient.
- Whether the answer needs validation.

[Traditional RAG vs. Agentic RAG: The Evolution of Intelligent Systems | by Shantanu Sharma | Medium](https://images.openai.com/static-rsc-4/3hHpKwaWF-IA8WT0ecVqvb0hZUZm3DRgWNi9rwKXfIYZJUHJPxtXlAFdnzoqaS1PIJCbaA4ZtYtB9nPEtzymj1BCJX4sugWsM7_Evp-6BJ4QTAHjJ_aJqPfNRMBbG9-qTNn8Wlb4dZHdILiA-IOTu2p2TmcdnQi9pJntR1gfQ0o?purpose=inline)

[medium.com](https://medium.com/%40shantanu_sharma/traditional-rag-vs-agentic-rag-the-evolution-of-intelligent-systems-20c6331e9cc7?utm_source=chatgpt.com)

Example:

"Compare our company's revenue growth with its competitors and prepare a report."

An Agentic RAG system might:

1. Retrieve internal company financial documents.
2. Search external competitor information.
3. Call a financial data API.
4. Calculate growth rates.
5. Check whether enough evidence is available.
6. Retrieve additional information if needed.
7. Generate a comparison report.

### **RAG vs Agentic RAG**

| Feature             | Traditional RAG   | Agentic RAG                   |
| ------------------- | ----------------- | ----------------------------- |
| Retrieval           | Usually fixed     | Dynamically selected          |
| Query               | Usually one query | Can generate multiple queries |
| Decision-making     | Limited           | Agent-driven                  |
| Tool calling        | Not necessary     | Common                        |
| Iterative retrieval | Usually limited   | Supported                     |
| Complexity          | Lower             | Higher                        |
| Latency and cost    | Generally lower   | Potentially higher            |

**When should you use each?**

- Traditional RAG: Document Q&A, knowledge-base chatbots, policy assistants.
- Agentic RAG: Complex research, multi-source analysis, financial analysis, and tasks requiring multiple retrieval or reasoning steps.

**Interview answer:**

"Traditional RAG follows a predefined retrieval-and-generation pipeline. Agentic RAG introduces an agent that dynamically decides how, when, and where to retrieve information, potentially using multiple retrieval strategies and tools iteratively."

## **4. What is tool calling?**

Tool calling allows an LLM-powered application to invoke external functions, APIs, databases, or services to accomplish a task.

The model doesn't directly execute the tool. It generates a structured tool-call request, and the application executes it.

**Example:**

User: "Find the revenue of Reliance Industries for FY2025."

The model might generate:

```
{
  "tool": "get_company_revenue",
  "arguments": {
    "company": "Reliance Industries",
    "financial_year": "2025"
  }
}
```

The application then:

1. Validates the tool call.
2. Executes the function.
3. Retrieves the result.
4. Sends the result back to the LLM.
5. Generates the final answer.

**Common tools used by agents:**

- REST APIs
- SQL queries through controlled functions
- Python execution
- Web search
- Vector database retrieval
- MCP tools
- Internal microservices

**Important:** Tool calling is not the same as autonomous execution. The application must implement the actual execution and permission checks.

## **5. What is function calling?**

Function calling is a capability offered by LLM APIs that allows the model to generate structured arguments matching a predefined function schema.

For example:

```
def get_stock_price(symbol: str):    return {        "symbol": symbol,        "price": 1250.50    }
```

You can expose the function schema to an LLM.

The LLM may generate:

```
{
    "name": "get_stock_price",
    "arguments": {
        "symbol": "RELIANCE"
    }
}
```

Your application parses the arguments and calls the actual Python function.

### **Tool calling vs Function calling**

These terms are often used interchangeably, but there is a useful distinction:

| Function Calling                              | Tool Calling                                      |
| --------------------------------------------- | ------------------------------------------------- |
| Model generates structured function arguments | Broader concept of invoking external capabilities |
| Often refers to an LLM API feature            | Refers to the application-level integration       |
| Can be used for Python functions              | Can include APIs, databases, MCP tools and more   |
| Describes model interaction                   | Describes a larger execution workflow             |

**Interview answer:**

"Function calling is the mechanism through which an LLM generates structured arguments for a predefined function. Tool calling is the broader process of exposing, selecting, executing, and returning results from external capabilities."

## **6. What is agent orchestration?**

Agent orchestration is the process of managing how agents, LLMs, tools, and workflows work together to complete a task.

It controls:

- Which agent or tool runs.
- What executes first.
- How information flows.
- How decisions are made.
- What happens when an action fails.
- When human approval is required.
- When the workflow should stop.

**Example: Financial research workflow**

**User Request**

**Orchestrator / Supervisor**

**Research Agent**

Searches documents

**Financial Agent**

Calculates ratios

**Analysis Agent**

Compares results

**Report Agent**

Creates report

**Final Output**

### **Popular orchestration frameworks**

| Framework       | Main purpose                                     |
| --------------- | ------------------------------------------------ |
| LangGraph       | Stateful agent workflows and graph orchestration |
| LangChain       | LLM application development and integrations     |
| AutoGen         | Multi-agent conversations and collaboration      |
| CrewAI          | Role-based multi-agent workflows                 |
| Semantic Kernel | AI orchestration and enterprise integrations     |

**My recommendation for an interview:** Understand LangGraph particularly well because it provides explicit state management, conditional routing, checkpointing, and human-in-the-loop workflows.

## **7. What is multi-agent architecture?**

Multi-agent architecture is a system where multiple specialized agents collaborate to solve a complex problem.

Instead of assigning every responsibility to one agent, we divide the workflow into smaller tasks.

**Example: Enterprise AI research platform**

| Agent            | Responsibility                    |
| ---------------- | --------------------------------- |
| Supervisor Agent | Understands and distributes tasks |
| Research Agent   | Collects relevant information     |
| RAG Agent        | Retrieves internal knowledge      |
| Financial Agent  | Performs calculations             |
| Validation Agent | Checks accuracy                   |
| Report Agent     | Generates the final report        |

### **Common multi-agent patterns**

**1. Supervisor pattern**

One main agent assigns tasks to other agents.

**2. Sequential pattern**

Agents execute one after another.

**3. Parallel pattern**

Multiple agents execute independent tasks simultaneously.

**4. Hierarchical pattern**

A supervisor delegates work to sub-supervisors and specialized agents.

**5. Collaborative pattern**

Agents exchange messages and refine their results.

**Interview answer:**

"Multi-agent architecture distributes complex tasks across specialized agents. Each agent has a defined responsibility, and an orchestration layer coordinates communication, shared state, execution order, and final output."

## **8. What is shared memory between agents?**

Shared memory is a mechanism through which multiple agents access common information during workflow execution.

It prevents agents from independently repeating work and helps maintain consistency.

### **Types of shared memory**

| Memory type       | Purpose                                 | Example                |
| ----------------- | --------------------------------------- | ---------------------- |
| Short-term memory | Current conversation or task state      | User's current request |
| Long-term memory  | Persistent information                  | User preferences       |
| Shared state      | Information exchanged during a workflow | Research findings      |
| Vector memory     | Semantic retrieval                      | Previous reports       |
| Database memory   | Structured persistent data              | Customer profile       |

### **Example**

Suppose three agents are working on a company analysis.

- Research Agent retrieves company information.
- Financial Agent calculates revenue growth.
- Report Agent generates the report.

They can share a common state:

```
shared_state = {    "company": "Reliance Industries",    "research_data": {},    "financial_metrics": {},    "analysis": {},    "final_report": None}
```

The Research Agent updates `research_data`.

The Financial Agent reads that information and updates `financial_metrics`.

The Report Agent consumes the available information.

**How does LangGraph handle this?**

LangGraph uses a shared state object that nodes can read and update. Its reducers determine how updates to state fields are combined.

**Important interview point:**

Shared memory does not necessarily mean all agents share the same conversation history. In production, share only the information each agent needs.

You should also consider:

- Concurrent state updates.
- Data consistency.
- Tenant isolation.
- Sensitive information.
- Memory expiration.
- Versioning and auditability.

## **9. What is the ReAct framework?**

ReAct stands for **Reason + Act**.

It is an agent pattern in which the LLM alternates between reasoning about a problem, taking an action, observing the result, and deciding what to do next.

### **ReAct execution cycle**

**Thought**

What should I do next?

**Action**

Call a tool or API

**Observation**

Understand the tool result

**Repeat if necessary**

**Final Answer**

### **Example**

User: "What is the current market capitalization of Reliance Industries?"

| Stage       | Agent behaviour                                   |
| ----------- | ------------------------------------------------- |
| Reason      | I need current share price and outstanding shares |
| Action      | Call stock data API                               |
| Observation | API returns price and share count                 |
| Reason      | Calculate market capitalization                   |
| Action      | Execute calculation                               |
| Observation | Calculation completed                             |
| Final       | Return market capitalization                      |

**Interview answer:**

"ReAct combines reasoning and action. The agent reasons about the next step, invokes an appropriate tool, observes the result, and continues until it can complete the task."

**Important:** ReAct is an execution pattern, not a separate LLM or orchestration framework.

## **10. What is planning and reasoning in agents?**

Planning and reasoning are two related but different capabilities.

**Reasoning:** Understanding a problem and deciding what action makes sense.

**Planning:** Breaking a larger objective into smaller, executable steps.

Example:

User: "Prepare a report comparing two companies."

The agent creates this plan:

1. Identify both companies.
2. Retrieve financial statements.
3. Extract revenue and profit.
4. Calculate financial ratios.
5. Compare historical performance.
6. Validate the results.
7. Generate the report.

### **Different planning approaches**

| Approach              | Description                         |
| --------------------- | ----------------------------------- |
| Zero-shot planning    | Model creates a plan directly       |
| Step-by-step planning | Model breaks down a task            |
| ReAct                 | Plans and acts iteratively          |
| Plan-and-Execute      | Creates a plan, then executes steps |
| Hierarchical planning | Breaks goals into subgoals          |

### **Reasoning vs Planning**

| Reasoning                         | Planning                              |
| --------------------------------- | ------------------------------------- |
| Decides what makes sense          | Defines how to achieve the goal       |
| Evaluates alternatives            | Defines execution steps               |
| Can happen at each step           | Often establishes workflow structure  |
| Example: Which API should I call? | Example: Call API A, then calculate B |

**Production consideration:**

Don't rely exclusively on LLM-generated plans. Validate plans against available tools, permissions, budgets, execution limits, and business rules.

## **11. What is the difference between autonomous and deterministic agents?**

This is a common architecture question.

### **Autonomous agents**

Autonomous agents have flexibility to decide what actions to take based on the goal, current context, and observations.

Example:

"Research this company and prepare a report."

The agent decides which sources to search, which tools to use, and whether additional research is necessary.

### **Deterministic agents**

Deterministic agents follow a predefined execution workflow.

Example:

1. Retrieve document.
2. Extract text.
3. Generate embedding.
4. Store embedding.
5. Return success.

The execution path is predefined.

### **Comparison**

| Feature         | Autonomous Agent         | Deterministic Agent |
| --------------- | ------------------------ | ------------------- |
| Decision-making | Dynamic                  | Predefined          |
| Workflow        | Flexible                 | Fixed               |
| Tool selection  | Can be LLM-driven        | Usually predefined  |
| Predictability  | Lower                    | Higher              |
| Control         | Less direct              | More direct         |
| Testing         | More challenging         | Easier              |
| Best for        | Research and exploration | Business workflows  |

**Important nuance:** These are architectural tendencies, not mutually exclusive categories. An agent can combine deterministic workflow steps with autonomous decisions at selected points.

**What would I choose in enterprise applications?**

I would prefer a hybrid approach:

- Deterministic workflows for critical business operations.
- LLM-driven reasoning for ambiguous tasks.
- Human approval for sensitive actions.

For example, a payment approval workflow should not allow an autonomous agent to bypass predefined authorization rules.

## **12. How do agents communicate with each other?**

Agents can communicate through several mechanisms.

### **1. Direct message passing**

One agent sends structured information to another agent.

Example:

```
{
  "sender": "research_agent",
  "receiver": "financial_agent",
  "task": "calculate_growth",
  "data": {
    "revenue_2024": 1000,
    "revenue_2025": 1200
  }
}
```

### **2. Shared state**

Agents read and write to a common state object.

This is commonly used in LangGraph.

### **3. Message queues**

Agents communicate asynchronously through systems such as:

- RabbitMQ
- Kafka
- Google Cloud Pub/Sub
- AWS SQS

Useful for distributed agent systems.

### **4. API communication**

Agents expose APIs and communicate through HTTP or other service protocols.

### **5. MCP**

Model Context Protocol provides a standardized way for AI applications to connect to external tools and context providers. It is not inherently an agent-to-agent messaging protocol, but agents can use MCP-enabled tools to interact with other services.

### **Communication comparison**

| Method           | Best use case                       |
| ---------------- | ----------------------------------- |
| Shared state     | Agents inside one workflow          |
| Direct messaging | Simple agent collaboration          |
| Message queue    | Distributed asynchronous agents     |
| REST API         | Service-to-service communication    |
| MCP              | Standardized AI-to-tool integration |

**Interview answer:**

"Agents can communicate through shared state, direct messages, APIs, or message brokers. For a single orchestrated workflow, I would use shared state. For distributed agents, I would consider asynchronous messaging with clear message schemas and correlation IDs."

## **13. What is Human-in-the-Loop (HITL)?**

Human-in-the-Loop means involving a human at important stages of an AI workflow to review, approve, reject, or modify the agent's decisions.

It is particularly important in enterprise applications.

### **Example**

Suppose an AI agent prepares a financial transaction.

1. User requests a transaction.
2. Agent validates the request.
3. Agent prepares the transaction.
4. Workflow pauses.
5. Human reviews the transaction.
6. Human approves or rejects it.
7. Agent continues accordingly.

**AI Agent**

**Human Review**

**Approve**

**Reject**

**Continue or Stop Workflow**

### **How to implement HITL in LangGraph?**

LangGraph supports interrupt-based workflows.

Conceptually:

```
from langgraph.types import interruptdef approval_node(state):    decision = interrupt({        "action": state["proposed_action"],        "message": "Please approve this action"    })    return {        "approved": decision["approved"]    }
```

The graph is checkpointed and paused until a human provides a decision and the workflow resumes.

**When should HITL be used?**

- Financial transactions.
- Sending external communications.
- Deleting or modifying critical records.
- Sensitive customer operations.
- Low-confidence decisions.
- Regulatory or compliance-sensitive workflows.

## **14. How do you prevent infinite agent loops?**

This is an important production engineering question.

An agent can enter an infinite loop when it repeatedly calls tools, retries the same operation, or fails to recognize that its objective has been achieved.

### **Example**

```
Agent
  ↓
Search API
  ↓
No useful result
  ↓
Search API again
  ↓
No useful result
  ↓
Search API again
  ↓
Infinite loop
```

### **Prevention strategies**

**1. Maximum iteration limit**

```
MAX_ITERATIONS = 10for iteration in range(MAX_ITERATIONS):    result = run_agent_step()    if result.is_complete:        breakelse:    raise RuntimeError("Maximum iterations exceeded")
```

**2. Execution timeout**

Stop execution after a defined duration.

**3. Token and cost limits**

Set maximum token consumption and API spending per workflow.

**4. Repeated tool-call detection**

Track tool names and normalized arguments. Detect repeated calls with identical inputs and no useful progress.

**5. Explicit termination conditions**

Define clear success and failure states.

**6. State-based validation**

Check whether the agent has made meaningful progress before continuing.

**7. Retry limits**

Use bounded retries with exponential backoff and jitter for transient errors.

**8. Deterministic routing**

Use predefined workflow transitions where possible rather than letting the LLM decide every next step.

**Interview answer:**

"I would prevent infinite agent loops using maximum iteration limits, execution timeouts, token budgets, repeated tool-call detection, bounded retries, and explicit termination conditions. I would also monitor workflow state to identify whether the agent is actually making progress."

## **15. How do you handle agent failures?**

Agent failures can happen at different layers. A production system needs error handling at each layer.

### **Common failure types**

| Failure               | Example                  | Handling                                 |
| --------------------- | ------------------------ | ---------------------------------------- |
| LLM failure           | API timeout              | Retry with backoff                       |
| Tool failure          | External API unavailable | Retry or fallback                        |
| Retrieval failure     | No relevant documents    | Refine query or ask user                 |
| Invalid output        | Incorrect JSON           | Schema validation and repair             |
| Reasoning failure     | Incorrect tool selection | Re-evaluate or route to another strategy |
| Infinite loop         | Repeated tool calls      | Iteration limit                          |
| Database failure      | Connection timeout       | Connection retry and circuit breaker     |
| Authorization failure | Insufficient permission  | Stop and report clearly                  |

### **Recommended failure-handling architecture**

**Agent Execution**

**Validate Output / Tool Result**

**Success or Failure?**

**Success**

Continue workflow

**Failure**

Classify error

**Retry / Fallback / Human Escalation**

**Return Result or Graceful Failure**

### **Important production techniques**

1. **Retry with exponential backoff:** For temporary network or service errors.
2. **Circuit breaker:** Stop repeatedly calling an unhealthy service.
3. **Fallback:** Use an alternative model, retriever, or data source where appropriate.
4. **Checkpointing:** Save workflow state so execution can resume after a failure.
5. **Idempotency:** Prevent duplicate actions when a workflow is retried.
6. **Structured logging:** Capture tool calls, inputs, outputs, errors, and execution IDs.
7. **Tracing:** Track the complete execution path across agents and tools.
8. **Human escalation:** Route unresolved or high-risk failures to a human.

### **Example: Python retry logic**

```
import asyncioimport randomasync def call_with_retry(func, max_retries=3):    for attempt in range(max_retries):        try:            return await func()        except (TimeoutError, ConnectionError):            if attempt == max_retries - 1:                raise            delay = (2 ** attempt) + random.uniform(0, 0.5)            await asyncio.sleep(delay)
```

This is a simplified example. In production, classify errors carefully: authentication failures and invalid requests should not be retried blindly.

# **Important: How these concepts fit together**

You should be able to explain how all 15 concepts connect in a real application.

Consider an enterprise AI research assistant.

## **Enterprise AI Agent Architecture**

**React / Flutter Frontend**

User interaction

**FastAPI Backend**

Authentication, APIs, request validation

**LangGraph Orchestrator**

Planning, state, routing, HITL, retries

**Research Agent**

Web search and APIs

**RAG Agent**

Vector retrieval

**Financial Agent**

Calculations and SQL

**Validation Agent**

Evidence and quality checks

**MCP / Tool Integration Layer**

External APIs, databases, business systems

**PostgreSQL**

**Vector DB**

CROSS-CUTTING CONCERNS

Human approval

LangSmith / Langfuse

Cost monitoring

Security

Evaluation

This is a useful architecture to discuss because it combines agentic AI with conventional backend engineering, database systems, APIs, and production controls.

# **Top 15 follow-up questions to prepare**

These are natural next questions after the interviewer finishes the initial 15.

| Question                                                   | What you should know                                |
| ---------------------------------------------------------- | --------------------------------------------------- |
| 1. What is the difference between an agent and a chatbot?  | Autonomy, tools, execution                          |
| 2. What is a supervisor agent?                             | Delegation and routing                              |
| 3. What is the difference between LangChain and LangGraph? | Components vs stateful orchestration                |
| 4. What is a state graph?                                  | Nodes, edges, state                                 |
| 5. What is checkpointing?                                  | Persisting workflow state                           |
| 6. What is agent memory?                                   | Short-term and long-term memory                     |
| 7. What is a reflection agent?                             | Self-evaluation and refinement                      |
| 8. What is Plan-and-Execute?                               | Planning and execution separation                   |
| 9. What is an agent evaluator?                             | Quality and correctness measurement                 |
| 10. How do you evaluate an agent?                          | Task success, tool accuracy, latency, cost          |
| 11. How do you secure agent tools?                         | Authentication, authorization, validation           |
| 12. How do you handle prompt injection?                    | Untrusted input and tool boundaries                 |
| 13. How do you scale multi-agent systems?                  | Queues, concurrency, stateless workers              |
| 14. How do you monitor agents?                             | Traces, logs, token usage                           |
| 15. How do you optimize agent costs?                       | Routing, caching, model selection, iteration limits |

# **What I recommend prioritizing for your Deloitte interview**

Given your existing experience with Python, FastAPI, RAG, LangChain, PostgreSQL, microservices, and cloud deployments, I'd prioritize these areas rather than spending equal time on every definition.&#x20;

## **Interview preparation priorities**

**1. LangGraph and orchestration**

Highest

StateGraph, nodes, edges, conditional routing, checkpointing, interrupts, retries.

**2. Agentic RAG**

Highest

Query rewriting, multiple retrievers, relevance grading, iterative retrieval, hallucination control.

**3. Tool calling and MCP**

Highest

Tool schemas, execution lifecycle, custom MCP server, authentication and authorization.

**4. Multi-agent architecture**

High

Supervisor, parallel execution, shared state, message passing and agent coordination.

**5. Production reliability**

High

HITL, retries, circuit breakers, evaluation, tracing, security and cost optimization.

## **One practical project you should be able to explain**

Build a **Multi-Agent Financial Research Assistant**:

- Research Agent: Collects company information.
- RAG Agent: Retrieves relevant financial documents.
- Financial Agent: Calculates financial metrics.
- Validation Agent: Checks calculations and source evidence.
- Report Agent: Generates the final report.
- LangGraph: Coordinates the workflow.
- MCP: Exposes external data and business tools.
- PostgreSQL: Stores structured data and workflow records.
- Vector database: Stores document embeddings.
- Langfuse or LangSmith: Tracks traces, latency, token usage, and evaluation results.

If you can explain this architecture, implement a simplified version in Python, and discuss its failure handling and security, you'll be in a much stronger position for the technical interview.

**My suggestion:** Prepare to explain and code one end-to-end agentic workflow rather than memorizing 100 isolated definitions.