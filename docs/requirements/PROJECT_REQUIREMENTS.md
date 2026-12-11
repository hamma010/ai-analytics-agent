# AI Analytics Agent – Software Requirements Specification

**Project:** AI Analytics Agent  
**Version:** 0.2.0  
**Status:** Under Review  
**Product Type:** AI-powered Data Analytics Platform  
**Primary Domain:** Smart Water Management

---

## 1. Project Vision

AI Analytics Agent is an AI-powered analytics platform that enables business users to interact with relational databases using natural language.

The platform uses Large Language Models (LLMs) and an agent orchestration framework to translate business questions into SQL queries, validate and execute them securely, interpret results, and generate visualizations.

The initial implementation will use the Smart Water Data Platform PostgreSQL database.

## 2. Business Objectives

- Make structured data accessible to non-technical users.
- Reduce manual SQL development.
- Automate business intelligence workflows.
- Provide reliable and explainable analytical insights.
- Demonstrate a production-oriented integration of Data Engineering and Generative AI.

## 3. Target Users

**Business Analysts**
- Ask analytical questions without writing SQL.
- Explore operational data.
- Generate reports.

**Operations Managers**
- Monitor pumping station performance.
- Analyze water flow and pressure.
- Understand energy consumption.

**Data Engineers**
- Inspect generated SQL.
- Verify data lineage and execution.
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
| FR-08 | Generate visualizations. | Must |
| FR-09 | Maintain conversational context. | Should |
| FR-10 | Log agent execution steps. | Must |
| FR-11 | Handle invalid or ambiguous questions. | Must |
| FR-12 | Allow users to inspect generated SQL. | Must |

## 5. Non-Functional Requirements

**NFR-01 – Security**
- Use dedicated read-only database credentials.
- Reject unauthorized SQL statements.
- Prevent multiple-statement execution.
- Protect credentials using environment variables.
- Apply query timeouts and result-size limits.

**NFR-02 – Reliability**
- Handle LLM and database errors gracefully.
- Implement bounded retry mechanisms.
- Never present failed queries as successful results.

**NFR-03 – Maintainability**
- Follow modular architecture.
- Apply separation of concerns.
- Use type hints and structured configuration.
- Maintain automated tests.

**NFR-04 – Performance**
- Target a response time below 15 seconds for simple analytical questions under normal conditions.
- Measure LLM latency, database execution time and total response time separately.
- Enforce configurable query timeouts.

**NFR-05 – Observability**
- Implement structured application logging.
- Track agent execution steps.
- Monitor token usage and LLM costs.
- Record SQL execution status without exposing secrets.

## 6. AI Agent Workflow

The initial agent workflow will consist of:

1. User Input
2. Question Understanding
3. Schema Retrieval
4. SQL Generation
5. SQL Validation
6. SQL Execution
7. Results Analysis
8. Visualization Generation
9. Final Response

The workflow will be orchestrated using LangGraph.

The agent must be able to stop execution when a query is invalid, unsafe or cannot be generated reliably.

## 7. Database Requirements

**Initial database:** Smart Water PostgreSQL database.

Expected business entities include:

- Pumping stations.
- Sensor readings.
- Energy consumption.
- Equipment operational status.

The exact schema, relationships and constraints must be verified during database discovery.

The AI Agent will use a separate database account with read-only permissions.

## 8. Security Requirements

- Only SELECT statements are permitted.
- Reject INSERT, UPDATE, DELETE, DROP, ALTER, TRUNCATE and other write operations.
- Reject multiple SQL statements.
- Restrict access to approved schemas and tables.
- Enforce maximum execution time.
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

Evaluation metrics will include:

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
3. Valid SQL queries are generated.
4. Unsafe queries are rejected.
5. Authorized queries execute successfully.
6. Query results are interpreted correctly.
7. At least one chart type is generated.
8. Errors are handled without crashing the application.
9. Automated tests cover the principal workflow.
10. The application can run using documented setup instructions.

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

**Included in MVP**
- PostgreSQL connectivity.
- Natural language to SQL.
- Secure query execution.
- Result interpretation.
- Basic visualizations.
- Conversational interface.
- Automated testing.

**Future enhancements**
- Multi-agent orchestration.
- Forecasting and anomaly detection.
- Additional database connectors.
- Advanced semantic search.
- User authentication and role-based access.
- Production monitoring and cloud deployment.

## 13. Assumptions and Constraints

- The Smart Water PostgreSQL database will be available.
- The initial dataset will be suitable for analytical demonstrations.
- An LLM API key will be configured through environment variables.
- The first release will target a single database.
- The system will not modify source data.
- Performance targets are provisional and will be validated through testing.

---

**Document owner:** AI Engineering Team  
**Review status:** Pending technical approval  
**Version:** 0.2.0