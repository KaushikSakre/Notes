# 🏗️ Runnables in LangChain - Detailed Summary


---

## 📌 What is a Runnable in LangChain?

**Runnables** are the **core building blocks of LangChain Expression Language (LCEL)**. They allow you to **compose and link together chains, prompts, LLMs, tools, retrievers, and memory** into a modular pipeline.

> Think of a `Runnable` as a function-like component: you give it input, and it gives you output.

Everything in LangChain — a chain, a model, a prompt — can be treated as a Runnable.

---

## 🔧 Why Use Runnables?

| Benefit | Description |
|--------|-------------|
| Reusability | Wrap logic into modular, pluggable units |
| Composability | Chain together prompts, models, retrievers easily |
| Debuggability | Each step is testable and traceable |
| Flexibility | Mix and match models, retrievers, memory, tools |

---

## 🧱 Runnable Basics

Any component in LangChain that implements `.invoke()` is a Runnable.

### Example:

```python
from langchain.llms import OpenAI

llm = OpenAI()
output = llm.invoke("What is LangChain?")
```

You can wrap prompts, chains, retrievers, etc. — and use `.invoke()`, `.batch()`, or `.stream()` on them.

---

## ⚙️ RunnableLambda

A special type of Runnable that allows **custom logic** via Python functions.

```python
from langchain_core.runnables import RunnableLambda

def double(x):
    return x * 2

double_runnable = RunnableLambda(double)
print(double_runnable.invoke(4))  # Output: 8
```

Useful for adding logic, control, or transformation steps in your chain.

---

## 🔗 RunnableSequence

Combines multiple Runnables using piping (`|` operator).

```python
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

prompt = PromptTemplate.from_template("Tell me a joke about {topic}.")
chain = prompt | OpenAI()

result = chain.invoke({"topic": "programmers"})
print(result)
```

This allows you to create **clean, readable pipelines**.

---

## 🧪 Streaming and Batching

All Runnables support:

- `.invoke(input)` → for single input
- `.batch([input1, input2])` → for parallel batch processing
- `.stream(input)` → for token-wise streaming

Useful for real-time apps and performance optimization.

---

## 🧩 Composing Complex Workflows

You can create branches, conditionals, and dynamic workflows:

```python
from langchain_core.runnables import RunnableBranch

branch = RunnableBranch(
    (lambda x: "age" in x, age_chain),
    (lambda x: "name" in x, name_chain),
    default_chain
)
```

Here, based on input keys, the correct chain is selected.

---

## 🧠 When to Use Runnables

| Scenario | Use Runnable? |
|----------|----------------|
| Modular AI pipelines | ✅ Yes |
| Custom logic in chains | ✅ Yes |
| Real-time streaming | ✅ Yes |
| One-off static prompt | ❌ Not needed |
| Experimental notebook code | ❌ May not be required |

---

## ✅ Final Thoughts

- `Runnable` is **LangChain’s core abstraction** for creating robust AI workflows.
- You can wrap, compose, and execute every component predictably.
- Perfect for building scalable apps with clear data flow.

---

