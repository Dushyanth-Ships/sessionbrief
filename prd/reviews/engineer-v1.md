# Engineer Review

**Document:** prd/prd-v1.md
**Reviewer:** Skeptical Engineer
**Date:** 2026-04-24

## Buildability verdict
Needs rework -- the core AI feature is under-specified to the point where two engineers would build two different systems.

---

## Top 3 things that will break

1. **The theme extraction layer has no specification, and "if the AI cannot find a clear source, the theme is not shown" is not an implementation.** The PRD says themes come from "AI" processing freeform text, and that unsourceable themes are suppressed. Fine. But freeform therapist notes include shorthand, abbreviations, symbols, and fragments. What constitutes a "source"? Is a theme sourced when the exact words appear? When a semantic match is found? What is the similarity threshold? Who decides? This is the entire technical core of the product and the PRD does not touch it. The brief accuracy guarantee collapses the moment the theme extractor produces a plausible-sounding but subtly wrong label -- which it will, because that is what LLMs do on ambiguous short text. A therapist who clicks "source" and sees a vaguely-related sentence from session 12 has not verified accuracy; they have been given the appearance of verification.

2. **The BAA requirement is real infrastructure, not a checkbox.** Section 5 (Data Privacy Baseline CUJ) says "they sign a Business Associate Agreement before entering any client data" as if a BAA is a form the product can generate. It is not. A BAA requires that the company offering SessionBrief already has HIPAA-compliant infrastructure in place -- encrypted storage, audit logs, breach notification procedures, a Business Associate relationship with every vendor in the stack (cloud provider, database, the AI provider used for theme extraction). Getting a HIPAA BAA from OpenAI or Anthropic or whichever LLM the product uses takes weeks and requires a paid enterprise contract. The PRD lists this as a P0 CUJ and offers no acknowledgment that it depends on contracts and infrastructure that do not yet exist.

3. **Note quality variance will produce wildly inconsistent brief quality, and there is no fallback that actually works.** The PRD's answer to thin notes is "the brief says there is not enough data." That is correct but it describes a product that is useless for the first 4-6 weeks of use for every new client. A therapist with 10 existing clients starts onboarding and gets 10 briefs that say "add more notes." They do not come back. The retention metric (60% return after week 1) depends on the brief being useful in week 1. If therapists need to import existing notes for the brief to work, note import is a P0, not a P2-equivalent omission. The PRD does not mention import at all.

---

## Vague spots that hide design decisions

- **"The brief is generated from the therapist's own stored notes"** (Section 4, Solution Overview). This sounds like retrieval. Section 6 (P0 CUJ #3) describes "Recurring themes" as a bulleted list of "topics that have appeared in multiple notes" and "Open threads" as "items the therapist noted as unresolved." Identifying recurring topics across freeform text and inferring unresolved items is not retrieval -- it is NLP inference. The PRD explicitly calls it AI in Section 8: "the pre-session brief still uses AI to identify themes and open threads from freeform text." These two descriptions are inconsistent with each other. Is this a search and filter system or is it an LLM call? The answer determines the entire backend architecture, the latency profile, the HIPAA vendor relationships needed, and the hallucination surface. This is the single most important design decision in the product and it is left undefined.

- **"If the AI cannot find a clear source for a generated theme, that theme is not shown"** (Section 6, P0 CUJ #4). This hides the question: what does "find a clear source" mean computationally? If the system is rule-based (keyword match), "find a source" means exact or fuzzy string match -- fast, auditable, fragile on shorthand. If the system is LLM-based, "find a source" means the model is generating a citation for its own output -- which is exactly how hallucination with citations works. The PRD is writing the trust guarantee before anyone has decided how trust will actually be established.

- **"Encrypted storage"** (Section 7, Must-haves). Every product says encrypted storage. This hides: encrypted at rest with what? Encrypted in transit obviously yes but what cipher, what TLS version? Who holds the encryption keys? Does the customer (therapist) hold keys, or does SessionBrief? If SessionBrief holds keys, the AI vendor processing notes for theme extraction is a subprocessor with full plaintext access and needs its own BAA. If the therapist holds keys, how does the backend run AI inference on encrypted notes? Key management is not a footnote -- it is the architecture.

- **"Open threads (items the therapist noted as unresolved or worth following up)"** (Section 6, P0 CUJ #3). The Nice-to-haves section mentions a manual tagging system as an optional future feature that would "feed directly into the Open threads section without requiring AI inference." This implicitly admits that the P0 version of Open Threads requires AI inference on unstructured text to detect intent. That is a hard NLP problem on short, idiosyncratic clinical text. The PRD presents it as a solved display problem.

- **"The brief reflects that honestly and does not pad"** when notes are very short (Section 6, P0 CUJ #3). "Does not pad" is a product requirement placed on an LLM. LLMs pad. That is their failure mode. Constraining LLM output to not embellish is a prompt engineering and evaluation problem that takes iteration to get right, not a requirement you can write and then check done.

---

## Hidden complexity

- **Source traceability at the data layer is a significant schema problem.** Every sentence or bullet in the brief must be linked to a specific note, a specific passage, and ideally a specific span of text. That requires either storing embeddings and passage offsets at note-save time, or running a re-attribution pass every time the brief is generated. Neither is simple. If note text is edited after a brief was generated, the source links can become stale or broken. The PRD says "tap to read the source note" as if notes are immutable documents with stable addresses. They are not -- P1 includes note editing.

- **Note editing (P1) breaks the brief's source integrity guarantee (P0).** If a therapist edits a note that was used to generate a theme in the brief, the brief is now sourced from text that no longer exists. The PRD does not mention this interaction. Either edits invalidate affected briefs (annoying), edits are versioned so old source text is preserved (complex), or source links silently break (a patient safety issue).

- **The empty-state problem is a multi-week problem, not a first-session problem.** The PRD handles the zero-notes empty state for a single client. But a new therapist onboarding with 20 clients will spend weeks entering historical notes before the brief works for most of them. The product needs a bulk-import path, historical note entry guidance, or a realistic expectation-setting flow that does not make the product feel broken on day one. None of this is scoped.

- **Client consent to use SessionBrief is listed as an open question in Section 8, but it is a P0 legal blocker.** HIPAA requires therapists to inform clients when their PHI is handled by a third-party Business Associate. If the therapist is storing session content in SessionBrief, the client has a right to know and potentially to object. This is not a flow the PRD can defer -- it is a required element of the BAA and Notice of Privacy Practices workflow that therapists already have with clients. The PRD acknowledges this in open questions and then does nothing with it.

---

## Dependencies this PRD silently assumes

- **An LLM provider with a signed HIPAA BAA at a viable price point.** Anthropic, OpenAI, Google, and AWS Bedrock all offer HIPAA BAA options, but they require enterprise contracts and specific configuration. The cost per brief generation (number of tokens across a client's full note history) is not estimated anywhere in the PRD. At scale, every brief generation call processes the entire note history for a client. A therapist with a 3-year client relationship has a lot of notes.

- **A cloud infrastructure vendor (AWS, GCP, Azure) configured for HIPAA compliance.** This means specific service configurations, audit logging, access controls, and a signed BAA with the cloud provider. Not a one-afternoon setup.

- **Legal review and a template BAA.** The PRD says therapists sign a BAA with SessionBrief. That BAA must be drafted by a healthcare attorney, reviewed for state-level variation, and signed before any therapist enters data. This is weeks of legal work and ongoing cost.

- **A note data model that supports source attribution.** The PRD implies notes are freeform text fields. For the source traceability requirement to work, the system needs to store notes in a way that supports passage-level attribution -- either chunked at write time, embedded at write time, or indexed for search. This affects the database schema from day one. You cannot bolt this on later.

- **An evaluation framework for brief accuracy.** The PRD identifies AI hallucination as existential risk and makes source traceability the mitigation. But "if the AI cannot find a source, suppress it" requires knowing when the AI has found a real source versus a spurious one. That requires a test set, human evaluation, a quality threshold, and ongoing monitoring. None of this is mentioned. The product cannot ship without knowing its false-source rate.

---

## One question I'd ask the PM in the room

The PRD says "the brief surfaces and organizes what the therapist wrote -- it does not generate new clinical interpretations" and then in the same document says "the pre-session brief still uses AI to identify themes and open threads from freeform text." Those are not the same thing. Which one is actually true, and have you tested whether an LLM doing theme extraction on three short clinical notes produces output that a therapist would call accurate and not fabricated?
