# SessionBrief: PRD

**Owner:** dushyanthkg@gmail.com
**Status:** Draft v2
**Last updated:** 2026-04-24

---

## Changelog (v2)

**Applied from review synthesis:**
- Double-entry problem moved from Section 8 (open question) to Section 7 (trade-off), stated plainly as a known MVP design choice with a reason -- flagged by all three reviewers, most sharply by the Senior PM.
- P0 #5 (Data Privacy Baseline CUJ) removed from the CUJ table. Substance moved to Section 7 (Must-haves) and Section 8 (Risks). The onboarding flow (BAA signing, plain-English privacy summary) is now a hard requirement, not a user journey -- flagged by all three reviewers.
- Open threads: AI inference removed from P0 CUJ #3. Replaced with explicit therapist-flagging as the MVP behavior. AI-inferred open threads moved to P2 and noted in Section 7 -- flagged by all three reviewers.
- P0 #4 (brief accuracy review) collapsed into P0 #3 as a hard UI requirement, not a standalone CUJ. Source traceability language sharpened to "tap that theme and read the exact sentences from my own notes that produced it, so I can decide in under 10 seconds whether to trust it" -- Director's structure, Senior PM's language.
- JTBD in Section 3 extended with the Senior PM's sentence on transferring memory failure to the client at the moment they are most vulnerable. Traces to TherapyDen workaround evidence.
- Section 3 Metrics: added brief-quality leading indicator (percentage of therapists who tap at least one source note after opening a brief) -- Senior PM.
- Section 1: added sticky-note-per-client workaround and open-ended opener as memory jog. Both trace to research (Workarounds table). These show why the per-client brief is the right product shape -- Senior PM.
- Section 7 Must-haves: added data privacy baseline as a hard requirement (BAA before data entry, no training use of notes, storage location disclosed in onboarding) -- all three reviewers.
- Section 7 Trade-offs: added double-entry trade-off explicitly, added open threads flagging vs. inference trade-off.
- Section 8 Risks: added "minimum necessary" HIPAA risk (AI over-summarizing content the therapist did not intend to foreground) -- traces to Quote 16 in research. Added activation problem as an explicit open question -- flagged by all three reviewers, no answer in the evidence.

**Rejected:**
- Note import as P0: the Engineer is right that empty states are a real problem. However, import introduces format-mismatch complexity (process notes vs. progress notes, EHR export formats, encoding issues) that exceeds MVP scope. Kept as an open question in Section 8, with a note that it may need to move to P1.
- Full PRD restructure: the 8-section bones are solid. Edits applied section by section.

**Moved to open questions:**
- Activation event (what triggers first use): all three reviewers flagged this and the evidence does not answer it. Added to Section 8.
- Minimum viable note history threshold (how many notes before the brief is reliable): already in v1, kept and clarified.
- Note import path: moved to open questions with a flag that it may need to become P1 given the cold-start problem the Engineer described.

---

## 1. Problem & User

### The problem

Solo private-practice therapists with 15-30 clients per week spend 20-30 minutes per session writing documentation after hours, then arrive at the next session with that client having skimmed a note for 3-5 minutes or asked the client to recap -- because nothing automatically surfaces what mattered last time.

The most common workaround before a session is the open-ended opener: "Where do you want to start today?" used as a memory jog when the therapist has not had time to review their notes. A second workaround, documented in professional community discussions, is keeping a physical sticky note per client at the desk with key themes written on it -- a handmade, one-page brief. These are the current best solutions. The open-ended opener transfers the recall burden to the client. The sticky note is not connected to the session record and goes stale. Neither scales past a small caseload.

### The person

A solo or small-practice (1-3 clinicians) therapist or psychologist seeing 15-30 clients per week, typically running 5-8 sessions per day with back-to-back scheduling. They write session notes after hours or batch them on weekends. Their notes range from brief compliance-grade progress notes to informal "process notes" kept separately as private memory aids. Before each session they have 5-10 minutes, if that, to recall where they left off with a specific client. They are not forgetting their clients; they are losing the texture -- which worry surfaced three sessions ago, what homework the client committed to, which themes are accumulating. Many already use or are evaluating AI tools (Freed, Mentalyc, Scribeberry, Autonotes, Upheal) primarily to cut documentation time. Some describe documentation itself as a clinical and personal burden: "documentation is the bane of my ADHD existence" (r/therapists, via getfreed.ai).

### Why it matters to them

The documentation load is not occasional. Industry estimates from professional literature and practitioner accounts put after-session documentation at 20-30 minutes per 50-minute session, adding 8-12 hours of administrative work per week for a full caseload. That time is paid by the therapist, not the client. Pre-session review is a recognized best practice, but back-to-back scheduling makes it structurally difficult. Therapists describe using open-ended openers ("where do you want to start today?") as a memory jog when they cannot review notes in time -- a workaround that puts the recall burden on the client. The AI tools currently available solve the documentation-writing problem (generating the note after the session) but none are specifically solving the pre-session-prep problem (surfacing what matters before the session starts).

---

## 2. Evidence

The proof this problem is real, not a hunch.

### Key quotes from research

- "Documentation is the bane of my ADHD existence." (u/More_Award6567, r/therapists, via getfreed.ai Reddit compilation)

- "Before I was working with Mentalyc, I had severe problems with keeping up with my notes. The notes give me insights that help me conceptualize my clients better." (Sophia Bakker, Temp LPC, Mentalyc testimonial)

- "Scribeberry has been a game-changer for my practice with regard to summarizing clinical data and pulling out themes -- tasks I struggle with due to ADHD. It's like having a second brain and allows me to be more present with clients." (Anonymous clinician, Trustpilot review of Scribeberry, via getfreed.ai)

- "When this has happened to me, I wrote a list of which clients had unfinished notes and tackled a few clients each day until I was caught up." (April Snow, therapist/author, sensitivetherapist.com)

- "On the surface, it sounded like a dream: less admin, more time with clients. But when I dug deeper into the privacy policy, I noticed vague language around data storage and third-party sharing." (Jessica Gaddy, DSW-C, LCSW, psychology.org)

- "I ultimately decided against adopting one that lacked HIPAA compliance and did not offer clarity on data handling." (Shari B. Kaplan, LCSW, psychology.org)

- "Had very incorrect information about the client. The note indicated past child sexual abuse and a medical condition, neither of which this client has ever experienced." (Anonymous therapist, Alma community forum, reported in ClearHealthCosts, March 2025)

- "My notes are coming back with things I haven't talked about with my client -- it's adding that my client has substance abuse and suicidal issues when they do not." (Anonymous therapist, Alma community forum, ClearHealthCosts, March 2025)

- "The note was inaccurate, portrayed my client as a child abuser, and did not stick to the principle of 'the minimum necessary.'" (Anonymous therapist, Alma community forum, ClearHealthCosts, March 2025)

- "With the AI-generated notes, I'm seeing errors... They take two forms, omissions and commissions... I'm going to start seeing problems in litigation and problems in licensing board cases, when the AI-generated notes are subpoenaed." (Frederic G. Reamer, PhD, Professor Emeritus of Social Work, Rhode Island College, ClearHealthCosts, March 2025)

- "General AI models are not HIPAA-compliant. But there are platforms that are HIPAA compliant and actually take it a step further with SOC2 Type 2 verification." (u/_Stock_Industry_3489_, r/therapists, via getfreed.ai Reddit compilation)

### Patterns we saw

- Documentation lag is universal and chronic in solo practice. Every source confirms therapists fall behind on notes. Workarounds include Sunday catch-up blocks, batching notes on "theme days," and shorthand symbols during session. None of these solve the problem -- they manage it.

- Pre-session review is recognized as best practice but routinely skipped due to back-to-back scheduling. The most common workaround is the open-ended session opener, which transfers the memory burden to the client. A second workaround is the sticky note per client -- a physical, handmade brief kept at the desk. Both workarounds confirm that therapists want a one-page, per-client context summary before each session.

- Therapists who adopt AI tools frame the benefit in terms that point toward pre-session context, not just note-writing speed. "Conceptualize my clients better," "like having a second brain," "more present with clients" -- these are not descriptions of a faster transcription tool. They describe wanting organized, accessible, client-specific history.

- AI adoption is active and accelerating in solo practice, with Freed, Mentalyc, Scribeberry, Autonotes, and Upheal all cited by working therapists. The primary stated motivation is time savings on documentation.

- AI hallucination in clinical notes is not hypothetical. ClearHealthCosts (March 2025) documented specific cases: fabricated trauma histories, invented diagnoses, fabricated risk factors, and content that violated HIPAA's "minimum necessary" standard by surfacing more than the therapist recorded. Expert Frederic Reamer predicts licensing board and litigation consequences. The APA Monitor reports at least 60% of psychologists are concerned about inaccurate AI outputs (APA Monitor, March 2026).

- Privacy and compliance concerns are causing a deliberate split. Therapists are not uniformly adopting. Named clinicians (Gaddy, Kaplan) describe evaluating and rejecting tools specifically because of opaque data policies. This is an informed rejection, not technophobia. The split does not correlate with age or tech fluency -- both camps include credentialed clinicians.

### What this tells us

The documentation burden in solo practice is severe, recurring, and well-evidenced. The gap the evidence exposes is narrower than "note-taking is hard": it is that no current tool is built specifically around pre-session prep. Therapists are using AI to write faster, but the behavior they describe wanting -- recall, synthesis, client-specific context -- points to a pre-session briefing product. The sticky-note-per-client workaround is a physical prototype of exactly what SessionBrief does. The hallucination evidence means any AI note product for therapists carries existential risk if accuracy is not addressed head-on. The therapists who are most actively looking for tools are also the most exposed to that risk.

---

## 3. Goals & Success Metrics

### Job to be done

When I am about to see a client I have not seen in one or two weeks, I want to read a focused one-page brief of where we left off and what matters for today, so I can walk in clinically present without spending 20 minutes digging through old notes -- and without asking the client "remind me where we left off," which transfers my memory failure to them at the moment they are most vulnerable.

### Success metrics

If this product shipped, we would measure:

1. Therapists open the client brief for at least 70% of scheduled sessions by week 4 of use. This is the core behavior. If therapists are not reading the brief before sessions, the product has not solved the prep problem.

2. At least 40% of therapists who open a brief tap at least one source note to verify a claim. Zero taps means either blind trust (a patient safety risk if the brief is wrong) or the brief is being ignored (a product failure). Both outcomes are bad for different reasons. This is a leading indicator of brief quality, not just brief usage, and gives signal within the first week rather than waiting for month-end surveys.

3. Therapists who use the brief rate their session-entry confidence at 4 or above on a 5-point scale, surveyed weekly via a single in-app prompt shown immediately after they close the brief. Monthly cadence is too slow to catch early churn -- if the brief is wrong once, therapists stop trusting it before a monthly survey fires.

4. At least 60% of therapists who complete onboarding (adding their first 3 clients and entering at least 2 notes per client) return the following week. Measures whether the tool earns a weekly habit, not just curiosity.

---

## 4. Solution Overview

SessionBrief is a per-client note organization tool for solo and small private-practice therapists. The therapist stores their session notes inside the tool, organized by client. Before each appointment, the tool generates a short pre-session brief -- drawn entirely from the therapist's own stored notes -- that surfaces recurring themes, flagged open threads, and what was discussed in the most recent session. The brief is not a new AI-generated interpretation of the client; it is a structured retrieval of what the therapist already wrote, with every item traceable to a source note. The therapist reads it in the 5 minutes before the session starts, walks in oriented, and does not have to ask the client to recap. The core promise: give therapists back the clinical context they already captured but cannot quickly find.

---

## 5. Key CUJs (Critical User Journeys)

| Priority | Category | CUJ | Description |
|---|---|---|---|
| P0 | Client setup | As a therapist, I want to create a client profile and store my notes for that client | Foundation of everything. No client history stored means no brief can be generated. |
| P0 | Note input | As a therapist, I want to add a session note for a specific client after our session | The core data-entry moment. Must support freeform typed notes and basic structure (date, session number). No audio recording in MVP. |
| P0 | Pre-session brief | When I have a session starting in 10 minutes and I cannot remember what the client was working through three weeks ago, I want to open one screen that tells me what mattered last time and what was left flagged as unresolved, so I can walk in clinically present -- and if I do not recognize a theme the brief surfaces, I want to tap it and read the exact sentences from my own notes that produced it, so I can decide in under 10 seconds whether to trust it before I walk in. | The central product value. The brief surfaces what was discussed, recurring themes, and therapist-flagged open threads. Source traceability is a hard UI requirement, not an optional feature: nothing in the brief is unsourced. |
| P1 | Session history view | As a therapist, I want to read the full chronological note history for a client in one place | Useful for longer-standing clients or when the brief needs more context. Not the primary daily use case. |
| P1 | Note editing | As a therapist, I want to edit a note I already saved | Notes written after a long day have errors. Editing is expected but not on the critical first-session path. Note: editing a note that sourced a brief item requires the brief to regenerate or flag the affected item as stale. |
| P2 | Scheduling integration | As a therapist, I want the brief to appear automatically when I have a session coming up today | Reduces the step of manually opening the client. Deferred because it requires calendar or EHR integration, which adds compliance and technical complexity. |

P0 = must have for MVP. P1 = next release. P2 = someday. Three P0s is correct for this product.

---

## 6. MVP Scope

This section expands the P0 CUJs into product detail. Not engineering detail. What does the user see, feel, and expect? What edge behavior should the prototype handle?

### P0 CUJ #1: Create a client profile and store notes

**What the user expects:** The therapist opens the app and sees a list of their clients. They tap "Add client" and enter a name (or initials -- many therapists use initials for privacy even in their own notes). They then add their first note: a date field, a session number, and a freeform text area. They save the note and see it appear in the client's timeline. From then on, the client appears in the main list with the date of the most recent session and a count of total notes.

**Edge behavior:** If the therapist has zero clients, the home screen shows an empty state with a clear "Add your first client" prompt, not a blank page. If they leave the note-entry form without saving, they get a confirmation prompt before losing the draft. Names or initials are accepted; the system never requires a full legal name.

**What success looks like:** The therapist finishes onboarding a single client with two notes stored, and the client appears on the home screen. The process takes under 5 minutes.

### P0 CUJ #2: Add a session note after a session

**What the user expects:** The therapist taps a client's name, sees their session timeline, and taps "Add note." The date defaults to today. They type their note in freeform -- whatever they would normally write in a progress note or process note. The note entry screen includes a small flag icon. Tapping it marks this note entry as an open thread -- something the therapist wants to surface in the next brief. They save. The note is immediately visible in the timeline, most-recent-first. No audio. No transcription. No format enforcement.

**Edge behavior:** If the therapist forgets to add a note the same day, they can change the date to a past date. If they want to write in shorthand, abbreviations, or unstructured paragraphs, the field accepts it without validation. There is no minimum word count, no required fields beyond date and text. The flag icon is optional and off by default.

**What success looks like:** The therapist writes a note in 3-5 minutes, optionally flags something as an open thread, saves it, and feels like they just put it somewhere they can find it again. It is faster than their current method (Word doc, EHR note field, or paper).

### P0 CUJ #3: Read the pre-session brief

**What the user expects:** The therapist has a session in 10 minutes. They tap the client's name and see a "Pre-session brief" section at the top, above the note timeline. The brief is one short page, divided into three parts: "Last session" (one paragraph summarizing the most recent note), "Recurring themes" (a bulleted list of topics that have appeared in multiple notes), and "Open threads" (items the therapist explicitly flagged in note entries as needing follow-up). Each theme and each open thread has a visible "source" indicator showing which session it came from. The therapist can tap any item and read the exact text from their note that produced it -- the specific sentences, not a paraphrase. If they do not recognize a theme, they tap it and read the source in under 10 seconds. Nothing in the brief is unsourced.

**Open threads are therapist-flagged only for MVP.** The brief displays flagged items verbatim, exactly as the therapist wrote them. There is no AI inference of what is unresolved. This is the right MVP choice for three reasons: AI inference of unresolved intent on short, idiosyncratic clinical text is a hard problem that produces unreliable output; fabricated open threads carry the same hallucination risk as fabricated themes; and explicit flagging gives therapists direct control over what appears in this section. AI-inferred open threads move to P2. If a client has no flagged items, the "Open threads" section shows "Nothing flagged yet. Use the flag icon when adding a note to mark something to revisit."

**Edge behavior:** If there is only one note, the "Recurring themes" section says "Add more notes to see patterns here" -- it does not fabricate content. If the most recent note is from more than 6 weeks ago, the brief flags this: "Last session was [date]. Review the full history before relying on this brief." If the note text is very short (one or two sentences), the brief reflects that honestly and does not pad. If the AI cannot find a reliable source passage for a generated theme, that theme is not shown. The brief shows fewer items rather than fabricating. This is the explicit design choice: a shorter, reliable brief over a longer, suspect one.

**What success looks like:** The therapist reads the brief in 3-4 minutes, recalls where the client is in their work, and walks into the session feeling oriented. They do not have to ask "remind me where we left off." If a theme surprises them, they tap it, read the source, and either confirm it or flag it as incorrect. They walk in trusting what they read because they can verify it.

### Explicitly out of scope for MVP

- No audio recording or transcription. The hallucination risk from audio-to-text AI generation is severe (ClearHealthCosts, March 2025). MVP takes text only, written by the therapist. This removes the need for session recording consent and reduces the hallucination surface.
- No AI note generation. The product does not write notes for therapists. It organizes and surfaces notes the therapist wrote.
- No EHR or practice management integration. The therapist enters notes here, in this tool. Integration with SimplePractice, TherapyNotes, or similar is a later-release problem.
- No client-facing features. The brief is for the therapist only. Sending session summaries to clients is a separate use case with separate consent requirements.
- No scheduling or calendar integration. The therapist opens the client manually before a session. Automatic brief delivery requires calendar data the MVP does not collect.
- No multi-clinician practice management. The MVP is for solo practitioners. Group practice features (shared client rosters, supervisor access) require different permission models.
- No AI inference of open threads. See P0 CUJ #3 above.

---

## 7. Requirements & Trade-offs

### Must-haves

1. The BAA must be signed before any client data can be entered. There is no workaround or demo mode that accepts real clinical content before the compliance step is complete.

2. During onboarding, the therapist reads a plain-English privacy summary (not just a link to a policy) that states: where notes are stored, who can access them, that no note content is used to train AI models, and how to export or delete their data. The BAA flow and privacy summary are required steps, not optional. If the therapist attempts to skip the BAA, they cannot proceed to client data entry.

3. Every claim in the pre-session brief must be traceable to a source note with a tap. The brief cannot contain any statement that the therapist cannot verify in under 10 seconds by reading the underlying text. Source traceability is a hard UI requirement on brief design, not a nice-to-have.

4. Note input must accept freeform text without format enforcement. Therapists write in shorthand, paragraphs, lists, abbreviations, and non-standard formats. The tool must accept all of it without validation friction.

5. If there is insufficient note history to generate a reliable brief, the brief must say so rather than generating thin or speculative content. Fewer items, honestly labeled, over more items with uncertain provenance.

6. The product must be HIPAA-compliant at launch, including a signed BAA and encrypted storage. This is not a future consideration. Multiple named clinicians in the evidence describe rejecting tools specifically for this gap.

### Nice-to-haves

1. AI inference of open threads (P2). For MVP, open threads are therapist-flagged only. AI-inferred open threads require reliable detection of unresolved intent in idiosyncratic short clinical text -- a hard NLP problem that is out of scope for MVP. When the product has enough usage data and evaluation infrastructure to validate inference accuracy, this moves to P1.

2. Export: all notes for a client as a plain-text or PDF file, suitable for transfer to a new EHR or for the therapist's own records.

3. A "note streak" or nudge that reminds the therapist to add a note if they have had a session in the last 24 hours but have not entered one. Gentle, not guilt-inducing.

### Trade-offs we are making

- **Text-only input over audio transcription:** We are choosing typed notes over audio-to-text AI generation because the documented hallucination risk (fabricated diagnoses, fabricated trauma histories, per ClearHealthCosts March 2025) is an existential threat to a product used for clinical records. This makes the tool slower to input but reliable. Therapists who want audio transcription have Freed and Mentalyc. We are solving a different problem.

- **Retrieval over generation:** The pre-session brief surfaces and organizes what the therapist wrote; it does not generate new clinical interpretations. This means the brief is bounded by the quality of what the therapist put in. A therapist with thin notes gets a thin brief. We are accepting this limitation rather than papering over it with AI-generated filler that cannot be verified.

- **Double-entry in v1:** We are requiring therapists to enter notes in SessionBrief separately from their EHR. This is a known design choice, not an open question. We accept that this reduces adoption among therapists who treat their EHR as primary and will not maintain two note systems. We believe therapists who are most frustrated by pre-session prep -- those who rely on the open-ended opener as a memory jog, or who keep a sticky note per client at their desk -- will tolerate this friction because the alternative, asking the client to recap, is worse. EHR integration is P1 and must be prioritized in the next release based on adoption data.

- **Open threads: explicit flagging over AI inference:** The brief shows therapist-flagged items only in the "Open threads" section for MVP. AI inference of what is unresolved from freeform clinical text is a hard NLP problem. Getting it wrong produces the same hallucination risk as fabricated themes. Getting it right requires an evaluation framework and test set we do not yet have. Explicit flagging is simpler, gives the therapist control, and is still clinically useful. AI inference of open threads is a P2 feature.

- **Solo practice over group practice:** The MVP is scoped to one clinician managing their own clients. Group practices need shared client records, supervisor access, and multi-user permissions. Building that now would slow the core use case significantly. Therapists in group practices already have IT and admin support; they are not our most acute user.

- **No scheduling integration at launch:** Automatic brief delivery would require calendar or EHR access. The compliance, integration, and maintenance cost of that is high for an MVP. The therapist opens the brief manually. This is less convenient but removes a significant integration dependency in the first version.

---

## 8. Risks & Open Questions

### What could kill this

- **AI hallucination risk is existential, not marginal.** Even though the MVP avoids AI note generation, the pre-session brief still uses AI to identify themes from freeform text. Any case where the brief misrepresents what a therapist wrote -- and the therapist acts on that misrepresentation in a session -- is a patient safety incident and a product-ending liability event. ClearHealthCosts (March 2025) documented exactly this failure mode in existing tools: fabricated abuse histories, fabricated diagnoses. The source traceability requirement in P0 CUJ #3 is a direct response to this risk, but it mitigates rather than eliminates it. If the AI theme-extraction layer produces errors that therapists do not catch, the product can harm clients and expose therapists to licensing consequences. This must be treated as the primary engineering and design constraint.

- **The "minimum necessary" hallucination risk.** Beyond fabrication, there is a second failure mode: the brief surfaces content that is technically present in the notes but that the therapist did not intend to foreground. Quote 16 from the research documents a therapist describing AI output that "did not stick to the principle of 'the minimum necessary.'" A brief that over-summarizes, elevates incidental detail to the level of a recurring theme, or generates clinical language from shorthand notes can itself constitute a HIPAA violation of the minimum necessary standard. This is not a duplicate of the fabrication risk -- it is a different failure mode in which the content is technically present but incorrectly weighted. Section 6 addresses this by showing fewer items rather than more, and by suppressing unsourced themes. The risk is still real and must be part of the evaluation framework for brief accuracy.

- **Compliance is a hard gate, not a feature.** Therapists who evaluate note tools specifically check for signed BAAs, HIPAA-compliant storage, and SOC 2 Type II certification (u/_Stock_Industry_3489_, r/therapists; Gaddy, Kaplan, psychology.org). If the product launches without these in place, the most compliance-aware therapists -- who are also the most likely early adopters in small practice -- will not use it. There is no "we'll add compliance later" path for a product holding clinical data. A signed BAA requires the company to have HIPAA-compliant infrastructure in place first, including contracts with every vendor in the stack (cloud provider, database, AI provider). This is weeks of legal and infrastructure work, not a checkbox.

- **Note quality determines brief quality.** The brief is only as good as the notes the therapist stores. Therapists in solo practice frequently write minimal, shorthand notes for compliance purposes and keep richer process notes separately (or not at all). If therapists store thin notes, the brief will be thin. There is no way to tell from the outside whether a therapist's notes are rich enough to produce a useful brief until they have used the product for several weeks.

- **Consent friction for recording is solved by not recording -- but typing is slower.** The MVP avoids the client recording consent problem entirely by not accepting audio. However, this means the therapist must type their notes. Therapists who adopted Freed or Mentalyc specifically because they eliminated post-session typing may not find a text-only tool compelling. The product is solving a different problem than those tools (pre-session prep vs. post-session documentation speed), but the overlap in target user means the comparison will be drawn.

- **Monetization is undefined.** The evidence does not tell us what solo-practice therapists will pay for pre-session prep tooling specifically. They pay for EHRs (SimplePractice starts at ~$29/month). Freed is ~$99/month. We do not know where a pre-session brief tool fits in their budget or whether they see it as an add-on to their existing EHR or a standalone product.

### Open questions

- **What is the activation event?** The Director's question is the right one: "What is the specific trigger that makes a therapist decide today is the day they start writing notes in a second system?" The evidence documents the pain clearly. It does not document a trigger -- the moment when the pain becomes acute enough that the therapist acts. Without an answer, the cold-start experience cannot be designed and the conversion problem cannot be solved. This requires direct interviews with 8-10 solo-practice therapists, not inference from existing evidence. This is the most important question the team has not answered.

- **Does the demand signal hold up to direct testing?** No therapist in the research said "I want a tool that stores my notes per client and gives me a brief before each session." The desire is real -- it appears in how they describe the value of Scribeberry and Mentalyc -- but it has not been articulated as a product feature request. Before building, we should interview 8-10 solo-practice therapists specifically about pre-session prep and the double-entry question to confirm the brief is the right format and that therapists will maintain a second note system to get it.

- **How thin is too thin?** We need to define the threshold below which the brief should decline to generate themes rather than produce unreliable ones. One note is clearly too few. Is three notes enough? Five? The answer affects the early-use experience significantly. This is also a conversion problem: a therapist who adds one client and two notes and sees "Add more notes to see patterns here" right after onboarding has experienced the product's worst moment at its most critical moment.

- **Should note import move to P1?** The Engineer identified the cold-start problem correctly: a new therapist onboarding with 10 existing clients sees 10 empty briefs. The week-1 retention metric depends on the brief being useful in week 1. Import of existing notes (from a Word doc, a PDF, or plain text) would address this without requiring EHR integration. The format-mismatch complexity is real but may be smaller than the conversion risk. This question should be answered before engineering begins.

- **What note format do solo-practice therapists actually write?** Process notes (unstructured, private) and progress notes (structured, in the EHR, billable) serve different purposes. If therapists are entering progress-note-style text, theme extraction may work well. If they are entering shorthand symbols and personal shorthand, it may not. We do not know from the evidence what format the notes the product will ingest actually look like.

- **How does a therapist introduce this tool to a client when the client asks?** The BAA governs the therapist's data handling, but the client has a right to know if their session information is stored in a third-party tool. We have not mapped the client-consent workflow for using SessionBrief, and getting this wrong creates HIPAA exposure. This is a P0 legal question that needs a legal answer before launch.

- **Is the brief retrieval or inference?** Section 4 describes retrieval. Theme extraction across freeform text is inference. These are not the same system. The answer determines the backend architecture, the latency profile, the HIPAA vendor relationships required, and the hallucination surface. This is the most important technical decision in the product and it is not yet made.
