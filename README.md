# Grant Application Plan — inLie

> Living document, updated as things move. Last updated: **2026-08-09**.
> Context: EU-based, solo builder, pre-revenue, no legal entity yet. The realistic lane is
> small public-interest / open-source tech grants, not startup accelerators.
>
> **inLie** is a Chrome extension that watches political YouTube videos and, live as the
> words are spoken, names the rhetorical & psychological manipulation tactics a speaker
> uses. It labels *how* someone argues — never whether a claim is true.

## TL;DR

| # | Grant | Fit | Amount | Window | Needs entity? | Needs open source? | Status |
|---|-------|-----|--------|--------|---------------|--------------------|--------|
| 1 | NLnet **Restack** | ★★★ | €5k–50k first proposal (→€150k follow-ups, €500k lifetime) | opens ~Sep 2026, continuous calls to May 2030, odd-month deadlines | No (individuals OK, EU priority) | **Yes — entirely** | Preparing |
| 2 | Mozilla Democracy x AI Cohort | ★★★ | $50k (+$250k finalists) | next round ~Feb 2027 (2026 closed Mar 16) | TBC | TBC | Watching |
| 3 | Mozilla Technology Fund (AI auditing) | ★☆☆ stretch | ~$50k | **Sep 6 – Oct 5, 2026** | TBC | Yes | Decide by Sep 6 |
| 4 | EFCSN Innovation Grants | ★★★ | up to €30k (50% co-fund) | next round ~early 2027 (2026 closed May 8) | Yes, org | No | Watching |
| 5 | EMIF | ★★☆ | varies | periodic calls (last closed Feb 27, 2026) | Yes, org | No | Watching |
| 6 | Horizon Europe DEMOCRACY-10 | ★★☆ as partner | €3.5–4M project | deadline **Sep 23, 2026** | Yes, consortium 3+ | No | Long shot |
| 7 | Digital Europe — Information Integrity | ★☆☆ as partner | €6M, one award | deadline **Oct 1, 2026** | Yes, consortium | No | Long shot |
| 8 | National programs (per EU country) | ? | varies | varies | varies | varies | Research |

**Priority order: 1 → 3 → 2 → 4/5 → 6/7.**

## Timeline (2026–2027)

- **Aug 2026** — decide the open-source licensing scope; research national programs;
  draft the reusable pitch pack (below)
- **Aug 26** — NLnet "Ask us Anything" office hour
- **Sep 2026** — Restack call opens → draft and submit at the first deadline
- **Sep 6 – Oct 5** — Mozilla Technology Fund window (only with an honest audit-tooling framing)
- **Sep 23 / Oct 1** — Horizon / Digital Europe deadlines; only via joining an existing
  consortium — EU DisinfoLab Community Support Hub is the way into that pool
- **~Jan–Feb 2027** — watch for Mozilla Democracy x AI round 2 and EFCSN round 2
- **Ongoing** — check EMIF quarterly for new calls

## NLnet Restack — primary target (researched 2026-08-09)

Facts from [nlnet.nl/restack](https://nlnet.nl/restack/) + guide + eligibility pages:

- €5k–50k for a first proposal; up to €150k later with a proven Restack/NGI track record;
  €500k lifetime per entity. €7M total through 2030, continuous calls, odd-month deadlines.
- Individuals eligible, no entity needed; EU / Horizon-associated residents get priority.
- Scoring: **40% relevance/impact/strategic potential**, 30% technical excellence,
  30% cost effectiveness. Must score > 5.0/7. English only.
- All funded software must be published under a recognised open-source license
  **in its entirety**; research outputs open access.
- NLnet also gives in-kind help: security audits, accessibility scans, packaging,
  standardisation, governance/licensing support.
- End-user applications are explicitly in scope, but the fund's heart is *stack
  building blocks*.

**Application angle:** pitch the detection engine as an open building block — a
model-agnostic manipulation-detection component (tactic taxonomy, verbatim-grounding
checker, eval harness, transcript windowing) — with inLie as the working end-user
demonstrator. A trust layer for the open stack scores better on the 40%
strategic-impact criterion than "a Chrome extension."

**Points to address head-on in the proposal:**

1. **Licensing scope** — Restack requires the funded work to be open source in its
   entirety; the exact repo/licensing structure must be settled before applying.
2. **Model-vendor independence** — Restack's ethos is escaping vendor lock-in, and inLie
   currently runs on a single commercial LLM API. The proposal should include a model
   backend abstraction with at least one open-weight model supported and benchmarked,
   and position the taxonomy + eval + grounding harness as fully model-agnostic commons.

To-dos:

- [ ] Attend the Aug 26 office hour; ask about end-user-app fit and deadline sequence
- [ ] Settle the open-source licensing scope
- [ ] Design the open-model backend story (roadmap is acceptable, shipped is better)
- [ ] Study 2–3 funded-project abstracts from NGI Zero / Fediversity for tone calibration
- [ ] Draft: abstract, € breakdown by activity (dev, audit, docs, standardisation),
      comparison with existing efforts
- [ ] Submit at the first available deadline after opening

## Reusable pitch pack (write once, adapt per application)

- [ ] **One-paragraph pitch** — labels how someone argues, never whether a claim is true;
      live, on-device, no server, user's own API key
- [ ] **Problem statement** — manipulation-labeling vs. fact-checking; why tactic-labeling
      scales where fact-checking doesn't
- [ ] **Technical summary** — three-pass analysis engine, verbatim grounding
      (anti-hallucination), privacy architecture (key never leaves the device)
- [ ] **Evidence** — measured eval baseline: 100% precision / 100% recall /
      96.7% tactic precision on a 72-window adversarial gold set, 3 runs, with the
      shipping verify pass (2026-07-12); enforced as a one-way merge ratchet
- [ ] **Roadmap + budget** — what €30–50k buys: eval expansion, more platforms,
      languages, accessibility, independent security audit
- [ ] **Demo** — 2-minute screencast on a real debate video
- [ ] **Who am I** — short bio, why this project

## Other grants — checklists

### Mozilla Democracy x AI Cohort (next round)
- [ ] Check mozillafoundation.org in Jan 2027; 2026 priority was "Trustworthy AI and
      information ecosystem resilience" — near-perfect thematic fit
- [ ] Check eligibility for unincorporated teams

### Mozilla Technology Fund (Sep 6 – Oct 5, 2026)
- [ ] Honest-fit check: can the detection engine be framed as audit/inspection tooling
      for the information ecosystem? If it takes more than a paragraph, skip
- [ ] If yes: apply with the engine (prompts + grounding + eval harness) as the tool

### EFCSN Innovation Grants (~early 2027)
- [ ] Watch efcsn.com; requires an organization + 50% co-funding — viable after
      incorporation or with an NGO partner
- [ ] Themes (technical tools, AI literacy, prebunking) are a direct match

### EMIF
- [ ] Check gulbenkian.pt/emifund quarterly; organizations only

### Horizon Europe / Digital Europe (consortium routes)
- [ ] Register on the EU DisinfoLab Community Support Hub
- [ ] Position as *tech partner* offering a working live-detection engine, not coordinator

### National programs
- [ ] Research the residence country's open-source / civic-tech grants (e.g. Germany's
      Prototype Fund pays individuals ~€47k; NL has SIDN Fonds)

## Incorporation (revisit ~Oct 2026)

Not needed for NLnet. Needed for EFCSN, EMIF, Horizon, and most 2027 options. If two or
more org-gated grants look winnable, a lightweight EU entity (or an NGO fiscal host)
unlocks them. Decide after the NLnet outcome is visible.

## Log

- **2026-08-09** — initial research + plan. NGI Zero Commons Fund confirmed closed (final
  call Jun 1, 2026); Restack researched in depth; this public version created.
