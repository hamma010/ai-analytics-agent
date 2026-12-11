# AI Analytics Agent – Software Requirements Specification

**Project:** AI Analytics Agent
**Version:** 0.3.0
**Status:** Technically Reviewed – Pending GitHub Approval
**Product:** AI-powered Data Analytics Platform
**Primary Domain:** Smart Water Management

## 1. Project Vision

AI Analytics Agent is an AI-powered analytics platform that enables business users to interact with relational databases using natural language.

The platform uses Large Language Models (LLMs) and LangGraph to translate business questions into SQL queries, validate and execute them securely, interpret results, and generate visualizations.

The initial implementation will use the Smart Water Data Platform PostgreSQL database.

## 2. Business Objectives

- Make structured data accessible to non-technical users.
- Reduce manual SQL development.
- Automate analytical workflows.
- Provide reliable and explainable data insights.
- Demonstrate the integration of Data Engineering and Generative AI.

## 3. Target Users

**Business Analysts**
- Ask analytical questions without writing SQL.
- Explore operational data.
- Generate analytical reports.

**Operations Managers**
- Monitor pumping station performance.
- Analyze water flow, pressure and energy consumption.
- Understand operational trends.

**Data Engineers**
- Inspect generated SQL.
- Verify database access and execution.
- Monitor agent performance.

## 4. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Accept natural language questions. | Must |
| FR-02 | Retrieve relevant database schema metadata. | Must |
| FR-03 | Generate SQL using an LLM. | Must |
| FR-04 | Validate SQL before execution. | Must |
| FR-05 | Execute authorized read-only queries. | Must |
| FR-06 | Return structured query results. | Must |
| FR-07 | Interpret results using an LLM. | Must |
| FR-08 | Generate data visualizations. | Must |
| FR-09 | Maintain short-term conversation context. | Must |
| FR-10 | Log agent execution steps. | Must |
| FR-11 | Detect ambiguous or unsupported questions. | Must |
| FR-12 | Display generated SQL in an expandable interface section. | Must |
| FR-13 | Retry recoverable SQL errors with a bounded retry policy. | Must |

## 5. Non-Functional Requirements

### NFR-01 – Security
- Use dedicated read-only database credentials.
- Reject unauthorized SQL statements.
- Reject multiple SQL statements.
- Restrict access to approved schemas and tables.
- Protect credentials using environment variables.
- Apply query timeouts and result-size limits.

### NFR-02 – Reliability
- Handle LLM and database errors gracefully.
- Implement bounded SQL correction attempts.
- Never present failed queries as successful results.
- Never retry rejected security violations.

### NFR-03 – Maintainability
- Follow modular architecture.
- Apply separation of concerns.
- Use Python type hints and structured configuration.
- Maintain automated tests.

### NFR-04 – Performance
- Target a response time below 15 seconds for simple analytical questions under normal conditions.
- Apply a configurable 10-second database statement timeout initially.
- Limit returned query results to 1,000 rows initially.
- Measure LLM latency, database execution time and total response time separately.

### NFR-05 – Observability
- Implement structured application logging.
- Track agent execution steps.
- Monitor token usage and LLM costs.
- Record SQL execution status without exposing secrets.

## 6. AI Agent Workflow

The initial agent workflow will consist of:

1. User Input
2. Question Understanding
3. Ambiguity Detection
4. Schema Retrieval
5. SQL Generation
6. SQL Validation
7. SQL Execution
8. Results Analysis
9. Visualization Generation
10. Final Response

The workflow will be orchestrated using LangGraph.

### 6.1 Ambiguity Handling

When a question has multiple materially different interpretations, the agent must ask the user for clarification before generating SQL.

The agent must not silently assume a business definition that could change the analytical result.

### 6.2 SQL Visibility

Generated SQL will be displayed in an expandable interface section.

Users will be able to inspect the query used to produce their analytical results.

### 6.3 SQL Error Handling

- Allow an initial SQL execution attempt.
- For recoverable SQL errors, allow up to two correction retries.
- Total execution attempts must not exceed three.
- Pass relevant error information to the SQL correction workflow.
- Revalidate every corrected query before execution.
- Never retry security violations.
- Explain the error when the retry limit is reached.

### 6.4 Conversation Memory

The MVP will use short-term, session-scoped conversation memory.

The agent must resolve references to previous questions when sufficient context is available.

Conversation context must not be shared across unrelated user sessions.

Long-term persistent memory is outside the initial MVP scope.

## 7. Database Requirements

Initial database: Smart Water PostgreSQL database.

Expected entities include:

- Pumping stations.
- Sensor readings.
- Energy consumption.
- Equipment operational status.

The exact schema, relationships and constraints must be verified during database discovery.

The AI Agent will use a separate database account with read-only permissions.

## 8. Security Requirements

- Only authorized SELECT queries are permitted.
- Reject INSERT, UPDATE, DELETE, DROP, ALTER, TRUNCATE and other write operations.
- Reject multiple SQL statements.
- Restrict access to approved schemas and tables.
- Enforce query execution timeouts.
- Enforce maximum returned rows.
- Protect against SQL injection and prompt injection.
- Treat database contents as untrusted data.
- Never expose database credentials or API keys.
- Do not allow the LLM to bypass application security controls.

SQL validation must use structured SQL parsing and database-level permissions, not LLM judgment alone.

## 9. AI Evaluation Requirements

The project must include a benchmark dataset containing:

- Natural language questions.
- Expected SQL queries.
- Expected result characteristics.
- Difficulty levels.
- Expected behavior for invalid or ambiguous questions.

Evaluation metrics:

- SQL execution accuracy.
- Result correctness.
- SQL validation accuracy.
- Agent task completion rate.
- Response latency.
- Token consumption and cost.

## 10. MVP Acceptance Criteria

The MVP will be accepted when:

1. Users can submit natural language questions.
2. The agent retrieves relevant database schema information.
3. Ambiguous questions trigger clarification.
4. Valid SQL queries are generated.
5. Unsafe queries are rejected before execution.
6. Authorized queries execute successfully.
7. Recoverable SQL errors follow the bounded retry policy.
8. Query results are interpreted correctly.
9. Generated SQL is inspectable by users.
10. At least one chart type is generated.
11. Conversation context is maintained within a session.
12. Automated tests cover the principal workflow.
13. The application can run using documented setup instructions.

## 11. Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python 3.12 |
| Agent orchestration | LangGraph |
| LLM | OpenAI API |
| Backend | FastAPI |
| Database | PostgreSQL |
| Database toolkit | SQLAlchemy |
| Data validation | Pydantic |
| SQL parsing | SQLGlot |
| Frontend | Streamlit |
| Testing | Pytest |
| Code quality | Ruff |
| Containerization | Docker |
| CI/CD | GitHub Actions |

## 12. Project Scope

### Included in MVP
- PostgreSQL connectivity.
- Natural language to SQL.
- Schema retrieval.
- Secure query execution.
- Result interpretation.
- Basic visualizations.
- Session-scoped conversation memory.
- Automated testing.

### Future enhancements
- Multi-agent orchestration.
- Forecasting and anomaly detection.
- Additional database connectors.
- Advanced semantic search.
- User authentication and role-based access.
- Production monitoring and cloud deployment.

## 13. Initial Technical Constraints

- Python 3.12 runtime.
- One PostgreSQL database in the first release.
- Smart Water dataset as the initial analytical domain.
- LLM API key configured through environment variables.
- Separate read-only database credentials.
- Initial SQL timeout of 10 seconds.
- Initial result limit of 1,000 rows.
- Maximum of three total SQL execution attempts, including the initial attempt.

## 14. Approval Status

**Requirements review:** Technically reviewed.

**Architecture decisions:** Five decisions approved.

**Next action:** Publish the revised requirements and architecture decision record through GitHub.

**Document owner:** AI Engineering Team.
