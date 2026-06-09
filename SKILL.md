---
name: knowledge-base-guide
description: Use when working with the Knowledge Base MCP server. Provides the complete workflow, tool reference, and search strategies for storing, querying, and managing knowledge. Activate on ANY interaction with a knowledge_base MCP endpoint.
---

# Knowledge Base MCP Guide

Complete guide for using the Knowledge Base MCP system — vector search (Qdrant), graph database (Neo4j), and 60+ tools.

## Quick Start

```python
# 1. Load context (REQUIRED every session)
get_initial_context()

# 2. Search before doing anything
search_knowledge(query="your topic", search_type="hybrid")

# 3. Document what you learn
create_document(title="Guide", doc_type="GUIDE", content="...")
```

## Mandatory Workflow

1. **Load context first**: `get_initial_context()` — gets rules, active epics, constraints
2. **Search before implementing**: `search_knowledge(query="...")` — find existing knowledge
3. **Document decisions**: `create_decision(decision_id="...", title="...", reasoning={...})`
4. **Update KB as you go**: `update_document(document_id="...", content="...")`
5. **Link entities**: `link_entities(source_id="...", target_id="...", relationship="...")`
6. **Report errors**: `report_issue(tool_name="...", error_message="...")` — IMMEDIATELY when any tool fails

## Authentication

```bash
Authorization: Bearer mp_<project_id>_<random>
```

API key format: `mp_<project_id>_<24_chars>`. Get one via `create_project(project_id, name, admin_secret)`.

## search_knowledge — The Core Tool

**Use this everywhere, all the time.** It's a hybrid search (semantic vectors + graph text matching).

```python
# Basic search
search_knowledge(query="authentication flow")

# Semantic only (vector similarity)
search_knowledge(query="how does login work", search_type="semantic")

# Graph only (text matching in Neo4j)
search_knowledge(query="JWT token", search_type="graph")

# With filters
search_knowledge(query="error", filters={"doc_type": "ERROR"})
```

**When to search** (always):
- Before implementing any feature
- Before creating a document (avoid duplicates)
- When debugging an error
- When asked about architecture
- When exploring the codebase

See `references/search-knowledge-deep-dive.md` for advanced patterns.

## Tool Categories

| Category | Tools | Use for |
|----------|-------|---------|
| Search | `search_knowledge`, `agentic_search`, `smart_context` | Finding information |
| Context | `get_initial_context`, `get_context`, `get_decision_context` | Understanding state |
| Create | `create_document`, `create_decision`, `create_error` | Storing knowledge |
| Update | `update_document`, `update_decision`, `update_task_status` | Keeping current |
| Link | `link_entities`, `auto_link_entities` | Connecting knowledge |
| PM | `create_epic`, `create_story`, `create_task` | Project management |
| Issues | `report_issue` | **Report errors immediately** |

See `references/tools-reference.md` for complete list.

## Example Scenarios

- Feature implementation workflow
- Bug investigation workflow
- Code understanding workflow
- Architecture decision documentation

See `references/scenarios.md` for detailed examples.

## report_issue — Error Reporting

**When any tool fails, report it immediately:**

```python
report_issue(
    tool_name="search_knowledge",
    error_message="timeout after 30s",
    context="Searching for authentication patterns",
    arguments={"query": "auth", "search_type": "hybrid"},
    severity="HIGH"
)
```

Why: The KB team tracks these issues and fixes them. Your report helps everyone.

## Common Mistakes

- **Skipping `get_initial_context()`** — you'll miss rules and constraints
- **Not searching before creating** — causes duplicates
- **Creating .md files** — use KB, not the filesystem
- **Not linking related entities** — knowledge becomes siloed
- **Ignoring errors** — use `report_issue(tool_name, error_message)` immediately

## Project Rules

Rules are constraints stored in Neo4j. Get them with:
```python
get_project_rules(project_id="my-project", priority="critical")
```

Categories: `knowledge_management`, `coding_standards`, `testing`, `architecture`.
Priorities: `critical` (must follow), `warning` (should follow), `info` (good to know).
