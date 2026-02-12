# Contributing to LangChain Masterclass

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the LangChain Masterclass project.

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [Ways to Contribute](#ways-to-contribute)
3. [Getting Started](#getting-started)
4. [Development Workflow](#development-workflow)
5. [Coding Standards](#coding-standards)
6. [Commit Guidelines](#commit-guidelines)
7. [Pull Request Process](#pull-request-process)
8. [Testing](#testing)
9. [Documentation](#documentation)
10. [Questions & Support](#questions--support)

## Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inclusive environment for all contributors. We pledge to:

- Be respectful of differing opinions and experiences
- Welcome constructive criticism and feedback
- Focus on what is best for the community
- Show empathy towards other community members

### Our Standards

Examples of behavior that contributes to a positive environment:
- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Accepting constructive criticism gracefully
- Focusing on what is best for the community
- Showing empathy towards other contributors

Examples of unacceptable behavior:
- Harassment, discrimination, or derogatory comments
- Personal attacks or unwelcome sexual attention
- Trolling or insulting remarks
- Publishing confidential information
- Other conduct which could reasonably be considered inappropriate

## Ways to Contribute

### 1. Report Bugs

Found a bug? Create an issue with:
- **Title**: Clear, descriptive title
- **Description**: What you were doing when the bug occurred
- **Expected Behavior**: What should have happened
- **Actual Behavior**: What actually happened
- **Steps to Reproduce**: Detailed steps to reproduce the issue
- **Environment**: Python version, OS, installed packages

**Example**:
```
Title: PDF loader fails with encrypted PDFs

Expected: PDFs should load regardless of encryption
Actual: RuntimeError raised on encrypted PDFs
Steps: Run pdf_loader.py with sample_encrypted.pdf
Environment: Python 3.10, Windows 11, langchain 0.1.0
```

### 2. Suggest Enhancements

Have ideas for improvements?
- **Title**: Clear, concise title
- **Description**: Detailed explanation of the enhancement
- **Use Case**: Why this enhancement would be useful
- **Possible Implementation**: Any ideas on how to implement it

### 3. Add Examples

Contribute new example scripts:
- New integration examples
- Use case demonstrations
- Advanced technique tutorials
- Real-world applications

### 4. Improve Documentation

Help improve guides and documentation:
- Fix typos and grammar issues
- Clarify confusing sections
- Add missing examples
- Update outdated information
- Add translations

### 5. Code Contributions

Help improve the codebase:
- Bug fixes
- Performance improvements
- Code refactoring
- New features

## Getting Started

### Step 1: Fork the Repository

Click the "Fork" button on GitHub to create your own copy of the repository.

### Step 2: Clone Your Fork

```bash
git clone https://github.com/YOUR_USERNAME/langchain-masterclass.git
cd langchain-masterclass
```

### Step 3: Add Upstream Remote

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/langchain-masterclass.git
```

### Step 4: Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 5: Install Development Dependencies

```bash
pip install -r requirements.txt
# Optional: pip install pytest black flake8 mypy
```

## Development Workflow

### 1. Create a Feature Branch

```bash
# Update main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
```

**Branch naming conventions**:
- `feature/short-description` - New features
- `fix/short-description` - Bug fixes
- `docs/short-description` - Documentation updates
- `refactor/short-description` - Code refactoring
- `test/short-description` - Adding tests

### 2. Make Changes

Edit files and make your improvements.

### 3. Test Your Changes

```bash
# Test your specific changes
python path/to/your_example.py

# Run existing related examples to verify nothing broke
python path/to/related_example.py
```

### 4. Commit Changes

See [Commit Guidelines](#commit-guidelines) below.

### 5. Push to Your Fork

```bash
git push origin feature/your-feature-name
```

### 6. Create a Pull Request

On GitHub, create a PR from your fork to the main repository.

## Coding Standards

### Python Style Guide

We follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) with these additions:

**Code Formatting**:
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Use double quotes for strings: `"string"`
- Add spaces around operators: `x = y + z`

**Naming Conventions**:
```python
# Functions and variables: snake_case
def load_document():
    file_path = "./document.pdf"

# Classes: PascalCase
class DocumentLoader:
    pass

# Constants: UPPER_SNAKE_CASE
MAX_CHUNK_SIZE = 1000
DEFAULT_MODEL = "gpt-3.5-turbo"

# Private methods/attributes: _leading_underscore
def _internal_helper():
    pass
```

**Imports**:
```python
# Standard library first
import os
import sys
from typing import List, Optional

# Third-party libraries
import numpy as np
from langchain_openai import ChatOpenAI

# Local modules
from .utils import helper_function
```

**Documentation**:
```python
def process_documents(documents: List[str], chunk_size: int = 1000) -> List[str]:
    """
    Process multiple documents and split them into chunks.
    
    Args:
        documents: List of document text strings to process
        chunk_size: Size of each chunk in characters (default: 1000)
        
    Returns:
        List of text chunks
        
    Raises:
        ValueError: If chunk_size is less than 1
        
    Example:
        >>> docs = ["Document 1 text...", "Document 2 text..."]
        >>> chunks = process_documents(docs, chunk_size=512)
        >>> len(chunks)
        4
    """
    if chunk_size < 1:
        raise ValueError("chunk_size must be at least 1")
    
    chunks = []
    for doc in documents:
        # Implementation
        pass
    
    return chunks
```

### Code Quality Checks (Optional)

```bash
# Format code with Black
black path/to/file.py

# Check style with Flake8
flake8 path/to/file.py

# Type checking with mypy
mypy path/to/file.py
```

## Commit Guidelines

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type** (required):
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation update
- `style`: Code style change (formatting, missing semicolons, etc)
- `refactor`: Code refactoring
- `perf`: Performance improvement
- `test`: Adding tests
- `chore`: Build process, dependencies, etc

**Scope** (optional):
- `chains`, `loaders`, `models`, `parsers`, `prompts`, `runnables`, `splitters`, `structured-output`

**Subject** (required):
- Use imperative mood ("add" not "added" or "adds")
- Don't capitalize first letter
- No period (.) at the end
- Limit to 50 characters

**Body** (optional):
- Explain what and why, not how
- Wrap at 72 characters
- Separate from subject with blank line

**Footer** (optional):
- Reference issues: `Closes #123`
- Breaking changes: `BREAKING CHANGE: description`

### Examples

```
feat(loaders): add support for DOCX files

Implement DOCXLoader to handle Microsoft Word documents.
This allows users to load .docx files alongside PDF and CSV files.

Closes #456
```

```
fix(parsers): handle null values in JSON parser

Previously, JSON parser would throw an error when encountering
null values. Now it properly handles nulls as empty strings.

Closes #789
```

```
docs(getting-started): add environment setup section

Added comprehensive .env setup instructions with examples
for all supported model providers.
```

## Pull Request Process

### Before Submitting

1. **Update your branch** with latest upstream changes:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Test thoroughly**:
   ```bash
   # Run all related examples
   python test_example_1.py
   python test_example_2.py
   ```

3. **Check for conflicts** and resolve if any

4. **Update documentation** if needed

### PR Description Template

```markdown
## Description
Brief description of what this PR does.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Breaking change

## Related Issues
Closes #(issue number)

## Testing
Describe tests performed:
- [ ] Tested with Python 3.8
- [ ] Tested with Python 3.11
- [ ] Ran examples X and Y

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-reviewed my code
- [ ] Added/updated documentation
- [ ] Changes generate no new warnings
- [ ] Added examples where appropriate
```

### After Submitting

- Respond promptly to feedback and review comments
- Make requested changes in new commits (don't force push)
- Update PR description if scope changes
- Be patient - reviews may take a few days

### PR Review Criteria

Your PR will be reviewed for:
- **Code Quality**: Does it follow our standards?
- **Documentation**: Is it well-documented?
- **Testing**: Have you tested it?
- **Performance**: Are there any performance implications?
- **Compatibility**: Does it work with different Python versions/models?

## Testing

### Adding Tests

If applicable, add test cases:

```python
# tests/test_example.py
def test_process_documents():
    documents = ["Test document 1", "Test document 2"]
    result = process_documents(documents, chunk_size=10)
    
    assert len(result) > 0
    assert all(len(chunk) <= 10 for chunk in result)

def test_process_documents_invalid_size():
    with pytest.raises(ValueError):
        process_documents(["doc"], chunk_size=0)
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_example.py

# Run with coverage
pytest --cov=.
```

## Documentation

### Writing Documentation

- Use clear, concise language
- Include code examples where helpful
- Explain the "why" not just the "how"
- Add docstrings to all functions
- Keep README.md up-to-date

### Documentation Requirements

- Title with appropriate level (# or ##)
- Clear description of feature/concept
- Code examples with expected output
- Link to related resources
- Note any prerequisites

### Example Documentation

```markdown
## Document Similarity Search

Measure semantic similarity between documents using embeddings.

**Requirements**:
- OpenAI API key for embeddings

**Usage**:
\`\`\`python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings()
vector1 = embeddings.embed_query("machine learning")
vector2 = embeddings.embed_query("deep learning")

# Calculate similarity
similarity = cosine_similarity([vector1], [vector2])[0][0]
print(f"Similarity: {similarity:.2f}")
\`\`\`

**Output**:
\`\`\`
Similarity: 0.87
\`\`\`

**See Also**: [Document Embeddings](../models/embeddings.md)
```

## Questions & Support

### Getting Help

- **Bugs & Issues**: Use GitHub Issues
- **Discussions**: Use GitHub Discussions
- **Chat**: Join our Discord community
- **Email**: For sensitive issues, contact maintainers

### Before Asking

- Search existing issues and discussions
- Check documentation and examples
- Read error messages carefully
- Include minimal reproducible example

## Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes
- GitHub contributors page

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## Quick Reference

| Need | Command |
|------|---------|
| Fork repo | Click "Fork" on GitHub |
| Clone fork | `git clone [YOUR_FORK]` |
| Create branch | `git checkout -b feature/name` |
| Make changes | Edit files as needed |
| Commit | `git commit -m "type(scope): msg"` |
| Push | `git push origin feature/name` |
| Create PR | Use GitHub interface |
| Update branch | `git pull upstream main` |
| Sync fork | `git fetch upstream && git rebase upstream/main` |

---

Thank you for contributing! We appreciate your help in making LangChain Masterclass better! 🙏
