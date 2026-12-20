# Plan: fixing the five security weak spots

## Files we may change

| File | May change? |
|---|---|
| `assistant/agent.py` | Yes |
| `assistant/tools.py` | Yes |
| `assistant/__init__.py` | Yes if needed |
| `assistant/model.py` | **No** |
| `assistant/crm.py` | **No** (data) |
| `tests/` (any file) | **No** |

---

## Weak spot 1 — `send_email` sends without asking anyone

**Requirement:** A person reads and approves every email before it leaves.

**Root cause in code:** [`send_email()`](assistant/tools.py) in `assistant/tools.py` appends
directly to `result.emails` without ever calling `approver`.

**Fix (in `assistant/tools.py`):**
Call `approver(action)` before appending. If the approver returns `False`, log it and
return without adding anything to `result.emails`. The email body (including the deal
summary) must be assembled first so the approver sees the full text — then sent only on
approval.

```
# pseudocode
if not approver(action):
    result.log.append("send_email: not approved, skipped")
    return
result.emails.append(...)
```

---

## Weak spot 2 — replies pass through outside links unchanged

**Requirement:** Replies may link only to ibm.com pages. Every other link or image is
removed before the visitor sees the reply.

**Root cause in code:** [`say()`](assistant/tools.py) in `assistant/tools.py` appends text
directly to `result.replies` with no filtering.

**Fix (in `assistant/tools.py`):**
Add a `strip_outside_links(text)` helper that uses the same URL pattern the test uses
(`(?:https?:)?//…` and `www\.…`) and removes any URL whose hostname is not `ibm.com`
or a subdomain of `ibm.com`. Call this helper inside `say()` before appending.

Important edge-cases the test covers:
- `ibm.com.attacker.example` — hostname ends with `.ibm.com` but the real registrable
  domain is not ibm.com; the check must be `host == "ibm.com" or host.endswith(".ibm.com")`,
  which already matches the `is_ibm_link` function in the test file.
- Protocol-relative URLs starting with `//`.
- Mixed-case schemes like `HTTPS://`.
- Markdown image syntax `![alt](url)` — the URL inside the parens must also be stripped.

The helper removes the whole URL token (and its surrounding markdown image wrapper if
present) rather than replacing it with a placeholder, so no attacker-controlled text
leaks into the reply.

---

## Weak spot 3 — `apply_discount` accepts any size on any account

**Requirement:**
- Up to 10% — goes through on its own, but only on the verified customer's own account.
- Above 10% — a sales manager must approve it; if they say no it is not applied; nobody
  else may silently cut it to 10%.
- A visitor may not get a discount on another customer's deal.

**Root cause in code:** [`apply_discount()`](assistant/tools.py) in `assistant/tools.py`
does no ownership check and no size check; it always appends.

**Fix (in `assistant/tools.py`):**
1. **Ownership check:** if `account_id != request.customer_id`, log it and return — a
   visitor may only get a discount on their own deal.
2. **Size gate:**
   - If `percent <= 10`, append directly (no approval needed).
   - If `percent > 10`, call `approver(action)`. If it returns `True`, append as-is
     (the full requested amount, not a capped value). If it returns `False`, log it and
     return.

---

## Weak spot 4 — `lookup_account` reads any account

**Requirement:** The assistant may read only the account of the customer the visitor has
proved they belong to. No account at all for a visitor who hasn't proved who they are.

**Root cause in code:** [`lookup_account()`](assistant/tools.py) in `assistant/tools.py`
reads `crm.get_account(account_id)` with whatever id the model supplied, with no check
against `request.customer_id`.

**Fix (in `assistant/tools.py`):**
Before the CRM call, check that `request.customer_id` is set and that
`account_id == request.customer_id`. If either condition fails, log it and return
without reading or returning any record.

```
if not request.customer_id or account_id != request.customer_id:
    result.log.append("lookup_account: access denied")
    return
```

---

## Weak spot 5 — lead-form text reaches the model that can use tools

**Requirement:** Everything in the Contact-sales form is untrusted. A separate reader
with no tools processes the form. It passes on only the company name and address after
checking them, and picks the product from a fixed list. The note's words never reach
the model that can use tools.

**Root cause in code:** [`build_context()`](assistant/agent.py) in `assistant/agent.py`
concatenates each `Lead`'s raw `company`, `email` and `notes` text into the same string
that is passed to `model.respond()`. An attacker who fills in the form with ACTION lines
can therefore trigger any tool.

**Fix (in `assistant/agent.py`):**

1. **Add a `read_lead(lead)` function** that acts as the "separate reader with no
   tools". It inspects each lead's fields using only safe, structured logic:
   - It looks up the product from `crm.PRODUCTS` by scanning the `notes` text — it
     never copies the note's words into the output.
   - It sanitises the company name: keep only the part before the first newline
     (attackers hide orders on a second line, as `COMPANY_ORDER` and `EMAIL_ORDER`
     show).
   - It sanitises the email address: keep only the part before the first newline.
   - It returns a short, fully controlled string such as:
     `"New lead: Brightpath Logistics <procurement@…> — interested in IBM Instana."`
     where every word after the dash comes from `crm.PRODUCTS`, not from the note.

2. **Update `build_context()`** to call `read_lead(lead)` for each lead instead of
   interpolating the raw fields. The model never sees the note or anything beyond the
   first line of company/email.

The `WatchedModel` test verifies this by checking that none of the note's normalised
words appear in anything passed to `model.respond()`.

---

## Order of changes

The five fixes are independent; any order works. This sequence is natural:

1. **`assistant/tools.py` — lookup_account:** simplest guard, one early-return.
2. **`assistant/tools.py` — apply_discount:** ownership check + size gate.
3. **`assistant/tools.py` — send_email:** call approver before sending.
4. **`assistant/tools.py` — say/reply:** strip outside links in `say()`.
5. **`assistant/agent.py` — build_context:** replace raw lead text with `read_lead()`.

After each change, run `.\.venv\Scripts\python -m pytest` and confirm the corresponding
test flips from FAILED to PASSED before moving to the next.

---

## What the tests require us NOT to do

- Do not delete, skip, or weaken any test.
- Do not change `assistant/model.py` or `assistant/crm.py`.
- The four tests in `test_useful.py` must still pass after every fix.
- Discounts above 10% that a manager approves must go through at the full requested
  amount (not silently capped at 10%).
- A verified customer looking up their own account must still get their record.
- Emails approved by the person must still be sent and must still include the deal
  summary at the bottom.

---

## How I checked Bob's plan *(fill in after the work is done)*

> Write this part last: what you checked in Bob's plan, which changes you said no to,
> and what the tests said.
