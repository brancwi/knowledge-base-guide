# Example Scenarios

Complete workflows showing how to use knowledge_base tools together.

## Scenario 1: Implementing a Feature

```python
# Step 1: Load context
get_initial_context()

# Step 2: Search for existing work
search_knowledge(query="user authentication")
search_decisions(query="authentication")

# Step 3: Check if already documented
search_knowledge(query="JWT refresh token flow")

# Step 4: If implementing new auth, document the decision first
create_decision(
    decision_id="dec-auth-jwt-001",
    title="JWT with Refresh Token Rotation",
    description="Implement JWT access tokens with rotating refresh tokens",
    reasoning={
        "constraints": ["stateless", "distributed"],
        "alternatives": ["session-based", "opaque tokens"],
        "tradeoffs": ["no server state", "token size", "revocation complexity"]
    },
    status="APPROVED"
)

# Step 5: Create epic + story + task
create_epic(epic_id="EPIC-AUTH-001", title="JWT Authentication")
create_story(story_id="STORY-AUTH-001", title="Implement JWT tokens", epic_id="EPIC-AUTH-001")
create_task(task_id="TASK-AUTH-001", title="Create token endpoint", story_id="STORY-AUTH-001")

# Step 6: Implement (search as needed during implementation)
search_knowledge(query="FastAPI dependency injection")

# Step 7: Document the result
update_task_status(task_id="TASK-AUTH-001", status="DONE")
update_document(document_id="doc-auth-guide", content="Updated implementation details...")

# Step 8: Link related entities
link_entities(source_id="dec-auth-jwt-001", target_id="api-auth-001", relationship="IMPLEMENTED_BY")
auto_link_entities(min_confidence=0.8)
```

## Scenario 2: Debugging an Error

```python
# Step 0: Report the error IMMEDIATELY
report_issue(
    tool_name="search_knowledge",
    error_message="Connection refused to Qdrant",
    context="Trying to search for authentication docs",
    arguments={"query": "auth", "search_type": "hybrid"},
    severity="HIGH"
)

# Step 1: Search for the error
search_errors(query="timeout connection refused")

# Step 2: If found, get the solution
get_error_solution(error_id="err-timeout-001")

# Step 3: If not found, document it
create_error(
    error_id="err-db-timeout-001",
    title="PostgreSQL connection timeout under load",
    description="When >100 concurrent connections, queries timeout after 30s",
    solution={
        "root_cause": "Connection pool exhaustion",
        "fix": "Increase pool size + add connection retry logic",
        "code_changes": "Update database.py pool_size from 5 to 20"
    },
    status="OPEN"
)

# Step 4: Create a fix task
create_task(task_id="TASK-FIX-001", title="Fix DB connection timeout")

# Step 5: After fixing, update
update_error(error_id="err-db-timeout-001", status="RESOLVED")
update_task_status(task_id="TASK-FIX-001", status="DONE")
```

## Scenario 3: Exploring Unknown Code

```python
# Step 1: Search documentation
search_knowledge(query="payment processing flow")

# Step 2: Find related code
search_code(query="process_payment")
search_code_by_symbol(symbol_name="PaymentProcessor")

# Step 3: Get entity context
get_context(entity_id="api-payment-001")

# Step 4: Explore relationships
get_entity_relationships(entity_id="api-payment-001")

# Step 5: Deep dive with graph query
query_graph(cypher="""
    MATCH (api:API)-[r]->(dec:DECISION)
    WHERE api.project_id = 'my-project'
    RETURN api.title, type(r), dec.title
""")
```

## Scenario 4: Knowledge Maintenance

```python
# Step 1: Check what exists
search_knowledge(query="", filters={"doc_type": "DOCUMENT"})
list_epics(status="IN_PROGRESS")

# Step 2: Find stale content
search_knowledge(query="deprecated API")
search_decisions(query="old architecture")

# Step 3: Update outdated docs
update_document(document_id="doc-api-v1", content="Updated: this API is deprecated...")
update_decision(decision_id="dec-arch-001", status="SUPERSEDED")

# Step 4: Discover hidden connections
find_hidden_links(entity_id="doc-api-v1")
auto_link_entities(min_confidence=0.7, auto_create=True)
```

## Scenario 5: Onboarding a New Agent

```python
# Step 1: Load full context
get_initial_context()

# Step 2: Understand the project
search_knowledge(query="project overview")
get_project_stats(project_id="my-project")
get_project_rules(project_id="my-project")

# Step 3: Explore active work
list_epics(status="IN_PROGRESS")
list_tasks(status="TODO")

# Step 4: Understand key decisions
search_decisions(query="architecture")
search_decisions(query="technology stack")

# Step 5: Get familiar with APIs
search_knowledge(query="API endpoints")
```
