# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Python package implementing document-related tools (conversion/processing), exposed through an MCP server so AI assistants can call them.

## Commands

```bash
# Create venv and install in editable mode
uv venv
source .venv/bin/activate
uv pip install -e .

# Run the MCP server
uv run main.py

# Run all tests
uv run pytest

# Run a single test
uv run pytest tests/test_document.py::TestBinaryDocumentToMarkdown::test_binary_document_to_markdown_with_docx
```

## Architecture

- `main.py` creates the `FastMCP` server instance and registers tool functions with `mcp.tool()(fn)`. This is the single entry point that wires together everything under `tools/`.
- `tools/` contains plain Python functions, one concern per module (e.g. `math.py`, `document.py`). These are not MCP-aware themselves — `main.py` is what exposes them as MCP tools.
- `tools/document.py` wraps `markitdown` (`MarkItDown`) to convert binary document data (DOCX, PDF, etc.) into markdown text, given raw bytes and a file type/extension via `StreamInfo`.
- `tests/fixtures/` holds binary sample documents (e.g. `mcp_docs.docx`, `mcp_docs.pdf`) used by tests that exercise real conversion rather than mocking `markitdown`.

## Defining MCP tools

Tools are plain Python functions registered with the server via:

```python
mcp.tool()(my_function)
```

Tool descriptions (the function's docstring) should:

- Begin with a one-line summary
- Provide a detailed explanation of functionality
- Explain when to use (and not use) the tool
- Include usage examples with expected input/output

Parameters should use `Field` from `pydantic` for their descriptions:

```python
from pydantic import Field

def my_tool(
    param1: str = Field(description="Detailed description of this parameter"),
    param2: int = Field(description="Explain what this parameter does")
) -> ReturnType:
    """Comprehensive docstring here"""
    # Implementation
```

`tools/math.py:add` follows this pattern end-to-end (summary, explanation, when to use, doctest-style examples, `Field`-described params) and is the reference example to copy when adding a new tool.
