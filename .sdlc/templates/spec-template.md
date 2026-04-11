# Feature: <feature-name>

> **Status:** Draft | Review | Approved
> **Author:** <name>
> **Date:** YYYY-MM-DD
> **Related Issues:** #

---

## 1. Problem Statement

### 1.1 User Problem
<!-- What pain point or need does this feature address? -->

### 1.2 Business Impact
<!-- Why does this matter? Quantify if possible. -->

### 1.3 Success Criteria
<!-- Measurable outcomes. Example: "Reduce search-related support tickets by 35%" -->

- [ ] <metric 1>
- [ ] <metric 2>

---

## 2. User Stories & Acceptance Criteria

### Story 1: <title>

**As a** <role>,
**I want** <action/functionality>,
**so that** <benefit/outcome>.

#### Acceptance Criteria

- **Given** <context/state>,
  **When** <action/event>,
  **Then** <expected result>.

- **Given** <context/state>,
  **When** <action/event>,
  **Then** <expected result>.

### Story 2: <title>

**As a** <role>,
**I want** <action/functionality>,
**so that** <benefit/outcome>.

#### Acceptance Criteria

- **Given** <context/state>,
  **When** <action/event>,
  **Then** <expected result>.

---

## 3. Functional Requirements

### 3.1 Core Behaviors

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1 | <description> | Must / Should / Could |
| FR-2 | <description> | Must / Should / Could |

### 3.2 Edge Cases

- <edge case 1: e.g., empty input, max limit>
- <edge case 2: e.g., concurrent access>

### 3.3 Error Handling

| Scenario | Expected Behavior |
|----------|-------------------|
| <error condition> | <how system responds> |
| <error condition> | <how system responds> |

---

## 4. Non-Functional Requirements

### 4.1 Performance

- Response time: <e.g., < 500ms for API calls>
- Throughput: <e.g., handle 100 req/s>

### 4.2 Security

- <e.g., input validation, auth requirements, data encryption>

### 4.3 Constraints

- Platform: <e.g., Deno runtime, Node.js compatibility>
- Dependencies: <list any>
- Compatibility: <list any>
- Integration: <e.g., must work with existing auth system>

---

## 5. Boundaries

### [ALLOW] Always Do

- <e.g., Run tests before commits>
- <e.g., Follow naming conventions in AGENTS.md>

### [CAUTION] Ask First

- <e.g., Modifying database schemas>
- <e.g., Adding new dependencies>

### [FORBID] Never Do

- <e.g., Commit secrets or API keys>
- <e.g., Edit node_modules/ or vendor/>

---

## 6. Verification

### 6.1 Test Plan

| Requirement | Test Method | Status |
|-------------|-------------|--------|
| FR-1 | <unit test / integration test / manual> | Pending |
| FR-2 | <unit test / integration test / manual> | Pending |

### 6.2 Acceptance Checklist

- [ ] All user stories implemented
- [ ] All acceptance criteria met
- [ ] Edge cases handled
- [ ] Error responses match spec
- [ ] Performance targets achieved
- [ ] Tests pass with required coverage
- [ ] No boundary violations

---

## 7. Out of Scope

<!-- Explicitly list what this feature does NOT cover to prevent scope creep -->

- <item 1>
- <item 2>

---

## 8. Change Log

<!-- Track every change to this spec after initial creation. Keeps spec as a living document. -->

| Date | Version | Changed By | Change Summary | Reason | Affected Sections |
|------|---------|------------|----------------|--------|-------------------|
| YYYY-MM-DD | v1.0 | <author> | Initial spec | — | All |
| | | | | | |

### Change Rules

1. **Every change must be logged** — no silent edits
2. **Version format:** `v{major}.{minor}` — bump major for scope change, minor for clarification
3. **Reason must be explicit** — e.g., "User feedback", "Tech constraint discovered", "PM request"
4. **Affected sections must reference IDs** — e.g., "FR-3, AC-2, §4.1"
5. **Never delete old entries** — append only, history is audit trail

### Change Types

| Type | When to Use | Version Bump |
|------|-------------|--------------|
| **Clarification** | Ambiguous requirement made explicit | Minor |
| **Addition** | New requirement or acceptance criteria | Minor |
| **Removal** | Requirement explicitly dropped | Major |
| **Scope Change** | Feature boundaries expanded or reduced | Major |
| **Correction** | Factual error fixed | Minor |
