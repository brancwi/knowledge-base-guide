# search_knowledge Deep Dive

The most important tool. Use it **constantly** — before every implementation, every decision, every documentation.

## Parameters

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `query` | str | required | Search text (natural language) |
| `search_type` | str | `"hybrid"` | `"hybrid"`, `"semantic"`, or `"graph"` |
| `limit` | int | `10` | Max results (1-100) |
| `filters` | dict | `null` | Filter by metadata |

## Search Types

### Hybrid (default)
Combines vector similarity (Qdrant) + text matching (Neo4j). Best for most queries.
```python
search_knowledge(query="how does authentication work")
```

### Semantic
Pure vector similarity. Good for conceptual queries where exact keywords don't match.
```python
search_knowledge(query="user access control patterns", search_type="semantic")
```

### Graph
Pure text matching in Neo4j. Good for exact terms, IDs, known names.
```python
search_knowledge(query="ERR_AUTH_001", search_type="graph")
```

## Filter Patterns

```python
# By document type
search_knowledge(query="auth", filters={"doc_type": "DECISION"})

# By tags
search_knowledge(query="deployment", filters={"tags": ["docker", "k8s"]})

# By date range
search_knowledge(query="migration", filters={"created_after": "2025-01-01"})
```

## When to Search (ALWAYS)

1. **Before implementing** — find existing patterns
2. **Before creating** — avoid duplicates
3. **When debugging** — find known errors
4. **When exploring** — understand architecture
5. **When asked about X** — search for X first
6. **After major changes** — verify consistency

## Response Structure

```json
{
  "results": [
    {
      "id": "doc-001",
      "title": "Auth Guide",
      "source": "document|decision|error|api|code",
      "score": 0.85,
      "content_preview": "First 200 chars..."
    }
  ],
  "total_count": 5,
  "query": "your search"
}
```

## Advanced: Agentic Search

For complex questions, use `agentic_search` — it does multi-hop reasoning:
```python
agentic_search(query="what are the trade-offs of our auth approach?")
```

## Advanced: Smart Context

For comprehensive analysis combining multiple sources:
```python
smart_context(query="analyze our testing strategy")
```

## Tips

- Use natural language — the semantic search understands meaning
- Be specific — "JWT token refresh flow" > "auth stuff"
- Search in the language of your docs (FR/EN)
- Combine with `get_context(entity_id)` for deep dives
- Use `get_entity_relationships(entity_id)` to explore connections
