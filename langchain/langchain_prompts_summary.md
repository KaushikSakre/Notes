# 📘 LangChain Prompts - Video Summary
---

## ✨ What is a Prompt in LangChain?

A **prompt** is the message or query we send to the LLM to generate a response. In LangChain, prompts can be:
- Static (fixed string)
- Dynamic (with input variables)
- Structured (templates, system + user roles)

---

## 🔠 Types of Prompts in LangChain

1. **String Prompt** (basic)
   ```python
   prompt = "Tell me a joke about elephants."
   ```

2. **PromptTemplate** (dynamic prompt with variables)
   ```python
   from langchain.prompts import PromptTemplate

   template = "Tell me a {adjective} joke about {topic}."
   prompt = PromptTemplate.from_template(template)
   prompt.format(adjective="funny", topic="doctors")
   ```

3. **ChatPromptTemplate** (for structured chats)
   ```python
   from langchain.prompts import ChatPromptTemplate

   prompt = ChatPromptTemplate.from_messages([
       ("system", "You are a helpful assistant"),
       ("user", "{question}")
   ])
   prompt.format(question="What is LangChain?")
   ```

4. **Few-Shot Prompt Template**
   - Include examples in the prompt to guide the model.
   ```python
   from langchain.prompts import FewShotPromptTemplate

   examples = [
       {"input": "2+2", "output": "4"},
       {"input": "3*3", "output": "9"}
   ]
   example_prompt = PromptTemplate.from_template("Input: {input}
Output: {output}")

   prompt = FewShotPromptTemplate(
       examples=examples,
       example_prompt=example_prompt,
       prefix="Solve the following math problems",
       suffix="Input: {input}
Output:",
       input_variables=["input"]
   )
   ```

---

## 🧠 Why Use Prompt Templates?

- Reusability
- Consistency in format
- Simplifies multi-turn conversations
- Easy debugging and updates
- Supports chain integration

---

## 💡 Best Practices

- Keep prompts clear and explicit
- Avoid ambiguity in instructions
- Use role-based prompting (`system`, `user`, `assistant`) for better structure
- Try few-shot prompting when LLMs behave inconsistently

---

## 🧩 Summary

LangChain supports multiple prompt formats for different use cases:
- Static messages
- Parameterized templates
- Role-based chat prompts
- Few-shot examples

These prompts can then be combined with LLMs using `LLMChain`, `SequentialChain`, or `AgentExecutor` to build real-world applications.

✅ Mastering prompts is foundational to building intelligent LLM applications with LangChain.

---

