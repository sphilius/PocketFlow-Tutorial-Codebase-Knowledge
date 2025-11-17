# CLAUDE.md - AI Assistant Guide for PocketFlow Tutorial Codebase Knowledge

**Purpose:** This document helps AI coding assistants (Claude, GPT-4, Cursor, etc.) understand the codebase structure, development patterns, and best practices for contributing to this project.

**Last Updated:** 2025-11-17
**Codebase Version:** Latest (107+ commits)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Architecture](#codebase-architecture)
3. [Key Design Patterns](#key-design-patterns)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Debugging Tips](#debugging-tips)
9. [LLM Integration](#llm-integration)
10. [Deployment](#deployment)

---

## Project Overview

### What This Project Does

PocketFlow Tutorial Codebase Knowledge is an **AI-powered documentation generator** that:
1. Crawls GitHub repositories or local directories
2. Uses LLMs to identify core abstractions (key concepts/classes)
3. Analyzes relationships between abstractions
4. Generates beginner-friendly tutorials with:
   - Multi-chapter Markdown documentation
   - Mermaid diagrams showing relationships
   - Code examples with explanations
   - Multi-language support

### Tech Stack Summary

```python
{
    "framework": "PocketFlow (100-line LLM orchestration)",
    "language": "Python 3.10+",
    "llm_default": "Google Gemini 2.5 Pro",
    "llm_alternatives": ["Azure OpenAI", "Claude 3.7", "O1", "OpenRouter"],
    "key_dependencies": [
        "pocketflow>=0.0.1",
        "google-genai>=1.9.0",
        "gitpython>=3.1.0",
        "pyyaml>=6.0"
    ],
    "deployment": ["Docker", "Web Service (code2tutorial.com)"],
    "total_code": "~1,762 lines of Python"
}
```

### Project Metrics

- **Status:** Production-ready, active development
- **Community:** 900+ Hacker News upvotes, 10+ contributors
- **Generated Tutorials:** 20+ major projects (FastAPI, NumPy, Flask, etc.)
- **Runtime:** 3-30 minutes depending on repository size
- **Test Coverage:** ⚠️ **None** (highest priority to add)

---

## Codebase Architecture

### Directory Structure

```
PocketFlow-Tutorial-Codebase-Knowledge/
│
├── main.py                    # CLI entry point (97 lines)
│   ├── Argument parsing (12 parameters)
│   ├── Shared state initialization
│   └── Flow execution
│
├── flow.py                    # Workflow orchestration (33 lines)
│   ├── Node instantiation
│   ├── Node chaining with >> operator
│   └── Flow creation
│
├── nodes.py                   # Core processing nodes (880 lines)
│   ├── FetchRepo              # Crawls GitHub/local files
│   ├── IdentifyAbstractions   # LLM identifies core concepts
│   ├── AnalyzeRelationships   # LLM maps interactions
│   ├── OrderChapters          # Determines learning sequence
│   ├── WriteChapters          # BatchNode for parallel chapter generation
│   └── CombineTutorial        # Assembles final Markdown output
│
├── utils/
│   ├── __init__.py
│   ├── call_llm.py            # LLM client with caching
│   ├── crawl_github_files.py  # GitHub API + Git operations
│   └── crawl_local_files.py   # Local directory traversal
│
├── docs/
│   ├── design.md              # **CRITICAL**: System design specification
│   ├── [20+ tutorial folders] # Generated tutorial examples
│   └── index.md               # Documentation hub
│
├── requirements.txt           # 8 Python dependencies
├── Dockerfile                 # Container configuration
├── .gitignore                 # Excludes logs, cache, venv, output
└── README.md                  # User-facing documentation
```

### Data Flow Pipeline

```mermaid
flowchart TD
    A[main.py: CLI Arguments] --> B[Shared State Dict]
    B --> C[FetchRepo Node]
    C --> D[IdentifyAbstractions Node]
    D --> E[AnalyzeRelationships Node]
    E --> F[OrderChapters Node]
    F --> G[WriteChapters BatchNode]
    G --> H[CombineTutorial Node]
    H --> I[Output: Markdown Tutorial]

    style A fill:#e1f5ff
    style B fill:#fff4e6
    style C fill:#f3e5f5
    style D fill:#f3e5f5
    style E fill:#f3e5f5
    style F fill:#f3e5f5
    style G fill:#ffe6e6
    style H fill:#f3e5f5
    style I fill:#e8f5e9
```

### Shared State Dictionary

**Critical Concept:** All nodes read from and write to a shared dictionary (`shared`). Understanding this structure is essential.

```python
shared = {
    # --- Input Configuration ---
    "repo_url": str | None,           # GitHub URL (mutually exclusive with local_dir)
    "local_dir": str | None,          # Local path (mutually exclusive with repo_url)
    "project_name": str | None,       # Derived from repo_url/local_dir if not provided
    "github_token": str | None,       # For private repos/rate limits
    "output_dir": str,                # Base directory (default: "output")
    "include_patterns": set,          # File globs to include (e.g., {"*.py", "*.js"})
    "exclude_patterns": set,          # File globs to exclude (e.g., {"tests/*", "*.log"})
    "max_file_size": int,             # Bytes (default: 100000)
    "language": str,                  # Tutorial language (default: "english")
    "use_cache": bool,                # Enable LLM caching (default: True)
    "max_abstraction_num": int,       # Max concepts to identify (default: 10)

    # --- Intermediate Data ---
    "files": List[Tuple[str, str]],   # [(file_path, file_content), ...]
    "abstractions": List[Dict],       # [{"name": str, "description": str, "files": [int]}, ...]
    "relationships": Dict,            # {"summary": str, "details": [{"from": int, "to": int, "label": str}]}
    "chapter_order": List[int],       # Ordered indices into abstractions list
    "chapters": List[str],            # Generated Markdown content for each chapter

    # --- Output ---
    "final_output_dir": str | None    # Path to generated tutorial (e.g., "output/FastAPI")
}
```

**Key Pattern:** Nodes use indices (integers) to reference files and abstractions, minimizing data redundancy.

---

## Key Design Patterns

### 1. PocketFlow Node Pattern

Every node inherits from `pocketflow.Node` and implements:

```python
from pocketflow import Node

class MyNode(Node):
    def prep(self, shared: dict) -> Any:
        """
        Read from shared state, prepare data for exec.
        Returns: Data to pass to exec() method.
        """
        pass

    def exec(self, prep_result: Any) -> Any:
        """
        Core processing logic (LLM calls, computations).
        Should be idempotent where possible.
        Returns: Processed result.
        """
        pass

    def post(self, shared: dict, prep_result: Any, exec_result: Any):
        """
        Write results back to shared state.
        Modifies shared dict in-place.
        """
        pass
```

**Important Notes:**
- `prep()` and `post()` have access to `shared` state
- `exec()` only gets `prep_result` (isolated processing)
- Built-in retry logic via `max_retries` and `wait` parameters
- Nodes are connected with `>>` operator: `node1 >> node2`

### 2. BatchNode Pattern (Parallel Processing)

Used by `WriteChapters` to generate multiple chapters in parallel:

```python
from pocketflow import BatchNode

class WriteChapters(BatchNode):
    def prep(self, shared: dict) -> List[Any]:
        """
        Returns: Iterable of items to process in parallel.
        """
        return [item1, item2, item3]  # Each becomes an exec() call

    def exec(self, item: Any) -> Any:
        """
        Processes a single item.
        Called in parallel for each item from prep().
        """
        pass

    def post(self, shared: dict, prep_result: List[Any], exec_results: List[Any]):
        """
        exec_results is a list matching prep_result order.
        """
        shared["chapters"] = exec_results
```

### 3. Index-Based References

**Why:** Avoid duplicating large strings (file contents, descriptions) across LLM prompts.

**How:**
- `shared["files"]` is a list: `[(path1, content1), (path2, content2), ...]`
- `shared["abstractions"]` references files by index: `{"files": [0, 3, 7]}`
- `shared["relationships"]` uses indices: `{"from": 2, "to": 5, "label": "uses"}`

**Example:**
```python
# Instead of storing full file content in abstractions:
{
    "name": "Node",
    "files": ["/path/to/node.py content here..."]  # BAD
}

# Store indices:
{
    "name": "Node",
    "files": [0, 3, 5]  # Indices into shared["files"]  # GOOD
}
```

### 4. LLM Prompt Engineering Pattern

All LLM-calling nodes follow this pattern:

```python
def exec(self, prep_data):
    # 1. Construct prompt with clear instructions
    prompt = f"""
You are analyzing a codebase.

Context:
{prep_data["context"]}

Task:
{prep_data["task_description"]}

Output Format:
{prep_data["format_spec"]}  # Usually YAML for structured data
"""

    # 2. Call LLM with caching
    response = call_llm(prompt, use_cache=shared["use_cache"])

    # 3. Parse structured response (YAML)
    parsed = yaml.safe_load(response)

    # 4. Validate and normalize
    validated = self._validate(parsed)

    return validated
```

**Critical:** Always validate LLM responses (they can hallucinate or format incorrectly).

### 5. Multilingual Support Pattern

If `shared["language"] != "english"`:
- Add instructions to translate names, descriptions, chapter content
- Note in prompts which input might already be translated
- Keep fixed UI elements (e.g., "Chapters", footer) in English

```python
if language != "english":
    prompt += f"\nIMPORTANT: Generate all output in {language}."
```

---

## Development Workflows

### Adding a New Node

1. **Update `docs/design.md`** first (design-driven development)
   - Add node to "Flow Design" section
   - Specify purpose, type (regular/batch), inputs/outputs
   - Update shared state schema if needed

2. **Implement in `nodes.py`**
   ```python
   class MyNewNode(Node):
       def __init__(self, max_retries=3, wait=10):
           super().__init__(max_retries=max_retries, wait=wait)

       def prep(self, shared: dict):
           # Read from shared
           data = shared["some_key"]
           return {"processed": data}

       def exec(self, prep_result):
           # Core logic (idempotent)
           result = process(prep_result["processed"])
           return result

       def post(self, shared, prep_result, exec_result):
           # Write to shared
           shared["new_key"] = exec_result
   ```

3. **Connect in `flow.py`**
   ```python
   my_new_node = MyNewNode(max_retries=5, wait=20)
   previous_node >> my_new_node >> next_node
   ```

4. **Update `main.py`** if new CLI arguments needed
   ```python
   parser.add_argument("--my-param", help="Description")
   shared["my_param"] = args.my_param
   ```

5. **Test manually** (until test suite exists)
   ```bash
   python main.py --repo https://github.com/small/repo --my-param value
   ```

### Switching LLM Providers

**Current Process (Manual):**

Edit `utils/call_llm.py`:

```python
# Comment out current provider
# client = genai.Client(api_key=...)

# Uncomment desired provider
def call_llm(prompt, use_cache: bool = True):
    from anthropic import Anthropic
    client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))
    response = client.messages.create(
        model="claude-3-7-sonnet-20250219",
        max_tokens=21000,
        messages=[{"role": "user", "content": prompt}]
    )
    return response.content[1].text
```

**Future Improvement:** Environment variable-based selection (see UPDATES.md).

### Adding File Pattern Filters

Update default patterns in `main.py`:

```python
DEFAULT_INCLUDE_PATTERNS = {
    "*.py", "*.js", "*.tsx",  # Add your extensions
}

DEFAULT_EXCLUDE_PATTERNS = {
    "tests/*", "build/*",  # Add your exclusions
}
```

Users can override via CLI:
```bash
python main.py --repo URL --include "*.go" "*.mod" --exclude "vendor/*"
```

### Handling Encoding Issues

**UTF-8 BOM Handling (PR #112):**

When reading files, use:
```python
with open(file_path, "r", encoding="utf-8-sig") as f:
    content = f.read()
```

`utf-8-sig` automatically strips byte order marks (BOM) that can cause parsing errors.

---

## Code Conventions

### Style Guide

**General:**
- Python 3.10+ (use type hints where practical)
- Follow PEP 8 (4 spaces, snake_case variables, PascalCase classes)
- Line length: ~100 characters (flexible for readability)

**Naming Conventions:**
```python
# Variables and functions
file_path = "/path/to/file"
def crawl_github_files(repo_url: str) -> dict:
    pass

# Classes
class IdentifyAbstractions(Node):
    pass

# Constants
DEFAULT_INCLUDE_PATTERNS = {...}
MAX_FILE_SIZE = 100000
```

**Imports:**
```python
# Standard library
import os
import argparse
from typing import List, Dict

# Third-party
import yaml
from pocketflow import Flow, Node, BatchNode

# Local
from utils.call_llm import call_llm
from nodes import FetchRepo, IdentifyAbstractions
```

### Logging

Use the configured logger in `utils/call_llm.py`:

```python
import logging
logger = logging.getLogger("llm_logger")

# In code
logger.info(f"Processing {len(files)} files")
logger.warning(f"Failed to parse YAML, retrying...")
logger.error(f"Failed after {max_retries} attempts: {error}")
```

Logs go to `logs/llm_calls_YYYYMMDD.log`.

### Error Handling

**Node-Level:** PocketFlow handles retries automatically if exceptions are raised.

```python
def exec(self, prep_result):
    # Raise exceptions on failure - framework retries
    if not prep_result:
        raise ValueError("Invalid prep result")

    # LLM call with built-in retry
    response = call_llm(prompt)  # Can raise exceptions

    # Validate
    if not self._is_valid(response):
        raise ValueError("LLM returned invalid format")

    return response
```

**Utility-Level:** Provide clear error messages.

```python
def crawl_github_files(repo_url, token=None):
    if not repo_url.startswith("https://github.com/"):
        raise ValueError(f"Invalid GitHub URL: {repo_url}")

    try:
        response = requests.get(api_url, headers=headers)
        response.raise_for_status()
    except requests.RequestException as e:
        raise RuntimeError(f"Failed to fetch {api_url}: {e}")
```

### Documentation

**Docstrings:** Use for complex functions.

```python
def create_llm_context(files: List[Tuple[str, str]], max_chars: int = 10000) -> str:
    """
    Creates a context string for LLM prompts from file contents.

    Args:
        files: List of (file_path, file_content) tuples
        max_chars: Maximum characters per file (truncates if longer)

    Returns:
        Formatted string with numbered file listings

    Example:
        >>> files = [("a.py", "print('hello')"), ("b.py", "x = 1")]
        >>> create_llm_context(files)
        "0 # a.py\nprint('hello')\n\n1 # b.py\nx = 1"
    """
    pass
```

**Comments:** Explain _why_, not _what_.

```python
# Bad
files = [f for f in all_files if f.endswith(".py")]  # Filter Python files

# Good
# Only include Python files to reduce LLM context size
files = [f for f in all_files if f.endswith(".py")]
```

---

## Common Tasks

### Task 1: Run the Generator Locally

```bash
# 1. Set up environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# 2. Configure LLM (edit utils/call_llm.py or set env var)
export GEMINI_API_KEY="your-key-here"

# 3. Test LLM setup
python utils/call_llm.py

# 4. Generate tutorial
python main.py --repo https://github.com/pallets/click \
               --include "*.py" \
               --exclude "tests/*" "docs/*" \
               --max-size 50000 \
               --output ./my_tutorials

# 5. View output
ls my_tutorials/click/
cat my_tutorials/click/index.md
```

### Task 2: Debug LLM Response Parsing Errors

**Symptom:** `yaml.scanner.ScannerError` or "Failed to parse YAML"

**Steps:**
1. Check logs: `tail -f logs/llm_calls_YYYYMMDD.log`
2. Look for the last `PROMPT:` and `RESPONSE:` entries
3. Verify response format matches expected structure
4. Common issues:
   - LLM added markdown code fences (` ```yaml ... ``` `)
   - LLM hallucinated extra fields
   - LLM used wrong indentation

**Fix:**
- Improve prompt to be more explicit about format
- Add response cleaning (strip markdown fences)
- Validate with stricter schema

Example fix in `nodes.py`:
```python
def exec(self, prep_result):
    response = call_llm(prompt)

    # Clean markdown code fences
    response = response.strip()
    if response.startswith("```"):
        response = "\n".join(response.split("\n")[1:-1])

    parsed = yaml.safe_load(response)
    return parsed
```

### Task 3: Add Support for a New LLM Provider

1. **Add commented template to `utils/call_llm.py`**:
   ```python
   # # Use MyProvider
   # def call_llm(prompt, use_cache: bool = True):
   #     from my_provider import Client
   #     client = Client(api_key=os.environ.get("MY_PROVIDER_KEY"))
   #     response = client.generate(prompt)
   #     return response.text
   ```

2. **Document environment variables** in README.md:
   ```markdown
   ### Using MyProvider

   Set `MY_PROVIDER_KEY` environment variable:
   ```bash
   export MY_PROVIDER_KEY="your-key"
   python main.py --repo <URL>
   ```
   ```

3. **Test with small repo** before committing.

### Task 4: Modify Generated Tutorial Format

**Location:** `CombineTutorial` node in `nodes.py` (around line 700-880).

**Key sections:**
- `_generate_mermaid_diagram()`: Modify diagram style
- `prep()`: Change `index.md` template
- `exec()`: Add footer to chapters

Example: Add timestamps to chapters:
```python
def exec(self, prep_data):
    # ... existing code ...

    # Add timestamp footer
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    footer = f"\n\n---\n*Generated: {timestamp}*"

    for chapter_info in prep_data["chapters_to_write"]:
        chapter_info["content"] += footer
```

### Task 5: Increase/Decrease Abstraction Count

**CLI:**
```bash
python main.py --repo URL --max-abstractions 15  # More detailed
python main.py --repo URL --max-abstractions 5   # High-level overview
```

**Code:** Passed to `IdentifyAbstractions` via `shared["max_abstraction_num"]`.

Prompt uses this value:
```python
prompt = f"Identify {max_num} core abstractions..."
```

---

## Testing Guidelines

### Current State

⚠️ **No test suite exists.** This is the highest priority improvement.

### Recommended Test Structure

```
tests/
├── __init__.py
├── test_utils_crawl_local.py
├── test_utils_crawl_github.py
├── test_utils_call_llm.py
├── test_nodes.py
├── test_flow.py
├── test_integration.py
└── fixtures/
    ├── sample_repo/
    │   ├── main.py
    │   └── utils.py
    └── mock_llm_responses.yaml
```

### Writing Node Tests

**Pattern:** Mock LLM calls, test logic independently.

```python
# tests/test_nodes.py
import pytest
from unittest.mock import patch, MagicMock
from nodes import IdentifyAbstractions

@patch("nodes.call_llm")
def test_identify_abstractions_basic(mock_llm):
    # Mock LLM response
    mock_llm.return_value = """
- name: Node
  description: Core processing unit
  files:
    - 0 # nodes.py
    """

    # Prepare shared state
    shared = {
        "files": [("nodes.py", "class Node: pass")],
        "project_name": "TestProject",
        "language": "english",
        "use_cache": False,
        "max_abstraction_num": 5
    }

    # Run node
    node = IdentifyAbstractions()
    node.run(shared)

    # Verify output
    assert len(shared["abstractions"]) == 1
    assert shared["abstractions"][0]["name"] == "Node"
    assert shared["abstractions"][0]["files"] == [0]
```

### Integration Tests

```python
# tests/test_integration.py
import tempfile
import os
from flow import create_tutorial_flow

def test_full_flow_small_repo():
    # Create temp directory with sample files
    with tempfile.TemporaryDirectory() as tmpdir:
        # Write sample files
        with open(f"{tmpdir}/main.py", "w") as f:
            f.write("def main(): pass")

        # Run flow
        shared = {
            "local_dir": tmpdir,
            "output_dir": tmpdir,
            # ... other config
        }

        flow = create_tutorial_flow()
        flow.run(shared)

        # Verify output
        assert os.path.exists(f"{tmpdir}/test_project/index.md")
        assert len(shared["chapters"]) > 0
```

### Running Tests

```bash
# Install pytest
pip install pytest pytest-cov

# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test file
pytest tests/test_nodes.py

# Run specific test
pytest tests/test_nodes.py::test_identify_abstractions_basic
```

---

## Debugging Tips

### Enable Verbose Logging

Add to top of `main.py`:
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Inspect Shared State

Add after each node in `flow.py`:
```python
fetch_repo >> identify_abstractions

# Debug checkpoint
def debug_node(shared):
    print(f"Files: {len(shared.get('files', []))}")
    print(f"Abstractions: {shared.get('abstractions', [])}")
    return shared

identify_abstractions >> debug_node >> analyze_relationships
```

### Disable Caching for Testing

```bash
python main.py --repo URL --no-cache
```

Or manually delete cache:
```bash
rm llm_cache.json
```

### Reduce Scope for Faster Iteration

```bash
# Test with tiny repo
python main.py --repo https://github.com/pallets/click \
               --include "click/core.py" \
               --max-abstractions 3 \
               --output ./test_output
```

### Check Generated Prompts

Tail logs in real-time:
```bash
tail -f logs/llm_calls_*.log | grep "PROMPT:"
```

### Common Issues

| Symptom | Cause | Solution |
|---------|-------|----------|
| `KeyError: 'files'` | Node expects key not yet set | Check node order in flow.py |
| `IndexError` in abstractions | Invalid file index | Validate indices in IdentifyAbstractions |
| `yaml.scanner.ScannerError` | LLM returned malformed YAML | Improve prompt, add response cleaning |
| Empty tutorial output | LLM returned no abstractions | Check LLM logs, verify API key |
| Slow execution | Large repo + no caching | Enable cache, reduce file patterns |

---

## LLM Integration

### Prompt Engineering Best Practices

**1. Be Explicit About Format:**
```python
prompt = """
Output EXACTLY in this YAML format (no markdown, no extra text):

- name: AbstractionName
  description: One-line description
  files:
    - 0 # path/to/file.py
    - 1 # path/to/other.py
"""
```

**2. Provide Examples:**
```python
prompt = """
Example output:
- name: Node
  description: Core processing unit
  files:
    - 0 # nodes.py
    - 3 # flow.py
"""
```

**3. Reference by Index:**
```python
# Include file listings with indices
context = "\n".join([f"{i} # {path}\n{content[:500]}..."
                      for i, (path, content) in enumerate(files)])
prompt = f"Files:\n{context}\n\nReference files by index (e.g., '0 # nodes.py')"
```

**4. Handle Multi-Language:**
```python
if language != "english":
    prompt += f"""

IMPORTANT: Write ALL output in {language.upper()}:
- Translate abstraction names
- Translate descriptions
- Translate chapter content
"""
```

### Caching Strategy

**Purpose:** Reduce API calls by 40-60%, save cost/time.

**Implementation:**
```python
# utils/call_llm.py
cache_file = "llm_cache.json"

def call_llm(prompt: str, use_cache: bool = True) -> str:
    if use_cache:
        cache = load_cache()
        if prompt in cache:
            return cache[prompt]

    response = actual_llm_call(prompt)

    if use_cache:
        cache[prompt] = response
        save_cache(cache)

    return response
```

**When to Disable:**
- Testing new prompts
- LLM returns errors
- Retry logic (see `nodes.py`: `use_cache=False` on retries)

**Maintenance:**
```bash
# Check cache size
du -sh llm_cache.json

# Clear cache
rm llm_cache.json

# Disable for single run
python main.py --repo URL --no-cache
```

### Handling LLM Failures

**Built-In Retry Logic:**

Nodes with `max_retries=5, wait=20`:
```python
# In flow.py
identify_abstractions = IdentifyAbstractions(max_retries=5, wait=20)
```

PocketFlow automatically:
1. Catches exceptions in `exec()`
2. Waits `wait` seconds
3. Retries up to `max_retries` times
4. Exponential backoff (optional, not currently implemented)

**Custom Validation:**
```python
def exec(self, prep_result):
    for attempt in range(3):
        response = call_llm(prompt, use_cache=(attempt == 0))

        try:
            parsed = yaml.safe_load(response)
            self._validate(parsed)
            return parsed
        except Exception as e:
            if attempt == 2:
                raise
            print(f"Retry {attempt+1}/3: {e}")
```

---

## Deployment

### Docker Deployment

**Build Image:**
```bash
docker build -t pocketflow-app .
```

**Run Container:**
```bash
# GitHub repository
docker run -it --rm \
  -e GEMINI_API_KEY="your-key" \
  -v "$(pwd)/output_tutorials":/app/output \
  pocketflow-app --repo https://github.com/user/repo

# Local directory
docker run -it --rm \
  -e GEMINI_API_KEY="your-key" \
  -v "/path/to/codebase":/app/code_to_analyze \
  -v "$(pwd)/output_tutorials":/app/output \
  pocketflow-app --dir /app/code_to_analyze
```

**Multi-Platform Build:**
```bash
docker buildx build --platform linux/amd64,linux/arm64 -t pocketflow-app .
```

### Environment Variables

Required:
```bash
GEMINI_API_KEY=your-google-ai-studio-key
```

Optional:
```bash
GITHUB_TOKEN=ghp_xxxxx           # For private repos
GEMINI_PROJECT_ID=my-gcp-project # For Vertex AI
GEMINI_LOCATION=us-central1      # For Vertex AI
GEMINI_MODEL=gemini-2.5-pro-exp  # Override model
LOG_DIR=./custom_logs            # Custom log directory
```

### Production Considerations

**1. Rate Limiting:**
- Google Gemini: 60 requests/minute (free tier)
- Implement backoff: `time.sleep(1)` between LLM calls
- Use caching aggressively

**2. Error Monitoring:**
- Collect logs from `logs/` directory
- Monitor for repeated retries (indicates prompt issues)
- Track LLM costs via API dashboards

**3. Security:**
- Never commit API keys (use `.env`, secrets managers)
- Validate input URLs (prevent SSRF)
- Sanitize file paths (prevent directory traversal)

**4. Scaling:**
- Current: Single-threaded sequential processing
- Future: Parallelize node execution where possible
- Consider queuing system for web service (Celery, RabbitMQ)

---

## Quick Reference

### File Locations Cheat Sheet

| Need to... | File to Edit |
|-----------|--------------|
| Add CLI argument | `main.py` (argument parser) |
| Modify processing logic | `nodes.py` (specific node class) |
| Change LLM provider | `utils/call_llm.py` |
| Adjust file crawling | `utils/crawl_github_files.py` or `crawl_local_files.py` |
| Reorder nodes | `flow.py` |
| Update tutorial format | `nodes.py` (`CombineTutorial` node) |
| Change default patterns | `main.py` (DEFAULT_INCLUDE/EXCLUDE_PATTERNS) |
| View design spec | `docs/design.md` |

### Common Commands

```bash
# Development
python main.py --repo URL --include "*.py" --exclude "tests/*"
python utils/call_llm.py  # Test LLM setup
tail -f logs/llm_calls_*.log  # Monitor logs

# Testing (when implemented)
pytest tests/
pytest --cov=. --cov-report=html

# Docker
docker build -t pocketflow-app .
docker run -e GEMINI_API_KEY="..." pocketflow-app --repo URL

# Maintenance
rm llm_cache.json  # Clear cache
du -sh llm_cache.json  # Check cache size
ls -lh logs/  # Check log files
```

### Getting Help

- **Design Questions:** Read `docs/design.md` first
- **User Guide:** See `README.md`
- **Current Status:** See `UPDATES.md`
- **Community:** GitHub Discussions
- **Issues:** GitHub Issues

---

## Contributing Checklist

Before submitting a PR:

- [ ] Read `docs/design.md` to understand system architecture
- [ ] Update design doc if adding new nodes or changing flow
- [ ] Follow code conventions (PEP 8, type hints, docstrings)
- [ ] Add logging for key operations
- [ ] Test manually with small repository
- [ ] Update README.md if changing CLI interface
- [ ] Update this file (CLAUDE.md) if changing development workflows
- [ ] Check logs for errors: `tail logs/llm_calls_*.log`
- [ ] Verify output quality in `output/` directory

**Future (when test suite exists):**
- [ ] Add tests for new functionality
- [ ] Ensure all tests pass: `pytest`
- [ ] Check coverage: `pytest --cov=.`

---

## Appendix: Key Code Snippets

### A1: Minimal Node Template

```python
from pocketflow import Node

class MyNode(Node):
    """One-line description of what this node does."""

    def __init__(self, max_retries=3, wait=10):
        super().__init__(max_retries=max_retries, wait=wait)

    def prep(self, shared: dict):
        """Read inputs from shared state."""
        input_data = shared.get("my_input", [])
        return {"data": input_data}

    def exec(self, prep_result):
        """Process data (idempotent, no side effects)."""
        processed = [x.upper() for x in prep_result["data"]]
        return processed

    def post(self, shared, prep_result, exec_result):
        """Write outputs to shared state."""
        shared["my_output"] = exec_result
```

### A2: LLM Calling Pattern

```python
from utils.call_llm import call_llm
import yaml

def exec(self, prep_result):
    # Build prompt
    prompt = f"""
Analyze the following code:

{prep_result["code"]}

Output YAML:
- key1: value1
- key2: value2
"""

    # Call LLM
    response = call_llm(prompt, use_cache=shared["use_cache"])

    # Parse and validate
    try:
        parsed = yaml.safe_load(response)
        assert isinstance(parsed, list)
        return parsed
    except Exception as e:
        raise ValueError(f"LLM returned invalid YAML: {e}\n{response}")
```

### A3: Index-Based Lookup Helper

```python
def get_content_for_indices(files: List[Tuple[str, str]], indices: List[int], max_chars: int = 5000) -> str:
    """Get file contents for specified indices."""
    result = []
    for idx in indices:
        if 0 <= idx < len(files):
            path, content = files[idx]
            truncated = content[:max_chars]
            result.append(f"{idx} # {path}\n{truncated}\n")
    return "\n".join(result)
```

### A4: Mermaid Diagram Generation

```python
def _generate_mermaid_diagram(abstractions, relationships):
    """Generate Mermaid flowchart from relationships."""
    lines = ["```mermaid", "flowchart TD"]

    # Add nodes
    for i, abstraction in enumerate(abstractions):
        name = abstraction["name"].replace(" ", "_")
        lines.append(f"    {i}[{abstraction['name']}]")

    # Add edges
    for rel in relationships["details"]:
        from_idx = rel["from"]
        to_idx = rel["to"]
        label = rel["label"]
        lines.append(f"    {from_idx} -->|{label}| {to_idx}")

    lines.append("```")
    return "\n".join(lines)
```

---

**End of CLAUDE.md**

*This document is maintained by the project team. Last updated: 2025-11-17*
*For questions or improvements, open a GitHub issue or discussion.*
