# 📘 Output Parsers in LangChain - Summary

## 🧠 What are Output Parsers in LangChain?

**Output Parsers** are used to **structure, extract, and validate** the raw responses from language models.

By default, LLMs return plain text. Output Parsers help you:
- Convert it into **JSON**, **Python dicts**, **lists**, etc.
- Enforce **formatting** for downstream processing
- Ensure compatibility with tools or APIs

---

## 🔧 Why Use Output Parsers?

| Problem | Solution |
|--------|----------|
| LLM returns free text | Use parser to extract structured values |
| LLM output needs validation | Parser checks and formats output |
| LLM interacts with tools | Output must be parsed to select correct tool/input |

---

## 🔍 Types of Output Parsers

1. **Simple OutputParser** – For extracting clean string outputs
2. **Structured OutputParser** – To get JSON/dict outputs
3. **PydanticOutputParser** – Use [Pydantic](https://docs.pydantic.dev) for schema enforcement

---

## ✅ Example: Simple OutputParser

```python
from langchain.output_parsers import OutputParser

class MyParser(OutputParser):
    def parse(self, text: str):
        return text.strip().upper()
```

---

## 🧪 Example: Structured JSON Output

```python
from langchain.output_parsers import StructuredOutputParser
from langchain.output_parsers.schema import ResponseSchema

schemas = [
    ResponseSchema(name="capital", description="Capital of the country"),
    ResponseSchema(name="population", description="Population of the country"),
]

parser = StructuredOutputParser.from_response_schemas(schemas)
format_instructions = parser.get_format_instructions()
```

Then embed `format_instructions` into your prompt so the LLM returns expected JSON.

---

## 🔄 Integration with Chains

Output Parsers are integrated in Chains to automatically format LLM output.

```python
chain = LLMChain(
    llm=OpenAI(),
    prompt=prompt_template,
    output_parser=parser
)
```

---

## 🔍 When to Use Output Parsers?

- When your output needs to be **used programmatically**
- When you need **multiple fields** in structured format
- When calling external **tools, APIs, or agents**

---

## 🧠 Final Thoughts

Output Parsers make LangChain apps **robust**, **structured**, and **integration-ready**.  
They reduce post-processing errors and increase system reliability.

---
