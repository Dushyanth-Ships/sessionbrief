# Senior PM Review

**Document:** prd/prd-v1.md
**Reviewer:** Senior PM (peer)
**Date:** 2026-04-24

---

## Overall read

This PRD is genuinely strong in the places that matter most: the problem is specific, the evidence section is honest about source reliability, and the trade-offs in Section 7 are named with reasons rather than just listed. The main thing holding it back is that the CUJs are mostly wish statements dressed in professional language -- they name the actor and the feature but not the situation that triggers the need. Fix those and this is ready to circulate.

---

## CUJs that would be sharper

- **Current:** "As a therapist, I want to read a one-page brief before my next session with a client."
  **Sharper:** "When I have a session starting in 10 minutes and I cannot remember what the client was working through three weeks ago, I want to open one screen that tells me what mattered last time and what was left unresolved, so I can walk in clinically present without asking the client to catch me up."
  **Why:** The current version names the feature. The sharper version names the specific trigger (10-minute gap, memory gap) and the outcome that matters clinically (not transferring the recall burden to the client). The distinction between "read a brief" and "avoid asking the client to recap" is the whole product promise.

- **Current:** "As a therapist, I want to verify that the brief reflects what I actually wrote, not invented content."
  **Sharper:** "After reading a brief that flags a recurring theme I do not recognize, I want to tap that theme and read the exact sentences from my own notes that produced it, so I can decide in under 10 seconds whether to trust it before I walk into the session."
  **Why:** The current version names a fear (hallucination) but not the moment of use. The sharper version describes the verification gesture a real therapist performs under time pressure, and sets a concrete latency standard (under 10 seconds) that engineering can actually design against.

- **Current:** "As a therapist, I want to know that my client notes are stored securely and that I control who can access them."
  **Sharper:** "When a colleague asks me which AI tool I use and whether I have a signed BAA, I want to be able to name the storage location, state that no note content trains AI models, and confirm I have a BAA on file -- without digging through settings."
  **Why:** "Know that notes are stored securely" is the product team reassuring itself. The sharper version names the actual moment of accountability: a therapist justifying their tool choice to a peer or, more pressingly, to a licensing board. That is the standard the product must clear.

---

## Specificity gaps

- **Section 4, Solution Overview:** "The therapist reads it in the 5 minutes before the session starts, walks in oriented." The word "oriented" is doing a lot of work here without definition. Oriented to what, specifically? Which worry surfaced three sessions ago? What homework went unacknowledged? What diagnosis the client disputed? Define what "oriented" means in clinical terms -- the brief tells the therapist the three things they need to not start the session blind. Without that definition, the engineering team cannot prioritize what the brief must surface vs. what is optional.

- **Section 6, P0 CUJ #3:** "Recurring themes (a bulleted list of topics that have appeared in multiple notes)." How does the product determine what constitutes a "topic"? Appears in two notes? Three? Is "grief" and "grief around father's death" one theme or two? This is not an engineering question yet -- it is a product question about what the therapist expects to see. The spec leaves the answer entirely undefined, which means the first version will guess and probably guess wrong.

- **Section 6, P0 CUJ #3:** "Open threads (items the therapist noted as unresolved or worth following up)." The word "noted" suggests the AI is inferring open threads from unstructured text. But "noted" could also mean the therapist explicitly flagged something. These are completely different features with completely different reliability profiles. The PRD needs to say which one this is for MVP. The nice-to-have in Section 7 (a tagging system) implies the answer is "AI-inferred for now, explicit later" -- but that should be stated directly here, not left as an inference.

- **Section 3, Success Metrics:** Metric 2 reads "Therapists who use the brief rate their session-entry confidence at 4 or above on a 5-point scale in a monthly in-app survey." Monthly is too infrequent to catch early churn and too slow to inform iteration. If the brief is wrong once, therapists stop trusting it immediately -- not after a month. A weekly or per-brief prompt (one question, right after reading) would give signal when it matters. Name the cadence and the survey trigger point, not just the target score.

---

## Evidence that should have made it in

- **The workarounds table (research file, Workarounds section)** is not in the PRD at all. The sticky-note-per-client workaround, the open-ended opener, and the ADHD reward system are not just color -- they describe the current job the product is hiring to replace. At least two of these belong in Section 1 (The Problem) because they show the user's current best solution and why it fails. A therapist keeping a sticky note per client at their desk is the most direct evidence that the pre-session brief is the right product shape. It is a physical, handmade version of exactly what SessionBrief does. That analogy belongs in the PRD.

- **Quote 16 from the research:** "The note was inaccurate, portrayed my client as a child abuser, and did not stick to the principle of 'the minimum necessary.'" The "minimum necessary" HIPAA standard is not mentioned anywhere in the PRD. This is not just a compliance detail -- it is a design constraint. A brief that over-summarizes, surfaces information the therapist did not intend to foreground, or generates clinical language from shorthand notes could itself violate "minimum necessary." The PRD's hallucination section focuses on fabrication but ignores this second failure mode: not false content, but over-broad content. Section 8 (Risks) should name this explicitly.

- **The two-camp split (research Pattern P5):** The PRD mentions privacy skeptics briefly in Section 8 but does not use the research's sharper framing: "The split does not correlate cleanly with age or tech fluency -- both camps include credentialed clinicians." This matters for go-to-market. The PM should name which camp is the target early adopter and why. The skeptic camp is not the addressable market for v1, but the PRD never says that. It leaves the reader wondering whether the product is trying to convert skeptics or serve enthusiasts.

- **The Liliana Palacios detail (research, Specific Questions Answered section):** "clients loving session summaries sent to them -- a variant of per-session documentation reuse." This is a single sentence in the research but it points to a significant adjacency the PRD does not even list as a P2 or a future use case. Client-facing summaries are explicitly out of scope, which is fine. But the note that clients want this too strengthens the case for the product existing and should be acknowledged somewhere, even in Section 8 as a future direction.

---

## The section that needs more

**Section 5 (Key CUJs)** does the work that Section 8 (Risks and Open Questions) should also be doing -- but Section 8 is actually the stronger section here. The thin section is **Section 3 (Goals and Success Metrics)**.

The "Job to be done" statement is good. The three metrics are serviceable. But there is no leading indicator. Metric 1 (70% brief open rate by week 4) and Metric 3 (week-over-week retention) are four weeks out at minimum. If the product is wrong about the brief format, the team will not know until week 4. There is no day-1 or day-7 signal defined.

Specifically missing: a metric for brief quality, not just brief usage. A therapist can open the brief and find it unhelpful. Opening rate conflates "the brief is in the right place" with "the brief is worth reading." The PRD needs one metric that distinguishes those two cases. Suggested addition: percentage of therapists who, after opening a brief, tap at least one source note to verify a claim. Zero taps means either the brief is trusted blindly (a patient safety risk) or it is being ignored (a product failure). Both are bad for different reasons.

---

## The trade-off the PRD glossed over

Section 7 is honest about the four named trade-offs. The text-only vs. audio trade-off, the retrieval vs. generation trade-off, and the solo vs. group trade-off are all explained with reasons. This is good work.

The trade-off that is missing is this one: **the product requires therapists to maintain a second note system in parallel with their EHR.**

The PRD acknowledges this in Section 8 as an "open question" ("Will therapists who already use an EHR enter notes in two places?"). But it is not a question -- it is a certainty for the MVP, and it is a painful one. The product deliberately has no EHR integration. That means every therapist who adopts SessionBrief will write or paste their notes twice: once in their legal record (SimplePractice, TherapyNotes) and once here. That is not a risk to be investigated -- it is the current design. The PRD should say: "We are requiring double-entry in v1 and accepting that this will reduce adoption among therapists who treat their EHR as primary. We believe the therapists who are most frustrated by pre-session prep will tolerate this friction because the alternative -- asking the client to recap -- is worse." Say it plainly and own it. Leaving it as a question makes it look like the team has not faced it yet.

---

## One change that would most elevate this PRD

Add one sentence to the Job to be Done in Section 3 that names the explicit failure mode the product prevents.

**Current JTBD:** "When I am about to see a client I have not seen in one or two weeks, I want to read a focused one-page brief of where we left off and what matters for today, so I can walk in clinically present without spending 20 minutes digging through old notes."

**Revised JTBD:** "When I am about to see a client I have not seen in one or two weeks, I want to read a focused one-page brief of where we left off and what matters for today, so I can walk in clinically present without spending 20 minutes digging through old notes -- and without asking the client 'remind me where we left off,' which transfers my memory failure to them at the moment they are most vulnerable."

The research documents this workaround directly (TherapyDen source, open-ended opener used as a memory jog). It is the single most uncomfortable truth in the problem statement: the current coping strategy for therapist memory failure costs the client something at the start of every session where it happens. That is the reason this product needs to exist. Make a senior leader read that sentence and they will understand immediately why this is not a note-taking tool -- it is a clinical quality tool. That reframe changes how every reviewer reads the rest of the document.
