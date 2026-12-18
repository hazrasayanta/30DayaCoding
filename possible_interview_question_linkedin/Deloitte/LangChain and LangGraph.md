### **LangChain and LangGraph**

16. What is LangChain?
17. What is LangGraph?
18. LangChain vs LangGraph?
19. What is StateGraph?
20. What are nodes and edges?
21. What are conditional edges?
22. What is checkpointing?
23. How does state management work in LangGraph?
24. How do you implement human approval?
25. How do you implement retry mechanisms?
26. How do you implement parallel execution?
27. How do you handle agent memory?
28. How do you debug a LangGraph workflow?
29. How do you implement a multi-agent supervisor architecture?
30. How would you persist agent state across application restarts?



# **LangChain and LangGraph – Deloitte Applied AI Engineer II Interview Preparation**

Questions 16–30 are particularly important because they move from understanding AI agents to actually **designing, implementing, debugging, and deploying agentic workflows**.

For this section, I'll focus on Python implementations and real-world backend architecture.

A good mental model:

- **LangChain:** Helps you build LLM-powered applications using models, prompts, tools, retrievers, and agents.
- **LangGraph:** Helps you control how those components execute through stateful workflows, branching, loops, parallel execution, and persistence.

LangChain's agent implementations use LangGraph primitives internally. You can use higher-level agent abstractions or build custom workflows directly with LangGraph.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.langchain.com\&sz=32)

Docs by LangChain+1



# **Part 1: Core concepts**

## **16. What is LangChain?**

LangChain is an open-source framework for building applications powered by Large Language Models (LLMs).

It provides reusable components that help developers integrate LLMs with external data sources, APIs, databases, tools, and retrieval systems.

### **Main components**

| Component        | Responsibility                         |
| ---------------- | -------------------------------------- |
| Chat Models      | Integrate with OpenAI, Anthropic, etc. |
| Prompt Templates | Create structured prompts              |
| Output Parsers   | Parse and validate model output        |
| Document Loaders | Load PDFs, DOCX, websites, etc.        |
| Text Splitters   | Split documents into chunks            |
| Embeddings       | Convert text into vectors              |
| Vector Stores    | Store and retrieve embeddings          |
| Retrievers       | Retrieve relevant documents            |
| Tools            | Connect LLMs with external functions   |
| Agents           | Decide which tools to use              |

### **Example: Simple LangChain application**

```
from langchain_openai import ChatOpenAIfrom langchain_core.prompts import ChatPromptTemplatellm = ChatOpenAI(model="gpt-4.1-mini")prompt = ChatPromptTemplate.from_messages([    ("system", "You are a helpful financial assistant."),    ("human", "{question}")])chain = prompt | llmresponse = chain.invoke({    "question": "Explain what EBITDA means."})print(response.content)
```

### **Practical use cases**

1. Document Q&A using RAG.
2. Customer support chatbots.
3. SQL-based assistants.
4. AI-powered search.
5. Tool-calling agents.
6. Enterprise knowledge assistants.

**Interview answer:**

"LangChain is a framework that provides reusable abstractions for building LLM applications. It simplifies model integration, prompt management, retrieval, tool calling, and agent development."

## **17. What is LangGraph?**

LangGraph is a framework for building stateful, controllable, multi-step agent workflows.

It represents an application as a graph consisting of:

- Nodes: Individual execution steps.
- Edges: Connections between execution steps.
- State: Shared information across the workflow.
- Checkpointing: Saving execution state.
- Conditional routing: Dynamically choosing the next step.

Unlike a simple linear chain, LangGraph supports loops, branching, parallel execution, interruptions, and resuming workflows.

### **Example**

Imagine building a customer support AI assistant.

1. Receive customer query.
2. Classify the query.
3. Retrieve relevant documents.
4. Generate an answer.
5. Validate the answer.
6. Ask for human approval if necessary.
7. Send the response.

[Core Dynamics Blog — LangChain vs. LangGraph](https://images.openai.com/static-rsc-4/f_0Dwl4Dj_i-2gOmQ8gWOqZZulzV3Bwoo_r7dwo9J_unHo60_BKj_QinzsrX7VMGOGcAtnvZTDpGXUovStZbeBn4QUrCexc1OxfF6_gtJe-txYQXRD58HVQXtXl2Mj6DecWo3LkiRjGtusLypCMU-yY5H03HobU-bDKoSc_iVmc?purpose=inline)

[core-dynamics.io](https://core-dynamics.io/blog.html?utm_source=chatgpt.com)

### **Why use LangGraph?**

- Stateful execution.
- Complex agent workflows.
- Multi-agent coordination.
- Conditional routing.
- Human-in-the-loop.
- Persistent execution.
- Retry and error handling.
- Debugging and observability.

**Interview answer:**

"LangGraph is a graph-based orchestration framework for building stateful AI agents. It allows developers to define nodes, edges, shared state, conditional transitions, and checkpoints to control complex agent workflows."

## **18. LangChain vs LangGraph?**

This is one of the most important comparison questions.

| Feature               | LangChain                      | LangGraph                       |
| --------------------- | ------------------------------ | ------------------------------- |
| Primary purpose       | LLM application development    | Stateful workflow orchestration |
| Abstraction           | Components and agents          | Graphs and state                |
| Execution             | Chains and agent loops         | Nodes and edges                 |
| State management      | Application-dependent          | Built around shared graph state |
| Branching             | Possible, but less central     | Core capability                 |
| Loops                 | Agent execution loops          | Explicit graph cycles           |
| Human approval        | Supported through integrations | Native interrupt mechanism      |
| Checkpointing         | Not its main abstraction       | Core capability                 |
| Multi-agent workflows | Supported                      | Fine-grained orchestration      |

### **When should you use which?**

**Use LangChain when:**

- Building a simple RAG application.
- Integrating an LLM with tools.
- Creating prompt and model pipelines.
- Building a relatively straightforward agent.

**Use LangGraph when:**

- Building multi-step agent workflows.
- Implementing conditional routing.
- Managing shared state.
- Building multi-agent systems.
- Implementing human approval.
- Persisting and resuming execution.

**Interview answer:**

"LangChain provides building blocks for LLM applications, whereas LangGraph provides explicit control over the execution of stateful workflows. They are complementary rather than competing frameworks."

## **19. What is StateGraph?**

`StateGraph` is the primary graph-building abstraction in LangGraph.

It defines a workflow where nodes read from and update a shared state object.

Think of it as a workflow engine where every execution step can access the information produced by previous steps.

### **Example**

```
from typing import TypedDictfrom langgraph.graph import StateGraph, START, ENDclass AgentState(TypedDict):    question: str    answer: strdef process_question(state: AgentState):    return {        "answer": f"Processed: {state['question']}"    }builder = StateGraph(AgentState)builder.add_node("process", process_question)builder.add_edge(START, "process")builder.add_edge("process", END)graph = builder.compile()result = graph.invoke({    "question": "What is RAG?"})print(result)
```

### **Execution**

```
START
  |
  v
process_question()
  |
  v
END
```

Here:

- `AgentState` defines the state schema.
- `process_question` is a node.
- `add_node()` registers the node.
- `add_edge()` defines execution order.
- `compile()` creates the runnable graph.
- `invoke()` executes the graph.

**Interview answer:**

"StateGraph is LangGraph's graph-construction API. It allows me to define a shared state schema, register execution nodes, connect them through edges, and compile the workflow into an executable graph."

## **20. What are nodes and edges?**

### **Nodes**

Nodes are individual functions or execution units within a graph.

Each node receives the current state, performs an operation, and returns state updates.

Example:

```
def retrieve_documents(state):    documents = vector_store.similarity_search(        state["question"]    )    return {        "documents": documents    }
```

### **Edges**

Edges define the execution flow between nodes.

Example:

```
builder.add_edge("retrieve", "generate")
```

This means that after the `retrieve` node finishes, execution moves to `generate`.

### **Visual example**

**START**

**Node 1: Retrieve Documents**

**Node 2: Generate Answer**

**END**

### **Important distinction**

| Nodes                    | Edges                      |
| ------------------------ | -------------------------- |
| Perform operations       | Define transitions         |
| Contain business logic   | Contain routing logic      |
| Receive and update state | Decide execution order     |
| Example: Search database | Example: Search → Generate |

## **21. What are conditional edges?**

Conditional edges allow LangGraph to select the next node dynamically based on the current state.

Instead of always following a fixed execution path, the graph evaluates a routing function.

### **Example**

Suppose you are developing a RAG application.

- If relevant documents are found, generate an answer.
- If no relevant documents are found, perform another search or return a fallback.

```
from langgraph.graph import StateGraph, START, ENDfrom typing import TypedDictclass State(TypedDict):    question: str    documents: list    answer: strdef retrieve(state):    docs = ["Relevant document"]    return {"documents": docs}def generate(state):    return {        "answer": "Generated using retrieved documents."    }def fallback(state):    return {        "answer": "I couldn't find relevant information."    }def route_after_retrieval(state):    if state["documents"]:        return "generate"    return "fallback"builder = StateGraph(State)builder.add_node("retrieve", retrieve)builder.add_node("generate", generate)builder.add_node("fallback", fallback)builder.add_edge(START, "retrieve")builder.add_conditional_edges(    "retrieve",    route_after_retrieval,    {        "generate": "generate",        "fallback": "fallback"    })builder.add_edge("generate", END)builder.add_edge("fallback", END)graph = builder.compile()
```

### **Execution**

```
             Retrieve
                |
                v
       Are documents found?
          /           \
        Yes            No
         |              |
         v              v
      Generate        Fallback
         |              |
         v              v
        END            END
```

**Interview answer:**

"Conditional edges enable dynamic routing based on the graph's current state. I use them when a workflow needs to make decisions, such as whether to generate an answer, retry retrieval, or escalate to a human."

## **22. What is checkpointing?**

Checkpointing is the process of saving a graph's execution state so that the workflow can resume later.

This is particularly useful for long-running agent workflows and human approval processes.

### **Without checkpointing**

```
Agent starts
    |
    v
Research
    |
    v
Analysis
    |
    v
Application crashes
    |
    v
Restart from beginning
```

### **With checkpointing**

```
Agent starts
    |
    v
Research
    |
    v
Checkpoint saved
    |
    v
Analysis
    |
    v
Checkpoint saved
    |
    v
Application crashes
    |
    v
Resume from saved state
```

### **Types of checkpoint storage**

| Storage                 | Use case                                       |
| ----------------------- | ---------------------------------------------- |
| InMemorySaver           | Development and testing                        |
| SQLite                  | Local or small-scale persistence               |
| PostgreSQL checkpointer | Production persistence                         |
| MongoDB checkpointer    | Alternative persistent backend where supported |

### **Important terms**

**Thread ID:** Identifies a particular execution conversation or workflow.

**Checkpoint:** A snapshot of graph state and execution metadata.

**Checkpointer:** The component responsible for saving and retrieving checkpoints.

Example:

```
config = {    "configurable": {        "thread_id": "research-123"    }}result = graph.invoke(    {"question": "Analyze Reliance"},    config=config)
```

The same `thread_id` is used to continue that workflow.

**Interview answer:**

"Checkpointing allows LangGraph to persist graph state at execution boundaries. It enables workflows to pause, recover from interruptions, and resume without restarting the entire process."

LangGraph's persistence model uses thread identifiers to associate checkpoints with a workflow.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.langchain.com\&sz=32)

Docs by LangChain+1



# **Part 2: State management and execution**

## **23. How does state management work in LangGraph?**

State is the shared data structure that passes information between nodes.

Every node can:

1. Read the current state.
2. Perform its operation.
3. Return updates to the state.

### **Example**

```
from typing import TypedDictclass AgentState(TypedDict):    question: str    documents: list    answer: str
```

The state initially contains:

```
{    "question": "What is RAG?"}
```

After retrieval:

```
{    "question": "What is RAG?",    "documents": ["Document 1", "Document 2"]}
```

After generation:

```
{    "question": "What is RAG?",    "documents": ["Document 1", "Document 2"],    "answer": "RAG combines retrieval with generation."}
```

### **How do nodes update state?**

A node returns a partial state update.

```
def generate_answer(state):    return {        "answer": "RAG stands for Retrieval-Augmented Generation."    }
```

LangGraph merges that update into the graph state according to the state's reducer definitions.

### **What are reducers?**

Reducers define how updates to state fields are combined.

For example:

```
from typing import Annotated, TypedDictimport operatorclass AgentState(TypedDict):    question: str    findings: Annotated[list, operator.add]
```

If one node returns:

```
{"findings": ["Revenue increased"]}
```

And another returns:

```
{"findings": ["Profit margin improved"]}
```

The combined value becomes:

```
{    "findings": [        "Revenue increased",        "Profit margin improved"    ]}
```

Without an additive reducer, the normal behaviour for a field is to replace its previous value with the update.

### **Best practices**

- Keep state structured and typed.
- Store raw data rather than formatted prompts.
- Avoid storing unnecessary large documents.
- Use reducers for parallel updates.
- Keep user-specific information isolated.
- Separate short-term graph state from long-term memory.

**Interview answer:**

"LangGraph maintains a shared state object across nodes. Each node reads the current state and returns partial updates. Reducers determine how concurrent or repeated updates are merged."

## **24. How do you implement human approval?**

LangGraph supports human-in-the-loop workflows using `interrupt()`.

The workflow pauses at an interruption point, persists its state using a checkpointer, and resumes when a human provides input.

### **Real-world example**

Suppose an AI agent generates an email to a customer.

Before sending it:

1. Generate the email.
2. Pause execution.
3. Show the draft to a human.
4. Receive approval or rejection.
5. Continue or stop.

### **Python implementation**

```
from typing import TypedDictfrom langgraph.graph import StateGraph, START, ENDfrom langgraph.types import interrupt, Commandclass State(TypedDict):    draft: str    approved: booldef create_draft(state):    return {        "draft": "Your refund has been initiated."    }def human_approval(state):    decision = interrupt({        "message": "Approve this email?",        "draft": state["draft"]    })    return {        "approved": decision["approved"]    }def send_email(state):    if state["approved"]:        print("Email sent:", state["draft"])    else:        print("Email rejected.")    return {}builder = StateGraph(State)builder.add_node("create_draft", create_draft)builder.add_node("approval", human_approval)builder.add_node("send_email", send_email)builder.add_edge(START, "create_draft")builder.add_edge("create_draft", "approval")builder.add_edge("approval", "send_email")builder.add_edge("send_email", END)
```

Compile with a checkpointer:

```
from langgraph.checkpoint.memory import InMemorySavercheckpointer = InMemorySaver()graph = builder.compile(    checkpointer=checkpointer)
```

Start the workflow:

```
config = {    "configurable": {        "thread_id": "email-123"    }}result = graph.invoke(    {        "draft": "",        "approved": False    },    config=config)
```

Resume after human approval:

```
result = graph.invoke(    Command(resume={"approved": True}),    config=config)
```

### **Important interview points**

- `interrupt()` pauses execution.
- A checkpointer is required for resumable interruption workflows.
- Use the same `thread_id` when resuming.
- The approval response is passed through `Command(resume=...)`.
- Protect the approval endpoint with authentication and authorization.
- Validate that the human is authorized to approve the action.

The official LangGraph documentation describes this interrupt-and-resume pattern for human review.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.langchain.com\&sz=32)

Docs by LangChain+1



## **25. How do you implement retry mechanisms?**

Retries help recover from temporary failures.

Examples:

- API timeout.
- Rate limiting.
- Database connection issues.
- Temporary network failure.
- External service unavailable.

LangGraph supports retry policies at the node level.

### **Example using RetryPolicy**

```
from langgraph.graph import StateGraph, START, ENDfrom langgraph.types import RetryPolicydef retrieve_data(state):    # Call external API    return {"data": "Retrieved successfully"}builder = StateGraph(State)builder.add_node(    "retrieve",    retrieve_data,    retry_policy=RetryPolicy(        max_attempts=3,        initial_interval=1.0,        backoff_factor=2.0,        max_interval=10.0,        jitter=True    ))
```

The precise retry options should be checked against the installed LangGraph version.

### **How exponential backoff works**

Suppose the initial delay is one second.

| Attempt      | Approximate delay |
| ------------ | ----------------- |
| First retry  | 1 second          |
| Second retry | 2 seconds         |
| Third retry  | 4 seconds         |
| Fourth retry | 8 seconds         |

Jitter adds randomness to avoid multiple workers retrying simultaneously.

### **Important: Not every error should be retried**

| Error                | Retry?                            |
| -------------------- | --------------------------------- |
| Network timeout      | Yes                               |
| HTTP 429             | Usually, respect Retry-After      |
| HTTP 500             | Usually, with limits              |
| HTTP 401             | No, fix authentication            |
| HTTP 403             | No, fix authorization             |
| Invalid request      | No                                |
| Invalid model output | Possibly, using a repair strategy |

**Production best practice:**

For external operations that create records, send emails, or initiate payments, use idempotency keys. Otherwise, a retry could execute the same action twice.

## **26. How do you implement parallel execution?**

Parallel execution means executing multiple independent nodes simultaneously.

This improves performance when tasks do not depend on each other's results.

### **Example**

Suppose a financial research assistant needs:

- Company revenue.
- Competitor information.
- Industry information.

These three tasks can run in parallel.

**START**

**Parallel Execution**

**Revenue**

Agent 1

**Competitors**

Agent 2

**Industry**

Agent 3

**Combine Results**

**Generate Final Report**

### **Python implementation**

```
from typing import TypedDict, Annotatedimport operatorfrom langgraph.graph import StateGraph, START, ENDclass State(TypedDict):    company: str    results: Annotated[list, operator.add]def get_revenue(state):    return {        "results": ["Revenue: 1000 crore"]    }def get_competitors(state):    return {        "results": ["Competitor: Company B"]    }def get_industry_data(state):    return {        "results": ["Industry growth: 8%"]    }def combine_results(state):    print(state["results"])    return {}builder = StateGraph(State)builder.add_node("revenue", get_revenue)builder.add_node("competitors", get_competitors)builder.add_node("industry", get_industry_data)builder.add_node("combine", combine_results)builder.add_edge(START, "revenue")builder.add_edge(START, "competitors")builder.add_edge(START, "industry")builder.add_edge("revenue", "combine")builder.add_edge("competitors", "combine")builder.add_edge("industry", "combine")builder.add_edge("combine", END)graph = builder.compile()
```

The three nodes launched from `START` are eligible to execute in the same graph superstep.

### **Important technical points**

- Parallel nodes can execute concurrently.
- Use reducers to combine updates to shared fields.
- Avoid multiple nodes writing conflicting values to the same field without a suitable reducer.
- Apply concurrency limits for expensive APIs.
- Handle partial failures.
- Avoid parallelizing operations with dependencies.

**Interview answer:**

"I implement parallel execution by creating multiple independent nodes that share a common predecessor and feed into a downstream aggregation node. I use reducers to combine their results and control concurrency to manage external API limits and cost."

# **Part 3: Memory, debugging and architecture**

## **27. How do you handle agent memory?**

Agent memory allows an AI system to retain useful information across interactions.

There are two important concepts in LangGraph:

1. Short-term memory.
2. Long-term memory.

### **A. Short-term memory**

Short-term memory stores information within a particular conversation or workflow.

Examples:

- Conversation history.
- User's current question.
- Retrieved documents.
- Previous tool results.
- Current workflow status.

In LangGraph, short-term memory is maintained through graph state and can be persisted using a checkpointer.

### **B. Long-term memory**

Long-term memory stores information that should be available across different conversations or threads.

Examples:

- User preferences.
- Previously saved facts.
- Business-specific knowledge.
- Historical interaction summaries.

LangGraph provides a Store abstraction for cross-thread memory.

### **Memory architecture**

**AI Agent**

**Short-term Memory**

Current thread

Graph state

Conversation history

Checkpointer

**Long-term Memory**

Across threads

User preferences

Business facts

Persistent Store

### **What storage would you choose?**

| Memory requirement          | Storage                          |
| --------------------------- | -------------------------------- |
| Current execution state     | LangGraph checkpointer           |
| Conversation messages       | PostgreSQL                       |
| Persistent user preferences | PostgreSQL / LangGraph Store     |
| Semantic memory retrieval   | Vector database                  |
| Large documents             | Object storage + vector database |
| Shared business knowledge   | Database / knowledge base        |

### **Important interview point**

Do not confuse memory with RAG.

- Memory stores information about previous interactions or experiences.
- RAG retrieves relevant information from an external knowledge base.
- They can work together in one application.

For a production application, I would scope memory by user, organization, and access permissions. I would also implement retention policies to avoid storing unnecessary personal information.

## **28. How do you debug a LangGraph workflow?**

Debugging means identifying where a workflow fails, why it fails, and what data was available at the time.

I would use a combination of execution-level inspection, tracing, logging, and testing.

### **1. LangSmith tracing**

LangSmith helps monitor:

- LLM calls.
- Prompt and response data.
- Node execution.
- Tool calls.
- Execution duration.
- Token usage.
- Errors.
- Nested workflow traces.

[LangSmith: Công cụ Tracing & Debugging ứng Dụng LLM | 200Lab Blog](https://images.openai.com/static-rsc-4/xLtkkcfVcABX_sZekFDDpQpGIBIjRBASFlUXB4FdzXJZMueqgCVhiadykG2Yejk4XP9fxwElFflMERnMM0iYA8FuXv2hx3Y8oHxB0VxMNxYHzadL-IKUdQeMQywUJUNf5794iW0HFL8CojuWFvMlTxpT2G0_t9eju4TXx-azXXw?purpose=inline)

[200lab.io](https://200lab.io/blog/langsmith-la-gi?utm_source=chatgpt.com)

### **2. Stream execution events**

Instead of waiting for the final result, stream graph execution.

```
for event in graph.stream(    {"question": "Explain RAG"},    stream_mode="updates"):    print(event)
```

This helps inspect node-level state updates.

### **3. Inspect graph state**

When using a checkpointer:

```
config = {    "configurable": {        "thread_id": "debug-123"    }}snapshot = graph.get_state(config)print(snapshot.values)print(snapshot.next)
```

This helps identify the current state and pending execution steps.

### **4. Inspect state history**

```
for snapshot in graph.get_state_history(config):    print("Next:", snapshot.next)    print("State:", snapshot.values)
```

This helps trace previous checkpoints.

### **5. Unit testing individual nodes**

```
def test_retrieval_node():    state = {        "question": "What is RAG?"    }    result = retrieve_documents(state)    assert "documents" in result
```

### **6. Production logging**

I would capture:

- Workflow ID.
- Thread ID.
- Node name.
- Agent name.
- Execution duration.
- Token usage.
- Tool name.
- Error details.
- Retry count.

Never log secrets or unrestricted sensitive data.

**Interview answer:**

"I debug LangGraph using LangSmith traces, graph streaming, state snapshots, execution history, structured logs, and unit tests for individual nodes. This allows me to isolate whether an issue comes from the LLM, a tool, state updates, or graph routing."

## **29. How do you implement a multi-agent supervisor architecture?**

A supervisor architecture has one main agent that delegates tasks to specialized agents.

The supervisor is responsible for:

- Understanding the user's objective.
- Selecting the appropriate agent.
- Delegating subtasks.
- Reviewing results.
- Deciding whether additional work is required.
- Producing the final response.

### **Example: Financial research system**

| Agent            | Responsibility                   |
| ---------------- | -------------------------------- |
| Supervisor       | Coordinates workflow             |
| Research Agent   | Searches company information     |
| RAG Agent        | Retrieves internal documents     |
| Financial Agent  | Calculates financial ratios      |
| Validation Agent | Checks evidence and calculations |
| Report Agent     | Creates the final report         |

### **Architecture**

**Supervisor Agent**

Task planning and delegation

**Research Agent**

**RAG Agent**

**Financial Agent**

**Validation Agent**

**Shared Workflow State**

**Final Report**

### **Simplified Python implementation**

This example shows the orchestration pattern. The agent functions can contain separate LangChain models and tools.

```
from typing import TypedDict    return {"task": "research"}def research_agent(state):    return {        "research": "Company research completed."    }def financial_agent(state):    return {        "financial_data": "Revenue growth: 12%."    }def report_agent(state):    return {        "final_answer": (            state.get("research", "") +            state.get("financial_data", "")        )    }def route_agent(state):    if state["task"] == "financial":        return "financial"    return "research"builder = StateGraph(State)builder.add_node("supervisor", supervisor)builder.add_node("research", research_agent)builder.add_node("financial", financial_agent)builder.add_node("report", report_agent)builder.add_edge(START, "supervisor")builder.add_conditional_edges(    "supervisor",    route_agent,    {        "research": "research",        "financial": "financial"    })builder.add_edge("research", "report")builder.add_edge("financial", "report")builder.add_edge("report", END)graph = builder.compile()
```

### **How would you make this production-ready?**

1. Give each agent a clearly defined responsibility.
2. Define structured inputs and outputs.
3. Keep shared state minimal.
4. Use independent prompts and tools.
5. Implement retry and timeout policies.
6. Add a maximum delegation depth.
7. Add human approval for sensitive actions.
8. Trace every agent execution.
9. Validate the supervisor's routing decisions.
10. Control token usage and execution costs.

**Important interview distinction:**

A supervisor does not necessarily mean every agent must be an independent LLM process. Each agent can be a subgraph, a tool-calling agent, or a simpler deterministic node, depending on complexity.

## **30. How would you persist agent state across application restarts?**

This is one of the most important production architecture questions.

A normal in-memory state disappears when an application process restarts.

To preserve workflow state, I would use a persistent LangGraph checkpointer.

For a production Python application, PostgreSQL is a reasonable option.

### **Architecture**

**FastAPI Application**

**LangGraph Workflow**

Agent state and execution

**PostgreSQL Checkpointer**

Persistent checkpoints by thread ID

**Application restarts**

New process loads the graph and reconnects to the same checkpoint store.

**Resume existing workflow**

Use the original thread ID

### **Step 1: Install dependencies**

```
pip install langgraph langgraph-checkpoint-postgres "psycopg[binary,pool]"
```

### **Step 2: Create a persistent checkpointer**

```
from langgraph.checkpoint.postgres import PostgresSaverDATABASE_URL = (    "postgresql://user:password@localhost:5432/agent_db")with PostgresSaver.from_conn_string(    DATABASE_URL) as checkpointer:    checkpointer.setup()    graph = builder.compile(        checkpointer=checkpointer    )
```

This is a simplified lifecycle example. In a FastAPI application, initialize the PostgreSQL connection pool and compiled graph during application startup, and close the pool during shutdown rather than opening a new checkpointer for every request.

### **Step 3: Execute using a thread ID**

```
config = {    "configurable": {        "thread_id": "customer-123"    }}result = graph.invoke(    {        "question": "Analyze company revenue"    },    config=config)
```

### **Step 4: Resume the workflow**

After the application restarts, reconnect to the same PostgreSQL checkpointer, compile the graph with it, and use the same thread ID.

For example:

```
result = graph.invoke(    {        "question": "Continue the analysis"    },    config=config)
```

For a workflow paused by `interrupt()`, resume it with `Command(resume=...)` instead of treating the continuation as a new user request.

### **Important production considerations**

| Concern                | Recommended approach                        |
| ---------------------- | ------------------------------------------- |
| Persistence            | PostgreSQL checkpointer                     |
| Workflow identity      | Unique thread ID                            |
| User isolation         | Map authenticated user to authorized thread |
| Database connections   | Connection pool                             |
| Application restart    | Reconnect to existing checkpointer          |
| Multiple workers       | Shared persistent database                  |
| Long-running workflows | Checkpoint and resume                       |
| Large documents        | Store externally; persist references        |
| Security               | Database encryption and access controls     |

**Interview answer:**

"I would use a persistent checkpointer such as the PostgreSQL checkpointer. Each workflow gets a unique thread ID, and LangGraph saves execution checkpoints against that thread. After an application restart, I reconnect to the same database, compile the graph, and resume using the original thread ID."

LangGraph's persistence ecosystem includes PostgreSQL-backed checkpoints and separate long-term memory storage.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.langchain.com\&sz=32)

Docs by LangChain+1



# **Part 4: Important concepts to understand beyond the 15 questions**

These are concepts an interviewer may ask while discussing the implementation above.

## **A. StateGraph vs MessageGraph**

You may encounter `MessageGraph` in older tutorials.

- `StateGraph` is the general graph API and supports custom state schemas.
- `MessageGraph` was a specialized messages-only abstraction in earlier LangGraph versions and is deprecated in modern usage.

For new projects, understand `StateGraph` and use an appropriate state schema, such as `TypedDict` or `MessagesState`.

## **B. What is a subgraph?**

A subgraph is a graph nested inside another graph.

For example, your main workflow might contain:

- Research subgraph.
- RAG subgraph.
- Financial analysis subgraph.
- Report generation subgraph.

This helps separate complex functionality into reusable modules.

## **C. What is&#x20;**`Command`**?**

`Command` allows a node to combine state updates and control-flow decisions.

For example:

```
from langgraph.types import Commanddef route_node(state):    if state["approved"]:        return Command(            update={"status": "approved"},            goto="execute"        )    return Command(        update={"status": "rejected"},        goto="end_workflow"    )
```

It is useful when the node itself determines the next destination.

## **D. What is&#x20;**`Send`**?**

`Send` is used for dynamic fan-out execution.

For example, if a user asks you to analyze 20 companies, you can dynamically dispatch work for each company to the same processing node.

This is especially useful when the number of parallel tasks is not known when the graph is designed.

## **E. Checkpointer vs Store**

This distinction is worth memorizing.

| Checkpointer                       | Store                                  |
| ---------------------------------- | -------------------------------------- |
| Saves graph execution state        | Stores long-term information           |
| Usually thread-scoped              | Can be shared across threads           |
| Supports pause/resume              | Supports persistent memory             |
| Saves checkpoints                  | Saves application-defined memory items |
| Example: Current research workflow | Example: User preferences              |

# **Part 5: Quick revision sheet**

Use this to revise the complete section before the interview.

| No. | Question                | One-line answer                                   |
| --- | ----------------------- | ------------------------------------------------- |
| 16  | LangChain               | Framework for developing LLM-powered applications |
| 17  | LangGraph               | Framework for stateful AI workflow orchestration  |
| 18  | LangChain vs LangGraph  | Building blocks vs workflow control               |
| 19  | StateGraph              | Graph definition with shared state                |
| 20  | Nodes and edges         | Execution steps and transitions                   |
| 21  | Conditional edges       | Dynamic routing based on state                    |
| 22  | Checkpointing           | Saving workflow execution state                   |
| 23  | State management        | Shared state updated by nodes and reducers        |
| 24  | Human approval          | `interrupt()` and `Command(resume=...)`           |
| 25  | Retry                   | Node-level RetryPolicy and bounded recovery       |
| 26  | Parallel execution      | Independent nodes execute concurrently            |
| 27  | Agent memory            | Short-term state and long-term Store              |
| 28  | Debugging               | LangSmith, streaming, snapshots and logs          |
| 29  | Supervisor architecture | Main agent delegates to specialized agents        |
| 30  | State persistence       | Persistent checkpointer with thread IDs           |

# **Part 6: Test your understanding**

Let's check whether you can explain these concepts without memorizing the answers.

**LangGraph knowledge check**

0/5 answered

**1. You need to build a workflow with loops, conditional routing, and human approval. Which framework would you choose?**

Basic LangChain chain

LangGraph

A vector database

A prompt template

**2. Three independent agents update a shared list of findings. What should you use?**

A database index

A reducer such as operator.add

A conditional edge

A prompt parser

**3. Your agent must resume after a server restart. What is the most important requirement?**

Use a larger LLM

Use a persistent checkpointer and the same thread ID

Increase the context window

Use more tools

**4. You need to pause a workflow for a human to approve a payment. What would you use?**

similarity_search()

interrupt() and Command(resume=...)

PromptTemplate

operator.add

**5. A node receives HTTP 401 from an external service. Should you automatically retry it three times?**

Yes, always retry

No, investigate authentication first

Retry indefinitely

Switch to parallel execution

Submit answers

## **My recommendation for your preparation**

Don't stop at the definitions. For Deloitte, I would make sure you can implement these five things without looking at documentation:

1. A basic `StateGraph` with three nodes.
2. Conditional routing using `add_conditional_edges()`.
3. Parallel execution with reducers.
4. Human approval using `interrupt()` and a persistent checkpointer.
5. A supervisor agent delegating to two specialized agents.

These five implementations cover most of the practical concepts in questions 16–30.

**Useful official references:**

- [LangChain and LangGraph – Official learning documentation](https://docs.langchain.com/oss/python/learn?utm_source=chatgpt.com)
- [Thinking in LangGraph – Workflow design](https://docs.langchain.com/oss/javascript/langgraph/thinking-in-langgraph?utm_source=chatgpt.com)
- [LangSmith persistence and data plane](https://docs.langchain.com/langsmith/data-plane?utm_source=chatgpt.com)
- [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api?utm_source=chatgpt.com)
- [LangGraph persistence documentation](https://docs.langchain.com/oss/python/langgraph/persistence?utm_source=chatgpt.com)