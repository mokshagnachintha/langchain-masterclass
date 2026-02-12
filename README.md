# LangChain Masterclass

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)](https://github.com/langchain-ai/langchain)

A comprehensive, production-ready guide to **LangChain** - the framework for developing applications powered by large language models (LLMs). This repository contains practical examples, tutorials, and best practices for building AI applications.

## 📚 Project Overview

LangChain Masterclass is a complete learning resource covering:

- **LangChain Chains**: Sequential, parallel, and conditional chains for orchestrating LLM workflows
- **Document Loaders**: Loading data from PDFs, CSV files, text files, web pages, and directories
- **Language Models**: Integration with OpenAI, Anthropic, Google Gemini, and Hugging Face
- **Chat Models**: Chat-based interactions with various LLM providers
- **Embedding Models**: Text embeddings for semantic similarity and retrieval
- **Output Parsers**: Structured parsing of LLM outputs (JSON, Pydantic, String)
- **Prompt Engineering**: Templates, prompt optimization, and message management
- **Runnables**: Advanced composition patterns (sequences, branching, lambdas, parallel execution)
- **Structured Output**: Type-safe outputs with JSON Schema, Pydantic, and TypedDict
- **Text Splitters**: Intelligent text chunking for processing large documents

## 🚀 Quick Start

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/langchain-masterclass.git
   cd langchain-masterclass
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your API keys (OpenAI, Anthropic, Google, HuggingFace, etc.)
   ```

### Running Examples

Each subdirectory contains standalone scripts demonstrating different LangChain features:

```bash
# Run a simple chain
python langchain-chains-main/simple_chain.py

# Load and process documents
python langchain-document-loaders-main/pdf_loader.py

# Chat with different models
python langchain-models-master/2.ChatModels/1_chatmodel_openai.py

# Parse structured outputs
python langchain-output-parsers-main/jsonoutputparser.py
```

## 📖 Tutorial Modules

### 1. **Chains** (`langchain-chains-main/`)
Learn how to build LLM applications by chaining components together:
- `simple_chain.py` - Basic prompt → model → parser chain
- `sequential_chain.py` - Multiple sequential operations
- `parallel_chain.py` - Parallel execution of chains
- `conditional_chain.py` - Dynamic chain branching based on conditions

### 2. **Document Loaders** (`langchain-document-loaders-main/`)
Load and process various document formats:
- `pdf_loader.py` - Extract text from PDF files
- `csv_loader.py` - Load data from CSV files
- `text_loader.py` - Read plain text files
- `directory_loader.py` - Batch load files from directories
- `webbase_loader.py` - Scrape and load web content

### 3. **Language Models** (`langchain-models-master/`)
Integrate with different LLM providers:

#### LLMs (`1.LLMs/`)
- `1_llm_demo.py` - Basic LLM interactions

#### Chat Models (`2.ChatModels/`)
- `1_chatmodel_openai.py` - OpenAI's ChatGPT
- `2_chatmodel_anthropic.py` - Anthropic's Claude
- `3_chatmodel_google.py` - Google's Gemini
- `4_chatmodel_hf_api.py` - Hugging Face API models
- `5_chatmodel_hf_local.py` - Local Hugging Face models

#### Embeddings (`3.EmbeddingModels/`)
- `1_embedding_openai_query.py` - Query embeddings with OpenAI
- `2_embedding_openai_docs.py` - Document embeddings
- `3_embedding_hf_local.py` - Local embedding models
- `4_document_similarity.py` - Semantic similarity search

### 4. **Output Parsers** (`langchain-output-parsers-main/`)
Structure and parse LLM outputs:
- `stroutputparser.py` - Simple string parsing
- `jsonoutputparser.py` - JSON output formatting
- `pydanticoutputparser.py` - Type-safe Pydantic models
- `structuredoutputparser.py` - Complex structured outputs

### 5. **Prompts** (`langchain-prompts-main/`)
Master prompt engineering and template management:
- `prompt_template.py` - Create reusable prompt templates
- `chat_prompt_template.py` - Chat-specific prompts
- `message_placeholder.py` - Variable interpolation
- `prompt_generator.py` - Dynamic prompt generation
- `chatbot.py` - Complete chatbot implementation

### 6. **Runnables** (`langchain-runnables-main/`)
Advanced composition and execution patterns:
- `runnable_sequence.py` - Chain components in sequence
- `runnable_parallel.py` - Execute components in parallel
- `runnable_branch.py` - Conditional branching logic
- `runnable_lambda.py` - Lambda functions in chains
- `runnable_passthrough.py` - Pass values through chains

### 7. **Structured Output** (`langchain-structured-output-main/`)
Generate and validate structured outputs:
- `with_structured_output_pydantic.py` - Pydantic model validation
- `with_structured_output_json.py` - JSON schema validation
- `with_structured_output_typeddict.py` - TypedDict validation
- `pydantic_demo.py` - Pydantic examples
- `typeddict_demo.py` - TypedDict examples

### 8. **Text Splitters** (`langchain-text-splitters-main/`)
Intelligent document chunking strategies:
- `length_based.py` - Fixed-size text splitting
- `semantic_meaning_based.py` - Context-aware chunking
- `text_structure_based.py` - Split by document structure
- `markdown_splitting.py` - Intelligent Markdown splitting
- `python_code_splitting.py` - Code-aware splitting

## 🔧 Common Use Cases

### Building a Question-Answering System
```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

template = "Answer this question: {question}"
prompt = ChatPromptTemplate.from_template(template)
model = ChatOpenAI(model="gpt-3.5-turbo")
parser = StrOutputParser()

chain = prompt | model | parser
answer = chain.invoke({"question": "What is LangChain?"})
```

### Processing Multiple Documents
```python
from langchain_document_loaders import DirectoryLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

loader = DirectoryLoader('./documents', glob="**/*.pdf")
documents = loader.load()

splitter = RecursiveCharacterTextSplitter(chunk_size=1000)
chunks = splitter.split_documents(documents)
```

### Creating Embeddings for Semantic Search
```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

embeddings = OpenAIEmbeddings()
vectorstore = Chroma.from_documents(documents, embeddings)
results = vectorstore.similarity_search("search query", k=5)
```

## 💡 Best Practices

1. **API Key Management**: Store API keys in `.env` files, never hardcode them
2. **Error Handling**: Implement retry logic for API calls
3. **Prompt Engineering**: Iterate and test prompts for optimal results
4. **Document Chunking**: Choose appropriate chunk sizes for your use case
5. **Memory Management**: Clear conversation history periodically for chatbots
6. **Monitoring**: Log all LLM interactions for debugging and analytics
7. **Cost Optimization**: Monitor token usage and implement caching

## 🔐 Environment Setup

Create a `.env` file in the project root:

```bash
# OpenAI
OPENAI_API_KEY=your_openai_key_here

# Anthropic
ANTHROPIC_API_KEY=your_anthropic_key_here

# Google
GOOGLE_API_KEY=your_google_key_here

# Hugging Face
HUGGINGFACE_API_KEY=your_huggingface_key_here

# Other configs
LANGCHAIN_DEBUG=false
LANGCHAIN_TRACING=false
```

## 📦 Dependencies

- **langchain** (>=0.1.0) - Core LangChain framework
- **langchain-openai** - OpenAI integration
- **langchain-anthropic** - Anthropic integration
- **langchain-google-genai** - Google Gemini integration
- **langchain-huggingface** - Hugging Face integration
- **python-dotenv** - Environment variable management
- **numpy** - Numerical computing
- **scikit-learn** - Machine learning utilities
- **transformers** - Hugging Face models

See `requirements.txt` for complete dependency list.

## 🎓 Learning Resources

- [Official LangChain Documentation](https://python.langchain.com/)
- [LangChain GitHub Repository](https://github.com/langchain-ai/langchain)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Anthropic Claude Documentation](https://docs.anthropic.com/)
- [Google Gemini Documentation](https://ai.google.dev/)

## 🤝 Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

## ⚠️ Disclaimer

This is an educational project. When using LLMs in production:
- Implement robust error handling
- Monitor API costs closely
- Consider rate limiting and fallback strategies
- Ensure data privacy and security compliance

## 🙋 Support

For issues, questions, or suggestions:
- Open an [GitHub Issue](https://github.com/yourusername/langchain-masterclass/issues)
- Check existing discussions first

## 👨‍💻 Author

Created as a comprehensive learning resource for LangChain development.

---

**Happy coding! 🚀**
