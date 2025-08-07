# 🔗 LangChain Chains - Detailed Summary

---

## 📌 What are Chains in LangChain?

**Chains** in LangChain are sequences of modular steps that allow you to go from a prompt to a structured output.

Instead of manually calling an LLM, processing its output, and routing it to the next tool or component, **Chains automate that workflow**.

Think of them as pipelines: each step feeds into the next.

---

## 🔁 Why Use Chains?

- Most LLM-based applications require **multiple steps** (e.g., fetch data → generate prompt → call LLM → extract result).
- Chains reduce boilerplate code and make your app **modular**, **scalable**, and **maintainable**.
- They allow you to **reuse** and **combine** components like memory, tools, prompts, retrievers, etc.

---

## 🧱 Core Chain Types in LangChain

| Chain Type | Description |
|------------|-------------|
| `LLMChain` | Basic single-step: prompt → LLM → output |
| `SequentialChain` | Output of one chain is passed as input to the next |
| `SimpleSequentialChain` | A simplified version of sequential chain |
| `RetrievalQA` | Retrieves documents before answering |
| `ConversationalChain` | Maintains context using memory |

---

## ⚙️ `LLMChain` - The Simplest Chain

```python
from langchain.prompts import PromptTemplate
from langchain.llms import ChatOpenAI
from langchain.chains import LLMChain

prompt = PromptTemplate.from_template("What is the capital of {country}?")
llm = ChatOpenAI()
chain = LLMChain(prompt=prompt, llm=llm)

response = chain.run("India")
print(response)  # Output: New Delhi
```

✅ Ideal for simple Q&A, rewriting, summarizing, classification.

---

## 🔁 `SequentialChain`

Used when multiple chains are executed **in order**, and each step depends on the previous output.

```python
from langchain.chains import SequentialChain

chain = SequentialChain(
    chains=[chain1, chain2, chain3],
    input_variables=["input"],
    output_variables=["final_result"]
)
```

- More flexible than SimpleSequentialChain
- Handles complex dependencies

---

## ⚡ `SimpleSequentialChain`

```python
from langchain.chains import SimpleSequentialChain

chain = SimpleSequentialChain(chains=[chain1, chain2])
```

- Passes output of one chain as input to the next
- No intermediate state handling

---

## 📚 `RetrievalQA` Chain

```python
from langchain.chains import RetrievalQA

retrieval_qa = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=my_vectorstore.as_retriever()
)
```

- Supports **RAG** (Retrieval-Augmented Generation)
- Combines document search + question answering

---

## 💬 `ConversationalChain`

```python
from langchain.chains import ConversationChain
from langchain.memory import ConversationBufferMemory

conversation = ConversationChain(
    llm=llm,
    memory=ConversationBufferMemory()
)
```

- Adds **chat memory** to the chain
- Useful for building bots with follow-up question support

---

## 🧠 Why Chains are Powerful

- You can build **reusable, testable components**
- Chains can be extended to **Agents** and **Tools**
- They support **logging**, **streaming**, and **callbacks**
- Great for multi-step workflows

---

## 🛠️ Best Practices

| Tip | Description |
|-----|-------------|
| Start with `LLMChain` | For simple prompt-based tasks |
| Use `SimpleSequentialChain` | When chaining fixed steps |
| Switch to `SequentialChain` | When variable inputs/outputs are involved |
| Use memory with chat chains | For multi-turn conversations |
| Debug with `.verbose=True` | Shows intermediate steps and errors |

---

## ✅ Final Thoughts

- Chains are the **building blocks** of LangChain-powered apps.
- Mastering Chains allows you to build complex, flexible, and robust LLM workflows.
- They can be combined with prompts, memory, retrievers, agents, and tools for advanced AI systems.

---

