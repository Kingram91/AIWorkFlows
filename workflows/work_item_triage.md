# Workflow: Work Item Triage

## Objective
Parse and fully understand the work item before any code is touched. Surface ambiguities early.

## Steps

### 1. Classify the Work Item
Identify which type this is:
- **Bug** — something is broken or behaving incorrectly
- **Feature** — new capability being added
- **Refactor** — existing behavior preserved, internal structure improved
- **Task** — configuration, infrastructure, tooling, or process work

### 2. Extract Key Information
Pull out:
- **What** — the explicit requirement or problem statement
- **Why** — the business or technical reason driving it
- **Who** — the affected users, systems, or consumers
- **Acceptance Criteria** — what "done" looks like; if not stated, derive it from context and confirm with user
- **Constraints** — deadlines, compatibility requirements, performance targets, security requirements

### 3. Identify Scope Boundaries
- What is explicitly in scope
- What is explicitly out of scope
- What might creep in — flag any YAGNI risks

### 4. Flag Ambiguities
List any questions that must be answered before design begins. Ask them now. Do not proceed with assumptions on ambiguous requirements.

### 5. Confirm Understanding
Summarize the work item back to the user in your own words:
- One sentence on the problem/goal
- Bullet list of acceptance criteria
- Any open questions

Wait for the user to confirm before moving to Phase 2.
