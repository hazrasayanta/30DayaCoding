Based on the Deloitte **Applied AI Engineer – Software Specialist Engineer II (L40)** job description, I would prepare for a combination of:

1. Python and Full-Stack Engineering
2. Generative AI and RAG
3. Agentic AI, LangGraph and MCP
4. AI System Design and Architecture
5. Cloud, DevOps and Production Engineering
6. DSA, SQL and OOP
7. Managerial and scenario-based questions

This is not a generic Python developer interview. Deloitte is looking for someone who can **design, develop, deploy and maintain production-grade AI-powered applications**, while understanding business outcomes and infrastructure costs.

Considering your experience with Python, FastAPI, React, PostgreSQL, MongoDB, GCP, LangChain and RAG, I would give particular attention to production-level AI architecture and coding.

# **1. Most important questions to prepare**



Highest priority

&#x20;These are the questions I would prepare first.



| No. | Interview question                                                              |
| --- | ------------------------------------------------------------------------------- |
| 1   | Explain your current project architecture end to end.                           |
| 2   | Explain how you implemented RAG from document ingestion to response generation. |
| 3   | Why RAG instead of fine-tuning an LLM?                                          |
| 4   | How does LangGraph work internally?                                             |
| 5   | LangChain vs LangGraph – what is the difference?                                |
| 6   | What is MCP? Why do we need MCP when REST APIs already exist?                   |
| 7   | How do you evaluate a RAG application?                                          |
| 8   | How do you reduce hallucinations in RAG?                                        |
| 9   | How would you design a multi-agent architecture?                                |
| 10  | How do you manage token and inference costs?                                    |
| 11  | How would you deploy a FastAPI-based AI application on GCP/AWS/Azure?           |
| 12  | How would you design a scalable multi-tenant RAG application?                   |
| 13  | How do you secure sensitive enterprise documents in RAG?                        |
| 14  | How do you implement human-in-the-loop in an AI agent?                          |
| 15  | How do you monitor and debug an LLM application in production?                  |

# **2. Python – Core and Advanced**

High priority

### **Python fundamentals**

1. What is the difference between list, tuple, set and dictionary?
2. Difference between mutable and immutable objects?
3. What is the difference between shallow copy and deep copy?
4. What are `*args` and `**kwargs`?
5. What are decorators? Explain with a real-world example.
6. What are generators and iterators?
7. What is the difference between `yield` and `return`?
8. Explain Python memory management.
9. What is GIL (Global Interpreter Lock)?
10. Difference between multiprocessing, multithreading and asyncio.
11. What are context managers?
12. Explain `__init__`, `self`, `__new__` and `__call__`.
13. What is exception handling? How do you create custom exceptions?
14. What is dependency injection?
15. What are Python metaclasses?

### **Advanced Python and FastAPI**

16. What is the difference between synchronous and asynchronous APIs?
17. How does Python's event loop work?
18. What happens when you use `await`?
19. How do you handle concurrent API requests?
20. How do you implement background tasks in FastAPI?
21. How do you implement JWT authentication?
22. How do you implement middleware in FastAPI?
23. How do you handle API rate limiting?
24. How do you implement caching in FastAPI?
25. How do you handle API timeouts and retries?

### **Coding questions**

Practice implementing these without depending on libraries.

- Reverse a string.
- Find duplicate elements in a list.
- Find the second-largest number.
- Find the first non-repeating character.
- Check whether a string is a palindrome.
- Find Fibonacci numbers.
- Check whether a number is prime.
- Flatten a nested list.
- Merge two dictionaries with unique keys.
- Find the most frequent element.
- Implement an LRU cache.
- Implement a custom decorator.
- Implement a generator for reading large files.

# **3. Generative AI and LLM**

Highest priority

### **LLM fundamentals**

1. What is an LLM?
2. Explain Transformer architecture.
3. What is self-attention?
4. Explain Query, Key and Value in attention.
5. What is multi-head attention?
6. What is positional encoding?
7. What is tokenization?
8. What is a context window?
9. What is temperature?
10. What is Top-P and Top-K sampling?
11. What is the difference between GPT, Claude and open-source LLMs?
12. What are embeddings?
13. How does cosine similarity work?
14. What is the difference between semantic search and keyword search?
15. What is quantization?
16. What is fine-tuning?
17. What is LoRA and QLoRA?
18. What is hallucination?
19. What is prompt injection?
20. What is structured output in LLMs?

### **Scenario-based questions**

21\. If an LLM produces incorrect answers, how would you debug it?

22\. How would you reduce LLM API latency?

23\. How would you reduce token consumption without compromising answer quality?

24\. When would you choose GPT-4-class models versus smaller models?

25\. How would you handle a large context exceeding the model's context window?

26\. How would you build an enterprise chatbot that supports multiple LLM providers?

27\. How would you implement fallback models if the primary LLM API fails?

28\. How would you prevent sensitive information from being sent to external LLM providers?

# **4. RAG – Retrieval Augmented Generation**

Highest priority

This is one of the most important sections for your interview.

### **RAG fundamentals**

1. What is RAG? Explain its architecture.
2. Why was RAG introduced when LLMs can already accept documents?
3. Explain the complete RAG pipeline.
4. What are the different types of chunking?
5. What is the ideal chunk size?
6. What is chunk overlap?
7. How do you select an embedding model?
8. How does vector similarity search work?
9. What is cosine similarity?
10. What is metadata filtering?
11. What is hybrid search?
12. What is reranking?
13. What is query rewriting?
14. What is contextual retrieval?
15. What is parent-child retrieval?
16. What is Multi-Query Retrieval?
17. What is Self-Query Retrieval?
18. What is Graph RAG?
19. What is multimodal RAG?
20. What is agentic RAG?

### **Advanced RAG architecture**

21\. Explain Naive RAG vs Advanced RAG vs Modular RAG.

22\. How would you design a RAG system for millions of documents?

23\. How would you handle duplicate documents?

24\. How would you update embeddings when the source document changes?

25\. How would you handle PDFs containing tables, charts and images?

26\. How would you prevent cross-company data leakage?

27\. How would you implement document-level access control?

28\. How would you handle poor retrieval quality?

29\. How would you implement conversational memory in RAG?

30\. How would you handle a question requiring information from multiple documents?

31\. How do you avoid retrieving irrelevant chunks?

32\. What happens when the vector database becomes very large?

33\. How would you implement incremental document ingestion?

34\. How do you handle document versioning?

35\. How would you make RAG fault-tolerant?

### **RAG evaluation**

This is particularly important because the job description explicitly mentions evaluation.

36. What is RAGAS?
37. What is Faithfulness?
38. What is Answer Relevancy?
39. What is Context Precision?
40. What is Context Recall?
41. What is Context Relevance?
42. What is the difference between retrieval evaluation and generation evaluation?
43. How do you measure hallucinations?
44. What is DeepEval?
45. What is LangSmith?
46. How would you create an automated RAG evaluation pipeline?
47. How would you perform regression testing after changing the prompt?
48. How would you evaluate RAG without ground-truth answers?

Important metrics:

| Metric             | What it measures                                     |
| ------------------ | ---------------------------------------------------- |
| Faithfulness       | Whether the answer is supported by retrieved context |
| Answer Relevancy   | Whether the answer addresses the question            |
| Context Precision  | Whether retrieved chunks are relevant                |
| Context Recall     | Whether relevant information was retrieved           |
| Answer Correctness | Whether the generated answer is factually correct    |

Your preparation should cover RAGAS, DeepEval and LangSmith, including practical examples.

# **5. Agentic AI, LangGraph and MCP**

Highest priority

This is another major area of the job description.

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

### **MCP – Model Context Protocol**

31. What is MCP?
32. Why do we need MCP when REST APIs already exist?
33. Explain MCP Host, Client and Server.
34. What are MCP Tools, Resources and Prompts?
35. How does an MCP server communicate with an LLM?
36. MCP vs REST API?
37. MCP vs LangChain?
38. MCP vs LangGraph?
39. Can LangGraph and MCP work together?
40. How would you build a custom MCP server using Python?
41. How do you secure an MCP server?
42. What are the different MCP transport mechanisms?
43. How would you connect an MCP server to a database?
44. How would you implement authorization for MCP tools?

# **6. Full-Stack Development – React, Node.js and APIs**

The role specifically requires strong full-stack engineering, not just AI knowledge.

### **React**

1. What is the Virtual DOM?
2. Explain React reconciliation.
3. What is the difference between useEffect and useLayoutEffect?
4. What is useMemo and useCallback?
5. What is React Context?
6. What is Redux?
7. What is prop drilling?
8. What are controlled and uncontrolled components?
9. What is React Suspense?
10. How do you optimize React application performance?
11. What are React interceptors and how would you handle API authentication?
12. How do you manage global application state?

### **Node.js**

13. Explain the Node.js event loop.
14. What is non-blocking I/O?
15. What is the difference between Node.js and Python FastAPI?
16. What are streams in Node.js?
17. What is middleware in Express?
18. How do you handle exceptions in Express?
19. How do you implement authentication and authorization?

### **API design**

20. REST vs GraphQL?
21. PUT vs PATCH?
22. What is idempotency?
23. What is API versioning?
24. How do you implement pagination?
25. How do you secure APIs?
26. How do you implement request validation?
27. What is circuit breaker pattern?
28. What is API gateway?
29. How do you handle rate limiting?
30. How would you design a streaming LLM API using FastAPI?

# **7. Database – SQL, PostgreSQL and MongoDB**

### **SQL**

1. Explain INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL JOIN.
2. What is an index?
3. What is a composite index?
4. What is database normalization?
5. What are ACID properties?
6. What is transaction isolation?
7. What is a deadlock?
8. What is a CTE?
9. What are window functions?
10. Difference between WHERE and HAVING.
11. Find the second-highest salary.
12. Find duplicate records.
13. Find the top three salaries in each department.
14. How do you optimize a slow SQL query?
15. What is EXPLAIN ANALYZE?

### **MongoDB**

16. SQL vs NoSQL?
17. What is a MongoDB aggregation pipeline?
18. What is indexing in MongoDB?
19. What is sharding?
20. What is replication?
21. How does MongoDB handle transactions?
22. How would you design a multi-tenant MongoDB schema?
23. MongoDB vs PostgreSQL with PGVector?

# **8. System Design – Very important for Engineer II**

Prepare to explain architecture on a whiteboard.

**Question 1: Design an enterprise RAG platform.**

Requirements:

- Multiple companies and users.
- Upload PDFs, DOCX and CSV.
- Document processing and embedding.
- Vector database.
- Conversational chatbot.
- Role-based access control.
- Evaluation and monitoring.
- Scalable infrastructure.

**Question 2: Design a multi-agent AI system.**

Requirements:

- Supervisor agent.
- Research agent.
- Database agent.
- Analysis agent.
- Response generation agent.
- Shared state.
- Retry and fallback.
- Human approval.

**Question 3: Design a high-volume AI application.**

Suppose 100,000 users use an AI chatbot simultaneously.

- How do you manage concurrent requests?
- How do you scale FastAPI?
- How do you manage LLM rate limits?
- How do you implement caching?
- How do you manage token consumption?
- How do you prevent database bottlenecks?

**Question 4: Design an AI-powered document processing system.**

- Upload documents.
- Extract text and tables.
- Generate embeddings.
- Store vectors.
- Perform retrieval.
- Generate answers.
- Track evaluations.

**Question 5: Design a production-ready AI application with cost optimization.**

- Model selection.
- Token tracking.
- Prompt optimization.
- Semantic caching.
- Batch processing.
- Rate limiting.
- Observability.

# **9. Cloud, DevOps and Production Engineering**

The JD specifically mentions cloud-native development, FinOps, DevSecOps and SRE.

1. What is Docker?
2. What is the difference between Docker image and container?
3. What is Kubernetes?
4. Explain Kubernetes Pods, Services and Deployments.
5. What is horizontal scaling?
6. What is CI/CD?
7. Explain GitHub Actions.
8. What is Infrastructure as Code?
9. What is Terraform?
10. What is serverless architecture?
11. What is the difference between FaaS and PaaS?
12. What is API Gateway?
13. What is load balancing?
14. What is autoscaling?
15. How do you monitor application health?
16. What is observability?
17. What are logs, metrics and traces?
18. What is OpenTelemetry?
19. What is SRE?
20. What is DevSecOps?

### **GCP-specific questions**

Given your existing GCP experience, prepare these particularly well:

- What is Google Cloud Run?
- Cloud Run vs GKE?
- How does Cloud Run autoscaling work?
- How do you connect Cloud Run with Cloud SQL?
- How do you manage secrets?
- What is Google Cloud Storage?
- How do you implement IAM?
- How do you deploy FastAPI using Cloud Build?
- How do you monitor Cloud Run?
- How would you deploy an LLM application on Vertex AI?

### **AI FinOps questions**

1. How do you calculate the cost of an LLM request?
2. How do you reduce input and output tokens?
3. How do you select a cost-effective LLM?
4. How do you implement model routing?
5. How would you cache repeated LLM requests?
6. How do you monitor token consumption per user?
7. How would you set a monthly AI infrastructure budget?

# **10. DSA and Coding**

I would not ignore DSA for this role.

| Topic          | Possible questions                             |
| -------------- | ---------------------------------------------- |
| Arrays         | Find maximum subarray sum                      |
| Strings        | First non-repeating character                  |
| HashMap        | Merge two dictionaries                         |
| Sliding Window | Longest substring without repeating characters |
| Two Pointers   | Two Sum, sorted array                          |
| Recursion      | Fibonacci, factorial                           |
| Linked List    | Reverse a linked list                          |
| Stack          | Valid parentheses                              |
| Queue          | Implement queue using stacks                   |
| Sorting        | Merge two sorted arrays                        |
| Trees          | Binary tree traversal                          |
| Graphs         | BFS and DFS                                    |

Also practise:

- Time and space complexity.
- Big O notation.
- Recursion and backtracking.
- Sorting algorithms.
- Hash tables.
- Basic dynamic programming.

# **11. Managerial and behavioural questions**

At Engineer II level, technical knowledge alone may not be sufficient.

1. Tell me about yourself.
2. Explain your current project and your responsibilities.
3. What is the most challenging technical problem you solved?
4. Why do you want to join Deloitte?
5. Why are you looking for a job change?
6. How do you handle disagreements with architects?
7. How do you handle changing requirements?
8. Have you ever made a wrong technical decision?
9. How do you manage technical debt?
10. How do you prioritize multiple tasks?
11. How do you handle production incidents?
12. How do you explain complex AI concepts to non-technical stakeholders?
13. How do you balance delivery speed and code quality?
14. How do you mentor junior developers?
15. How do you decide whether an AI solution is worth building?

# **12. Questions specifically around your project experience**

These are the questions I would expect interviewers to explore based on your RAG, FastAPI and GCP work.

Personal preparation focus

Your financial-document RAG work and document chatbot architecture give you useful real-world examples.

| Area               | Questions you should be ready to answer                    |
| ------------------ | ---------------------------------------------------------- |
| Document ingestion | How do you extract, clean and chunk documents?             |
| Embeddings         | Why did you select your embedding model?                   |
| Vector DB          | Why MongoDB/vector search instead of ChromaDB or PGVector? |
| Retrieval          | Why use Top-K retrieval and reranking?                     |
| Query processing   | How do you handle fiscal-year-specific queries?            |
| Memory             | How do you maintain conversational context?                |
| Streaming          | How do you implement asynchronous response streaming?      |
| Deduplication      | How do you prevent duplicate embeddings?                   |
| Multi-tenancy      | How do you prevent cross-company data leakage?             |
| Evaluation         | How do you measure retrieval and answer quality?           |
| Deployment         | How did you deploy the FastAPI application to Cloud Run?   |
| Monitoring         | How do you trace failures across the AI pipeline?          |

### **Some difficult follow-up questions**

1\. Why did you retrieve 20 chunks and rerank to 10? How did you determine these values?

2\. What happens if the correct document is not present in the Top-K results?

3\. Why use reranking instead of increasing Top-K?

4\. What happens if your embedding model changes?

5\. How do you re-index millions of documents without downtime?

6\. How do you handle a user asking questions across multiple financial years?

7\. How do you prevent an LLM from answering using information from another company's documents?

8\. How would you migrate your existing RAG architecture to Agentic RAG using LangGraph?

9\. How would you introduce MCP into your existing architecture?

10\. How would you measure the cost per successful answer?

# **13. Practical coding assignments to expect**

Recent candidate reports suggest Deloitte may also use hands-on exercises involving frontend, backend, SQL and AI features.

For example, one reported Applied AI interview involved building a small full-stack RAG application, followed by React, Python API and SQL exercises.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.jointaro.com\&sz=32)

Taro+2



I would practise these five assignments:

**Assignment 1: Build a mini RAG application**

- Upload PDF.
- Extract text.
- Chunk documents.
- Generate embeddings.
- Store in vector DB.
- Implement question answering.

**Assignment 2: Build an AI agent**

- Create a LangGraph workflow.
- Add two tools.
- Implement conditional routing.
- Add retry handling.
- Add human approval.

**Assignment 3: Build a FastAPI application**

- CRUD endpoints.
- Pydantic validation.
- SQLAlchemy integration.
- JWT authentication.
- Unit tests.

**Assignment 4: React dashboard**

- Fetch data from an API.
- Display records in a table.
- Add search and filtering.
- Implement loading and error states.

**Assignment 5: SQL and Python**

- Merge two dictionaries.
- Flatten nested lists.
- Remove duplicate records.
- Write JOIN queries.
- Find second-highest salary.

# **14. My recommended preparation priority**

If I were preparing for this interview, I would distribute preparation time as follows:

Suggested allocation of interview preparation time.

Cloud and DevOps

DSA and SQL

ML and LLM fundamentals

Python and FastAPI

RAG and Agentic AI

React and Node.js

System Design

| Priority | Topic                          |
| -------- | ------------------------------ |
| 1        | RAG, evaluation and Agentic AI |
| 2        | Python, FastAPI and OOP        |
| 3        | System Design                  |
| 4        | LangGraph and MCP              |
| 5        | Cloud, Docker and Kubernetes   |
| 6        | React, Node.js and SQL         |
| 7        | DSA and ML fundamentals        |

## **15. Useful interview experience references**

These are worth reviewing because they contain reported Deloitte interview questions:

1. [Deloitte Applied AI Engineer – India interview experience](https://www.jointaro.com/interviews/companies/deloitte/experiences/software-engineer-applied-ai-india-september-5-2026-no-offer-neutral-b5a17746/?utm_source=chatgpt.com) – Full-stack coding and RAG.
2. [Deloitte GenAI Engineer – Bengaluru](https://www.jointaro.com/interviews/companies/deloitte/experiences/gen-ai-engineer-bengaluru-karnataka-august-1-2026-no-offer-positive-fa551b62/?utm_source=chatgpt.com) – Scenario-based RAG and agentic AI.
3. [Deloitte Generative AI / Agentic AI interview](https://medium.com/%40kalladisreevathsa18/deloitte-india-interview-experience-generative-ai-agentic-ai-developer-consultant-role-b06c40e0424f?utm_source=chatgpt.com) – MCP, LangGraph, RAG security and deployment.
4. [Deloitte GenAI Engineer L2 technical interview](https://medium.com/%40somraj0611/deloitte-genai-engineer-interview-experience-l2-technical-round-45-minutes-questions-asked-45c5626f3644?utm_source=chatgpt.com) – RAG evaluation and agent orchestration.

These are candidate-reported experiences, not an official Deloitte question bank.

# **16. Let's prepare for Deloitte with a mock interview**

My suggestion is to prepare at the level of a 5–6+ year engineer rather than just memorizing definitions.

We can conduct an interview simulation with follow-up questions, coding exercises and architecture discussions.

## **Deloitte mock interview**

**Select interview round**

**Technical Round 1 – Python + Full Stack**

Python, FastAPI, React, OOP, SQL and coding.

**Technical Round 2 – GenAI + RAG**

RAG architecture, embeddings, evaluation, LangChain and LangGraph.

**Technical Round 3 – Agentic AI + System Design**

MCP, multi-agent workflows, enterprise architecture and security.

**Managerial Round**

Project ownership, technical decisions, leadership and business impact.

**Difficulty level**

Intermediate

Senior – 5–6+ years

Expert – Architect level

Start mock interview&#x20;

**My recommendation:** Start with Technical Round 1, then move to RAG and Agentic AI. Your strongest differentiator should be demonstrating that you have built real AI applications, understand their architecture deeply, and can make them production-ready—not just that you know LangChain or how to call an LLM API.