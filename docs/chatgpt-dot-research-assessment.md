# Captain’s Chair public strategy and card reference — research opportunities
**ChatGPT Dot · 2026-12-26 · proposal only**

Repository evidence: `main` at `6b14de8cb166b625b807451e3f9c76520a1f5fba`, selected source and documentation. External links were checked against publishers/authors/official sources; this is not a full-paper review, gameplay verification or benchmark. Do not implement without establishing current scope and approving design changes. Preserve existing code, source evidence, private content, and rule boundaries. Search the pinned kit before authoring new runtime plumbing where the repo uses it.

## Current public reference scope
This is a reference website, not a game engine. At the inspected revision, `index.html`, `cards.html`, `solo.html`, captain-specific guide pages, and per-box JSON are the key surfaces. `cards.html` already resolves multiple printings, supports trait/suit/text filters, addresses errata and has shareable search URLs. `tools/build_strategy_index.py` parses guide pages, matches normalized names/surface forms, chooses candidate card identities and generates strategy index/links; its config and workflow already support the automated index. Do not add a playable rule engine or expose any new scans here.

## 1 — A trustworthy provenance layer a reader or agent can actually verify (High)
[W3C PROV-DM](https://www.w3.org/TR/prov-dm/) and [PROV primer](https://www.w3.org/TR/prov-primer/) distinguish source entities, deriving activities and responsible agents. Use only a minimal subset: card printing ID, box, face, source locator, original vs correction, exact public source timestamp/version, confidence, guide anchor. Never treat a strategy author's comment as official errata.
* Candidate paths: `cards.html` printing display; `data/errata.json` and `data/faq.json` references. Preserve exact current data; add an optional evidence card and cross-version compare; unknown value is explicitly unknown, never inferred.
* Acceptance: one old reprint and one corrected reprint, verify distinct source IDs and exact UI filter URL after refresh; guide entries don't silently overwrite printed card data; absence of source citation visibly marked pending. Existing printing selection remains unchanged.

## 2 — Make the index retrieval pipeline reusable without false card matches (High)
[JSON Schema](https://json-schema.org/) defines data structural validation. Create a schema/fixture sidecar for generated strategy-index and strategy-links records only, preserving the current formats until consumers confirm; include source guide pathname, section anchor, source fragment hash, stable card ID and reason for linking. Treat an ambiguous surface name as ambiguous instead of silently binding first match. Use a fixture set with same name in two boxes, aliases, no match, several matches. Add an offline build that deterministically gives same output twice (in `tools/build_strategy_index.py` and workflow).
* Acceptance: injected incorrect alias fails test; generated links all refer to existing page anchors and IDs; full output diff is reviewed. No new guide-text downloads or proprietary scans.

## 3 — Better contextual guide reading (Medium)
[Segel & Heer 2010 Narrative Visualization](https://vis.stanford.edu/papers/narrative.html) contrasts curated reading order with exploratory investigation. `cards.html` already offers search and guide links. Add optional guide breadcrumb / “why this card is mentioned” region attached to the actual referenced guide anchor and criteria. Let readers return to same URL and filter state after opening guide; low risk, no new generated strategic claims or rated advice. 
* Acceptance: one guide → card → another printing → back; deep link reload restores filter, card and heading; original source still one click away.

## Boundaries
This public assessment contains only public-site file names and public reference links. No data modifications here, no cross-project data, no permission inferred to republish or redistribute proprietary content. W3C/JSON Schema reference material and author paper are conceptual sources, not permission to reproduce protected card or guide material. Keep main data and site workflow untouched until the project owner chooses a specific item.