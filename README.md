# Claude Agent for E2E Testing of AI Agents


## What this agent does

This skill automates end-to-end QA testing of AI Agents: "Build the Agentic Enterprise"**. It uses Playwright MCP to drive a real browser through the testing exercises hosted on Adobe Experience Platform, validate each step, and produce a structured pass/fail report.

---

## How to invoke

```
summit-lab-test [argument]
```

| Argument | Behavior |
|----------|----------|
| *(none)* or `all` | Runs all exercises 1–4 in sequence |
| `1`, `2`, `3`, `4` | Runs only that exercise |
| `3a` or `3b` | Runs Exercise 3 Part A or Part B only |

---

## What happens at runtime

1. **Fetches live testing content** from `https://adobelabs.dev/orchestrating-experiences/l817/` to compare against the skill's step definitions, noting any drift.
2. **Verifies Playwright MCP** is connected before proceeding.
3. **Logs in** to Adobe Experience Cloud with the credentials provided.
4. **Executes each exercise** step-by-step, using a polling loop (up to ~2.5 min per turn) to handle long-running AI Assistant tasks.
5. **Captures artifacts** — including the generated SQL from Exercise 3a.
6. **Writes `SUMMIT_LAB_TEST_REPORT.md`** with a summary table, per-step details, captured SQL, any failures, and differences from live test flow content.

---

## Output

A `SUMMIT_LAB_TEST_REPORT.md` file is written at the end of a run containing:

- Summary table of PASS/FAIL per exercise
- Detailed step-by-step results for each exercise
- Full SQL captured from Exercise 3a
- Failures and blockers with descriptions
- Any divergence found between the skill's steps and the live test flow pages

---

## Dependencies

- **Playwright MCP** must be connected in the Claude environment
- Access to `https://experience.adobe.com` (Adobe Experience Cloud)
- Access to `https://adobelabs.dev` (live test flow content fetch)
-  credentials (need to be provided by the user or embedded in `SKILL.md`)

---

## Files in this skill

| File | Purpose |
|------|---------|
| `SKILL.md` | Full skill definition: credentials, setup, exercise steps, polling loop, report format, error recovery |
| `exercises-reference.md` | SQL reference query for Exercise 3b, state-detection helpers, Playwright tool cheat sheet |
| `README.md` | This file |
