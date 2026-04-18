# L817 Exercises Reference

Supplementary details for SKILL.md. Read this file only when you need specifics not covered in the main skill.

---

## Exercise 3 — SQL Reference

### SQL to paste for Part B (Optimize Existing SQL)

```sql
WITH order_summary AS (
    SELECT
        customer_id,
        COUNT(*) AS total_orders,
        MAX(order_date) AS last_order_date
    FROM luma_orders
    GROUP BY customer_id
),
web_events_filtered AS (
    SELECT *
    FROM luma_web_events
    WHERE LOWER(event_type) IN ('product_view', 'purchase')
)
SELECT DISTINCT
    p.customer_id,
    p.first_name,
    p.last_name,
    p.email,
    p.state,
    o.order_id,
    o.order_date,
    pc.product_name,
    pc.category,
    we.event_type,
    we.event_timestamp,
    os.total_orders,
    os.last_order_date
FROM luma_profiles p
LEFT JOIN luma_orders o
    ON p.customer_id = o.customer_id
LEFT JOIN luma_product_catalog pc
    ON o.product_id = pc.product_id
LEFT JOIN web_events_filtered we
    ON p.customer_id = we.customer_id
LEFT JOIN order_summary os
    ON p.customer_id = os.customer_id
WHERE
    UPPER(p.state) IN ('CA', 'NY', 'WA')
    AND DATE(o.order_date) >= DATE('2024-01-01')
ORDER BY o.order_date DESC;
```

---

## State Detection Helper

Use this `browser_evaluate` snippet to determine what the AI Assistant agent is currently doing:

```js
() => {
  const iframe = document.querySelector('iframe[name="Main Content"]');
  if (!iframe || !iframe.contentDocument) return { status: 'no_iframe' };
  const chatLog = iframe.contentDocument.querySelector('[role="log"][aria-label="Chat"]');
  if (!chatLog) return { status: 'no_chat_log' };
  const text = chatLog.innerText;
  const last500 = text.substring(text.length - 500);

  const isWaitingForInput = /\?\s*$/.test(last500.trim()) ||
    last500.includes('Would you like') ||
    last500.includes('Do you approve') ||
    last500.includes('Please confirm') ||
    last500.includes('Reply with') ||
    last500.includes('Proceed (') ||
    last500.includes('select one') ||
    last500.includes('Type Proceed');

  const isProcessing = last500.includes('Running') ||
    last500.includes('Calling') ||
    last500.includes('Reasoning') ||
    last500.includes('Finalizing') ||
    last500.includes('Started validating') ||
    last500.includes('long-running');

  const isComplete = last500.includes('successfully') ||
    last500.includes('onboarded') ||
    last500.includes('scheduled') ||
    last500.includes('case has been created') ||
    last500.includes('optimized');

  const isError = last500.includes('Error') ||
    last500.includes('503') ||
    last500.includes('Permission denied') ||
    last500.includes('failed');

  return { isWaitingForInput, isProcessing, isComplete, isError, last500 };
}
```

---

## Fast Chat Input Pattern

**Step 1:** Focus the input via `browser_evaluate`:

```js
() => {
  const iframe = document.querySelector('iframe[name="Main Content"]');
  const input = iframe.contentDocument.querySelector('[aria-label="Chat input"]');
  if (input) { input.focus(); return 'focused'; }
  return 'not_found';
}
```

**Step 2:** Take ONE `browser_snapshot`, find the `textbox "Chat input"` ref, type with `submit: true`.

**Alternative (if the above fails):**

```js
(message) => {
  const iframe = document.querySelector('iframe[name="Main Content"]');
  const doc = iframe.contentDocument;
  const input = doc.querySelector('[aria-label="Chat input"]');
  input.focus();
  input.textContent = message;
  input.dispatchEvent(new Event('input', { bubbles: true }));
  const submit = doc.querySelector('[data-testid="chat-input.submit-button"]');
  if (submit && !submit.disabled) submit.click();
  return 'submitted';
}
```

---

## Extract SQL from Iframe Code Blocks

```js
() => {
  const iframe = document.querySelector('iframe[name="Main Content"]');
  const codeBlocks = iframe.contentDocument.querySelectorAll('code, pre, [class*="code"]');
  const results = [];
  codeBlocks.forEach(el => { if (el.textContent.length > 10) results.push(el.textContent); });
  return results.join('\n---\n');
}
```

---

## Playwright MCP Tools Reference

| Tool | Purpose |
|------|---------|
| `browser_navigate` | Navigate to URLs |
| `browser_click` | Click elements by ref |
| `browser_type` | Type text (use `submit: true` for Enter) |
| `browser_wait_for` | Wait for text or time delay (max 15s) |
| `browser_snapshot` | Get accessibility tree to find element refs |
| `browser_evaluate` | Run JS in page (iframe content, state detection) |
| `browser_tabs` | Manage browser tabs |
| `browser_press_key` | Press individual keys |
| `browser_close` | Close page / reset browser state |

---

## Browser Crash Recovery

```
1. pkill -9 -f "mcp-chrome"  (via Bash tool)
2. sleep 3
3. browser_close
4. browser_navigate → https://experience.adobe.com/#/@experienceshowcase/ai-assistant/chat
5. wait_for(8)
6. Check if still logged in (look for AI Assistant chat interface)
7. If logged out: re-run login flow (Exercise 1)
8. Continue from last saved step
```

---

## Exercise 2 — File Navigation Path (Amazon S3)

```
Source: Amazon S3
Path: Data onboarding → mapping demo → demo_132_retail_100
Action: Save
```

If this path is not found, take a screenshot and log the exact path shown. The file structure may have changed — adapt and continue if an equivalent file is visible.

---

## Exercise 4 — Destination ID

The destination ID for the Facebook activation exercise is provided dynamically by the agent during the diagnostics flow. When the agent asks for it, read the ID from the agent's prompt and type it back exactly as shown.

If no ID is displayed, try: `12345` (placeholder — log this as an environment issue if it fails).
