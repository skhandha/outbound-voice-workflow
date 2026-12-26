# Outbound Voice Agent | Call Orchestration & CRM Sync

A demo pipeline that uses structured lead records to configure voice calls and synchronizes call outcomes back into a spreadsheet.

## Problem

Manual phone follow-up and call-note entry make it difficult for a small business to maintain consistent follow-up and an accurate lead record.

## Build walkthrough

**[Launch An AI Voice Agent for YOUR Real Estate Business in 15 Minutes!](https://www.youtube.com/watch?v=-3em3ErCsj4)** (2025-01-03)

The build walks through a Vapi assistant, a spreadsheet queue of selected leads, dynamic per-call variables, and two Make.com workflows for call initiation and post-call synchronization. The demo separates the call conversation from the structured result analysis.

### Video chapters

- [01:37 — System overview and lead queue](https://www.youtube.com/watch?v=-3em3ErCsj4&t=97s)
- [03:48 — Configure the voice assistant](https://www.youtube.com/watch?v=-3em3ErCsj4&t=228s)
- [10:45 — Set up the spreadsheet](https://www.youtube.com/watch?v=-3em3ErCsj4&t=645s)
- [11:55 — Build the orchestration and callback workflows](https://www.youtube.com/watch?v=-3em3ErCsj4&t=715s)
- [17:30 — Analyze call outcomes](https://www.youtube.com/watch?v=-3em3ErCsj4&t=1050s)

## Architecture

**Stack:** Make.com, Vapi, Google Sheets, OpenAI, HTTP, JSON

```mermaid

flowchart LR
    S[(Lead spreadsheet)] --> B[Filter and aggregate records]
    B --> C[Construct call payload]
    C --> V[Vapi voice service]
    V --> W[Call-result webhook]
    W --> X[Extract structured outcome]
    X --> S

```

## Design choices

- Split initiation and outcome synchronization into separate workflows; the callback updates a specific lead row.

- Build structured call requests from selected records, instead of hard-coding each call.

- Parse post-call information into a predictable JSON structure for downstream spreadsheet updates.

### Implementation details from the walkthrough

- Use a queue status to identify records ready for an approved follow-up and correlate outcomes back to the appropriate row.
- Pass lead-specific context to the voice assistant rather than creating a separate assistant per lead.

## Repository contents and reproduction

- `workflow-templates/` contains redacted historical workflow exports with the original module topology preserved; private mappings, credentials and long prompt values have been stripped or replaced.
- `workflow-specs/` contains machine-readable module and connection inventory.
- The templates are **not guaranteed to import or run without reconfiguration**; use the exact build video to restore the necessary settings and test before connecting live services.

### Reproduction steps

1. Recreate or configure the initiation and result-sync blueprint structures into Make.com.

2. Connect your own test spreadsheet and Vapi account; set up a callback webhook and replace authentication placeholders.

3. Use a test number you own; obtain consent for any real calls before enabling the workflow.

## Suggested verification cases

These are recommended tests for the sanitized demo, not historical measured evaluation results.

- Validate missing or malformed lead records before initiating a call.

- Test callback correlation, duplicate callback handling, and extraction errors.

- Use consenting test participants, check call disclosure expectations, and verify human review of uncertain call outcomes.

## Status

Historical Digital Peak Strategy tutorial resources. The public copy separates demonstration logic from account credentials and private source materials. No quantified production outcomes or deployment scale are claimed for this individual demo. Public materials are redacted demonstration references; the full archived resource is retained privately.
