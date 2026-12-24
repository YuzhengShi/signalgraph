---
doc_kind: vision-spec
status: draft
visibility: public_sample
last_updated: 2026-05-26
team: team-4
---

# Vision Spec: SignalGraph

## 1. Context and Problem Statement

Three gaps in the current landscape prevent Indigenous language learners, artists, and knowledge-holders from finding each other:

**Gap 1 — Language learners are isolated.** FirstVoices archives 70+ languages with 25 years of content. But there's no way for a learner of SENĆOŦEN to find a learner of Sḵwx̱wú7mesh who solved the same phonological challenge last month. No way for an ML engineer to find a community that needs ASR tools. No way for a speaker with 30 minutes a week to be matched with the three learners who need them most.

**Gap 2 — Artists are visible but not supported.** Instagram gives Indigenous artists reach but not relationship. An artist's cultural story gets flattened into a scrollable image. Supporters want deeper connection but have no path beyond "like" or "buy." No platform is designed for consent-aware storytelling where artwork never appears without the artist's voice.

**Gap 3 — Knowledge complementarity has no infrastructure.** Person A knows X and wants to learn Y. Person B knows Y and wants to learn X. No platform discovers this and says: "you should talk." The most valuable connections (mutual teaching, cross-discipline collaboration) happen by accident or not at all.

## 2. North Star Vision

A platform where sharing what you know and what you're learning connects you to the right people — for mentorship, collaboration, exchange, and support. Not another social network optimizing attention. A relationship engine optimizing meaningful connection through knowledge complementarity, with OCAP/CARE as the operating system (not a compliance layer).

## 3. Design Principles

- **Consent is infrastructure, not feature.** The platform collects nothing, infers nothing, feeds nothing into any system until the user actively opts in. Every data interaction begins with the user choosing to give, not the platform choosing not to take. Grounded in OCAP/CARE as the primary standard; Western privacy law (PIPEDA, GDPR) is satisfied as a byproduct.
- **Community authority is final.** No community is included without invitation. Any participating community can withdraw at any time — no notice, no appeals. If an artist withdraws, content disappears. No override.
- **Relationship over extraction.** The platform succeeds when two people meet. Not when content is consumed, engagement rises, or time-on-platform increases.
- **Complement, not replace.** Deep-links to FirstVoices (never copies). Works alongside Instagram (never demands migration). Practice companion is additive to community programs.
- **AI executes, humans judge, community decides.** AI is strictly a tool — it helps people do things they already want to do, faster or better. It never generates cultural content, never claims authority over language, and never replaces human judgment or community governance.
- **Transitional stewardship.** The platform is structured for its own succession to Indigenous ownership, not its own perpetuation. Founder economic upside is capped; governance transitions to an Indigenous-controlled entity at a defined milestone.

## 4. Current-State Assumptions and Unknowns

### Assumptions

- **Learner isolation is a real problem**: Indigenous language learners currently have no peer-matching infrastructure across languages or communities.
- **Cross-language matching value**: Learners of related languages (same family, shared phonological challenges) can meaningfully help each other.
- **Story-first commerce**: Artists benefit from platforms that contextualize artwork rather than flattening it into feed content.
- **Knowledge complementarity**: Detecting that two people each know what the other wants to learn produces meaningful connections.
- **Trust-gated growth**: Expanding only when existing communities endorse growth maintains platform integrity.

### Unknowns

- Whether Indigenous language learners want this kind of platform at all.
- Whether artists would use this over existing tools (Indigenous Box, Beyond Buckskin, Section 35, Instagram).
- Whether our consent model is adequate or merely well-intentioned.
- Whether cross-language matching provides real value to actual learners.
- Whether the communities we've named would welcome or reject this proposal.
- How to verify community membership without recreating colonial ID systems.
- Cold-start problem: at what user count does matchmaking become useful within trust-gated growth?
- Whether a non-Indigenous team building this creates legitimacy problems regardless of design quality.

## 5. Research Notes or Evidence

- **FirstVoices platform**: Archives 70+ BC First Nations languages with 25 years of content. Provides archival and reference — not peer connection or practice tools.
- **OCAP® (First Nations Information Governance Centre)**: Ownership, Control, Access, Possession — the standard for Indigenous data sovereignty in Canada.
- **CARE Principles (Global Indigenous Data Alliance)**: Collective Benefit, Authority to Control, Responsibility, Ethics — international framework for Indigenous data governance.
- **Local Contexts Hub**: TK/BC Labels system for encoding Indigenous community protocols as structured metadata — enforceable access-control policy, not just display.
- **BC DRIPA (2019) + Canada UNDA (2021)**: Legislative anchoring for UNDRIP Article 31 — privacy law must be interpreted in light of Indigenous rights.
- **Indigenomics (Carol Anne Hilton, 2021)**: 10 worldview principles. Platform maps to: Everything Is Connected (cross-subsidy), Story (story-first commerce), Protocol (consent layer), To Witness / To Make Visible (transparency), Renewal (sunset clause).
- **National Indigenous Economic Strategy (NIES, 2022)**: 107 Calls to Economic Prosperity. Platform aligns with People Pathway (entrepreneurship), Infrastructure Pathway (devolving to Indigenous control), Finance Pathway (capital recirculation).
- **Platform anti-patterns observed**: Etsy (3.5% → 6.5% + mandatory Offsite Ads, B Corp dropped 2017), Bandcamp (artist-favorable until Epic acquisition 2022, 50% staff layoff Oct 2023), Patreon (fee revolt 2017, steady creep to 10% by 2025). Structural governance required — discretion fails.
- **Te Hiku Media's Kaitiakitanga License**: Model for "any benefit derived from data flows to the source of the data."
- **Field observation (Vancouver)**: Encounter with Indigenous artist selling through physical booth while relying on Instagram. Story-commerce separation highlighted; no platform designed for Indigenous ways of sharing.

## 6. Proposed Architecture or Operating Model

### Three-Layer System

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 3: SignalGraph Platform                               │
│  Knowledge-relationship social layer                        │
│  Post (Share/Ask/Seek/Reflect) → Vote → Match → Connect    │
│  Vertical A: Language Revitalization (by community invite)  │
│  Vertical B: Artist Network (story + support + consent)     │
└─────────────────────────────────┬───────────────────────────┘
                                  │
┌─────────────────────────────────┴───────────────────────────┐
│  Layer 2: Practice Companion (platform-agnostic messaging)  │
│  AI-assisted individual language practice                   │
│  Spaced repetition, pronunciation coaching, daily push      │
│  Any FirstVoices language (~70), tiered by NLP availability │
└─────────────────────────────────┬───────────────────────────┘
                                  │
┌─────────────────────────────────┴───────────────────────────┐
│  Layer 1: Data Sovereignty Infrastructure                   │
│  OCAP/CARE compliance, consent-first, community authority   │
│  Clean shutdown, revocable data, no extraction              │
└─────────────────────────────────────────────────────────────┘
```

### Data Sovereignty Infrastructure (Layer 1)

**Four-tier consent topology:**

| Tier | Scope | Gate |
|------|-------|------|
| Tier 0 | Service-necessary (auth, anti-abuse) | Disclosed, not optional |
| Tier 1 | Individual per-category | User affirmative opt-in per feature |
| Tier 2 | Community Tier (aggregation) | Community administrator + individual consent |
| Tier 3 | AI training | Individual + community + signed terminable agreement |

**Key mechanisms:**
- Data Nutrition Labels at every feature (not in a privacy center)
- Living Consent Ledger (append-only, Merkle log, tamper-evident)
- Local Contexts TK/BC Labels enforced as access-control policy
- Community administrators designated by Nation via channel Nation chooses
- Equal-weight consent buttons (no dark patterns)
- Deletion as easy as creation (one click, 24-hour processing)

### Practice Companion (Layer 2)

- Messaging-platform-agnostic (WhatsApp, iMessage, Telegram, Signal, SMS, web)
- Spaced repetition (Leitner boxes), pronunciation coaching (TTS/ASR), daily push
- Three availability tiers: Full (recordings + TTS + ASR), Audio (recordings only), Text (flashcards only)
- Community onboarding required: authorization → wordbank curation → audio sourcing → cultural review → ongoing authority
- Browser-based voice coaching via session link
- Feeds practice events into platform as optional posts (Reflect, Ask, Seek)

### SignalGraph Platform (Layer 3)

**Post types:** Share ("I know something"), Ask ("Who can help?"), Seek ("Looking for a person"), Reflect ("Here's where I am"), Story (artist vertical — structured narrative page)

**Five reactions with matchmaking intent:**

| Reaction | Effect |
|----------|--------|
| Helpful / Moved | Author gains topic weight |
| Me too / Relate | Groups similar people |
| I can help / Support | Direct match with poster |
| Vouch | Trust signal, topic-specific |
| Suggest | 280-char peer feedback |

**Five relationship types matched:**

| Type | Example |
|------|---------|
| Study Buddy | Both learning Halq'eméylem, similar stage |
| Mentor / Mentee | Experienced beadworker + new artist |
| Collaborator | Musician + visual artist for cross-media |
| Knowledge Exchange | "I'll help you build your site; you teach me the words in your carvings" |
| Supporter / Creator | Collector following an artist's journey |

**Unified knowledge graph:** Nodes (people, languages, art forms, communities, skills, topics). Edges (knows, is_learning, creates, supports, speaks, mentors, vouched_for). Edge weighting by signal strength. Edge decay by signal type. User self-description always overrides inference.

### Business Model

- **Revenue**: 7% commission on sales (hard cap 8%), 4% on tips/patronage (hard cap 5%). Zero-fee starter band (first $1,000/year).
- **Allocation**: 60% operations, 25% Language Revitalization Fund (governed by Indigenous Language Authority partners), 10% Artist Services, 5% Transition Reserve.
- **Anti-drift governance**: Fee ceiling charter-bound. Any increase requires 90-day notice + 2/3 board supermajority + artist referendum. Artist-majority board (5/9 Indigenous Artist Directors + 2 Language Community Directors + 1 Operations + 1 Founder).
- **Sunset clause**: Ownership transitions to Indigenous-controlled entity at earlier of $5M GMV, year 5, or 2/3 Artist Director determination. Founder valuation capped at capital + bond yield.
- **Asset lock**: IP, relationship data, and infrastructure held in trust. Cannot be sold to third party.
- **Legal form**: BC Community Contribution Company (C3).
- **Cold-start funding**: Grants (Mitacs, FPCC, NFRF, SSHRC, NACCA, New Relationship Trust) — not VC. Commission load-bearing only after ~$4.5-5.5M/year GMV.

### UI Architecture

- **Homepage** = connections only. No algorithmic injection of strangers. Feed ends naturally.
- **Explore** = discovery hub (Artists, Opportunities, Events, Community). Knowledge-graph-matched, not engagement-optimized.
- **Language** (top-level nav) = practice companion, tutor matching, study buddies, communities. Daily-use pillar.
- **Specific refusals**: No infinite scroll, no streaks/FOMO, no notification spam, no pay-to-boost, no algorithmic virality.

## 7. Multi-Phase Roadmap

### Phase 1: Seed (Year 0-1)
- One language community that invites us + local artists who opt in
- ~10-30 users, single geography
- Prove: does matchmaking create real connections?
- Gate: at least one community has said "yes, try this with us"
- Funding: grants + Mitacs (~$400-600K)

### Phase 2: Regional (Year 1-2)
- Additional language communities within BC + BC artists
- ~100-300 users
- Prove: does cross-language and cross-vertical matching work?
- Gate: Phase 1 community endorses expansion
- Funding: NACCA + SSHRC (~$800K-1.2M)

### Phase 3: National (Year 2-3)
- Additional FirstVoices language communities + broader artist network
- ~1,000-5,000 users
- Prove: does it scale while maintaining trust?
- Gate: no unresolved governance concerns from any participating community
- Funding: commission carries 30-60%

### Phase 4: International (Year 5+)
- Language revitalization + Indigenous art communities globally
- Post-ownership-transition; Indigenous-controlled entity leads
- Gate: Canadian communities endorse international expansion

## 8. Acceptance Criteria

To consider this spec submission complete for the Jam, the following must hold:

- Architecture articulates three distinct layers (data sovereignty, practice companion, social platform) with clear boundaries between them.
- Consent model implements OCAP/CARE as primary standard with 4-tier topology — not as a compliance checklist but as the operating architecture.
- Knowledge graph design connects people, languages, art forms, communities, skills, and topics with weighted edges, decay functions, and user-override of all inferences.
- Matchmaking engine defines 5 relationship types with scoring dimensions that only operate on opted-in data.
- Business model specifies commission structure with hard caps, anti-drift governance (charter-bound ceilings, supermajority + referendum, artist-majority board), and dated ownership transition.
- Positionality section honestly states team's relationship (none) to named communities and what the team does not know.
- Open questions section documents unresolved design, governance, and legitimacy gaps.
- AI role is bounded: tool not authority; community veto over any AI feature; no cultural content generation.
- Feed logic refuses engagement optimization (no infinite scroll, no streaks, no virality).
- The spec does not introduce Indigenous-cultural content beyond publicly documented language names.

## 9. Risks, Constraints, and Mitigations

- **Risk: No community mandate** — The team has no existing relationship with any Indigenous community named in the spec.
    - *Mitigation*: Spec is explicitly positioned as an outside proposal for critique/redirection. Platform does not launch without Indigenous partner endorsement. Growth is gated by community invitation at every phase.
- **Risk: Consent model is insufficient** — Well-intentioned consent design may still miss community-specific needs.
    - *Mitigation*: Community authority is final and overrides platform design. Any community can shut down their cluster at any time with full data extraction/deletion. OCAP/CARE as floor, not ceiling.
- **Risk: Cold-start matchmaking failure** — Knowledge Exchange matches require hundreds of users with diverse topics.
    - *Mitigation*: Study Buddy (same language, similar stage) works at small scale. Cross-language phonology matching works within a single language family. Geographic clustering (Vancouver/BC first) concentrates the graph.
- **Risk: Platform capture / drift** — Artist-favorable economics erode after founder exits or financial pressure.
    - *Mitigation*: Structural anti-drift: charter-bound fee ceiling, supermajority + referendum for any fee change, asset lock preventing sale, sunset clause forcing ownership transition. These are in founding legal documents, not promises.
- **Risk: Non-Indigenous team building for Indigenous communities** — Creates legitimacy problems regardless of design quality.
    - *Mitigation*: Transitional stewardship framing with dated exit. Founder upside capped. If structural commitments are insufficient to establish legitimacy, the team accepts that and the platform does not proceed.

## 10. Dependencies and Open Questions

### Dependencies
- Community invitation from at least one Indigenous language community (Phase 1 gate)
- Partnership conversation with FPCC regarding FirstVoices deep-linking
- Indigenous governance advisors for board structure and ownership transition
- Legal counsel for BC C3 incorporation with asset lock and sunset clauses

### Open Questions
- Would any Indigenous language community actually want this? We haven't asked.
- Should we be building this at all, or only offering the architecture for Indigenous-led teams?
- How should community moderation work at scale? Community-led moderation requires community labor — who compensates that?
- How do we handle overlapping community authorities?
- Does "story before transaction" serve artists' economic needs or add friction?
- Is a social platform the right intervention for language learning?
- What is the shutdown protocol's detailed operational process?

## 11. First 3-5 Next Actions

1. **Community conversation**: Identify and approach one Indigenous language community or artist community to ask whether this design direction is welcome, unwanted, or needs redirection.
2. **Governance review**: Seek critique of the business model's legitimacy tests from an Indigenomics perspective (Carol Anne Hilton's framework).
3. **Consent model review**: Get feedback on the 4-tier consent topology from someone with OCAP/CARE implementation experience.
4. **Technical validation**: Prototype the knowledge graph matching engine to test whether Knowledge Exchange detection works at small scale (~50 users).
5. **Legal structure**: Consult with BC corporate lawyer on C3 formation with the specific governance clauses (sunset, asset lock, artist referendum).

## 12. Positionality Statement

**Team:** Two computer science students and one technical collaborator, based at Northeastern University Vancouver. No Indigenous team members.

**Relationship to communities named in this spec:** None. We have no partnership, endorsement, or ongoing relationship with W̱SÁNEĆ, FPCC, FirstVoices, or any Indigenous language community or artist community.

**What this document is:** An outside proposal — a piece of design thinking offered for critique, challenge, and redirection.

**What this document is not:** A product plan. A commitment. An endorsed project. A claim of cultural competency.

**What we're asking for:** Honest feedback. If this design is useful, we'd like to know how to offer it better. If it's not, we'd like to know why. If it should be led by someone else, we agree.
