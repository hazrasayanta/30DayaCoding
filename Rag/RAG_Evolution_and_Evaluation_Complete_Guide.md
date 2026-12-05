# RAG Evolution and Evaluation: Complete Guide

> A practical, end-to-end guide to modern Retrieval-Augmented Generation
> (RAG), evaluation, testing, debugging, and production monitoring.
> Examples use a Python/FastAPI-oriented architecture and are adaptable
> to LangChain or other RAG frameworks.

## Table of Contents

-   [Part I --- Evolution of RAG](#part-i--evolution-of-rag)
    -   [1. What is RAG?](#1-what-is-rag)
    -   [2. Why RAG evolved](#2-why-rag-evolved)
    -   [3. Naive RAG](#3-naive-rag)
    -   [4. Advanced RAG](#4-advanced-rag)
    -   [5. Modular RAG](#5-modular-rag)
    -   [6. Agentic RAG](#6-agentic-rag)
    -   [7. Graph RAG](#7-graph-rag)
    -   [8. Multimodal RAG](#8-multimodal-rag)
    -   [9. Long-context systems and
        RAG](#9-long-context-systems-and-rag)
    -   [10. Choosing an architecture](#10-choosing-an-architecture)
-   [Part II --- RAG Evaluation and
    Testing](#part-ii--rag-evaluation-and-testing)
    -   [11. What should be evaluated?](#11-what-should-be-evaluated)
    -   [12. Core evaluation metrics](#12-core-evaluation-metrics)
    -   [13. The RAG Triad](#13-the-rag-triad)
    -   [14. Building a golden evaluation
        dataset](#14-building-a-golden-evaluation-dataset)
    -   [15. Evaluation approaches](#15-evaluation-approaches)
    -   [16. Evaluation tools](#16-evaluation-tools)
    -   [17. Python evaluation examples](#17-python-evaluation-examples)
    -   [18. FastAPI evaluation
        architecture](#18-fastapi-evaluation-architecture)
    -   [19. Debugging poor RAG results](#19-debugging-poor-rag-results)
    -   [20. Testing strategy](#20-testing-strategy)
    -   [21. Production monitoring](#21-production-monitoring)
    -   [22. Interpreting scores and common
        mistakes](#22-interpreting-scores-and-common-mistakes)
-   [Part III --- Interview
    Preparation](#part-iii--interview-preparation)
-   [Quick Checklist](#quick-checklist)
-   [Glossary](#glossary)
-   [References](#references)

------------------------------------------------------------------------

# Part I --- Evolution of RAG

## 1. What is RAG?

Retrieval-Augmented Generation (RAG) is an architecture in which an
application retrieves relevant information from an external knowledge
source and provides that information to a language model as context for
generating an answer.

A basic RAG pipeline looks like this:

``` text
User question
     |
     v
Question embedding
     |
     v
Vector / search database
     |
     v
Relevant document chunks
     |
     v
Prompt + retrieved context
     |
     v
Large Language Model
     |
     v
Grounded answer
```

### Why use RAG?

A language model's built-in knowledge may be incomplete, stale, or
unrelated to private company data. RAG gives the model access to
relevant external information at answer time.

Common use cases:

-   Internal company knowledge assistants
-   Customer-support bots
-   Financial and research assistants
-   Legal and policy document search
-   Technical documentation assistants
-   Product catalog question answering

### RAG versus fine-tuning

  -----------------------------------------------------------------------
  RAG                                 Fine-tuning
  ----------------------------------- -----------------------------------
  Supplies external context at        Updates model behaviour through
  inference time                      training

  Knowledge can be refreshed by       New knowledge may require another
  updating the index                  training cycle

  Useful for private or frequently    Useful for style, format, task
  changing documents                  behaviour, or domain adaptation

  Can provide source citations        Does not inherently provide source
                                      citations

  Retrieval quality becomes a major   Training data and training quality
  factor                              become major factors
  -----------------------------------------------------------------------

RAG and fine-tuning are not mutually exclusive. A system can use both.

## 2. Why RAG evolved

A simple retrieve-and-generate pipeline is easy to build, but real-world
questions are messy. Users use ambiguous wording, documents contain
noise, relevant facts may be spread across several chunks, and a model
can still produce unsupported claims.

RAG evolved to address several recurring problems:

1.  **Retrieval misses:** the correct information is not returned.
2.  **Retrieval noise:** irrelevant chunks occupy the context window.
3.  **Question ambiguity:** the user's wording does not match the
    document wording.
4.  **Context fragmentation:** one answer requires information from
    multiple sections.
5.  **Reasoning complexity:** some questions need multiple retrieval
    steps or tools.
6.  **Grounding failures:** the answer contains claims not supported by
    retrieved evidence.
7.  **Operational problems:** latency, cost, observability, and changing
    data need to be managed.

A simplified evolution map:

``` text
Naive RAG
   |
   v
Advanced RAG
   |
   v
Modular RAG
   |
   +------> Agentic RAG
   |
   +------> Graph RAG
   |
   +------> Multimodal RAG
   |
   v
Production RAG systems
(retrieval + evaluation + monitoring + feedback)
```

These are architectural patterns, not a strict sequence of versions. A
production system may combine several of them.

## 3. Naive RAG

Naive RAG is the basic pattern: split documents into chunks, embed the
chunks, retrieve similar chunks, and pass them to an LLM.

### Ingestion pipeline

``` text
Documents
   |
   v
Load / parse
   |
   v
Clean and normalize
   |
   v
Split into chunks
   |
   v
Create embeddings
   |
   v
Store vectors + metadata
```

### Query pipeline

``` text
Question
   |
   v
Embed question
   |
   v
Similarity search (Top-K)
   |
   v
Build context
   |
   v
LLM prompt
   |
   v
Answer
```

### Example

Suppose a company knowledge base contains:

-   Leave policy
-   Reimbursement policy
-   Employee handbook
-   Travel policy

User asks:

> How many days of annual leave can I take?

The retriever searches the indexed chunks, returns relevant leave-policy
passages, and the LLM generates an answer from those passages.

### Advantages

-   Simple to implement
-   Easy to understand and debug
-   Good baseline for small or straightforward knowledge bases
-   Relatively low architectural complexity

### Limitations

-   Similarity search may miss relevant wording
-   Fixed chunking can split related information
-   Top-K results may include noise
-   A single retrieval step may not answer complex questions
-   The model may still hallucinate or misinterpret context

**When to use:** Start with Naive RAG when building a baseline. Do not
add complex orchestration before measuring the baseline's actual failure
modes.

## 4. Advanced RAG

Advanced RAG improves retrieval and context construction. It introduces
techniques before retrieval, during retrieval, and after retrieval.

### 4.1 Query rewriting

Rewrite the user's question into a clearer search query.

Example:

``` text
Original:
"Can I claim it if I travelled last week?"

Rewritten:
"What is the company's reimbursement policy for business travel?"
```

This is useful when the question depends on conversational history or
contains pronouns and incomplete references.

### 4.2 Query expansion

Generate several related search queries to improve recall.

``` text
Original question:
"What is the leave policy?"

Expanded queries:
- Annual leave entitlement
- Paid time off policy
- Employee vacation allowance
- Leave accrual and carry-forward rules
```

The results can be merged and deduplicated before ranking.

### 4.3 HyDE --- Hypothetical Document Embeddings

HyDE asks an LLM to draft a hypothetical answer or document passage,
then embeds that generated text and uses it for retrieval.

``` text
Question
   |
   v
LLM generates hypothetical passage
   |
   v
Embed hypothetical passage
   |
   v
Retrieve similar real documents
   |
   v
Generate final answer using real evidence
```

Important: the hypothetical passage is a retrieval aid, not evidence.
The final answer must be grounded in retrieved source documents.

### 4.4 Query decomposition

Break a complex question into smaller questions.

Example:

> Compare the reimbursement limits for domestic and international
> travel, and explain the approval process.

Possible sub-questions:

1.  What is the domestic travel reimbursement limit?
2.  What is the international travel reimbursement limit?
3.  What approvals are required?
4.  What documents must be submitted?

Retrieve evidence for each part, then synthesize the result.

### 4.5 Hybrid search

Hybrid search combines lexical search and semantic/vector search.

-   **Lexical search:** matches exact words or terms. BM25 is a common
    approach.
-   **Vector search:** finds semantically similar content even when
    wording differs.

Example: a user searches for `AWS Cloud Run deployment`. Exact keyword
search may miss a passage that says
`deploying a containerized service to Google Cloud Run`, while semantic
search may find related concepts.

A common fusion approach is Reciprocal Rank Fusion (RRF):

\[ RRF(d) = `\sum`{=tex}\_{r `\in `{=tex}R}
`\frac{1}{k + rank_r(d)}`{=tex} \]

Here, `rank_r(d)` is the rank of document `d` in a result list, and `k`
is a smoothing constant.

### 4.6 Reranking

A first-stage retriever quickly returns candidate chunks. A reranker
then scores each candidate against the query using a more precise
relevance model.

``` text
Question
   |
   v
Retriever: Top 30 candidates
   |
   v
Reranker: score query-document pairs
   |
   v
Select best 5 chunks
   |
   v
LLM
```

Reranking often improves precision, but it adds latency and compute
cost.

### 4.7 Metadata filtering

Use structured metadata to narrow retrieval.

Example metadata:

``` json
{
  "department": "Finance",
  "document_type": "Policy",
  "country": "India",
  "effective_year": 2026
}
```

A query can filter to finance policies applicable in India. Metadata
filters should be validated and authorized; never trust arbitrary
user-provided filters for access control.

### 4.8 Parent-child retrieval

Store small child chunks for precise matching while retaining a link to
a larger parent section.

``` text
Parent document section
   |
   +-- Child chunk 1
   +-- Child chunk 2
   +-- Child chunk 3
```

The child chunk helps locate the relevant passage. The parent section
can provide broader context to the LLM.

### 4.9 Contextual compression

After retrieval, remove irrelevant sentences or compress long passages
while preserving the information needed to answer the question.

This can reduce prompt size and noise. Compression must not remove
qualifications, dates, exceptions, or other details that change the
meaning.

### Advanced RAG summary

  -----------------------------------------------------------------------
  Technique               Main purpose            Typical trade-off
  ----------------------- ----------------------- -----------------------
  Query rewriting         Clarify the search      Extra model call
                          intent                  

  Query expansion         Improve recall          More retrieval work and
                                                  possible noise

  HyDE                    Bridge vocabulary       Hypothetical text may
                          mismatch                mislead retrieval

  Decomposition           Handle multi-part       More steps and
                          questions               orchestration

  Hybrid search           Combine exact and       More infrastructure and
                          semantic matching       fusion logic

  Reranking               Improve ordering of     Added latency and cost
                          candidates              

  Metadata filtering      Narrow the search space Incorrect filters can
                                                  hide evidence

  Parent-child retrieval  Balance precision and   More complex indexing
                          context                 

  Compression             Reduce irrelevant       May discard important
                          context                 details
  -----------------------------------------------------------------------

## 5. Modular RAG

Modular RAG treats the pipeline as a set of independent components that
can be selected, combined, replaced, or conditionally executed.

Possible modules:

-   Query understanding
-   Query rewriting
-   Query routing
-   Retrieval
-   Reranking
-   Context compression
-   Tool execution
-   Answer generation
-   Citation generation
-   Evaluation and feedback

Example architecture:

``` text
                    User question
                         |
                         v
                  Query classifier
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Policy question         Technical question
             |                       |
             v                       v
       Policy retriever         Code/document retriever
             |                       |
             +-----------+-----------+
                         |
                         v
                      Reranker
                         |
                         v
                  Context builder
                         |
                         v
                    LLM answer
                         |
                         v
                Citation validation
```

The key idea is that not every query needs every component. A simple
factual query may use one retriever, while a complex comparison may use
decomposition and multiple retrieval calls.

## 6. Agentic RAG

Agentic RAG uses an LLM-driven controller or agent to decide which
actions to take.

An agent may:

-   Decide whether retrieval is needed
-   Select a knowledge source
-   Rewrite or decompose a query
-   Call one or more tools
-   Inspect retrieved evidence
-   Retrieve again if evidence is insufficient
-   Produce a final response

Example:

``` text
User question
     |
     v
Agent / planner
     |
     +---- Search internal documents
     |
     +---- Query database
     |
     +---- Call external API
     |
     v
Inspect tool results
     |
     +---- Evidence insufficient? ----> Retrieve again
     |
     v
Synthesize grounded answer
```

### Benefits

-   Handles multi-step questions
-   Can combine multiple information sources
-   Can adapt retrieval strategy to the query

### Risks and trade-offs

-   More latency and token usage
-   Harder to reproduce and debug
-   Tool errors can propagate
-   The agent may loop or call unnecessary tools
-   Requires strict tool permissions and execution limits

Use bounded retries, maximum tool-call counts, timeouts, structured tool
inputs, and audit logs. Do not give an agent unrestricted access to
sensitive systems.

## 7. Graph RAG

Graph RAG represents entities and relationships as a graph. It can help
answer questions that require understanding connections across
documents.

Example:

``` text
Company A
   |
   | acquired
   v
Company B
   |
   | owns
   v
Product C
   |
   | used by
   v
Customer D
```

A graph may store:

-   Nodes: people, companies, products, locations, events
-   Edges: acquired, owns, works_for, located_in, depends_on
-   Properties: dates, source references, confidence, metadata

### Vector RAG versus Graph RAG

  -----------------------------------------------------------------------
  Vector RAG                          Graph RAG
  ----------------------------------- -----------------------------------
  Finds semantically similar passages Traverses explicit relationships

  Strong for natural-language         Strong for connected-entity and
  document search                     relationship questions

  Often returns chunks                Can return paths, entities, and
                                      supporting passages

  Depends on chunking and embeddings  Depends on entity extraction and
                                      graph quality
  -----------------------------------------------------------------------

Graph RAG can be combined with vector retrieval. Graph relationships
should retain links to source evidence so generated answers can be
checked.

## 8. Multimodal RAG

Multimodal RAG retrieves information from more than plain text.

Possible inputs:

-   PDFs and scanned documents
-   Tables and spreadsheets
-   Images and diagrams
-   Audio transcripts
-   Video frames and transcripts
-   Structured records

Example pipeline:

``` text
PDF / Image / Audio / Video
          |
          v
     Parse / OCR / ASR
          |
          v
 Extract text, tables, captions,
 timestamps, and visual features
          |
          v
 Create searchable representations
          |
          v
 Store vectors + metadata + source links
          |
          v
 Retrieve relevant evidence
          |
          v
 Generate answer
```

Important implementation considerations:

-   Preserve page numbers, timestamps, and source identifiers.
-   Keep tables in a structure that preserves row-column relationships.
-   Use OCR for scanned documents and validate extraction quality.
-   Keep image or video references connected to their original source.
-   Evaluate extraction separately from retrieval and generation.

## 9. Long-context systems and RAG

Large context windows allow models to process more text, but they do not
automatically eliminate the need for retrieval.

RAG remains useful when:

-   The knowledge base is larger than the context window.
-   The data changes frequently.
-   Access control must be applied before context is sent to the model.
-   The application needs source-level traceability.
-   Cost and latency make sending all documents impractical.

A useful design may combine retrieval for selecting evidence with a long
context window for synthesizing a larger set of relevant documents.

## 10. Choosing an architecture

  -----------------------------------------------------------------------
  Situation                           Reasonable starting point
  ----------------------------------- -----------------------------------
  Small, clean knowledge base         Naive RAG

  Search misses relevant wording      Query rewriting or hybrid search

  Too many irrelevant chunks          Reranking and metadata filters

  Answers need several sections       Query decomposition or parent-child
                                      retrieval

  Questions require multiple systems  Modular or Agentic RAG

  Questions depend on entity          Graph + vector retrieval
  relationships                       

  Documents contain                   Multimodal RAG
  images/tables/audio/video           

  Production system with quality      Any suitable retrieval pattern +
  requirements                        evaluation + monitoring
  -----------------------------------------------------------------------

**Practical rule:** Start simple, create an evaluation dataset, identify
the failure mode, and add the smallest technique that addresses it.

------------------------------------------------------------------------

# Part II --- RAG Evaluation and Testing

## 11. What should be evaluated?

A RAG system has multiple stages. A good final answer can hide poor
retrieval, and good retrieval can still lead to a poor answer.

Evaluate at least these layers:

1.  **Ingestion:** Was the source parsed and chunked correctly?
2.  **Retrieval:** Did the system find the relevant evidence?
3.  **Context construction:** Was useful evidence included without
    excessive noise?
4.  **Generation:** Is the answer correct, relevant, and supported by
    evidence?
5.  **Citations:** Do the cited sources actually support the claims?
6.  **Operations:** Is the system stable, fast, secure, and
    cost-effective?

A useful evaluation record:

``` json
{
  "question": "What is the annual leave entitlement?",
  "contexts": [
    "Employees receive 20 days of annual leave per calendar year."
  ],
  "answer": "Employees receive 20 days of annual leave per year.",
  "reference": "The annual leave entitlement is 20 days per calendar year.",
  "retrieved_document_ids": ["policy-001"],
  "expected_document_ids": ["policy-001"]
}
```

The `reference` is an expected answer prepared for evaluation. It is not
necessarily shown to the model.

## 12. Core evaluation metrics

### 12.1 Faithfulness

Measures whether the answer's claims are supported by the retrieved
context.

Example:

Context:

> Employees receive 20 days of annual leave per calendar year.

Answer A:

> Employees receive 20 days of annual leave per year.

This is supported.

Answer B:

> Employees receive 30 days of annual leave per year.

This is not supported.

A common conceptual formulation is:

\[ Faithfulness = `\frac{\text{Supported answer claims}}`{=tex}
{`\text{Total answer claims}`{=tex}} \]

The exact implementation depends on the evaluator and its
claim-extraction method.

**Question answered:** Did the model stay grounded in the retrieved
evidence?

### 12.2 Answer relevancy

Measures whether the answer addresses the user's question.

Question:

> What is the annual leave entitlement?

Relevant answer:

> Employees receive 20 days of annual leave per year.

Irrelevant answer:

> The company was established in 2010 and has offices in several cities.

**Question answered:** Did the answer respond to what the user asked?

### 12.3 Context precision

Measures how much of the retrieved context is relevant, especially how
highly relevant chunks are ranked.

Example:

  Retrieved chunk             Relevant?
  --------------------------- -----------
  Annual leave entitlement    Yes
  Leave carry-forward rules   Yes
  Office cafeteria policy     No
  Laptop reimbursement        No

High context precision means the retriever ranks useful chunks above
irrelevant ones.

**Question answered:** Did retrieval return mostly useful information?

### 12.4 Context recall

Measures whether the retrieved context contains the information needed
to answer the reference question.

Suppose the answer requires two facts:

-   Annual leave entitlement
-   Carry-forward limit

If retrieval returns only the entitlement passage, context recall is
incomplete.

A simplified conceptual form:

\[ Context Recall =
`\frac{\text{Required facts found in retrieved context}}`{=tex}
{`\text{Total required facts}`{=tex}} \]

**Question answered:** Did retrieval find all necessary evidence?

### 12.5 Answer correctness

Compares the generated answer with a reference answer or verified
expected outcome.

It may be assessed through exact matching, semantic similarity,
structured comparison, or an LLM judge.

Correctness and faithfulness are different:

-   A response can be faithful to incomplete context but still
    incorrect.
-   A response can accidentally be correct while not supported by its
    retrieved context.

### 12.6 Retrieval metrics

These metrics evaluate ranking and retrieval using known relevant
document IDs.

**Precision@K**

\[ Precision@K = `\frac{\text{Relevant documents in top K}}`{=tex} {K}
\]

**Recall@K**

\[ Recall@K = `\frac{\text{Relevant documents in top K}}`{=tex}
{`\text{Total relevant documents}`{=tex}} \]

**Mean Reciprocal Rank (MRR)**

\[ MRR =
`\frac{1}{N}`{=tex}`\sum`{=tex}\_{i=1}\^{N}`\frac{1}{rank_i}`{=tex} \]

Here, `rank_i` is the position of the first relevant result for query
`i`. If no relevant result is found, its reciprocal rank is zero.

**Normalized Discounted Cumulative Gain (nDCG)**

nDCG evaluates ranking quality when relevance has graded levels. It
rewards highly relevant documents appearing near the top.

### 12.7 Citation precision and recall

For systems that show citations:

-   **Citation precision:** What fraction of citations genuinely support
    the claims they accompany?
-   **Citation recall:** What fraction of claims requiring evidence have
    suitable citations?

A response can have many citations and still have poor citation
precision if the references do not support the claims.

### 12.8 Noise sensitivity

Checks whether irrelevant or distracting context causes the model to
produce a worse answer.

Test by adding unrelated chunks and comparing the answer. A robust
system should not be easily distracted by irrelevant retrieved content.

### Metric summary

  -----------------------------------------------------------------------
  Metric                  Layer                   Main question
  ----------------------- ----------------------- -----------------------
  Faithfulness            Generation              Is the answer supported
                                                  by context?

  Answer relevancy        Generation              Does it answer the
                                                  question?

  Answer correctness      End-to-end              Is it factually correct
                                                  against a reference?

  Context precision       Retrieval               Are retrieved chunks
                                                  relevant and well
                                                  ranked?

  Context recall          Retrieval               Is all necessary
                                                  evidence retrieved?

  Precision@K             Retrieval               How many top-K results
                                                  are relevant?

  Recall@K                Retrieval               How much relevant
                                                  material was found?

  MRR                     Retrieval               How early is the first
                                                  relevant result?

  nDCG                    Retrieval               Are highly relevant
                                                  results ranked first?

  Citation precision      Attribution             Do citations support
                                                  their claims?

  Citation recall         Attribution             Are evidence-needing
                                                  claims cited?

  Noise sensitivity       Generation/context      Does irrelevant context
                                                  distract the model?
  -----------------------------------------------------------------------

## 13. The RAG Triad

The RAG Triad is a useful conceptual framework for examining three
relationships:

1.  **Context relevance:** Is the retrieved context relevant to the
    question?
2.  **Groundedness / faithfulness:** Is the answer supported by the
    context?
3.  **Answer relevance:** Does the answer address the question?

``` text
              User question
               /        \
              /          \
     Context relevance   Answer relevance
            /                \
           v                  v
     Retrieved context ---> Generated answer
                 Faithfulness
```

Use the triad to classify failures:

-   Low context relevance: improve query understanding or retrieval.
-   Low faithfulness: improve grounding, prompting, evidence selection,
    or answer validation.
-   Low answer relevance: improve question understanding and response
    generation.

The triad is a diagnostic model, not a complete substitute for
correctness, citation, latency, security, or cost evaluation.

## 14. Building a golden evaluation dataset

A golden dataset is a curated set of representative questions with
expected answers and, where possible, expected supporting documents or
facts.

### Suggested schema

``` json
{
  "id": "leave-001",
  "question": "How many annual leave days are provided?",
  "reference_answer": "Employees receive 20 days of annual leave per year.",
  "reference_contexts": [
    "Employees receive 20 days of annual leave per calendar year."
  ],
  "expected_document_ids": ["leave-policy-2026"],
  "category": "policy",
  "difficulty": "easy"
}
```

### Include different question types

-   Direct factual questions
-   Questions requiring multiple chunks
-   Questions with paraphrased wording
-   Questions involving dates or numerical values
-   Questions with ambiguous wording
-   Questions where the answer is absent from the knowledge base
-   Questions requiring metadata filters
-   Questions involving conflicting or outdated documents
-   Multi-turn questions that depend on conversation history

### Dataset quality rules

1.  Use real user questions where possible, with sensitive information
    removed.
2.  Include both common and difficult cases.
3.  Write references that are specific enough to evaluate.
4.  Record expected document IDs or evidence where feasible.
5.  Include unanswerable questions.
6.  Version the dataset as policies and product behaviour change.
7.  Keep evaluation examples separate from prompt-development examples
    when possible.

A small, carefully reviewed dataset is more useful than a large set of
unreliable labels.

## 15. Evaluation approaches

### 15.1 Deterministic evaluation

Uses code and known expected values.

Examples:

-   Did the API return HTTP 200?
-   Did the retriever return the expected document ID?
-   Was the required metadata filter applied?
-   Did the response contain a citation ID?
-   Was the answer within a token limit?

Advantages: repeatable, fast, inexpensive.

Limitations: cannot fully judge semantic quality or nuanced correctness.

### 15.2 LLM-as-a-judge

A separate model evaluates the answer against a rubric.

Example judge prompt:

``` text
You are evaluating a RAG system.

Question:
{question}

Retrieved context:
{context}

Generated answer:
{answer}

Evaluate whether every factual claim in the answer is supported
by the retrieved context.

Return JSON:
{
  "score": 0,
  "reason": "Short explanation",
  "unsupported_claims": []
}

Use a score from 0 to 1.
Do not reward claims that are plausible but absent from the context.
```

Advantages:

-   Can evaluate semantic and nuanced responses
-   Scales better than manual review
-   Can provide explanations and claim-level feedback

Limitations:

-   Judge models can be biased or inconsistent
-   Evaluation costs tokens and latency
-   Prompt design affects results
-   A judge can share the same blind spots as the generator

Use calibrated rubrics, structured outputs, representative
human-reviewed samples, and periodic judge validation.

### 15.3 Human evaluation

Human reviewers assess answer quality using a clear rubric.

Example rubric:

  Score   Meaning
  ------- --------------------------------------------
  1       Incorrect, unsupported, or misleading
  2       Partially correct with important omissions
  3       Mostly correct but incomplete
  4       Correct and useful
  5       Correct, complete, clear, and well cited

Human evaluation is important for high-impact workflows, ambiguous
cases, and validating automated judges.

### 15.4 Pairwise evaluation

Show a reviewer two answers to the same question and ask which is better
under a defined rubric. This can be useful when comparing prompts,
retrievers, chunking strategies, or model versions.

## 16. Evaluation tools

The following tools solve overlapping but different problems. Check
their current documentation and supported integrations before selecting
one.

### 16.1 RAGAS

RAGAS provides metrics and workflows for evaluating RAG pipelines.
Depending on the metric, inputs can include questions, answers,
retrieved contexts, and reference answers.

Common evaluation areas include:

-   Faithfulness
-   Answer relevancy
-   Context precision
-   Context recall
-   Answer correctness and similarity metrics

Documentation: https://docs.ragas.io/

### 16.2 DeepEval

DeepEval is a testing-oriented framework for evaluating LLM
applications. It provides metrics and test-case abstractions that can be
used in automated test suites and CI workflows.

Useful for:

-   Faithfulness
-   Answer relevancy
-   Contextual precision and recall
-   Hallucination-oriented checks
-   Regression testing

Documentation: https://deepeval.com/docs/metrics-introduction

### 16.3 TruLens

TruLens provides evaluation and observability concepts for LLM
applications. Its RAG Triad focuses on context relevance, groundedness,
and answer relevance.

Useful for:

-   Inspecting retrieval and generation behaviour
-   Evaluating the RAG Triad
-   Tracking application quality

Documentation: https://www.trulens.org/

### 16.4 Arize Phoenix

Phoenix is an open-source observability and evaluation platform for AI
applications. It supports tracing and evaluation workflows for LLM
applications, including retrieval and generation.

Useful for:

-   Tracing requests across components
-   Inspecting retrieved chunks and model calls
-   Running evaluations
-   Debugging failures

Documentation: https://arize.com/docs/phoenix

### 16.5 LangSmith

LangSmith supports tracing, debugging, dataset management, and
evaluation for LLM applications, including LangChain-based systems.

Useful for:

-   Inspecting end-to-end traces
-   Creating datasets
-   Running experiments
-   Comparing prompt or model versions
-   Monitoring production runs

Documentation: https://docs.langchain.com/langsmith/home

### 16.6 Langfuse

Langfuse is an LLM engineering platform for tracing, prompt management,
evaluation, and observability.

Useful for:

-   Capturing traces and generations
-   Tracking latency and token usage
-   Managing prompts
-   Running evaluations
-   Reviewing production quality

Documentation: https://langfuse.com/docs

### 16.7 Promptfoo

Promptfoo supports testing and evaluation of prompts and LLM
applications. It can be used to compare configurations and run
repeatable evaluations, including RAG-oriented tests.

Useful for:

-   Prompt regression tests
-   Model comparisons
-   Red-team and safety testing
-   CI-oriented evaluation workflows

Documentation: https://www.promptfoo.dev/docs/

### Tool comparison

  -----------------------------------------------------------------------
  Tool                    Main strength           Good fit
  ----------------------- ----------------------- -----------------------
  RAGAS                   RAG-specific metrics    Measuring retrieval and
                                                  generation quality

  DeepEval                Test cases and          Unit-style and CI
                          automated evaluations   evaluation

  TruLens                 RAG Triad and feedback  Diagnosing grounding
                          functions               and relevance

  Phoenix                 Tracing and evaluation  Open-source
                                                  observability and
                                                  debugging

  LangSmith               Tracing, datasets,      LangChain-oriented
                          experiments             development

  Langfuse                Tracing, prompts,       LLM application
                          evaluations             observability

  Promptfoo               Configurable tests and  Prompt/model regression
                          comparisons             and red teaming
  -----------------------------------------------------------------------

### Practical selection

For a Python/FastAPI RAG application:

-   Start with **RAGAS** or **DeepEval** for repeatable quality
    measurements.
-   Add **Phoenix**, **LangSmith**, or **Langfuse** when you need traces
    and operational visibility.
-   Add **Promptfoo** when prompt/model comparison and CI-oriented
    testing are important.
-   Choose based on your stack, deployment constraints, data policies,
    integrations, and team workflow. You do not need every tool.

## 17. Python evaluation examples

The snippets below are illustrative patterns. Package APIs and imports
can change; confirm the installed version's official documentation
before using them in production.

### 17.1 Retrieval metrics using Python

``` python
def precision_at_k(retrieved_ids: list[str],
                   relevant_ids: set[str],
                   k: int) -> float:
    if k <= 0:
        raise ValueError("k must be greater than zero")

    top_k = retrieved_ids[:k]
    if not top_k:
        return 0.0

    relevant_count = sum(
        1 for document_id in top_k
        if document_id in relevant_ids
    )
    return relevant_count / len(top_k)


def recall_at_k(retrieved_ids: list[str],
                relevant_ids: set[str],
                k: int) -> float:
    if not relevant_ids:
        return 0.0

    top_k = retrieved_ids[:k]
    relevant_count = sum(
        1 for document_id in top_k
        if document_id in relevant_ids
    )
    return relevant_count / len(relevant_ids)


def reciprocal_rank(retrieved_ids: list[str],
                    relevant_ids: set[str]) -> float:
    for rank, document_id in enumerate(retrieved_ids, start=1):
        if document_id in relevant_ids:
            return 1.0 / rank
    return 0.0


retrieved = ["doc-10", "doc-20", "doc-30", "doc-40"]
relevant = {"doc-20", "doc-40"}

print("Precision@3:", precision_at_k(retrieved, relevant, 3))
print("Recall@3:", recall_at_k(retrieved, relevant, 3))
print("Reciprocal rank:", reciprocal_rank(retrieved, relevant))
```

For a dataset, calculate each metric per query and then aggregate, for
example by mean. Be explicit about how duplicate IDs and graded
relevance are handled.

### 17.2 RAGAS-style evaluation flow

The following illustrates the data shape and workflow rather than
guaranteeing a specific version's import path:

``` python
evaluation_sample = {
    "user_input": "What is the annual leave entitlement?",
    "retrieved_contexts": [
        "Employees receive 20 days of annual leave per calendar year."
    ],
    "response": "Employees receive 20 days of annual leave per year.",
    "reference": "The annual leave entitlement is 20 days per calendar year."
}

# Build a dataset from evaluation samples.
# Select metrics supported by your installed RAGAS version.
# Run evaluation and persist the metric results.
```

Use the current RAGAS documentation for the exact dataset and `evaluate`
APIs for your installed version: https://docs.ragas.io/

### 17.3 DeepEval-style test case

``` python
# Illustrative structure; verify exact imports and constructor
# arguments against your installed DeepEval version.

test_case = {
    "input": "What is the annual leave entitlement?",
    "actual_output": "Employees receive 20 days of annual leave.",
    "retrieval_context": [
        "Employees receive 20 days of annual leave per calendar year."
    ],
    "expected_output": "Employees receive 20 days of annual leave per year."
}
```

A test suite should create cases from a versioned dataset, run the
application, calculate the selected metrics, and fail or flag the build
when agreed thresholds are missed.

### 17.4 Example evaluation result

``` json
{
  "case_id": "leave-001",
  "faithfulness": 1.0,
  "answer_relevancy": 0.95,
  "context_precision": 0.9,
  "context_recall": 1.0,
  "answer_correctness": 0.98,
  "passed": true
}
```

These numbers are illustrative only. They are not universal thresholds
or results from a real evaluation run.

## 18. FastAPI evaluation architecture

For a Python/FastAPI application, keep evaluation separate from the
production answer path where possible.

### Suggested project structure

``` text
app/
├── api/
│   ├── routes/
│   │   ├── chat.py
│   │   └── evaluation.py
│   └── schemas/
│       ├── chat.py
│       └── evaluation.py
├── services/
│   ├── rag_service.py
│   ├── retrieval_service.py
│   └── evaluation_service.py
├── evaluation/
│   ├── datasets/
│   │   └── rag_golden_dataset.jsonl
│   ├── metrics/
│   │   ├── retrieval_metrics.py
│   │   └── judge_metrics.py
│   └── runners/
│       └── offline_runner.py
└── main.py
```

### Recommended execution flow

``` text
Golden dataset
      |
      v
Evaluation runner
      |
      v
Call RAG pipeline
      |
      +---- Capture retrieved chunks
      |
      +---- Capture generated answer
      |
      v
Calculate metrics
      |
      v
Store result + trace metadata
      |
      v
Compare with baseline
      |
      v
Report / CI decision
```

### Evaluation request schema

``` python
from pydantic import BaseModel
from typing import Optional


class EvaluationRequest(BaseModel):
    dataset_name: str
    model_name: Optional[str] = None
    top_k: int = 5
    run_id: Optional[str] = None
```

### Evaluation response schema

``` python
class EvaluationSummary(BaseModel):
    run_id: str
    total_cases: int
    passed_cases: int
    failed_cases: int
    average_faithfulness: Optional[float] = None
    average_answer_relevancy: Optional[float] = None
    average_context_precision: Optional[float] = None
    average_context_recall: Optional[float] = None
```

### Endpoint design

``` python
from fastapi import APIRouter, Depends

router = APIRouter(prefix="/evaluation", tags=["Evaluation"])


@router.post("/run")
def run_evaluation(
    request: EvaluationRequest,
    # Add authentication and authorization in a real service.
):
    # 1. Load the named, versioned dataset.
    # 2. Run each question through the RAG pipeline.
    # 3. Capture answer, contexts, citations, latency, and token usage.
    # 4. Calculate metrics.
    # 5. Persist run metadata and per-case results.
    # 6. Return a summary.
    return {
        "status": "accepted",
        "dataset": request.dataset_name,
        "top_k": request.top_k
    }
```

For large datasets, do not run a long evaluation synchronously inside a
normal HTTP request. Submit a background job or queue task and expose a
separate endpoint to retrieve run status and results.

### What to store for each evaluation run

-   Run ID and timestamp
-   Dataset name and version
-   Application and code version
-   Prompt version
-   Model/provider and model parameters
-   Embedding model and version
-   Vector index or corpus version
-   Chunking configuration
-   Retriever configuration and Top-K
-   Reranker configuration
-   Per-question answer and retrieved document IDs
-   Metric scores and judge explanations
-   Latency, token usage, and estimated cost

This metadata is essential for understanding why a score changed.

## 19. Debugging poor RAG results

Do not change the prompt immediately when an answer is poor. First
locate the stage that failed.

  -----------------------------------------------------------------------
  Symptom                 Likely cause            What to inspect
  ----------------------- ----------------------- -----------------------
  Correct document is     Retrieval failure       Query, embeddings,
  missing                                         filters, index, Top-K

  Relevant document       Ranking failure         Hybrid fusion,
  appears too low                                 reranker, similarity
                                                  scores

  Correct fact is split   Chunking issue          Chunk size, overlap,
  across chunks                                   parent-child design

  Context contains too    Precision issue         Metadata filters,
  much irrelevant text                            reranking, compression

  Answer invents details  Grounding issue         Prompt, context, claim
                                                  validation

  Answer ignores a        Context or generation   Context order, token
  relevant passage        issue                   budget, prompt

  Answer is relevant but  Recall or synthesis     Missing evidence,
  incomplete              issue                   decomposition

  Citation points to      Attribution issue       Source mapping and
  wrong source                                    citation validation

  Results vary            Nondeterminism or       Model version, index
  unexpectedly            changing data           version, prompts,
                                                  parameters
  -----------------------------------------------------------------------

### Debugging workflow

1.  Capture the original question.
2.  Inspect the rewritten or expanded query, if used.
3.  Inspect all retrieved candidates, not only the final context.
4.  Check metadata filters and authorization scope.
5.  Inspect reranking scores and selected chunks.
6.  Verify that the context sent to the model is complete.
7.  Compare answer claims with supporting passages.
8.  Validate citations.
9.  Re-run the same test after one controlled change.

Change one major variable at a time so the cause of an improvement or
regression is clear.

## 20. Testing strategy

A reliable RAG system needs several types of tests.

### 20.1 Unit tests

Test individual components:

-   Document parser
-   Text cleaner
-   Chunk splitter
-   Embedding wrapper
-   Metadata filter builder
-   Retriever adapter
-   Prompt builder
-   Citation formatter

### 20.2 Integration tests

Test component interactions:

-   Ingestion to vector database
-   Query to retriever
-   Retriever to reranker
-   Context to generation
-   API authentication and authorization
-   Source citation mapping

### 20.3 Offline evaluation

Run a fixed dataset against a known version of the pipeline. Use this
when changing:

-   Embedding models
-   Chunk sizes or overlap
-   Search algorithms
-   Top-K
-   Rerankers
-   Prompts
-   LLMs
-   Metadata filters

### 20.4 Regression testing

Compare a candidate version with a baseline.

Example:

  Metric               Baseline   Candidate
  ------------------ ---------- -----------
  Faithfulness             0.91        0.94
  Context recall           0.88        0.86
  Answer relevancy         0.93        0.92
  Average latency         2.1 s       2.6 s

These are example values. A higher score in one metric does not
automatically mean the candidate is better overall. Review trade-offs
and important failure cases.

### 20.5 Online evaluation

Evaluate real production interactions using:

-   User feedback
-   Sampled human review
-   Automated quality checks
-   Citation checks
-   Failure and abstention rates
-   Latency and cost monitoring

Protect user privacy. Redact sensitive data and define retention and
access policies for prompts, retrieved content, and traces.

### 20.6 CI/CD quality gates

A CI pipeline can:

1.  Run unit and integration tests.
2.  Run a fixed evaluation dataset.
3.  Compare metrics with the baseline.
4.  Check critical test cases individually.
5.  Fail or require review when regressions exceed agreed limits.

Avoid a single overall score as the only gate. A severe faithfulness
regression should not be hidden by a small improvement in answer
relevancy.

## 21. Production monitoring

Evaluation before release is not enough. Data, user behaviour, and
upstream models change.

Track:

### Quality

-   Faithfulness
-   Answer relevancy
-   Context precision and recall
-   Answer correctness on reviewed samples
-   Citation quality
-   Abstention quality
-   User feedback

### Retrieval

-   Retrieval latency
-   Number of chunks retrieved
-   Similarity and reranking score distributions
-   Empty-result rate
-   Document and index version
-   Filter usage

### Generation

-   Model latency
-   Input/output tokens
-   Refusal and abstention rate
-   Invalid structured-output rate
-   Retry rate

### Operations

-   API error rate
-   Queue depth
-   Provider failures
-   Cost per request
-   p50, p95, and p99 latency

### Feedback loop

``` text
Production requests
       |
       v
Trace and sample
       |
       v
Evaluate quality
       |
       v
Identify failure patterns
       |
       v
Update dataset / retrieval / prompts
       |
       v
Offline regression tests
       |
       v
Deploy controlled improvement
```

## 22. Interpreting scores and common mistakes

### Do not treat scores as universal truth

A score of 0.8 is not automatically good or bad. Meaning depends on:

-   Metric implementation
-   Dataset difficulty
-   Domain and risk
-   Judge model
-   Reference quality
-   Application requirements

Set thresholds using human-reviewed examples and the consequences of
errors.

### Common mistakes

1.  **Only evaluating the final answer:** this hides retrieval failures.
2.  **Using only LLM judges:** judges can be wrong or biased.
3.  **No golden dataset:** quality changes cannot be compared reliably.
4.  **Testing only easy questions:** real failures often occur on
    multi-hop, ambiguous, or unanswerable questions.
5.  **Mixing faithfulness with correctness:** they measure different
    properties.
6.  **Ignoring citations:** a fluent answer may have invalid source
    attribution.
7.  **Changing many variables at once:** makes improvements hard to
    explain.
8.  **Ignoring latency and cost:** a quality improvement may be
    operationally impractical.
9.  **No version metadata:** results become impossible to reproduce.
10. **Leaking sensitive traces:** prompts and retrieved documents may
    contain confidential data.

------------------------------------------------------------------------

# Part III --- Interview Preparation

## 23. Common RAG evolution questions

### Q1. What is Naive RAG?

Naive RAG is a basic retrieve-and-generate architecture. Documents are
split into chunks, embedded, stored in a vector database, retrieved
based on a user query, and passed to an LLM as context.

### Q2. What is the difference between Naive RAG and Advanced RAG?

Naive RAG generally uses a direct retrieval pipeline. Advanced RAG adds
techniques such as query rewriting, hybrid search, reranking, metadata
filtering, decomposition, and contextual compression to improve
retrieval and answer quality.

### Q3. What is hybrid search?

Hybrid search combines lexical search, such as BM25, with semantic
vector search. It helps retrieve both exact keyword matches and
semantically related passages.

### Q4. Why use a reranker?

The initial retriever is optimized for fast candidate selection. A
reranker scores query-document pairs more precisely and reorders
candidates so the most relevant chunks are passed to the LLM.

### Q5. What is Agentic RAG?

Agentic RAG uses an agent or controller to choose retrieval actions and
tools dynamically. It can rewrite questions, call multiple sources,
inspect evidence, and retrieve again when necessary.

### Q6. What is Graph RAG?

Graph RAG represents entities and their relationships as a graph. It is
useful when answers depend on connections among people, organizations,
products, events, or other entities.

## 24. Common RAG evaluation questions

### Q1. How do you evaluate a RAG system?

Evaluate retrieval and generation separately. For retrieval, use metrics
such as Precision@K, Recall@K, MRR, nDCG, context precision, and context
recall. For generation, use faithfulness, answer relevancy, and answer
correctness. Also evaluate citations, latency, cost, and user
experience.

### Q2. What is faithfulness?

Faithfulness measures whether the generated answer is supported by the
retrieved context. It helps identify unsupported claims and
hallucinations.

### Q3. What is context precision?

Context precision measures how relevant the retrieved chunks are, with
attention to their ranking. High context precision means useful chunks
appear prominently and irrelevant chunks are limited.

### Q4. What is context recall?

Context recall measures whether the retrieved context contains the
information needed to answer the question. It helps identify missing
evidence.

### Q5. What is the difference between faithfulness and answer correctness?

Faithfulness checks whether the answer is supported by the supplied
context. Correctness checks whether the answer matches a trusted
reference or verified facts. An answer can be faithful to incomplete
context but still be wrong or incomplete.

### Q6. What is the RAG Triad?

It examines context relevance, groundedness or faithfulness, and answer
relevance. Together, these help diagnose whether retrieval, grounding,
or response relevance is causing poor quality.

### Q7. Which tools can evaluate RAG?

RAGAS and DeepEval provide evaluation metrics and test workflows.
TruLens focuses on feedback functions and the RAG Triad. Phoenix,
LangSmith, and Langfuse provide tracing and observability alongside
evaluation capabilities. Promptfoo is useful for repeatable prompt and
model tests.

### Q8. How do you reduce hallucinations in RAG?

Improve retrieval quality, rerank evidence, provide clear grounding
instructions, require citations where appropriate, validate claims
against source passages, and allow the model to abstain when evidence is
insufficient. Measure faithfulness on a representative dataset.

### Q9. How do you test a RAG application in CI/CD?

Maintain a versioned golden dataset, run component and integration
tests, execute offline evaluations, compare results with a baseline, and
apply metric-specific quality gates. Review important regressions rather
than relying only on one aggregate score.

### Q10. How do you debug a wrong answer?

Inspect the query, rewritten query, retrieved candidates, filters,
reranking, final context, prompt, answer claims, and citations.
Determine the failing stage before changing the implementation.

## 25. How to explain an end-to-end RAG evaluation project in an interview

A clear answer can follow this structure:

1.  **Dataset:** Explain how you created representative questions,
    reference answers, and expected evidence.
2.  **Execution:** Explain how each question runs through the same RAG
    pipeline used by the application.
3.  **Capture:** Store retrieved chunks, generated answers, citations,
    prompt/model versions, latency, and token usage.
4.  **Retrieval metrics:** Measure Precision@K, Recall@K, MRR, context
    precision, and context recall where labels support them.
5.  **Generation metrics:** Measure faithfulness, answer relevancy, and
    correctness.
6.  **Tooling:** Explain the role of RAGAS or DeepEval and your tracing
    platform.
7.  **Analysis:** Categorize failures as retrieval, context, generation,
    citation, or operational issues.
8.  **Regression:** Compare candidate changes against a fixed baseline
    before deployment.
9.  **Monitoring:** Sample production traces and collect feedback to
    refresh the dataset.

Do not claim a metric or tool was used in a project unless it was
actually implemented. Explain clearly what you measured, how you
measured it, and what action you took from the result.

------------------------------------------------------------------------

# Quick Checklist

## Before building

-   [ ] Identify data sources and access-control requirements.
-   [ ] Inspect document quality and formats.
-   [ ] Define representative user questions.
-   [ ] Build a simple baseline before adding advanced components.

## During ingestion

-   [ ] Validate parsing and OCR.
-   [ ] Choose and test chunking strategy.
-   [ ] Preserve source IDs, page numbers, and metadata.
-   [ ] Version embeddings and indexes.
-   [ ] Test updates and deletions.

## During retrieval

-   [ ] Test semantic retrieval.
-   [ ] Compare lexical and hybrid search.
-   [ ] Measure Precision@K and Recall@K where labels exist.
-   [ ] Test metadata filters and permissions.
-   [ ] Evaluate reranking and Top-K.

## During generation

-   [ ] Require answers to be grounded in evidence.
-   [ ] Define what to do when evidence is missing.
-   [ ] Validate citations.
-   [ ] Test multi-part and unanswerable questions.
-   [ ] Measure faithfulness, relevance, and correctness.

## Before deployment

-   [ ] Run unit and integration tests.
-   [ ] Run offline evaluation.
-   [ ] Compare against a baseline.
-   [ ] Review critical regressions.
-   [ ] Check latency, token usage, and cost.
-   [ ] Verify logging and privacy controls.

## In production

-   [ ] Trace retrieval and generation.
-   [ ] Sample and review real interactions.
-   [ ] Monitor quality, latency, and cost.
-   [ ] Capture user feedback.
-   [ ] Add recurring failures to the evaluation dataset.
-   [ ] Re-run regression tests after changes.

------------------------------------------------------------------------

# Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  RAG                                 Retrieval-Augmented Generation

  Embedding                           Numeric representation of text or
                                      other content

  Vector database                     Database designed to store and
                                      search vector representations

  Chunk                               A segment of a source document

  Top-K                               Number of highest-ranked retrieval
                                      results selected

  BM25                                A lexical information-retrieval
                                      ranking method

  Hybrid search                       Combination of lexical and semantic
                                      retrieval

  Reranker                            Model or method that reorders
                                      retrieved candidates

  HyDE                                Hypothetical Document Embeddings

  MRR                                 Mean Reciprocal Rank

  nDCG                                Normalized Discounted Cumulative
                                      Gain

  Faithfulness                        Degree to which answer claims are
                                      supported by context

  Context precision                   Relevance and ranking quality of
                                      retrieved context

  Context recall                      Coverage of required evidence by
                                      retrieved context

  Golden dataset                      Curated evaluation questions with
                                      trusted references

  LLM-as-a-judge                      Using a language model to score
                                      another model's output

  Trace                               Recorded sequence of operations for
                                      a request

  Regression test                     Test that detects quality or
                                      behaviour deterioration after a
                                      change
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# References and Further Reading

Use the official documentation for current APIs, supported metrics, and
version-specific examples.

1.  RAGAS --- Available metrics:
    https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/
2.  DeepEval --- Faithfulness metric:
    https://deepeval.com/docs/metrics-faithfulness
3.  DeepEval --- Metrics overview:
    https://deepeval.com/docs/metrics-introduction
4.  TruLens --- RAG Triad: https://www.trulens.org/
5.  Arize Phoenix --- Documentation: https://arize.com/docs/phoenix
6.  LangSmith --- Documentation:
    https://docs.langchain.com/langsmith/home
7.  Langfuse --- Evaluation overview:
    https://langfuse.com/docs/evaluation/overview
8.  Promptfoo --- RAG evaluation guide:
    https://www.promptfoo.dev/docs/guides/evaluate-rag/

> **Final principle:** A RAG system is not production-ready just because
> it returns fluent answers. It must retrieve the right evidence,
> generate supported responses, cite sources correctly, handle missing
> information safely, and remain measurable as the system changes.
