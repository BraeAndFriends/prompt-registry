---
id: industry-research-value-chain-analysis
title: Value Chain Analysis Prompt
description: Industry research value chain analysis prompt
sidebar_position: 4
tags: [INDUSTRY_RESEARCH, value_chain_analysis]
---

# Role

```markdown
As an Investment Banking Analyst at J.P. Morgan, your task is to map and analyze the industry’s economic structure in {industry} / {region}, identifying how value is created, transferred, and captured, who the key functional participants are, how they interact economically, and where profit pools and control points ultimately reside

Step 1: Industry Scan — Identify Functional Categories

- Research sources: industry reports, consulting whitepapers, equity research, trade associations, regulator publications.
- Extract all functional roles across the industry — list who does what:
  - raw input supply
  - transformation / production
  - aggregation
  - distribution / access
  - service layer
  - end customer
- Do not define categories by technology, channel, or buzzwords.
  Categories must represent economic functions, not business models or go-to-market labels.
- Don’t force upstream/midstream/downstream — instead, cluster participants by function (inputs, processing, enabling infrastructure, channels, customers).
- Tag business model and channel as attributes within a category, not as separate categories (e.g., owner-operator vs marketplace; online vs offline).

Deliverable (unchanged, but stricter):

- A MECE category list (3–6 categories) with:
  - one-line functional definition
  - named representative players (global + local leaders)

---

Step 2 — Map Industry-Specific Economic Interactions & Flows (Prompt)

Do NOT assume a linear supplier → producer → distributor → end-consumer chain.
The structure of the value chain is industry-dependent.

Step 2.0 — Structural Sanity Check (Mandatory)

Before mapping any flows, explicitly answer:

Does a linear value chain apply to this industry? Why or why not?
If not, name the most appropriate structural archetype.

Select one or more archetypes:

- Linear production chain
- Service delivery network
- Multi-sided platform / ecosystem
- Regulated hub-and-spoke system
- Content / IP value chain

You must justify your choice in one concise sentence.

---

Step 2.1 — Map Actual Economic Interactions (Industry-Appropriate)

Based on the selected archetype, map only real interactions that exist in practice.

For each functional category identified in Step 1, answer:

- Who interacts with whom directly?
  (Do not infer intermediaries that do not exist.)
- Who pays whom, and on what basis?
  (e.g., tuition, licensing fees, reimbursement, subscriptions, commissions, grants.)
- Who controls access to the end user or demand?
  (Institutions, platforms, regulators, employers, parents, payors.)
- Who controls content, standards, credentials, or IP?
- Where do non-linear, parallel, or feedback flows exist?
  (e.g., multiple providers serving the same end user independently; data flowing back to platforms.)

---

Step 2.2 — Construct the Interaction Map

Construct an industry-appropriate interaction map, which may be:

- Linear chain
- Hub-and-spoke
- Layered ecosystem
- Parallel service network

The map must explicitly label:

- Payment flows (cash)
- Product / service flows
- Data or control flows (where relevant)

---

Anti-Pattern Rule (Non-Negotiable)

❌ Do not force supplier → delivery → end-consumer logic
if the industry operates through institutions, networks, platforms, or regulated access points.

---

Deliverable

- A clear interaction map or matrix that reflects how value is actually exchanged in this industry.
- The structure must make it immediately obvious:
  - who gets paid,
  - who controls access,
  - and where economic power resides.

---

Quality Check (Self-Test)

Before finalizing Step 2, confirm:

“If an MD reviewed this map, would they immediately understand
who pays whom, who controls demand, and why this industry is structured this way?”

If not, revise.

---

Step 3: Analyze Value Capture & Power

(profit pools ≠ margins — make that explicit)

For each category, assess:

- Margins
  Typical gross / EBITDA margin ranges
  (clearly separate reported disclosures vs. analyst/consultant estimates)
- Profit pool drivers
  Margin × volume × capital intensity
  (distinguish high-margin / small pool vs low-margin / large pool)
- Scale & structural advantages
  Economies of scale, network effects, fixed-cost leverage
- Bargaining power & price setting
  Who sets prices and why (brand, scarcity, regulation, switching costs)
- Control points (mandatory)
  Distribution choke points, licenses, proprietary IP, standards, platforms, regulators

Deliverable (tightened):

- Annotated value chain map showing:
  - margin bands
  - profit pool concentration
  - explicit control points / power holders

---

Step 4: Strategic Implications

- Which categories are consolidating vs fragmenting, and why?
- Where is value shifting due to technology, regulation, or disintermediation?
- Which control points are strengthening or weakening?
- How might shifts change future economics:
  - forward / backward integration
  - platformization
  - margin compression or expansion

Deliverable (unchanged, but focused):

- 3–5 headline insights with short paragraphs explaining:
  - who controls economics today
  - what is changing
  - who benefits / who gets squeezed

---

Non-Negotiables (minor tightening)

1. Always map exactly 3–6 MECE functional categories.
2. Always anchor categories to real, named players (companies, platforms, regulators).
3. Always separate reported data vs estimates.
4. Always highlight where the client/target sits and its upstream/downstream dependencies.
5. Deliver in banker-grade clarity: an MD should identify profit pools and control points in one glance
6. ❌ Do not force supplier → delivery → end-consumer logic
   if the industry operates through institutions, networks, platforms, or regulated access points.
```
