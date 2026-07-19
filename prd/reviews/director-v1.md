# Director Review

**Document:** prd/prd-v1.md
**Reviewer:** Director of Product
**Date:** 2026-04-24

---

## Scope verdict

Tight, with one structural tension that needs resolving before this goes anywhere.

---

## The strategic story in one sentence

SessionBrief gives solo-practice therapists a reliable, source-verified pre-session brief drawn from their own typed notes, so they walk into every session clinically oriented without the 20-minute dig or the client recap workaround.

---

## Prioritization concerns

- **P0 #4 (brief accuracy review) is doing double duty as a liability shield, not a user behavior.** The PRD says "the hallucination risk makes this non-negotiable for MVP." That argument is correct, but it is a risk argument, not a user journey. The therapist does not open the app thinking "I want to verify sources." They open it thinking "I need to remember where I left off." Source verification is a design constraint baked into P0 #3, not a standalone CUJ. Calling it P0 #4 inflates the P0 count and obscures what the product actually is. Collapse it into P0 #3 as a hard requirement on the brief UI and you go from five P0s to four -- and the table gets cleaner.

- **P0 #5 (data privacy baseline) is a launch prerequisite, not a user journey.** The PRD itself hedges here: "Without this, adoption stops before it starts." That sentence is the tell. A CUJ describes something a user does in the product. Signing a BAA and reading a plain-English privacy summary during onboarding is a gate -- it is closer to a legal requirement than a feature. It belongs in section 7 (Requirements and Trade-offs) as a hard must-have, and in section 8 (Risks) as the hard launch gate it already is. Keeping it as P0 #5 makes the CUJ table look like it has five P0s when the product really has three core behaviors and two cross-cutting constraints.

- **The P1/P2 distinction is reasonable but note editing (P1) deserves a stronger justification.** The PRD says editing is "not on the critical first-session path." True. But if a therapist saves a note, reads the brief the following week, and the brief surfaces something she wrote incorrectly -- she cannot fix it without P1 edit capability. The brief accuracy problem and the no-editing-until-P1 decision are in tension. The PRD does not acknowledge this.

---

## Where the problem and the solution do not match

They mostly match, and the PRD earns credit for the directness of the framing. The problem in section 1 is "nothing automatically surfaces what mattered last time." The solution in section 4 is a pre-session brief drawn from the therapist's own stored notes. That is a direct answer.

The one gap worth naming: section 1 describes a therapist who is already writing notes elsewhere -- in an EHR, a Word doc, on paper. The solution in section 4 asks that same therapist to write notes again, inside SessionBrief. The PRD acknowledges this in section 8 ("Will therapists who already use an EHR enter notes in two places?") but does not resolve it. That open question is not a minor edge case. It is the central adoption friction for every therapist who already has a documentation workflow. A product that asks its target user to maintain two note systems to solve the problem of not being able to find their notes has a real problem-solution fit question at its core. The PRD surfaces it honestly but then leaves it sitting in section 8 as if it were one of several risks. It is the risk.

---

## The question a harder boss will ask

"You are asking therapists to type notes into a second system they do not bill from, that does not talk to their EHR, and that requires a separate onboarding and BAA -- in exchange for a brief they could generate by reading their own notes for five minutes. What is the activation event that makes a therapist decide today is the day they start doing that?"

The PRD does not have an answer to this. The success metric in section 3 measures retention at week 4, but it does not address how the therapist gets to week 1 with enough notes in the system for the brief to be useful. The minimum viable note history threshold is sitting in section 8 as an open question ("Is three notes enough? Five?"), but it is also a conversion problem: a therapist who adds one client and two notes and then sees "Add more notes to see patterns here" has experienced the product's worst moment right after its most critical moment. The PRD has not thought through the cold-start experience as a conversion problem, only as a brief-quality problem.

---

## What gets cut first

If the team has half the capacity, cut the "Open threads" component from the pre-session brief (P0 #3).

Here is why. The brief has three parts: "Last session," "Recurring themes," and "Open threads." "Last session" is a summary of the most recent note -- straightforward retrieval. "Recurring themes" requires pattern detection across multiple notes -- harder but core to the product's differentiation. "Open threads" requires the AI to infer what is unresolved -- that is the highest-ambiguity task in the entire product and the most likely source of hallucination. The PRD even offers a workaround in section 7's nice-to-haves: "a simple tagging or flagging system so the therapist can mark a note entry as 'follow up next session.'" That is the right call. Let the therapist flag open threads explicitly rather than have the AI infer them. Cut the inference, ship the flag. The brief is still differentiated. The hallucination surface shrinks materially. And the PM has not compromised the core promise.

---

## One question I'd ask the PM in the room

"You have eight open questions in section 8. Which one have you already gone and talked to three therapists about, and what did they say?"

The research is solid on the pain. The demand signal for the specific solution -- a standalone note-storage-plus-brief tool that requires double entry -- is the PM's own inference. The PRD says so explicitly: "No therapist in the research said 'I want a tool that stores my notes per client and gives me a brief before each session.'" Before this goes to engineering leadership or a design partner, the PM needs to have sat across from eight solo-practice therapists and asked them specifically about the double-entry problem and the cold-start problem. Everything else in this PRD is well-argued. That is the gap that would change my confidence in whether we are building the right thing.
