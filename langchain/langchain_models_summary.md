# 📘 LangChain Models (LLMs) - Video Summary

---

## 🤖 What are LLMs in LangChain?

LLMs (Large Language Models) are the **brains** behind any LangChain application. They process input prompts and generate intelligent, natural-language responses.

LangChain integrates with both:
- **Cloud-based models** (OpenAI, Claude, Cohere)
- **Local open-source models** (Mistral, LLaMA, Ollama, HuggingFace)

---

## 🌐 Supported Models

| Model       | Description |
|-------------|-------------|
| **OpenAI**  | GPT-3.5, GPT-4 via API |
| **Mistral** | Lightweight open-source model |
| **Claude**  | By Anthropic – conversational, safe |
| **Cohere**  | LLMs and embeddings via Cohere API |
| **Ollama**  | Run open-source models locally |
| **HuggingFace** | Host or run community models |

---

## 🧩 Model Structure in LangChain

LangChain provides wrappers for each model provider so they can be used interchangeably.

```python
from langchain.llms import OpenAI, HuggingFaceHub

llm = OpenAI()  # or
llm = HuggingFaceHub(repo_id="gpt2")
```

You can switch models without changing the chain logic.

---

## 🔄 Why Use LangChain for Models?

- **Unified API** for different providers
- Easy switching between cloud vs local models
- Integrates seamlessly with Chains, Agents, Memory, etc.
- Control over parameters like temperature, max tokens

---

## 🔧 LLM Configuration

```python
llm = OpenAI(temperature=0.7, max_tokens=100)
```

- `temperature`: controls randomness
- `max_tokens`: limits output length

---

## ⚙️ LangChain Model Features

- Prompt formatting support
- Streaming outputs
- Batch processing
- Asynchronous calls

---

## 🧠 Choosing the Right Model

| Use Case | Recommended Model |
|----------|-------------------|
| Simple Q&A / Chatbots | GPT-3.5 / Claude |
| Privacy-focused apps | Mistral / Ollama |
| Domain-specific NLP | HuggingFace models |
| Cost-sensitive tasks | Cohere / Mistral |

---

## 📌 Takeaways

- LangChain supports multiple LLM providers with a unified interface.
- Choose models based on latency, cost, accuracy, and use case.
- Local models (like Mistral) are great for privacy; APIs are easy for scaling.

---