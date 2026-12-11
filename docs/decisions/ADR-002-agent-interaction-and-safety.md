# ADR-002: Agent Interaction and SQL Safety Policies

**Status:** Accepted
**Date:** 2026-12-11
**Decision Owners:** AI Engineering Team
**Related Document:** PROJECT_REQUIREMENTS.md

## 1. Context

The AI Analytics Agent interacts with a PostgreSQL database through LLM-generated SQL queries.

The system must provide a transparent, reliable and secure experience while preventing ambiguous interpretations and unsafe database operations.

The following architectural decisions have been approved.

## 2. Decisions

### D-01: Ambiguous Questions

**Decision:** Ask the user for clarification.

The agent must not generate SQL when the business question has multiple materially different interpretations.

**Reason:** Prevent incorrect analytical results caused by unsupported assumptions.

### D-02: SQL Transparency

**Decision:** Display generated SQL inside an expandable interface section.

**Reason:** Improve transparency, debugging and user trust.

### D-03: SQL Error Recovery

**Decision:** Implement bounded SQL correction retries.

- One initial execution attempt.
- Maximum two correction retries.
- Maximum three total attempts.
- Every corrected query must pass SQL validation again.
- Security violations must never trigger retries.

**Reason:** Improve reliability while preventing uncontrolled execution loops.

### D-04: Conversation Memory

**Decision:** Implement short-term, session-scoped conversation memory.

**Reason:** Support follow-up questions while keeping the initial implementation simple and isolating user sessions.

### D-05: Expensive Query Protection

**Decision:** Apply SQL validation, database statement timeouts and maximum result-row limits.

Initial configuration:
- Database statement timeout: 10 seconds.
- Maximum returned rows: 1,000.
- Dedicated read-only database credentials.

**Reason:** Protect database resources and prevent unrestricted query execution.

## 3. Consequences

**Positive consequences**
- Better analytical reliability.
- Improved SQL transparency.
- Reduced risk of database modification.
- Controlled agent execution.
- Better conversational experience.

**Trade-offs**
- Clarification may require additional user interaction.
- SQL correction retries increase LLM costs.
- Result limits may require pagination for large analytical outputs.
- Session memory requires conversation-state management.

## 4. Implementation Notes

- Use LangGraph for workflow orchestration.
- Use SQLGlot for SQL parsing and validation.
- Enforce read-only permissions at PostgreSQL level.
- Use session-scoped state management.
- Record retries, execution duration and error categories.
- Never rely exclusively on LLM-generated safety judgments.

## 5. Review Conditions

These decisions must be revisited if:
- Additional database engines are introduced.
- Multi-user authentication is implemented.
- Long-term conversation memory is required.
- Production workload testing identifies different timeout or result limits.

**Final Status:** Accepted for MVP implementation.
