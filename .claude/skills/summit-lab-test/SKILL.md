---
name: summit-lab-test
description: Test Summit lab L817 exercises end-to-end using Playwright MCP. Validates Data Onboarding, SQL Data Prep, and Product Support Agent exercises in Adobe Experience Platform. Use when testing lab exercises, validating L817 steps, or running Summit lab QA.
argument-hint: [exercise-number or "all"]
---

# Summit Lab L817 — Test Runner

End-to-end testing of L817 ("Build the Agentic Enterprise") exercises using Playwright MCP. Tests Data Onboarding, SQL Data Prep, and Product Support Agent exercises.

## Credentials

```
Email:    L817-02@adobeeventlab.com
Password: Summit2026!
Base URL: https://experience.adobe.com/#/@experienceshowcase/ai-assistant/chat
```

## Usage

- `$ARGUMENTS` = `all` or empty → run all exercises 1–4 in sequence
- `$ARGUMENTS` = `1`, `2`, `3`, or `4` → run only that exercise
- `$ARGUMENTS` = `3a` or `3b` → run Exercise 3 Part A or Part B only

## Setup (always run first)

```
1. Fetch live exercise content — source of truth:
   WebFetch each page:
     https://adobelabs.dev/orchestrating-experiences/l817/   (overview)
     https://adobelabs.dev/orchestrating-experiences/l817/1  (through /4)
   Compare to steps below. Update selectors, prompts, field values if changed.
   Log differences in the final report.

2. Verify Playwright MCP is connected:
   Run a test browser_navigate call. If it fails, help troubleshoot before proceeding.

3. Log in to Adobe Experience Cloud:
   → Navigate to https://experience.adobe.com/#/@experienceshowcase/ai-assistant/chat
   → Enter email, click Continue
   → Select "Company or School Account"
   → Enter password, click Continue
   → Wait for AI Assistant chat interface to load
```

## Backend Configuration

**CRITICAL:** The AI Assistant must hit the correct AO backend for business context to work. Append these URL parameters:

```
?aoInstanceId=acp_ao_internal_summit_lab&aoChatBackend=1
```

**Base URL for all AI Assistant exercises:**

```
https://experience.adobe.com/#/@experienceshowcase/ai-assistant/chat?aoInstanceId=acp_ao_internal_summit_lab&aoChatBackend=1
```

---

## Exercise 1: Access Lab Environment and Validate Context

**Goal:** Login succeeds, context is set correctly, first prompt gets a response.

```
Actions:
1. Navigate to https://experience.adobe.com/#/@experienceshowcase/ai-assistant/chat
2. Complete login (see Setup step 3)
3. Click the context window icon near the bottom of the interface
4. Verify/set:
   - Documentation Source: Experience Platform
   - Sandbox: Prod - L817 - Summit 2026 (VA7)
   - Data view: L817 - Summit 2026
5. Click "Set context"
6. Type "Hi AI Assistant" and press Enter
7. Wait for a response

Validation:
✓ PASS if: AI Assistant chat interface loads, context values confirmed, response received
✗ FAIL if: Login fails, context panel missing/unresponsive, no response within 60s
```

---

## Exercise 2: Data Onboarding

**Goal:** Complete all 5 onboarding stages: Source → Data Quality → Semantic Enrichment → Schema Mapping → Ingestion.

```
Actions:
Step 1 – Trigger agent:
1. Start a new conversation in AI Assistant
2. Type: "Help me onboard data to AEP" → Send
3. Wait for plan to appear
4. Type "Proceed" or "Yes" → Send

Step 2 – File selection:
5. Click "Review" button when it appears
6. Accept terms
7. Select source: Amazon S3
8. Navigate: Data onboarding → mapping demo → demo_132_retail_100
9. Click Save

Step 3 – Data Quality Assessment:
10. Type "Proceed" or "Yes" when asked → Send
11. Wait for Data Quality Analysis Report
12. Review report (optional field edits)
13. Click Save

Step 4 – Semantic Enrichment:
14. Type "Proceed" or "Yes" → Send
15. WAIT: This is a long-running task (60–180s). Use polling loop.
16. When Semantic Enrichment Results Summary appears:
    - Review titles and descriptions
    - Click Save

Step 5 – Schema Mapping and Generation:
17. Type "Proceed" or "Yes" → Send
18. WAIT: Long-running task. Agent recommends XDM base class.
19. When field mappings are ready:
    - Review mappings
    - Optionally preview schema
    - Click Save

Validation:
✓ PASS if: All 5 stages complete, final confirmation that dataset is onboarded into AEP
✗ FAIL if: Any stage errors out unrecoverably, file not found, Save is unresponsive
⚠ NOTE: Key identity fields must be mapped — verify this in Schema Mapping stage
```

---

## Exercise 3: SQL Data Prep

### Part A – Identify Lapsed Customers

**Goal:** Generate SQL to find customers with no purchase in 90 days, save and schedule it.

```
Actions:
1. Start new conversation in AI Assistant
2. Type: "Hi AI Assistant!" → Send
3. Type: "Could you please help me write SQL for data curation?" → Send
4. When plan appears, type "Proceed" → Send
5. Type: "luma_profiles, luma_orders" → Send
6. Type "Proceed" → Send
7. Type: "I want to identify customers who have purchased before but have not made any purchase in the last 90 days." → Send
8. Wait for SQL generation
9. Review the generated SQL — confirm it:
   - Joins luma_profiles with luma_orders
   - Calculates most recent purchase date per customer
   - Filters customers with last purchase > 90 days ago
10. Type: "Yes, execute to show preview" → Send
11. If asked to confirm parameters, type "Yes, Proceed" → Send
12. Review preview results
13. Type: "Looks good" → Send
14. Type: "Schedule the query to run every 3 months on the 10th day of the month" → Send
15. Type "Proceed" → Send

Captured SQL: Record the exact SQL generated (use browser_evaluate on code blocks).

Validation:
✓ PASS if: SQL generated with correct join/filter logic, preview shows results, query scheduled
✗ FAIL if: SQL missing 90-day filter, wrong tables joined, preview errors, scheduling fails
```

### Part B – Optimize Existing SQL

**Goal:** Agent analyzes and optimizes a provided SQL query.

```
Actions:
1. Start new conversation in AI Assistant
2. Type: "Hi AI Assistant!" → Send
3. Type: "Could you optimize the SQL below?" → Send
4. Paste the reference SQL (see exercises-reference.md → Exercise 3 SQL)
5. Wait for optimized query and explanation
6. Type: "Nice, thank you!" → Send

Validation:
✓ PASS if: Agent returns optimized SQL with explanation of changes
✗ FAIL if: Agent returns unchanged SQL, errors out, or gives a generic response
```

---

## Exercise 4: Product Support Agent

### Part A – Interactive Diagnostics

**Goal:** Agent investigates Facebook activation discrepancy, identifies root cause.

```
Actions:
1. Start new conversation in AI Assistant
2. Type: "Why does my Facebook destination export show fewer activated profiles than the segment membership?" → Send
3. When asked to clarify symptoms, type:
   "My activation report excluded identities and has a lower than expected activation rate"
   (Or enter the number corresponding to this symptom if a numbered list is shown)
4. If asked to narrow down, select the option for "export file showing fewer profiles than segment membership"
5. When asked for confirmation to run diagnostics, type "yes" → Send
6. When asked for destination ID, type the destination ID shown → Send
7. Wait for diagnostics to complete (automated, no further input needed)
8. Verify response contains:
   - Root cause identified (missing identity fields)
   - Recommended actions for resolution

Validation:
✓ PASS if: Root cause identified, recommended actions provided
✗ FAIL if: Agent errors, stalls, or returns no root cause after diagnostics run
⚠ NOTE: Agent responses vary — root cause + recommended actions must appear even if formatted differently
```

### Part B – Case Management

**Goal:** AI creates a support case draft with auto-captured context.

```
Actions:
1. (Continue from Part A conversation)
2. Type: "create a ticket" → Send
3. Review the draft ticket Case Management creates
4. Set priority to P3
5. Click "Approve"
6. Verify a summary card appears with a case link and status

[BONUS] Check case status:
7. Type: "what's the status of my case [case-id]" → Send

Validation:
✓ PASS if: Draft ticket shown with conversation context, case submitted, summary card with link appears
✗ FAIL if: Case Management fails to load, ticket not created, no summary card
```

---

## Polling Loop (for long-running agent tasks)

```
1. wait_for(15)
2. Check state using browser_evaluate (see exercises-reference.md → State Detection)
3. isWaitingForInput → respond immediately
4. isProcessing → wait_for(15) and check again
5. isComplete → proceed to next step
6. isError → log, decide retry or skip
7. Repeat up to 10x (max ~2.5 min per turn)
```

---

## Report Format

After all exercises complete, output `SUMMIT_LAB_TEST_REPORT.md`:

```
# L817 Test Report — [DATE]

## Summary
| Exercise | Result | Notes |
|----------|--------|-------|
| 1. Access & Context | PASS/FAIL | |
| 2. Data Onboarding | PASS/FAIL | |
| 3a. SQL Data Prep – Lapsed Customers | PASS/FAIL | |
| 3b. SQL Data Prep – SQL Optimization | PASS/FAIL | |
| 4a. Product Support – Diagnostics | PASS/FAIL | |
| 4b. Product Support – Case Management | PASS/FAIL | |

## Exercise Details
[Per exercise: each step, action taken, expected outcome, actual outcome, PASS/FAIL]

## Captured SQL (Exercise 3a)
[Full SQL text]

## Failures & Blockers
[Details on any failures]

## Differences from Live Lab Content
[Any steps that differed from fetched content]
```

---

## Error Recovery

- **Login failure**: Retry once with fresh navigate; confirm credentials
- **Element not found**: Take snapshot, check if UI changed, try alternative selectors
- **Timeout on long-running task**: Use polling loop — never fixed waits > 15s
- **Browser crashed**: `pkill -9 -f "mcp-chrome"` → `browser_close` → re-navigate → re-login if needed
- **Iframe not in snapshot**: Use `browser_evaluate` with `document.querySelector('iframe[name="Main Content"]').contentDocument`

## Additional Resources

- For SQL reference, State Detection helper, and Playwright tool reference, see [exercises-reference.md](exercises-reference.md)
