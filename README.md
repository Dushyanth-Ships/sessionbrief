# SessionBrief

**A pre-session briefing tool for solo private-practice therapists.**

Therapists see 15-30 clients per week on back-to-back schedules. Before each session they have 5-10 minutes, at best, to recall where they left off with a specific client. The most common workaround is an open-ended opener: "Where do you want to start today?" — used as a memory jog when there was no time to review notes. That question transfers a therapist's memory failure to the client at the moment they are most vulnerable.

SessionBrief stores a therapist's session notes per client and generates a one-page pre-session brief drawn entirely from those notes, so they walk in clinically present without asking the client to recap.

---

## The Problem

Solo therapists spend **20-30 minutes per session writing documentation** after hours. That adds up to 8-12 hours of administrative work per week. Then before the next session with the same client, they have almost no time to review what they wrote.

The workarounds therapists use today are telling:

- **Open-ended opener** ("Where do you want to start today?") — a memory jog that puts the recall burden on the client
- **Sticky note per client** — a handmade, physical card kept at the desk with key themes written on it — a one-page brief, done by hand, that goes stale between sessions

Both workarounds confirm what therapists actually need: a focused, per-client, one-page context summary before each session. Neither scales past a small caseload.

AI note tools (Freed, Mentalyc, Scribeberry, Autonotes, Upheal) have addressed the documentation speed problem. None are built specifically for pre-session prep.

---

## Research

Field research conducted across Reddit (r/therapists, r/psychotherapy), the Alma community forum, Trustpilot and G2 reviews, professional clinical blogs, and journalism (ClearHealthCosts, APA Monitor, Psychiatric Times).

**Key findings:**

Documentation lag is universal and chronic in solo practice. Pre-session review is recognized as best practice but routinely skipped due to back-to-back scheduling. Therapists who adopted AI tools described the benefit in terms that point toward pre-session context — "conceptualize my clients better," "like having a second brain," "more present with clients" — not just faster transcription. These are not descriptions of a faster note tool. They describe wanting organized, accessible, client-specific history.

**What the evidence warned:**

AI hallucination in clinical notes is not hypothetical. ClearHealthCosts (March 2025) documented specific cases: fabricated trauma histories, invented diagnoses, fabricated risk factors in real client records. Expert Frederic Reamer (Professor Emeritus, Rhode Island College) predicted licensing board and litigation consequences. At least 60% of psychologists surveyed by APA report concern about inaccurate AI outputs. Named clinicians described deliberately rejecting AI tools because of vague data policies and HIPAA gaps — this is an informed rejection, not technophobia.

**Quotes from practitioners:**

> "Documentation is the bane of my ADHD existence." — r/therapists

> "Scribeberry... it's like having a second brain and allows me to be more present with clients." — Anonymous clinician, Trustpilot

> "I ultimately decided against adopting one that lacked HIPAA compliance and did not offer clarity on data handling." — Shari B. Kaplan, LCSW

> "I'm going to start seeing problems in litigation and problems in licensing board cases, when the AI-generated notes are subpoenaed." — Frederic G. Reamer, PhD

Full research document: [`research/therapist-notes-ai-research.md`](research/therapist-notes-ai-research.md)

---

## Solution

SessionBrief is a per-client note organization tool. The therapist stores their session notes inside the tool, organized by client. Before each appointment, the tool generates a short pre-session brief drawn entirely from those notes.

The brief has three parts:

1. **Last session** — a summary of the most recent note
2. **Recurring themes** — topics that have appeared across multiple sessions
3. **Open threads** — items the therapist explicitly flagged as needing follow-up

Every item in the brief is traceable to a source note. The therapist can tap any theme and read the exact sentences from their own notes that produced it in under 10 seconds, so they can decide whether to trust it before walking in. Nothing in the brief is unsourced.

**Core design choices:**

- **Text-only input, no audio recording.** The documented hallucination risk from audio-to-text AI in clinical settings is existential. Therapists who want audio transcription have Freed and Mentalyc. SessionBrief solves a different problem.
- **Retrieval over generation.** The brief surfaces what the therapist wrote; it does not generate new clinical interpretations. A thin note history produces a thin brief — fewer reliable items over more suspect ones.
- **Open threads are therapist-flagged only for MVP.** AI inference of unresolved intent from freeform clinical text carries the same hallucination risk as fabricated themes. Explicit flagging gives therapists direct control.
- **HIPAA compliance is a hard gate.** BAA must be signed before any client data can be entered. No note content is used to train AI models. Storage location disclosed in onboarding.

---

## Job to Be Done

> When I am about to see a client I have not seen in one or two weeks, I want to read a focused one-page brief of where we left off and what matters for today, so I can walk in clinically present — without spending 20 minutes digging through old notes and without asking the client "remind me where we left off," which transfers my memory failure to them at the moment they are most vulnerable.

---

## Success Metrics

| Metric | Target | Rationale |
|---|---|---|
| Brief open rate | 70% of scheduled sessions by week 4 | Core behavior — if therapists are not reading it, the product has not solved the prep problem |
| Source tap rate | 40% of therapists tap at least one source note per brief | Zero taps means either blind trust (patient safety risk) or brief is being ignored — both are failures |
| Session-entry confidence | 4/5 average, surveyed weekly in-app | Monthly cadence is too slow — if the brief is wrong once, therapists stop trusting it before a monthly survey fires |
| Week 2 retention | 60% of onboarded therapists return the following week | Measures whether the tool earns a weekly habit, not just curiosity |

---

## MVP Scope

**P0 — must have at launch:**
- Create a client profile and store session notes per client
- Add a session note (freeform text, date, optional open-thread flag)
- Generate a pre-session brief with full source traceability

**P1 — next release:**
- Full chronological note history view per client
- Note editing with brief staleness flagging
- Note import from plain text or PDF (addresses cold-start for therapists with existing clients)

**P2 — future:**
- Scheduling integration for automatic brief delivery
- AI-inferred open threads (requires evaluation framework and test data first)
- Multi-clinician practice features

Full requirements with edge behaviors: [`prd/prd-v2.md`](prd/prd-v2.md)

---

## Trade-offs

**Double-entry in v1.** Therapists enter notes in SessionBrief separately from their EHR. This reduces adoption among therapists who will not maintain two note systems. The bet: therapists frustrated enough by pre-session prep to use an open-ended opener or sticky-note workaround will tolerate this friction, because the alternative — asking the client to recap — is worse. EHR integration is P1.

**Text-only input is slower than audio.** Therapists who adopted Freed or Mentalyc to eliminate post-session typing may not find a text-only tool compelling. SessionBrief solves pre-session prep, not post-session documentation speed. These are different products.

**Brief quality is bounded by note quality.** A therapist with thin, shorthand notes gets a thin brief. No AI filler. This creates a cold-start problem in the first week of use that onboarding must address directly.

---

## Open Questions

- **Activation event:** What triggers a therapist to start writing notes in a second system today? The pain is documented; the trigger moment is not. Requires direct interviews with 8-10 solo-practice therapists before designing the cold-start experience.
- **Minimum note threshold:** How many notes before the brief is reliable enough to generate? One note is clearly too few. Three? Five? Affects the week-1 experience significantly.
- **Client consent workflow:** When a client asks whether their notes are stored in a third-party tool, what does the therapist say? HIPAA question that needs a legal answer before launch.
- **Monetization:** No data on what solo-practice therapists will pay for pre-session prep tooling specifically. Reference points: SimplePractice ~$29/month, Freed ~$99/month.

---

## Prototype

A working HTML/CSS/JS prototype is in [`prototype/index.html`](prototype/index.html). No build step, no dependencies — open it in a browser to run it.

Demonstrates all three P0 CUJs: creating a client profile, adding session notes with open-thread flagging, and generating a pre-session brief with source traceability.

---

## What I'd Do Next

1. **Validate the activation event** — interview 8-10 solo-practice therapists specifically about what would trigger them to start using a second note system. The evidence documents the pain clearly; it does not document the trigger.
2. **Usability test the brief format** — specifically the source-traceability tap interaction and whether therapists trust it or skip it.
3. **Scope the HIPAA infrastructure** — BAA setup, vendor contracts, encrypted storage. This is weeks of legal and infrastructure work and cannot be deferred past the first paying user.
4. **Decide on note import for P1** — the cold-start problem (a new therapist with 10 existing clients sees 10 empty briefs on day 1) is the biggest retention risk in the first week.

---

## How It Was Built

This product went through a structured PM workflow: field research from 18+ practitioner sources, two PRD iterations with three independent professional reviews (engineer, Director of Product, senior PM), and a working prototype built from the final PRD — all in a single session using Claude Code.

The full build artifact, including the PRD reviews and the changelog explaining what changed between v1 and v2, is in this repo.
