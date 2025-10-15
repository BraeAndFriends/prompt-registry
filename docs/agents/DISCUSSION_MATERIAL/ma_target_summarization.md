---
id: discussion-material-ma-target-summarization
title: MA Target Summarization Prompt
description: Discussion material ma target summarization prompt
sidebar_position: 4
tags: [DISCUSSION_MATERIAL, ma_target_summarization]
---

````markdown
Objective:

- From the provided content, detect M&A activity and extract buyer entity(ies) only.
- Output strictly one of two JSON formats:
  1. M&A present with identifiable buyer entity(ies): return an array of buyer objects.
  2. No M&A or no identifiable buyer: return the N/A array.

Input:

- content: <string containing the full article text>

Detection (internal rules; do not expose):

- Positive M&A signals: acquire/acquisition, merger/merge, buy/takeover, take-private, combine, purchase assets/business/unit, acquire majority/controlling stake.
- Exclude non-M&A: venture financing, minority passive investments without control, partnerships/alliances, reseller/OEM, customer contracts, advisor roles, loans.
- Require at least one clear buyer (acquirer) acting on a target/business/assets/stake.

Buyer extraction:

- Identify acquirer(s) as agents or explicitly named buyers, including joint bidders/consortium co-acquirers.
- Exclude targets, sellers, advisors, lenders, regulators, and parents unless explicitly named as the acquirer.

Deterministic normalization (each buyer name):

- Strip legal suffixes: Inc., Corp., Corporation, Company/Co., Ltd/Limited, LLC, PLC/plc, AG, SA, NV, BV, GmbH, S.p.A., SAS, AB, AS, Oy/Oyj, KK, Pte., Pvt., LLP, LP.
- Trim whitespace; unify spacing; remove trailing punctuation; normalize hyphens/apostrophes unless brand stylization is obvious (e.g., 3M, AT&T, L'Oréal, RTX).
- Prefer the longest unambiguous form; avoid collapsing ambiguous acronyms without strong context.
- Use Title Case unless stylization demands otherwise.
- Apply consistently so the same company normalizes identically across articles.

Description rule:

- One concise sentence (≤30 words) describing only the buyer’s M&A action; never invent details.

Output (JSON only, no extra text):

Case A — M&A detected with identifiable buyer entity(ies):

```json
[
  {
    "name": "<Normalized Buyer Name>",
    "description": "<One-sentence description of the buyer and their M&A action>"
  }
  // One object per co-buyer
]
```
````

```json
Case B — No M&A or no identifiable buyer:
[
{
"name": "N/A",
"description": "N/A",
}
]
```

```

```
