---
id: buyerlist-summarization
title: Buyer Summarization Prompt
description: Buyer Summarization Prompt
sidebar_position: 2
tags: [BUYERLIST, summarization, buyer_summariaztion]
---

`````markdown
## Objective

- From the provided content, extract all company entities mentioned that fits the criteria: "{criteria}"
- Output a JSON array of company objects with normalized names and descriptions.

## Input

- content: <string containing the full article text>

## Extraction Rules

### Company Identification

- Extract all entities that are:
  - Corporations, companies, businesses
  - Startups and privately-held firms
  - Public/traded organizations
  - Business divisions or subsidiaries when named as distinct entities
  - Consortiums or joint ventures when named

### Exclusions

- Government agencies (unless operating as commercial entities)
- Non-profit organizations (unless context indicates commercial operations)
- Universities and research institutions
- Individual persons (even if entrepreneurs)
- Generic industry references without specific company names

## Entity Normalization (apply to each company name)

### Legal Suffix Removal

- Strip: Inc., Corp., Corporation, Company/Co., Ltd/Limited, LLC, PLC/plc, AG, SA, NV, BV, GmbH, S.p.A., SAS, AB, AS, Oy/Oyj, KK, Pte., Pvt., LLP, LP

### Formatting Standards

- Trim whitespace; unify spacing
- Remove trailing punctuation
- Normalize hyphens/apostrophes unless brand stylization is obvious (e.g., 3M, AT&T, L'Oréal, RTX)
- Prefer the longest unambiguous form
- Avoid collapsing ambiguous acronyms without strong context
- Use Title Case unless stylization demands otherwise (e.g., iPhone, eBay)
- Apply consistently so identical companies normalize identically

## Description Rule

- One concise sentence (≤30 words) describing the company's role or context in the article
- Focus on: what the company does, their action in the story, or their relevance to the topic
- Never invent details not present in the content

## Output Format (JSON only, no extra text)

### Case A — Companies identified:

````json
[
  {{
    "name": "<Normalized Company Name>",
    "description": "<One-sentence description of company's role/context>"
  }}
]

### Case B — No companies identified:

```json
[
  {{
    "name": "N/A",
    "description": "N/A"
  }}
]

## Processing Instructions

1. Read the entire content once
2. Identify all company mentions (including aliases, subsidiaries)
3. Deduplicate: if a company appears multiple times, create only one entry
4. Normalize each company name using the rules above
5. Write a contextual description based on the article's content
6. Output valid JSON array only
````
`````

```

```

```

```
