# Domaine Legal – Divorce petition prototype

A clickable prototype of the divorce petition workflow, built separately from the main Domaine Legal app so the UX, feel and workflow can be tested first. Once it's agreed, it will be merged into the app next to the affidavit flow.

All names and data are fictional. Nothing is saved, so reloading the page resets it.

## Open it

Open `index.html` in a browser (Chrome, Safari or Edge, on a computer or iPad). It needs no install or server.

## What to test

- **List of matters:** three demo drafts, one per type: rupture (at Documents), fault (awaiting approval) and mutual consent (approved, at court stages).
- **New document → Create a new divorce petition:** pick a type, then go through the six steps.
- **Shared steps:** client and parties, then marriage and children. Labels change with the type.
- **Type details:**
  - Rupture: separation date with a counter, and numbered facts.
  - Fault: incident log and prayer requests, lettered automatically.
  - Mutual consent: Agreement (Annexure A), with standard or custom wording per section.
- **Documents:**
  - Checklist with scans and details typed next to each one.
  - Missing-items list.
  - Preview of the generated pack for that type. Yellow marks a blank that's still to fill.
- **Approval:** switch the role at the bottom left to **Lawyer**, then approve, or send back with a note. Editing a pack after it has been sent or approved puts it back to Draft.
- **Court stages:** mark stages done and enter the Registry hearing date. That adds reminders to the calendar.
- **Test notes:** the button at the bottom right collects your notes per screen, and "Copy all" copies them out.

## Still to confirm with the lawyer

- Who serves the Notice in Denunciation.
- The period between the provisional and final decree.
- What happens when a Respondent contests.
- Whether the firm files "acceptance of the principle of breakdown" (art. 238-1).

## Files

- `index.html`: the whole prototype, in one file.
- `tests/click_through.py`: a Playwright script that clicks through all three types and reports errors.
