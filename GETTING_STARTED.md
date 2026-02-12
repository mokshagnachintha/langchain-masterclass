# Getting Started with LangChain Masterclass

Welcome! This guide will help you get up and running with LangChain in under 15 minutes.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Your First Chain](#your-first-chain)
4. [Understanding Core Concepts](#understanding-core-concepts)
5. [Next Steps](#next-steps)

## Prerequisites

- **Python 3.8 or higher** - [Download](https://www.python.org/downloads/)
- **Git** - [Download](https://git-scm.com/downloads)
- **API Key** - Choose at least one:
  - OpenAI API key ([Get it](https://platform.openai.com/api-keys))
  - Anthropic API key ([Get it](https://console.anthropic.com/))
  - Google API key ([Get it](https://ai.google.dev/))
  - Hugging Face API key ([Get it](https://huggingface.co/settings/tokens))

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/langchain-masterclass.git
cd langchain-masterclass
```

### Step 2: Create a Virtual Environment

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- LangChain and LangChain-core
- Model integrations (OpenAI, Anthropic, Google, Hugging Face)
- Utilities (python-dotenv, numpy, scikit-learn)

### Step 4: Set Up API Keys

Create a `.env` file in the project root:

```bash
# On macOS/Linux
echo "OPENAI_API_KEY=your_key_here" > .env

# On Windows
echo OPENAI_API_KEY=your_key_here > .env
```

Or manually create `.env` and add:

```
OPENAI_API_KEY=sk-...your-key...
ANTHROPIC_API_KEY=sk-ant-...your-key...
GOOGLE_API_KEY=AIza...your-key...
HUGGINGFACE_API_KEY=hf_...your-token...
```

## Your First Chain

### Example 1: Simple Fact Generator

Create a file called `my_first_chain.py`:

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Step 1: Define the prompt template
prompt_template = PromptTemplate(
    input_variables=["topic"],
    template="Generate 5 interesting facts about {topic}. Format as a numbered list."
)

# Step 2: Initialize the language model
model = ChatOpenAI(model="gpt-3.5-turbo", temperature=0.7)

# Step 3: Create an output parser
parser = StrOutputParser()

# Step 4: Chain all components together
chain = prompt_template | model | parser

# Step 5: Run the chain
if __name__ == "__main__":
    topic = "Python programming"
    result = chain.invoke({"topic": topic})
    print(f"\nFacts about {topic}:\n")
    print(result)
```

Run it:

```bash
python my_first_chain.py
```

Expected output:
```
Facts about Python programming:

1. Python was created in 1989 by Guido van Rossum...
2. Python's name comes from the British comedy series...
3. Python is used by major companies like Google, Meta, Netflix...
...
```

### Example 2: Simple Chat

Create a file called `my_first_chat.py`:

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, SystemMessage
from dotenv import load_dotenv

load_dotenv()

# Initialize the chat model
chat_model = ChatOpenAI(model="gpt-3.5-turbo")

# Create a conversation
messages = [
    SystemMessage(content="You are a helpful Python expert."),
    HumanMessage(content="What are decorators in Python?")
]

# Get response
response = chat_model.invoke(messages)
print(f"\nAssistant: {response.content}")
```

## Understanding Core Concepts

### 1. **Prompts**

Prompts are instructions sent to the LLM. They can be:
- **Static**: Fixed text
- **Dynamic**: Templates with variables

```python
from langchain_core.prompts import PromptTemplate

# Dynamic prompt with variables
prompt = PromptTemplate(
    template="Explain {concept} to a {audience}",
    input_variables=["concept", "audience"]
)

formatted = prompt.format(concept="Machine Learning", audience="5-year-old")
```

### 2. **Language Models**

Different types of models:
- **LLMs**: General text generation (OpenAI GPT, etc.)
- **Chat Models**: Conversation-optimized (ChatGPT, Claude, Gemini)
- **Embeddings**: Convert text to vectors for similarity search

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-3.5-turbo",
    temperature=0.7,  # Lower = more deterministic
    max_tokens=100
)
```

### 3. **Output Parsers**

Extract structured data from LLM outputs:

```python
from langchain_core.output_parsers import StrOutputParser, JsonOutputParser

# Simple string output
str_parser = StrOutputParser()

# JSON output with schema
from pydantic import BaseModel

class Person(BaseModel):
    name: str
    age: int

json_parser = JsonOutputParser(pydantic_object=Person)
```

### 4. **Chains (LCEL)**

LangChain Expression Language (LCEL) chains components:

```python
# Pipe | connects components
chain = prompt | model | parser

# Run the chain
result = chain.invoke({"variable": "value"})

# Batch process multiple inputs
results = chain.batch([
    {"variable": "value1"},
    {"variable": "value2"}
])

# Stream results
for chunk in chain.stream({"variable": "value"}):
    print(chunk, end="", flush=True)
```

### 5. **Memory**

Chains can remember conversation history:

```python
from langchain.memory import ConversationBufferMemory
from langchain.chains import ConversationChain

memory = ConversationBufferMemory()
conversation = ConversationChain(
    llm=model,
    memory=memory,
    prompt=prompt_template
)

# Each call remembers previous messages
response1 = conversation.predict(input="Hi, I'm Alice")
response2 = conversation.predict(input="What's my name?")
```

## Common Tasks

### Load and Process Documents

```python
from langchain_community.document_loaders import PDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

# Load a PDF
loader = PDFLoader("document.pdf")
documents = loader.load()

# Split into chunks
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
chunks = splitter.split_documents(documents)

for chunk in chunks[:3]:
    print(f"Chunk: {chunk.page_content[:100]}...\n")
```

### Create Embeddings

```python
from langchain_openai import OpenAIEmbeddings

# Create embeddings for a piece of text
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

text = "LangChain is a framework for developing LLM applications"
embedding = embeddings.embed_query(text)

print(f"Embedding dimension: {len(embedding)}")
print(f"First 5 values: {embedding[:5]}")
```

### Use Different Models

```python
# OpenAI
from langchain_openai import ChatOpenAI
openai_model = ChatOpenAI(model="gpt-3.5-turbo")

# Anthropic Claude
from langchain_anthropic import ChatAnthropic
claude_model = ChatAnthropic(model="claude-3-sonnet-20240229")

# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI
gemini_model = ChatGoogleGenerativeAI(model="gemini-pro")

# All work the same way!
chain = prompt | model | parser
```

## Debugging Tips

### 1. Enable Debug Mode

```python
import langchain
langchain.debug = True  # Shows all internal steps
```

### 2. Print Chain Visualization

```python
# See the chain structure
print(chain.get_graph().print_ascii())

# Or visualize with Mermaid
chain.get_graph().write_png("chain_diagram.png")
```

### 3. Check Token Usage

```python
from langchain_callbacks import get_openai_callback

with get_openai_callback() as cb:
    result = chain.invoke({"topic": "AI"})
    print(f"Tokens used: {cb.total_tokens}")
    print(f"Cost: ${cb.total_cost}")
```

### 4. Add Logging

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger(__name__)

# Your code here
```

## Next Steps

1. **Explore Examples**: Browse the different modules:
   - Start with `langchain-chains-main/`
   - Then try `langchain-models-master/`
   - Explore `langchain-output-parsers-main/`

2. **Read the Documentation**: Visit [python.langchain.com](https://python.langchain.com/)

3. **Build a Project**: Try creating:
   - A chatbot
   - A document Q&A system
   - A code analysis tool
   - A content generator

4. **Join the Community**:
   - [LangChain GitHub](https://github.com/langchain-ai/langchain)
   - [Discord Community](https://discord.gg/cU2adEKapZ)

## Common Issues

### Issue: `OPENAI_API_KEY not found`

**Solution**: Make sure your `.env` file exists and has:
```
OPENAI_API_KEY=sk-...your-actual-key...
```

And your Python file loads it:
```python
from dotenv import load_dotenv
load_dotenv()
```

### Issue: `ModuleNotFoundError: No module named 'langchain'`

**Solution**: Install dependencies:
```bash
pip install -r requirements.txt
```

### Issue: Rate limit errors

**Solution**: Implement retry logic:
```python
from langchain.utilities import RetryError
from tenacity import retry, wait_exponential

@retry(wait=wait_exponential(multiplier=1, min=2, max=10))
def call_model(prompt):
    return model.invoke(prompt)
```

## Tips for Success

1. **Start Simple**: Master basic chains before complex ones
2. **Test Iteratively**: Make small changes and test
3. **Monitor Costs**: Keep track of API usage
4. **Read Error Messages**: LangChain provides detailed error messages
5. **Use `.batch()` for Efficiency**: Process multiple inputs at once
6. **Version Your APIs**: Use specific API key versions/models for consistency

---

**Ready to dive in? Start with the examples and have fun! 🚀**
