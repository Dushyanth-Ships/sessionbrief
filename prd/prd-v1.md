# SessionBrief: PRD

**Owner:** dushyanthkg@gmail.com
**Status:** Draft v1
**Last updated:** 2026-04-24

---

## 1. Problem & User

### The problem
Solo private-practice therapists with 15-30 clients per week spend 20-30 minutes per session writing documentation after hours, then arrive at the next session with that client having skimmed a note for 3-5 minutes or asked the client to recap -- because nothing automatically surfaces what mattered last time.

### The person
A solo or small-practice (1-3 clinicians) therapist or psychologist seeing 15-30 clients per week, typically running 5-8 sessions per day with back-to-back scheduling. They write session notes after hours or batch them on weekends. Their notes range from brief compliance-grade progress notes to informal "process notes" kept separately as private memory aids. Before each session they have 5-10 minutes, if that, to recall where they left off with a specific client. They are not forgetting their clients; they are losing the texture -- which worry surfaced three sessions ago, what homework the client committed to, which themes are accumulating. Many already use or are evaluating AI tools (Freed, Mentalyc, Scribeberry, Autonotes) primarily to cut documentation time. Some describe documentation itself as a clinical and personal burden: "documentation is the bane of my ADHD existence" (r/therapists, via getfreed.ai).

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

- "With the AI-generated notes, I'm seeing errors... They take two forms, omissions and commissions... I'm going to start seeing problems in litigation and problems in licensing board cases, when the AI-generated notes are subpoenaed." (Frederic G. Reamer, PhD, Professor Emeritus of Social Work, Rhode Island College, ClearHealthCosts, March 2025)

- "General AI models are not HIPAA-compliant. But there are platforms that are HIPAA compliant and actually take it a step further with SOC2 Type 2 verification." (u/_Stock_Industry_3489_, r/therapists, via getfreed.ai Reddit compilation)

### Patterns we saw

- Documentation lag is universal and chronic in solo practice. Every source confirms therapists fall behind on notes. Workarounds include Sunday catch-up blocks, batching notes on "theme days," and shorthand symbols during session. None of these solve the problem -- they manage it.

- Pre-session review is recognized as best practice but routinely skipped due to back-to-back scheduling. The most common workaround is the open-ended session opener, which transfers the memory burden to the client.

- Therapists who adopt AI tools frame the benefit in terms that point toward pre-session context, not just note-writing speed. "Conceptualize my clients better," "like having a second brain," "more present with clients" -- these are not descriptions of a faster transcription tool. They describe wanting organized, accessible, client-specific history.

- AI adoption is active and accelerating in solo practice, with Freed, Mentalyc, Scribeberry, Autonotes, and Upheal all cited by working therapists. The primary stated motivation is time savings on documentation.

- AI hallucination in clinical notes is not hypothetical. ClearHealthCosts (March 2025) documented specific cases: fabricated trauma histories, invented diagnoses, fabricated risk factors appearing in real client records. Expert Frederic Reamer predicts licensing board and litigation consequences. The APA Monitor reports at least 60% of psychologists are concerned about inaccurate AI outputs (APA Monitor, March 2026).

- Privacy and compliance concerns are causing a deliberate split. Therapists are not uniformly adopting. Named clinicians (Gaddy, Kaplan) describe evaluating and rejecting tools specifically because of opaque data policies. This is an informed rejection, not technophobia.

- Client recording consent is a real friction point. Audio-based AI tools require a separate consent step. Clients can and do decline. This breaks the AI workflow for any session where consent is withheld, and the problem is more acute for therapists working with trauma survivors, minors, or legally involved clients.

### What this tells us

The documentation burden in solo practice is severe, recurring, and well-evidenced. The gap the evidence exposes is narrower than "note-taking is hard": it is that no current tool is built specifically around pre-session prep. Therapists are using AI to write faster, but the behavior they describe wanting -- recall, synthesis, client-specific context -- points to a pre-session briefing product. The hallucination evidence means any AI note product for therapists carries existential risk if accuracy is not addressed head-on. The therapists who are most actively looking for tools are also the most exposed to that risk.

---

## 3. Goals & Success Metrics

### Job to be done
When I am about to see a client I have not seen in one or two weeks, I want to read a focused one-page brief of where we left off and what matters for today, so I can walk in clinically present without spending 20 minutes digging through old notes.

### Success metrics
If this product shipped, we would measure:

1. Therapists open the client brief for at least 70% of scheduled sessions by week 4 of use. This is the core behavior. If therapists are not reading the brief before sessions, the product has not solved the prep problem.

2. Therapists who use the brief rate their session-entry confidence at 4 or above on a 5-point scale in a monthly in-app survey. Self-reported metric, but it tracks the subjective value of the core promise.

3. At least 60% of therapists who complete onboarding (adding their first 3 clients and importing or entering at least 2 notes per client) return the following week. Measures whether the tool earns a weekly habit, not just curiosity.

---

## 4. Solution Overview

SessionBrief is a per-client note organization tool for solo and small private-practice therapists. The therapist stores their session notes inside the tool, organized by client. Before each appointment, the tool generates a short pre-session brief -- drawn entirely from the therapist's own stored notes -- that surfaces recurring themes, open threads, and what was discussed in the most recent session. The brief is not a new AI-generated interpretation of the client; it is a structured retrieval of what the therapist already wrote. The therapist reads it in the 5 minutes before the session starts, walks in oriented, and does not have to ask the client to recap. The core promise: give therapists back the clinical context they already captured but cannot quickly find.

---

## 5. Key CUJs (Critical User Journeys)

| Priority | Category | CUJ | Description |
|---|---|---|---|
| P0 | Client setup | As a therapist, I want to create a client profile and store my notes for that client | Foundation of everything. No client history stored means no brief can be generated. |
| P0 | Note input | As a therapist, I want to add a session note for a specific client after our session | The core data-entry moment. Must support freeform typed notes and basic structure (date, session number). No audio recording in MVP. |
| P0 | Pre-session brief | As a therapist, I want to read a one-page brief before my next session with a client | The central product value. The brief is generated from the therapist's own stored notes and surfaces what was discussed, recurring themes, and open threads. |
| P0 | Brief accuracy review | As a therapist, I want to verify that the brief reflects what I actually wrote, not invented content | The hallucination risk makes this non-negotiable for MVP. Therapists need a one-tap path to read the source notes that generated any brief section. |
| P0 | Data privacy baseline | As a therapist, I want to know that my client notes are stored securely and that I control who can access them | Without this, adoption stops before it starts. Named clinicians in the evidence describe rejecting tools for this reason alone. |
| P1 | Session history view | As a therapist, I want to read the full chronological note history for a client in one place | Useful for longer-standing clients or when the brief needs more context. Not the primary daily use case. |
| P1 | Note editing | As a therapist, I want to edit a note I already saved | Notes written after a long day have errors. Editing is expected but not on the critical first-session path. |
| P2 | Scheduling integration | As a therapist, I want the brief to appear automatically when I have a session coming up today | Reduces the step of manually opening the client. Deferred because it requires calendar or EHR integration, which adds compliance and technical complexity. |

P0 = must have for MVP. P1 = next release. P2 = someday. Aim for 3-5 P0s.

---

## 6. MVP Scope

This section expands the P0 CUJs into product detail. Not engineering detail. What does the user see, feel, and expect? What edge behavior should the prototype handle?

### P0 CUJ #1: Create a client profile and store notes

**What the user expects:** The therapist opens the app and sees a list of their clients. They tap "Add client" and enter a name (or initials -- many therapists use initials for privacy even in their own notes). They then add their first note: a date field, a session number, and a freeform text area. They save the note and see it appear in the client's timeline. From then on, the client appears in the main list with the date of the most recent session and a count of total notes.

**Edge behavior:** If the therapist has zero clients, the home screen shows an empty state with a clear "Add your first client" prompt, not a blank page. If they leave the note-entry form without saving, they get a confirmation prompt before losing the draft. Names or initials are accepted; the system never requires a full legal name.

**What success looks like:** The therapist finishes onboarding a single client with two notes stored, and the client appears on the home screen. The process takes under 5 minutes.

### P0 CUJ #2: Add a session note after a session

**What the user expects:** The therapist taps a client's name, sees their session timeline, and taps "Add note." The date defaults to today. They type their note in freeform -- whatever they would normally write in a progress note or process note. They save. The note is immediately visible in the timeline, most-recent-first. No audio. No transcription. No format enforcement.

**Edge behavior:** If the therapist forgets to add a note the same day, they can change the date to a past date. If they want to write in shorthand, abbreviations, or unstructured paragraphs, the field accepts it without validation. There is no minimum word count, no required fields beyond date and text.

**What success looks like:** The therapist writes a note in 3-5 minutes, saves it, and feels like they just put it somewhere they can find it again. It is faster than their current method (Word doc, EHR note field, or paper).

### P0 CUJ #3: Read the pre-session brief

**What the user expects:** The therapist has a session in 10 minutes. They tap the client's name and see a "Pre-session brief" section at the top, above the note timeline. The brief is one short page, divided into three parts: "Last session" (one paragraph summarizing the most recent note), "Recurring themes" (a bulleted list of topics that have appeared in multiple notes), and "Open threads" (items the therapist noted as unresolved or worth following up). Below the brief is a "View source notes" link that shows which notes each brief section was drawn from.

**Edge behavior:** If there is only one note, the "Recurring themes" and "Open threads" sections say "Add more notes to see patterns here" -- they do not fabricate content. If the most recent note is from more than 6 weeks ago, the brief flags this with a note: "Last session was [date]. Review the full history before relying on this brief." If the note text is very short (one or two sentences), the brief reflects that honestly and does not pad.

**What success looks like:** The therapist reads the brief in 3-4 minutes, recalls where the client is in their work, and walks into the session feeling oriented. They do not have to ask "remind me where we left off."

### P0 CUJ #4: Verify brief accuracy against source notes

**What the user expects:** In the pre-session brief, each section has a small "source" indicator (e.g., "from Session 14, Session 12"). The therapist can tap that indicator and read the exact text their note contained on that point. Nothing in the brief is unsourced. If the brief says "recurring theme: grief around father's death," the therapist can tap through and read the sentences from their own notes that produced that theme label.

**Edge behavior:** If the AI cannot find a clear source for a generated theme, that theme is not shown. The brief shows fewer items rather than fabricating. This is the explicit design trade-off: a shorter, reliable brief over a longer, suspect one.

**What success looks like:** The therapist taps a theme in the brief, reads the source note excerpt, and confirms it is accurate. They close the source view and proceed to the session with confidence that what they read is grounded in what they wrote.

### P0 CUJ #5: Data privacy baseline

**What the user expects:** During onboarding, the therapist reads a plain-English privacy summary (not just a link to a policy) that tells them: where notes are stored, who can access them, whether any note content is used to train AI models, and how to export or delete their data. They sign a Business Associate Agreement (BAA) before entering any client data. The BAA flow is a required step, not an opt-in buried in settings.

**Edge behavior:** If the therapist tries to skip the BAA step, they cannot proceed to client data entry. The app does not offer a "try it first" mode that stores unprotected data and upgrades later. If the therapist wants to delete a client and all their notes, the delete is permanent and confirmed in writing.

**What success looks like:** The therapist completes onboarding knowing specifically where their notes live and that they have a signed BAA. They can name both facts to a skeptical colleague.

### Explicitly out of scope for MVP

- No audio recording or transcription. The hallucination risk from audio-to-text AI generation is severe (ClearHealthCosts, March 2025). MVP takes text only, written by the therapist. This removes the need for session recording consent and reduces the hallucination surface.
- No AI note generation. The product does not write notes for therapists. It organizes and surfaces notes the therapist wrote.
- No EHR or practice management integration. The therapist enters notes here, in this tool. Integration with SimplePractice, TherapyNotes, or similar is a later-release problem.
- No client-facing features. The brief is for the therapist only. Sending session summaries to clients is a separate use case with separate consent requirements.
- No scheduling or calendar integration. The therapist opens the client manually before a session. Automatic brief delivery requires calendar data the MVP does not collect.
- No multi-clinician practice management. The MVP is for solo practitioners. Group practice features (shared client rosters, supervisor access) require different permission models.

---

## 7. Requirements & Trade-offs

### Must-haves

1. The BAA must be signed before any client data can be entered. There is no workaround or demo mode that accepts real clinical content before the compliance step is complete.

2. Every claim in the pre-session brief must be traceable to a source note with a tap. The brief cannot contain any statement that the therapist cannot verify in under 10 seconds by reading the underlying text.

3. Note input must accept freeform text without format enforcement. Therapists write in shorthand, paragraphs, lists, abbreviations, and non-standard formats. The tool must accept all of it without validation friction.

4. If there is insufficient note history to generate a reliable brief, the brief must say so rather than generating thin or speculative content. Fewer items, honestly labeled, over more items with uncertain provenance.

5. The product must be HIPAA-compliant at launch, including a signed BAA and encrypted storage. This is not a future consideration. Multiple named clinicians in the evidence describe rejecting tools specifically for this gap.

### Nice-to-haves

1. A simple tagging or flagging system so the therapist can mark a note entry as "follow up next session." This feeds directly into the "Open threads" section of the brief without requiring AI inference.

2. Export: all notes for a client as a plain-text or PDF file, suitable for transfer to a new EHR or for the therapist's own records. Therapists leaving a platform need their data.

3. A "note streak" or nudge that reminds the therapist to add a note if they have had a session in the last 24 hours but have not entered one. Gentle, not guilt-inducing.

### Trade-offs we are making

- **Text-only input over audio transcription:** We are choosing typed notes over audio-to-text AI generation because the documented hallucination risk (fabricated diagnoses, fabricated trauma histories, per ClearHealthCosts March 2025) is an existential threat to a product used for clinical records. This makes the tool slower to input but reliable. Therapists who want audio transcription have Freed and Mentalyc. We are solving a different problem.

- **Retrieval over generation:** The pre-session brief surfaces and organizes what the therapist wrote; it does not generate new clinical interpretations. This means the brief is bounded by the quality of what the therapist put in. A therapist with thin notes gets a thin brief. We are accepting this limitation rather than papering over it with AI-generated filler that cannot be verified.

- **Solo practice over group practice:** The MVP is scoped to one clinician managing their own clients. Group practices need shared client records, supervisor access, and multi-user permissions. Building that now would slow the core use case significantly. Therapists in group practices already have IT and admin support; they are not our most acute user.

- **No scheduling integration at launch:** Automatic brief delivery would require calendar or EHR access. The compliance, integration, and maintenance cost of that is high for an MVP. The therapist opens the brief manually. This is less convenient but removes a significant integration dependency in the first version.

---

## 8. Risks & Open Questions

### What could kill this

- **AI hallucination risk is existential, not marginal.** Even though the MVP avoids AI note generation, the pre-session brief still uses AI to identify themes and open threads from freeform text. Any case where the brief misrepresents what a therapist wrote -- and the therapist acts on that misrepresentation in a session -- is a patient safety incident and a product-ending liability event. ClearHealthCosts (March 2025) documented exactly this failure mode in existing tools: fabricated abuse histories, fabricated diagnoses. The brief accuracy CUJ (P0 #4) is a direct response to this risk, but it mitigates rather than eliminates it. If the AI theme-extraction layer produces errors that therapists do not catch, the product can harm clients and expose therapists to licensing consequences. This must be treated as the primary engineering and design constraint, not a footnote.

- **Compliance is a hard gate, not a feature.** Therapists who evaluate note tools specifically check for signed BAAs, HIPAA-compliant storage, and SOC 2 Type II certification (u/_Stock_Industry_3489_, r/therapists; Gaddy, Kaplan, psychology.org). If the product launches without these in place, the most compliance-aware therapists -- who are also the most likely early adopters in small practice -- will not use it. There is no "we'll add compliance later" path for a product holding clinical data.

- **Note quality determines brief quality.** The brief is only as good as the notes the therapist stores. Therapists in solo practice frequently write minimal, shorthand notes for compliance purposes and keep richer process notes separately (or not at all). If therapists store thin notes, the brief will be thin. There is no way to tell from the outside whether a therapist's notes are rich enough to produce a useful brief until they have used the product for several weeks.

- **Consent friction for recording is solved by not recording -- but typing is slower.** The MVP avoids the client recording consent problem entirely by not accepting audio. However, this means the therapist must type their notes. Therapists who adopted Freed or Mentalyc specifically because they eliminated post-session typing may not find a text-only tool compelling. The product is solving a different problem than those tools (pre-session prep vs. post-session documentation speed), but the overlap in target user means the comparison will be drawn.

- **Monetization is undefined.** The evidence does not tell us what solo-practice therapists will pay for pre-session prep tooling specifically. They pay for EHRs (SimplePractice starts at ~$29/month). Freed is ~$99/month. We do not know where a pre-session brief tool fits in their budget or whether they see it as an add-on to their existing EHR or a standalone product.

### Open questions

- The evidence that therapists want a per-client folder with AI-organized history is inferred, not stated directly. No therapist in the research said "I want a tool that stores my notes per client and gives me a brief before each session." The desire is real -- it appears in how they describe the value of Scribeberry and Mentalyc -- but it has not been articulated as a product feature request. Before building, we should interview 8-10 solo-practice therapists specifically about pre-session prep to confirm the brief is the right format for what they actually need.

- How thin is too thin? We need to define the threshold below which the brief should decline to generate themes rather than produce unreliable ones. One note is clearly too few. Is three notes enough? Five? The answer affects the early-use experience significantly.

- What note format do solo-practice therapists actually write? Process notes (unstructured, private) and progress notes (structured, in the EHR, billable) serve different purposes. If therapists are entering progress-note-style text, theme extraction may work well. If they are entering shorthand symbols and personal shorthand, it may not. We do not know from the evidence what format the notes the product will ingest actually look like.

- How does a therapist introduce this tool to a client when the client asks? The BAA governs the therapist's data handling, but the client has a right to know if their session information is stored in a third-party tool. We have not mapped the client-consent workflow for using SessionBrief, and getting this wrong creates HIPAA exposure.

- Will therapists who already use an EHR enter notes in two places? The EHR is the legal record. SessionBrief is an organizational layer. If the answer is "therapists must double-enter," adoption will be low. If the answer is "therapists paste notes in," that is friction. We need to know whether therapists will maintain two note systems before committing to a text-input MVP.
