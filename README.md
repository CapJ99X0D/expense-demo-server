# Expense Demo Server

A lightweight Model Context Protocol (MCP) server for recording and summarizing expenses. It is built with FastMCP and SQLite.

## Tools and resource

- `add_expense` records a dated expense with category, optional subcategory, and note.
- `list_expenses` returns entries in a date range.
- `summarize` totals expenses by category, optionally filtered to one category.
- `expense://categories` exposes the category list from `categories.json`.

## Run locally

1. Install Python and `uv`.
2. Clone this repository.
3. Install dependencies with `uv sync`.
4. Start the MCP server with `uv run python main.py`.

The server creates `expenses.db` locally when started. Personal expense data, generated databases, virtual environments, and credentials should stay out of version control.
