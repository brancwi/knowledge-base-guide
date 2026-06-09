# Tools Reference

Complete list of 60+ MCP tools available on the Knowledge Base server.

## Search Tools (use these constantly)

| Tool | Description | Example |
|------|-------------|---------|
| `search_knowledge` | Hybrid search (semantic + graph) | `search_knowledge(query="auth flow")` |
| `agentic_search` | Multi-hop reasoning search | `agentic_search(query="complex question")` |
| `smart_context` | Multi-source context analysis | `smart_context(query="topic")` |
| `search_code` | Search in code files | `search_code(query="function_name")` |
| `search_code_by_symbol` | Find by function/class name | `search_code_by_symbol(symbol_name="authenticate")` |
| `search_decisions` | Find architecture decisions | `search_decisions(query="auth")` |
| `search_errors` | Find documented errors | `search_errors(query="timeout")` |
| `search_epics` | Find project epics | `search_epics(query="feature")` |

## Context Tools

| Tool | Description | Example |
|------|-------------|---------|
| `get_initial_context` | Load project context (REQUIRED) | `get_initial_context()` |
| `get_context` | Full entity context | `get_context(entity_id="doc-001")` |
| `get_decision_context` | Decision + reasoning | `get_decision_context(decision_id="dec-001")` |
| `get_error_solution` | Error + fix | `get_error_solution(error_id="err-001")` |
| `get_entity_relationships` | Entity neighborhood | `get_entity_relationships(entity_id="doc-001")` |
| `get_neighborhood_summary` | Summarized neighborhood | `get_neighborhood_summary(entity_id="doc-001")` |
| `query_graph` | Custom Cypher queries | `query_graph(cypher_query="MATCH (n) RETURN n LIMIT 10")` |

## Create Tools

| Tool | Description | Example |
|------|-------------|---------|
| `create_project` | Create project (public) | `create_project(project_id="proj", name="My App")` |
| `create_document` | Create KB document | `create_document(title="Guide", doc_type="GUIDE", content="...")` |
| `create_decision` | Document decision | `create_decision(decision_id="dec-001", title="Choice", reasoning={...})` |
| `create_error` | Document error | `create_error(error_id="err-001", title="Bug", solution={...})` |
| `create_api` | Document API endpoint | `create_api(api_id="api-001", title="Users", method="GET", path="/users")` |
| `create_epic` | Create epic | `create_epic(epic_id="EPIC-001", title="Feature")` |
| `create_story` | Create user story | `create_story(story_id="STORY-001", title="Login", epic_id="EPIC-001")` |
| `create_task` | Create task | `create_task(task_id="TASK-001", title="Implement")` |
| `bulk_import` | Import multiple docs | `bulk_import(documents=[...])` |

## Update Tools

| Tool | Description | Example |
|------|-------------|---------|
| `update_document` | Update document | `update_document(document_id="doc-001", content="...")` |
| `update_decision` | Change decision status | `update_decision(decision_id="dec-001", status="APPROVED")` |
| `update_error` | Update error status | `update_error(error_id="err-001", status="RESOLVED")` |
| `update_epic` | Update epic | `update_epic(epic_id="EPIC-001", status="IN_PROGRESS")` |
| `update_story` | Update story | `update_story(story_id="STORY-001", status="DONE")` |
| `update_task_status` | Update task status | `update_task_status(task_id="TASK-001", status="DONE")` |

## Delete Tools

| Tool | Description | Example |
|------|-------------|---------|
| `delete_document` | Archive document | `delete_document(document_id="doc-001")` |
| `delete_epic` | Delete epic + cascade | `delete_epic(epic_id="EPIC-001", cascade=True)` |
| `delete_project` | Delete project | `delete_project(project_id="proj", confirm=True)` |

## Linking Tools

| Tool | Description | Example |
|------|-------------|---------|
| `link_entities` | Create relationship | `link_entities(source_id="a", target_id="b", relationship="IMPLEMENTS")` |
| `auto_link_entities` | Auto-discover relationships | `auto_link_entities(min_confidence=0.8)` |
| `find_hidden_links` | Discover implicit connections | `find_hidden_links(entity_id="doc-001")` |

## Project Management

| Tool | Description | Example |
|------|-------------|---------|
| `list_projects` | List all projects | `list_projects()` |
| `get_project_stats` | Project statistics | `get_project_stats(project_id="proj")` |
| `get_project_rules` | Get rules | `get_project_rules(project_id="proj")` |
| `add_project_rule` | Add rule | `add_project_rule(category="coding", text="Use type hints")` |
| `list_epics` | List epics | `list_epics(status="IN_PROGRESS")` |
| `get_epic_progress` | Epic progress | `get_epic_progress(epic_id="EPIC-001")` |
| `list_stories` | List stories | `list_stories(epic_id="EPIC-001")` |
| `list_tasks` | List tasks | `list_tasks(status="TODO")` |
| `get_project_metrics` | Project KPIs | `get_project_metrics()` |

## Auth Tools

| Tool | Description | Example |
|------|-------------|---------|
| `get_user_info` | Current user profile | `get_user_info()` |
| `check_permission` | Check permission | `check_permission(permission="read")` |

## Issue Reporting

| Tool | Description | Example |
|------|-------------|---------|
| `report_issue` | Report error from any tool | `report_issue(tool_name="search_knowledge", error_message="timeout")` |

## Advanced

| Tool | Description | Example |
|------|-------------|---------|
| `index_files_batch` | Index source code | `index_files_batch(files=["src/main.py"])` |
| `extract_entities` | Extract entities | `extract_entities(text="...")` |
| `compress_text` | Compress text | `compress_text(text="...", ratio=0.5)` |
| `rerank_results` | Rerank results | `rerank_results(query="...", results=[...])` |
| `embedding_config` | Configure embeddings | `embedding_config(action="status")` |

## Response Format

All tools return a standardized envelope:
```json
{
  "success": true,
  "data": { ... },
  "text": "Human readable summary"
}
```

Errors:
```json
{
  "success": false,
  "error": { "message": "...", "code": "..." }
}
```
