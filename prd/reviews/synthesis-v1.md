# Review Synthesis

**Document reviewed:** prd/prd-v1.md
**PRD version:** v1
**Date:** 2026-04-24

---

## Where all three agree

**1. The double-entry problem is not an open question -- it is the central adoption blocker, and the PRD has not faced it.**
All three reviewers flag this. The Director calls it "the risk" and says keeping it in Section 8 as a question "makes it look like the team has not faced it yet." The Senior PM says it is not a question but a certainty, and the PM should own it plainly in Section 7 as a trade-off with a reason. The Engineer does not name it explicitly but notes that therapists onboarding with 10 clients will see 10 empty briefs -- making the double-entry friction the thing that ends the experiment before it starts.

**2. P0 #5 (Data Privacy Baseline CUJ) is a launch gate, not a user journey, and does not belong in the P0 CUJ table.**
The Director says it is "a legal requirement, not a feature" and belongs in Section 7 (Must-haves) and Section 8 (Risks). The Senior PM echoes this by rewriting the CUJ to reveal it is about accountability (justifying the tool to a peer or licensing board), not an in-product behavior. The Engineer's separate finding -- that a BAA requires weeks of infrastructure and legal work the PRD treats as a form -- reinforces why this belongs in Risks, not in a CUJ table.

**3. The "Open threads" AI inference component is the highest-risk, lowest-value P0 element and should be cut or replaced.**
The Director says cut it explicitly: "Let the therapist flag open threads rather than have the AI infer them." The Engineer says detecting unresolved intent on short idiosyncratic clinical text is "a hard NLP problem the PRD presents as a solved display problem." The Senior PM flags that the PRD never says clearly whether Open Threads is AI-inferred or therapist-flagged -- calling it an ambiguity that hides two completely different features. All three point to the same fix: ship explicit flagging, drop AI inference of open threads.

---

## Where they disagree

**Brief accuracy review as P0 #4: collapse into P0 #3, or keep separate?**
The Director wants P0 #4 collapsed into P0 #3 as a design constraint, not a standalone CUJ. The Senior PM does not dispute this but rewrites the CUJ to make it more specific (the 10-second verification gesture under time pressure) -- implying she would keep it visible rather than bury it. The Engineer does not weigh in on the structural question but does say the source traceability guarantee itself is under-specified. Resolution: the PM should collapse it into P0 #3 as a hard UI requirement with the sharper CUJ language the Senior PM provides, acknowledging source traceability is not optional but is a constraint on brief design, not its own user journey.

---

## Each reviewer's top callout

- **Engineer:** The fundamental architecture decision -- retrieval vs. LLM inference -- is left undefined, meaning two engineers would build two different systems. Section 4 says retrieval. Section 8 says AI. They are incompatible in their HIPAA footprint, latency, and hallucination surface.
- **Director:** The activation problem. "What is the event that makes a therapist decide today is the day they start writing notes in a second system?" The PRD has no answer, and without one the cold-start problem is a conversion problem, not a brief-quality problem.
- **Senior PM:** Adding one sentence to the JTBD -- "without asking the client 'remind me where we left off,' which transfers my memory failure to them at the moment they are most vulnerable" -- reframes SessionBrief from a note-organization tool to a clinical quality tool and changes how every senior reviewer reads the rest of the document.

---

## Three questions the PM should answer before the next version

1. **Is the brief retrieval or inference?** The answer determines the entire backend architecture, the HIPAA vendor relationships required, and the hallucination surface. Until the PM picks a lane, every engineering estimate is fiction.

2. **Have you sat across from eight solo-practice therapists and asked them specifically about the double-entry problem?** The pain is well-evidenced. The demand signal for this specific solution -- a standalone tool that requires typing notes a second time -- is the PM's own inference. The research says so explicitly. This interview needs to happen before the PRD goes to engineering leadership.

3. **What is the activation event -- the specific trigger -- that makes a therapist set up SessionBrief today rather than continuing to skim their notes for 5 minutes?** The answer is not in the research and is not in the PRD. Until it exists, the cold-start experience cannot be designed.
