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



















# **Deloitte Applied AI Engineer – Deep Dive: RAG Evaluation**



Interview preparation – Senior Engineer level

13 questions covered



RAG Evaluation is one of the most important subjects to master for your Deloitte interview because it tests whether you understand how to build **reliable, measurable and production-ready GenAI applications**, rather than simply integrating an LLM with a vector database.

We will approach this as an actual engineering interview.

I'll cover:

- Concept and mental model.
- Technical explanation.
- Mathematical formulas where relevant.
- Practical Python examples.
- Real-world scenarios.
- Interview questions and follow-ups.
- Common mistakes and interview traps.

Since your current stack involves Python, FastAPI, LangChain and vector databases, I'll use that architecture for the examples.

# **Part 1. First understand what we are evaluating**

Before learning RAGAS, DeepEval or LangSmith, understand the fundamental problem.

Consider this architecture:

## **RAG architecture**

**User Question**

What was the company's revenue in FY2025?

**Retriever**

Embedding → Vector Search → Metadata Filtering → Reranking

**Retrieved Context**

Relevant document chunks, tables and metadata

**LLM Generator**

System prompt + User question + Retrieved context

**Final Answer**

The company's FY2025 revenue was ₹500 crore.

### **Where evaluation happens**

**Retriever Evaluation**

Did we retrieve the correct information?

**Generator Evaluation**

Did the LLM generate a correct, grounded answer?

There are two major failure points:

**Failure 1 – Retrieval failure**

The correct document exists, but the retriever doesn't retrieve it.

**Failure 2 – Generation failure**

The correct document is retrieved, but the LLM generates an incorrect answer.

This distinction is the foundation of RAG evaluation.

# **Part 2. RAGAS – What is it?**

## **Question 36. What is RAGAS?**

### **Interview-ready definition**

RAGAS stands for Retrieval Augmented Generation Assessment.

It is an open-source evaluation framework designed to measure the quality of RAG applications through metrics that evaluate retrieval quality, answer quality and grounding.

Instead of manually checking every response, RAGAS provides automated evaluation metrics, many of which use an LLM as a judge.

Official documentation: [RAGAS – Available Metrics](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/?utm_source=chatgpt.com).

### **Why do we need RAGAS?**

Imagine you build a RAG chatbot for financial documents.

You test 100 questions and get 100 answers.

How do you know whether:

- The correct documents were retrieved?
- The answers are factually correct?
- The answers are supported by the retrieved context?
- The LLM generated irrelevant information?
- The system is improving after prompt modifications?

Manually reviewing 100 answers is possible, but reviewing 10,000 or 100,000 answers becomes expensive.

RAGAS helps automate this evaluation.

### **Important RAGAS metrics**

| Metric                                | What it evaluates                                        |
| ------------------------------------- | -------------------------------------------------------- |
| Faithfulness                          | Is the answer supported by context?                      |
| Answer Relevancy / Response Relevancy | Does the answer address the question?                    |
| Context Precision                     | Are relevant chunks ranked higher?                       |
| Context Recall                        | Does retrieved context contain the required information? |
| Context Relevance                     | Is retrieved context relevant to the question?           |
| Answer Correctness                    | Is the answer correct against a reference?               |

Note: Metric names and implementations vary across RAGAS versions. In particular, older RAGAS material commonly uses Answer Relevancy, while newer documentation uses Response Relevancy.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.ragas.io\&sz=32)

Ragas+1



### **How does RAGAS work?**

A typical evaluation dataset contains:

```
dataset = {    "question": [        "What was the revenue in FY2025?"    ],    "answer": [        "The revenue was ₹500 crore."    ],    "contexts": [        [            "The company reported revenue of ₹500 crore "            "for the financial year 2025."        ]    ],    "ground_truth": [        "The company's FY2025 revenue was ₹500 crore."    ]}
```

RAGAS evaluates the relationship between these fields.

### **Interview follow-up: Does RAGAS require ground truth?**

Not always.

Some metrics, such as Faithfulness and Response Relevancy, can be evaluated without a reference answer.

However, Context Recall and Context Precision in their traditional reference-based implementations require reference information.

**Remember:** RAGAS can perform reference-free evaluation, but reference-based evaluation is valuable for measuring correctness and retrieval completeness.

# **Part 3. Understand the five important metrics deeply**

We will use one common example for all five metrics.

### **Our example**

User asks:

"What was ABC Company's revenue and net profit in FY2025?"

Ground-truth information:

```
Revenue: ₹500 crore
Net Profit: ₹80 crore
EBITDA: ₹120 crore
```

Retrieved context:

```
Document 1:
ABC Company reported revenue of ₹500 crore
in FY2025.

Document 2:
ABC Company reported EBITDA of ₹120 crore
in FY2025.

Document 3:
ABC Company reported revenue of ₹450 crore
in FY2024.
```

Generated answer:

```
ABC Company's revenue in FY2025 was ₹500 crore
and its net profit was ₹90 crore.
```

Notice that the generated answer contains an incorrect net profit figure.

Let's evaluate it.

## **Question 37. What is Faithfulness?**

Generator evaluation

### **1. Definition**

Faithfulness measures whether the generated answer is supported by the retrieved context.

In simple terms:

**Does the LLM answer using the information provided to it, or does it invent additional facts?**

### **2. Mental model**

Suppose the retrieved context says:

```
Revenue = ₹500 crore
Net Profit = ₹80 crore
```

But the LLM answers:

```
Revenue = ₹500 crore
Net Profit = ₹90 crore
```

The revenue claim is supported.

The net profit claim is unsupported.

Therefore, the answer has a faithfulness problem.

### **3. How is Faithfulness calculated?**

The general RAGAS approach:

Step 1: Extract factual claims from the generated answer.

Step 2: Verify each claim against the retrieved context.

Step 3: Calculate the proportion of supported claims.

\\[ Faithfulness = \frac{\text{Supported Claims}} {\text{Total Claims}} \\]

For our example:

- Claim 1: Revenue = ₹500 crore → Supported.
- Claim 2: Net Profit = ₹90 crore → Not supported.

\\[ Faithfulness = \frac{1}{2}=0.5 \\]

**Faithfulness example**

Supported claims

**1 / 2**

Illustrative score: 0.50

One claim is supported by retrieved context; one is unsupported.

This is a simplified conceptual calculation. Actual RAGAS implementations can use more sophisticated claim extraction and LLM-based verification.

### **4. Python example using DeepEval**

```
from deepeval.metrics import FaithfulnessMetricfrom deepeval.test_case import LLMTestCasetest_case = LLMTestCase(    input="What was ABC Company's revenue?",    actual_output=(        "Revenue was ₹500 crore and "        "net profit was ₹90 crore."    ),    retrieval_context=[        "Revenue was ₹500 crore.",        "Net profit was ₹80 crore."    ])metric = FaithfulnessMetric(    threshold=0.8,    include_reason=True)metric.measure(test_case)print("Score:", metric.score)print("Reason:", metric.reason)
```

The evaluator checks the generated answer against the retrieved context.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://deepeval.com\&sz=32)

DeepEval - The LLM Evaluation Framework



### **5. How do you improve Faithfulness?**

- Improve prompt instructions.
- Explicitly instruct the LLM to use retrieved context.
- Tell the model to say "I don't know" when information is missing.
- Improve chunk quality.
- Remove irrelevant retrieved information.
- Add source citations.
- Use structured output and validation.

### **6. Deloitte scenario question**

**Interviewer:** Your RAG application has 95% Answer Relevancy but only 55% Faithfulness. What would you investigate?

**Strong answer:**

"I would investigate the generation pipeline first. High answer relevancy indicates that the LLM is addressing the question, but low faithfulness suggests that some claims are unsupported by the retrieved context.

I would inspect the generated claims, retrieved chunks, prompt instructions and model behaviour. I would also check whether the context contains conflicting information or whether the model is relying on its pretrained knowledge.

I would run controlled experiments with stricter grounding instructions, improved context formatting and source citations, then compare Faithfulness before and after."

## **Question 38. What is Answer Relevancy?**

Generator evaluation

### **1. Definition**

Answer Relevancy measures how relevant the generated answer is to the user's original question.

It checks whether the LLM actually answers what the user asked.

### **2. Example**

User:

"What was ABC Company's revenue in FY2025?"

Answer A:

"ABC Company's FY2025 revenue was ₹500 crore."

Answer B:

"ABC Company was established in 1995 and operates in multiple industries."

Answer A is relevant.

Answer B may be factually correct but does not answer the question.

### **3. How is it calculated?**

A common RAGAS approach uses reverse question generation.

The evaluator:

1. Takes the generated answer.
2. Generates possible questions that the answer could address.
3. Compares those generated questions with the original question.
4. Calculates semantic similarity.

Conceptually:

\\[ Answer\ Relevancy = \frac{1}{N} \sum\_{i=1}^{N} Similarity(Q,Q_i) \\]

Where:

- \\(Q\\) = Original question.
- \\(Q_i\\) = Question generated from the answer.
- \\(N\\) = Number of generated questions.

### **4. Important distinction**

An answer can be:

- Relevant but factually incorrect.
- Factually correct but irrelevant.
- Relevant and factually correct.
- Neither relevant nor correct.

Example:

Question: "What is the company's revenue?"

Answer: "The company's revenue was ₹900 crore."

If the actual revenue was ₹500 crore, the answer may still have high relevancy but low correctness and potentially low faithfulness.

**This is an important interview distinction.**

### **5. How to improve Answer Relevancy?**

- Improve system prompts.
- Remove unnecessary context.
- Improve query rewriting.
- Use question classification.
- Control response length.
- Instruct the LLM to answer only the requested question.

### **Interview follow-up**

**Can Answer Relevancy be high when Faithfulness is low?**

Yes.

Answer Relevancy measures whether the response addresses the question. Faithfulness measures whether the response is supported by retrieved context.

They measure different things.

## **Question 39. What is Context Precision?**

Retriever evaluation

### **1. Definition**

Context Precision measures whether relevant retrieved documents are ranked higher than irrelevant documents.

It evaluates the quality and ordering of retrieved information.

### **2. Example**

User asks:

"What was ABC Company's revenue in FY2025?"

Retriever returns:

| Rank | Retrieved document       | Relevant? |
| ---- | ------------------------ | --------- |
| 1    | FY2025 Revenue = ₹500 Cr | Yes       |
| 2    | FY2024 Revenue = ₹450 Cr | No        |
| 3    | FY2025 EBITDA = ₹120 Cr  | Yes       |
| 4    | Company history          | No        |

The retriever has returned some relevant information, but the ordering and noise could be improved.

### **3. Formula**

RAGAS Context Precision is based on Average Precision.

\\[ CP\@K = \frac{ \sum\_{k=1}^{K}(P\@k \times rel_k) }{ \text{Total relevant retrieved items} } \\]

Where:

- \\(P\@k\\) = Precision at position k.
- \\(rel_k\\) = 1 if the retrieved item is relevant, otherwise 0.
- K = Number of retrieved documents.

Let's calculate using the example.

| Rank | Relevant | Precision at rank |
| ---- | -------- | ----------------- |
| 1    | 1        | 1/1 = 1           |
| 2    | 0        | 1/2 = 0.5         |
| 3    | 1        | 2/3 = 0.667       |
| 4    | 0        | 2/4 = 0.5         |

\\[ CP = \frac{1 + 0.667}{2} \\]

\\[ CP \approx 0.833 \\]

Illustrative score: 0.833

### **4. Why is Context Precision important?**

Imagine the retriever returns 20 chunks.

Only 3 are relevant.

If the relevant chunks are at positions 18, 19 and 20, the LLM may not effectively use them.

Context Precision rewards placing relevant information near the top.

### **5. How to improve it?**

- Use a reranker.
- Tune Top-K.
- Improve embedding models.
- Implement hybrid search.
- Improve chunking.
- Add metadata filters.
- Remove duplicate chunks.

### **Deloitte follow-up**

**What is the difference between similarity search and reranking?**

Similarity search retrieves candidates using vector similarity.

Reranking evaluates the retrieved candidates more precisely, often using a cross-encoder or another relevance model, and reorders them.

A reranker can improve Context Precision without changing the original embedding model.

## **Question 40. What is Context Recall?**

Retriever evaluation

### **1. Definition**

Context Recall measures whether the retrieved context contains the information necessary to answer the question.

It focuses on completeness rather than ordering.

### **2. Example**

Question:

"What were ABC Company's revenue and net profit in FY2025?"

Ground truth:

```
Revenue: ₹500 crore
Net Profit: ₹80 crore
```

Retrieved context:

```
Revenue: ₹500 crore
```

The retriever found the revenue but missed net profit.

Therefore, retrieval is incomplete.

### **3. Formula**

A conceptual formulation is:

\\[ Context\ Recall = \frac{\text{Relevant ground-truth claims retrieved}} {\text{Total ground-truth claims}} \\]

For our example:

- Revenue retrieved.
- Net Profit missing.

\\[ Context\ Recall = \frac{1}{2}=0.5 \\]

### **4. Why is Context Recall important?**

Imagine you are building a financial-document chatbot.

A user asks:

"Compare FY2024 and FY2025 revenue."

If the retriever only finds FY2025 information, the generated answer cannot make a reliable comparison.

The problem is not necessarily the LLM. The retrieval system failed to retrieve complete information.

### **5. How to improve Context Recall?**

- Increase Top-K carefully.
- Improve chunk size and overlap.
- Use query expansion.
- Implement multi-query retrieval.
- Improve embedding models.
- Use hybrid retrieval.
- Implement parent-child retrieval.
- Improve document extraction.

### **Interview follow-up**

**Can Context Recall be high while Context Precision is low?**

Absolutely.

Suppose you retrieve 20 chunks and all required information is present, but 15 chunks are irrelevant.

You may have high Context Recall but low Context Precision.

This means you found the required information, but retrieved too much noise.

## **Question 41. What is Context Relevance?**

Retriever evaluation

### **1. Definition**

Context Relevance measures how relevant the retrieved context is to the original user question.

It checks whether the retriever is returning useful information rather than unrelated content.

### **2. Example**

Question:

"What was ABC Company's FY2025 revenue?"

Retrieved documents:

```
Document 1:
FY2025 revenue was ₹500 crore.

Document 2:
ABC Company was incorporated in 1995.

Document 3:
ABC Company's employee count is 10,000.
```

Only Document 1 is directly relevant.

Documents 2 and 3 add unnecessary context.

### **3. How is it measured?**

Typically, an LLM evaluator examines the question and retrieved chunks and estimates how much of the retrieved context is relevant.

A simplified conceptual measure:

\\[ Context\ Relevance = \frac{\text{Relevant retrieved information}} {\text{Total retrieved information}} \\]

This is illustrative, not the exact RAGAS formula.

### **4. Context Relevance vs Context Precision**

This is a common interview question.

| Context Relevance                                     | Context Precision                               |
| ----------------------------------------------------- | ----------------------------------------------- |
| Checks relevance of retrieved context to the question | Checks relevance and ranking of retrieved items |
| Often referenceless                                   | Traditionally reference-based                   |
| Focuses on retrieval noise                            | Focuses on useful items appearing higher        |
| Helps tune chunking and Top-K                         | Helps tune ranking and reranking                |

The distinction is important because different RAGAS versions and other frameworks use slightly different metric names.

For example, DeepEval calls its referenceless metric `ContextualRelevancyMetric`, while RAGAS documentation includes Context Relevance in some metric families.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://deepeval.com\&sz=32)

DeepEval - The LLM Evaluation Framework+2



# **Part 4. Retrieval Evaluation vs Generation Evaluation**

## **Question 42. What is the difference?**

This is one of the most important conceptual questions.

### **Retrieval evaluation**

It measures the performance of the retriever.

The main question:

"Did we find the right information?"

Important metrics:

- Context Precision.
- Context Recall.
- Context Relevance.
- Recall\@K.
- MRR.
- nDCG\@K.

### **Generation evaluation**

It measures the performance of the LLM generator.

The main question:

"Did we generate a good answer using the retrieved information?"

Important metrics:

- Faithfulness.
- Answer Relevancy.
- Answer Correctness.
- Hallucination.
- Response quality.

### **Comparison table**

| Parameter      | Retrieval                       | Generation                        |
| -------------- | ------------------------------- | --------------------------------- |
| Main component | Retriever                       | LLM                               |
| Input          | User query and corpus           | Query and retrieved context       |
| Output         | Retrieved documents             | Generated answer                  |
| Main concern   | Finding relevant information    | Producing grounded answers        |
| Metrics        | Precision, Recall, MRR          | Faithfulness, Relevancy           |
| Common failure | Missing relevant documents      | Unsupported statements            |
| Improvement    | Chunking, embeddings, reranking | Prompt, model, context formatting |

### **Real-world debugging scenario**

Suppose your chatbot generates incorrect answers.

How would you identify the problem?

I would follow this process:

**Debugging RAG evaluation**

**Incorrect answer detected**

**Inspect retrieved context**

**Wrong context**

Retrieval failure

Check embeddings, chunking, filters, Top-K and reranking.

**Correct context**

Generation failure

Check prompt, model, grounding and output validation.

**Apply fix and rerun evaluation**

### **Interview-ready answer**

"I prefer evaluating retrieval and generation independently before evaluating the entire RAG pipeline.

For retrieval, I measure Context Precision, Context Recall and Context Relevance. For generation, I measure Faithfulness, Answer Relevancy and Answer Correctness.

This separation helps identify whether a failure comes from retrieving incorrect information or generating an incorrect response. It also allows us to optimize the individual components independently."

# **Part 5. How do you measure hallucinations?**

## **Question 43. How do you measure hallucinations?**

### **1. Definition**

Hallucination occurs when an LLM generates information that is unsupported by available evidence or factually incorrect.

Example:

Retrieved context:

```
Company revenue: ₹500 crore.
```

Generated answer:

```
Company revenue: ₹500 crore.
Company net profit: ₹120 crore.
Company growth: 35%.
```

The net profit and growth figures are unsupported.

### **2. Methods to measure hallucinations**

**Method 1: Faithfulness evaluation**

Check whether individual answer claims are supported by retrieved context.

**Method 2: LLM-as-a-judge**

Use another LLM to evaluate whether the generated statements contradict or exceed the available evidence.

**Method 3: Ground-truth comparison**

Compare the answer against verified reference information.

**Method 4: Citation verification**

Check whether cited documents actually support the associated claims.

**Method 5: Human evaluation**

Domain experts manually review a sample of responses.

### **3. Hallucination vs Faithfulness**

These concepts overlap but are not identical in every evaluation setup.

- Faithfulness checks consistency with the retrieved context.
- Hallucination evaluation checks whether the answer conflicts with a trusted source of truth.

An answer can be faithful to an incorrect retrieved document but still be factually wrong in the real world.

For example:

The retrieved document incorrectly says revenue is ₹600 crore, and the LLM repeats ₹600 crore.

The answer may be faithful to the context, but it is factually incorrect.

This is why retrieval, generation and source-data quality must be evaluated separately.

DeepEval explicitly distinguishes its Faithfulness and Hallucination metrics by the evidence supplied to each evaluator.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://deepeval.com\&sz=32)

DeepEval - The LLM Evaluation Framework+1



### **4. How would you reduce hallucinations in production?**

My approach:

1. Improve document extraction quality.
2. Improve retrieval precision and recall.
3. Use strict grounding prompts.
4. Ask the model to abstain when context is insufficient.
5. Add citation verification.
6. Introduce confidence thresholds.
7. Evaluate high-risk answers with human review.
8. Monitor hallucination rates continuously.

### **Interview follow-up**

**Can we eliminate hallucinations completely?**

No. We can reduce and monitor hallucinations, but cannot guarantee their complete elimination.

I would use evidence-based generation, evaluation, abstention and human review for high-impact decisions.

# **Part 6. DeepEval**

## **Question 44. What is DeepEval?**

### **Interview-ready definition**

DeepEval is an open-source LLM evaluation framework that provides testing capabilities for LLM applications, RAG pipelines and AI agents.

It allows developers to write evaluation tests similar to unit tests using Python and integrate them into CI/CD pipelines.

Official documentation: [DeepEval metrics](https://deepeval.com/docs/metrics-introduction?utm_source=chatgpt.com).

### **Why do we need DeepEval?**

Imagine you change a prompt in your FastAPI RAG application.

You want to verify:

- Faithfulness hasn't decreased.
- Answer Relevancy hasn't decreased.
- Hallucinations haven't increased.
- Retrieval quality hasn't changed.
- Existing use cases still work.

DeepEval lets you create automated tests for these behaviours.

### **Important concepts**

| Concept       | Meaning                                                     |
| ------------- | ----------------------------------------------------------- |
| LLMTestCase   | Represents an individual test                               |
| Golden        | Represents an expected test input and reference information |
| Metric        | Defines what you want to evaluate                           |
| Threshold     | Minimum acceptable score                                    |
| evaluate()    | Executes evaluation across test cases                       |
| assert_test() | Checks whether an evaluation passes                         |

### **Practical example**

Install:

```
pip install -U deepeval
```

Create an evaluation test:

```
from deepeval import assert_testfrom deepeval.test_case import LLMTestCasefrom deepeval.metrics import (    FaithfulnessMetric,    AnswerRelevancyMetric,    ContextualRelevancyMetric)def test_rag_response():    test_case = LLMTestCase(        input="What was the company's revenue?",        actual_output=(            "The company's revenue was ₹500 crore."        ),        retrieval_context=[            "The company reported revenue "            "of ₹500 crore in FY2025."        ]    )    metrics = [        FaithfulnessMetric(threshold=0.8),        AnswerRelevancyMetric(threshold=0.8),        ContextualRelevancyMetric(threshold=0.7)    ]    assert_test(test_case, metrics)
```

This is a simplified single-case test. You would normally add fixtures to invoke your actual RAG application and pass its real retrieved context and generated answer.

### **DeepEval vs RAGAS**

| Feature                  | RAGAS                             | DeepEval                        |
| ------------------------ | --------------------------------- | ------------------------------- |
| Primary focus            | RAG evaluation                    | General LLM testing             |
| Faithfulness             | Yes                               | Yes                             |
| Answer relevancy         | Yes                               | Yes                             |
| Context precision        | Yes                               | Yes                             |
| Context recall           | Yes                               | Yes                             |
| Hallucination evaluation | Through grounding-related metrics | Dedicated metric                |
| Unit testing style       | Evaluation workflows              | Pytest-style testing            |
| CI/CD                    | Can be integrated                 | Strong testing workflow         |
| Agent evaluation         | Available metric support          | Agent and trajectory evaluation |

**My practical approach:** Use RAGAS for RAG-specific metric analysis and DeepEval for automated tests and CI/CD regression checks. They can complement each other.

Note that DeepEval also provides RAGAS-style metrics, so you don't necessarily need both libraries.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://deepeval.com\&sz=32)

DeepEval - The LLM Evaluation Framework+1



# **Part 7. LangSmith**

## **Question 45. What is LangSmith?**

### **Interview-ready definition**

LangSmith is an observability, tracing and evaluation platform for LLM applications developed by LangChain.

It helps developers trace execution, inspect prompts and model outputs, create evaluation datasets, compare experiments and monitor application behaviour.

Official documentation: [LangSmith Evaluation](https://www.langchain.com/langsmith/evaluation?utm_source=chatgpt.com).

### **Why do we need LangSmith?**

Imagine a user asks a question and gets an incorrect answer.

Your RAG architecture contains:

```
User Query
    ↓
Query Rewriting
    ↓
Embedding
    ↓
Vector Retrieval
    ↓
Reranking
    ↓
Prompt Construction
    ↓
LLM
    ↓
Final Response
```

Without tracing, it may be difficult to identify exactly where the failure happened.

LangSmith lets you inspect each step.

### **Important features**

**1. Tracing**

Track:

- LLM calls.
- Prompts.
- Model responses.
- Token usage.
- Latency.
- Retriever outputs.
- Tool execution.

**2. Datasets**

Maintain a collection of test inputs and expected outputs.

**3. Evaluators**

Run automated evaluations against generated responses.

**4. Experiments**

Compare:

- Prompt version A vs B.
- GPT vs Claude.
- Different embedding models.
- Different Top-K values.
- Different RAG architectures.

**5. Production monitoring**

Observe actual user interactions and identify recurring failures.

### **Example**

Suppose you have two prompts.

```
Prompt A: Original system prompt

Prompt B: Improved grounding instructions
```

You execute both against the same 100-question dataset.

| Metric           | Prompt A | Prompt B |
| ---------------- | -------- | -------- |
| Faithfulness     | 0.72     | 0.91     |
| Answer Relevancy | 0.90     | 0.92     |
| Context Recall   | 0.89     | 0.89     |
| Average latency  | 2.1 sec  | 2.3 sec  |

Prompt B improves faithfulness while preserving retrieval quality.

This is the kind of experiment LangSmith helps organize and compare.

### **DeepEval vs LangSmith vs RAGAS**

| Feature             | RAGAS              | DeepEval                  | LangSmith      |
| ------------------- | ------------------ | ------------------------- | -------------- |
| RAG metrics         | Excellent          | Excellent                 | Via evaluators |
| Automated testing   | Supported          | Excellent                 | Supported      |
| Observability       | Not primary focus  | Some tracing capabilities | Excellent      |
| Prompt comparison   | Through evaluation | Through evaluation        | Excellent      |
| CI/CD               | Supported          | Excellent                 | Supported      |
| Execution tracing   | Not primary focus  | Supported integrations    | Excellent      |
| Experiment tracking | Evaluation results | Evaluation results        | Excellent      |

### **Deloitte follow-up**

**Can LangSmith work without LangChain?**

Yes. LangSmith is framework-agnostic and can instrument custom Python applications through its SDK and APIs.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.langchain.com\&sz=32)

LangChain+1



# **Part 8. Automated RAG Evaluation Pipeline**

## **Question 46. How would you create an automated RAG evaluation pipeline?**

Very important system design question

This is where you should demonstrate your engineering experience.

### **1. Requirements**

Imagine Deloitte asks you to build an automated evaluation framework for an enterprise RAG platform.

Requirements:

- Evaluate thousands of questions.
- Measure retrieval and generation independently.
- Compare prompt versions.
- Detect regressions.
- Generate evaluation reports.
- Integrate with CI/CD.
- Control evaluation cost.

### **2. Proposed architecture**

## **Automated RAG evaluation architecture**

**Golden Evaluation Dataset**

Questions, ground truth, expected context and metadata

**Evaluation Runner**

Loads test cases and runs the RAG application

**Retriever**

Top-K chunks and ranking

**Generator**

Final answer and citations

**Evaluation Engine**

RAGAS + DeepEval + custom evaluators

**Results and Regression Analysis**

Scores, failures, thresholds, latency and cost

**CI/CD Pipeline**

Pass → Deploy | Fail → Investigate

### **3. Dataset design**

I would create a golden dataset.

Example:

```
{
  "id": "test_001",
  "question": "What was the revenue in FY2025?",
  "expected_answer": "₹500 crore",
  "expected_context": [
    "The company reported revenue of ₹500 crore."
  ],
  "metadata": {
    "company_id": "company_001",
    "document_type": "annual_report",
    "financial_year": "FY2025"
  }
}
```

I would include different categories:

- Simple factual questions.
- Multi-document questions.
- Comparative questions.
- Questions requiring numerical calculations.
- Ambiguous questions.
- Unanswerable questions.
- Questions involving tables.
- Questions requiring historical information.

### **4. Execute the RAG pipeline**

For each question:

```
def evaluate_rag_question(question):    contexts = retriever.search(question)    answer = generator.generate(        question=question,        contexts=contexts    )    return {        "question": question,        "contexts": contexts,        "answer": answer    }
```

### **5. Calculate evaluation metrics**

| Component   | Metrics                                       |
| ----------- | --------------------------------------------- |
| Retrieval   | Context Precision, Context Recall             |
| Generation  | Faithfulness, Answer Relevancy                |
| End-to-end  | Answer Correctness                            |
| Performance | Latency, throughput                           |
| Cost        | Input tokens, output tokens, cost per query   |
| Safety      | PII leakage, prompt injection, access control |

### **6. Generate reports**

Store:

```
evaluation_results/
    run_001.json
    run_001.csv
    run_001_summary.json
```

Example summary:

```
{
  "total_questions": 1000,
  "faithfulness": 0.91,
  "answer_relevancy": 0.94,
  "context_precision": 0.87,
  "context_recall": 0.90,
  "average_latency": 2.4,
  "passed": true
}
```

### **7. CI/CD integration**

Run the evaluation pipeline when:

- Prompt changes.
- Embedding model changes.
- Chunking strategy changes.
- Retrieval parameters change.
- LLM model changes.
- Application code changes.

### **Interview-ready answer**

"I would create a separate evaluation service instead of coupling evaluation logic with the production RAG API.

I would maintain a versioned golden dataset and execute the actual retriever and generator against it. Then I would calculate retrieval metrics separately from generation metrics using RAGAS or DeepEval.

I would store evaluation results with the corresponding prompt version, model version, embedding version and retrieval configuration.

Finally, I would integrate the evaluation runner into CI/CD with configurable thresholds, so changes that introduce significant quality regressions are identified before deployment.

I would also track token consumption, latency and evaluator costs because a system that is accurate but prohibitively expensive is not production-ready."

# **Part 9. Regression Testing after Prompt Changes**

## **Question 47. How would you perform regression testing after changing the prompt?**

This is a very practical question.

### **1. Understand the problem**

Suppose your existing production prompt is:

**Prompt V1**

```
Answer the user's question using the context.
```

You improve it:

**Prompt V2**

```
Answer only using the provided context.
If the answer is unavailable, say you do not have
sufficient information.

Never invent numerical values.
```

The new prompt might improve grounding but accidentally make responses incomplete or overly restrictive.

How do you verify that V2 is better?

### **2. My approach**

**Step 1 – Maintain a fixed evaluation dataset**

For example, 500 questions.

**Step 2 – Run the existing prompt**

Save:

- Generated answers.
- Retrieved contexts.
- Faithfulness.
- Answer Relevancy.
- Latency.
- Token usage.

**Step 3 – Run the new prompt**

Use the exact same dataset and conditions.

**Step 4 – Compare results**

| Metric             | V1   | V2   | Change |
| ------------------ | ---- | ---- | ------ |
| Faithfulness       | 0.78 | 0.92 | +0.14  |
| Answer Relevancy   | 0.91 | 0.89 | -0.02  |
| Context Recall     | 0.88 | 0.88 | 0      |
| Hallucination rate | 0.18 | 0.07 | -0.11  |
| Latency            | 2.0s | 2.2s | +0.2s  |

**Step 5 – Define acceptance criteria**

For example:

```
assert new_faithfulness >= 0.85assert (    new_answer_relevancy    >= old_answer_relevancy - 0.03)assert new_hallucination_rate <= 0.10
```

These are illustrative thresholds, not universal industry standards.

**Step 6 – Investigate failures**

If 20 questions fail, inspect individual examples.

Do not only compare aggregate averages.

### **3. Important engineering considerations**

Keep these fixed during a controlled prompt experiment:

- Evaluation dataset.
- Retrieved contexts.
- LLM model.
- Temperature.
- Retrieval configuration.
- Evaluation model.
- Metric configuration.

For prompt-only testing, freeze retrieval contexts. Otherwise, retrieval changes can contaminate the comparison.

Then perform a separate end-to-end test to validate the complete application.

Also, use repeated runs or statistical comparisons where model nondeterminism is significant.

### **Interview-ready answer**

"I would use a fixed golden dataset and compare the baseline prompt with the modified prompt under identical conditions.

I would measure Faithfulness, Answer Relevancy, Answer Correctness and hallucination rate. I would also track latency and token cost.

I would define quality thresholds and investigate individual failed cases rather than relying only on average scores.

If the new prompt improves grounding but decreases answer relevancy, I would examine whether the instructions are too restrictive and refine them.

I would deploy the new version only after it passes regression and integration testing."

# **Part 10. Evaluating RAG without Ground Truth**

## **Question 48. How would you evaluate RAG without ground-truth answers?**

Very important conceptual question

This question tests whether you understand the limitations of automated evaluation.

### **1. The problem**

Suppose your production chatbot receives 10,000 questions every day.

You don't have manually verified answers for all 10,000 questions.

How do you evaluate quality?

You cannot rely entirely on Answer Correctness because it requires a reference answer.

But you can still evaluate several aspects.

### **2. Use reference-free metrics**

The most useful approach is the RAG Triad.

## **RAG Triad**

**1. Contextual Relevancy**

Are the retrieved documents relevant to the user's question?

Retriever quality

**2. Faithfulness**

Is the generated answer supported by retrieved context?

Grounding quality

**3. Answer Relevancy**

Does the generated answer address the user's question?

Response quality

The RAG Triad is useful because these metrics can be evaluated without a manually supplied expected answer.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://deepeval.com\&sz=32)

DeepEval - The LLM Evaluation Framework



### **3. Other techniques**

**A. LLM-as-a-judge**

Use a separate evaluator model to assess:

- Whether the answer is supported.
- Whether it addresses the question.
- Whether retrieved context is relevant.

**B. Synthetic test dataset**

Generate questions from your existing documents.

For example:

1. Extract a document chunk.
2. Generate questions from that chunk.
3. Generate reference answers.
4. Run your RAG application.
5. Evaluate its responses.

RAGAS and DeepEval support synthetic evaluation workflows.

**C. Human evaluation**

Select a random sample of production responses and ask domain experts to assess correctness.

**D. User feedback**

Track:

- Thumbs up/down.
- Repeated questions.
- User corrections.
- Escalations.
- Unanswered questions.

**E. Retrieval-based metrics**

You can measure retrieval quality against a curated corpus or annotated relevant documents even if you don't have final answer references.

### **4. Important limitation**

Reference-free evaluation does not guarantee factual correctness.

Suppose:

Retrieved context:

```
Revenue: ₹500 crore.
```

Generated answer:

```
Revenue: ₹500 crore.
```

The answer is relevant and faithful.

But what if the original financial report itself contains an incorrect figure?

The evaluator may still give a high score.

Therefore, I would combine:

- Reference-free metrics.
- Synthetic datasets.
- Human evaluation.
- Periodic ground-truth validation.
- Source-document verification.

### **Interview-ready answer**

"In production, it is not practical to have manually verified ground truth for every user query.

I would use reference-free metrics such as Faithfulness, Answer Relevancy and Contextual Relevancy to evaluate the RAG Triad.

I would also generate synthetic test cases from the knowledge base, sample real production interactions for human review and periodically maintain a smaller, high-quality golden dataset.

However, I would not treat reference-free metrics as proof of factual correctness. They help measure grounding and relevance, while ground-truth evaluation and domain validation are still necessary for measuring actual correctness."

# **Part 11. One practical project to master all these concepts**

I recommend implementing a separate evaluation module for your existing Python/FastAPI RAG application.

You don't need to rewrite your production RAG pipeline.

Suggested structure:

```
rag_project/
│
├── app/
│   ├── api/
│   ├── services/
│   │   ├── retrieval_service.py
│   │   └── generation_service.py
│   └── main.py
│
├── evaluation/
│   ├── datasets/
│   │   └── golden_dataset.json
│   │
│   ├── metrics/
│   │   ├── retrieval_metrics.py
│   │   ├── generation_metrics.py
│   │   └── hallucination_metrics.py
│   │
│   ├── runners/
│   │   ├── ragas_runner.py
│   │   └── deepeval_runner.py
│   │
│   ├── reports/
│   │
│   ├── test_rag.py
│   └── evaluate.py
│
└── requirements.txt
```

### **Suggested evaluation flow**

**Evaluation lifecycle**

1. **Dataset creation**

   Create 100–500 representative test questions.
2. **Execute existing RAG**

   Capture retrieved chunks and generated answers.
3. **Run RAGAS**

   Calculate Faithfulness, Answer Relevancy, Context Precision and Context Recall.
4. **Run DeepEval**

   Execute automated tests and hallucination checks.
5. **Store traces in LangSmith**

   Inspect individual failures, prompts and execution steps.
6. **Generate reports**

   Compare baseline and new versions.
7. **Regression checks**

   Fail CI when critical quality thresholds are breached.

# **Part 12. Important formulas – Interview cheat sheet**

| Metric             | What to remember                                                                               |
| ------------------ | ---------------------------------------------------------------------------------------------- |
| Faithfulness       | Supported claims / Total claims                                                                |
| Answer Relevancy   | Semantic relevance of answer to question                                                       |
| Context Precision  | Average Precision of relevant retrieved items                                                  |
| Context Recall     | Relevant ground-truth information retrieved / Total relevant information                       |
| Context Relevancy  | Relevance of retrieved context to the question                                                 |
| Recall\@K          | Relevant documents retrieved in Top-K / Total relevant documents                               |
| Precision\@K       | Relevant documents in Top-K / K                                                                |
| MRR                | Reciprocal rank of first relevant result                                                       |
| Hallucination rate | Unsupported or incorrect claims / Total evaluated claims (one possible operational definition) |

Remember that some of these are conceptual simplifications. Actual RAGAS and DeepEval implementations use evaluator-specific scoring procedures.

# **Part 13. Deloitte interview practice – Test your understanding**

Let's test whether you can explain these concepts at a senior engineer level.

**Senior Engineer mini-assessment**

6 questions

Select one answer for each question. Submit to see your score and explanations.

**1. Your RAG application has high Context Recall but low Context Precision. What does this indicate?**

The retriever is missing most relevant documents.

The retriever finds the required information but also retrieves too much irrelevant information.

The LLM is generating hallucinations.

The embedding model is unavailable.

**2. Your answer has high Answer Relevancy but low Faithfulness. What is happening?**

The answer is irrelevant and unsupported.

The answer addresses the question but contains unsupported claims.

The retriever has perfect precision.

The ground truth is missing.

**3. Which metrics can be used without expected_output in the DeepEval RAG Triad?**

Contextual Precision, Contextual Recall and Answer Correctness.

Answer Relevancy, Faithfulness and Contextual Relevancy.

Contextual Recall and Answer Correctness only.

All metrics require ground truth.

**4. You change only the system prompt. What is the best way to compare versions?**

Use different datasets for each prompt.

Change the prompt, model and retriever simultaneously.

Use the same dataset and fixed retrieval contexts, then compare metrics.

Compare only the longest answer.

**5. The retrieved document itself contains incorrect financial data. The answer faithfully repeats it. What is the problem?**

Faithfulness proves the answer is factually correct.

The answer can be faithful to context but factually incorrect.

Context Recall automatically detects the error.

Answer Relevancy must be zero.

**6. What should you investigate first when Context Recall is low?**

Only the final response prompt.

Only the temperature.

Retrieval coverage, query rewriting, chunking, embeddings and filters.

Frontend rendering.

Submit answers

# **Part 14. Your final revision checklist**

Before the Deloitte interview, make sure you can explain these without looking at notes.

**Preparation progress**

# **0%**

0 of 14 topics completed

Explain RAGAS architecture and why it is needed.

Explain Faithfulness with a numerical example.

Explain Answer Relevancy and reverse question generation.

Calculate Context Precision using retrieved chunks.

Explain Context Recall using ground-truth claims.

Differentiate Context Relevance and Context Precision.

Explain retrieval evaluation vs generation evaluation.

Explain hallucination measurement and limitations.

Write a working DeepEval test.

Explain LangSmith tracing and experiment comparison.

Design an automated RAG evaluation pipeline.

Explain prompt regression testing.

Explain reference-free RAG evaluation and its limitations.

Explain cost, latency and evaluator reliability.

## **Official documentation to bookmark**

1. [RAGAS – Available metrics](https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/?utm_source=chatgpt.com)
2. [DeepEval – Faithfulness](https://deepeval.com/docs/metrics-faithfulness?utm_source=chatgpt.com)
3. [DeepEval – RAG evaluation](https://deepeval.com/guides/guides-rag-evaluation?utm_source=chatgpt.com)
4. [DeepEval – RAG Triad](https://deepeval.com/guides/guides-rag-triad?utm_source=chatgpt.com)
5. [LangSmith – Evaluation](https://www.langchain.com/langsmith/evaluation?utm_source=chatgpt.com)

## **My recommendation for your Deloitte preparation**

Don't stop at understanding definitions. The interviewer may ask you to open a Python editor and implement a working evaluation pipeline.

I would make your next practical exercise:

**Build a RAG Evaluation Framework using your existing FastAPI + LangChain project.**

The objective should be to demonstrate:

- Run your existing RAG pipeline without changing production logic.
- Capture retrieved chunks and generated responses.
- Evaluate with RAGAS.
- Write automated tests with DeepEval.
- Trace individual failures with LangSmith.
- Compare two prompt versions.
- Generate a CSV evaluation report.
- Integrate quality checks into CI/CD.

That one project will give you concrete answers to almost all 13 interview questions.

One important distinction to remember: RAGAS and DeepEval evaluate quality; LangSmith helps you trace, inspect and compare the system. They are complementary tools, not interchangeable names for the same thing.