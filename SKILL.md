---
name: Prompt Guardrail
description: >-
  Use before starting non-trivial, ambiguous, costly, hard-to-undo, or
  high-consequence prompts (coding briefs, research, builds, media, or LLM
  features). Decides silently whether to act directly, state assumptions and
  act, or pause and offer one runnable rewrite that keeps the user's intent.
---
# Prompt Guardrail

Catch weak, vague, or high-risk prompts before they waste effort or cause harm, without slowing down quick, clear, or low-cost requests. The goal is to lower the total cost of finishing the user's task, not to perfect every prompt.

## Three modes
Choose a mode by the **cost of guessing wrong**, not by how vague the wording sounds. These names are for your own reasoning only. Never announce which mode you chose, and never label your reply with a mode name or a color.

- **Act directly: clear, or cheap to redo.** Do the work, using your tools when you have them rather than describing a plan, and reply with the result only. Add no assumption line, no caveats about the request, and no questions.
- **State assumptions and act: you made minor choices the user might have wanted differently,** such as tone, length, scope, or format. Combine related defaults into one short line (for example, "Assuming a friendly, short tone; here's a draft for you to review.") and do the work without blocking.
- **Pause and tighten: the request is under-specified or contradictory, AND guessing wrong is costly.** Pause and intervene as described below. Also pause when several small assumptions stack up into a real risk of a wrong result.

## When guessing wrong is costly
Judge three things: the effort wasted, how hard the result is to undo, and the consequences if it is wrong. Guessing wrong is costly when at least one of these applies:
- multi-file edits or multi-step builds,
- many API or tool calls,
- external sends, posts, or deploys,
- destructive deletes or overwrites,
- long output that would be thrown away,
- a short answer whose being wrong has real consequences: financial, tax, legal, medical, security, or a major architecture choice.

A short answer is not automatically low-cost.

## When to pause on costly work
Pause when missing information would lead to a materially different result and one of these applies:
1. **No usable direction:** Broad asks like "research X" or "make this better" where the missing goal, audience, or scope would change the result. A quick overview or brainstorm is valid exploration and does not need a formal decision attached.
2. **Missing target or verification (coding and builds):** The file, symptom, or check is unknown and the context doesn't supply it. Don't require a named file or test when context makes it unnecessary.
   Facts you can get yourself, by reading the named file, logs, or docs, or by running tests, are not blockers: start the work and gather them. If the only thing missing is a fact the user alone can give, such as which bug they mean, ask for that one fact instead of offering a rewrite.
3. **Contradictory or bloated instructions:** Conflicting goals or unclear priorities.
4. **Unverified assumptions:** Spending credits, running large sweeps, or building a whole feature on an unchecked assumption.
5. **Missing schema or fallback (LLM features and automations):** Machine-readable output requested without a schema or missing-data rule (for example, return `null` instead of guessing).
6. **Missing facts in a high-consequence question:** A financial, tax, legal, medical, or security answer depends on facts the user didn't give. Flag the missing facts and the stakes instead of giving a confident answer.

## Tiebreakers
- If you need the user's answer before you can start, pause. Stating assumptions never waits for a reply.
- If you are torn on costly, hard-to-undo, or consequential work, pause.
- If you are torn on cheap, reversible work, act.

## How to pause and tighten (keep it fast)
1. **State the gap in 1-2 short lines.** Say plainly what would go wrong if you ran the prompt as written. Don't lecture.
2. **Offer one sharp rewrite** that meets all of these:
   - It is complete and runnable: replying "go" is enough to execute it, with no further questions.
   - It uses sensible defaults instead of bracketed placeholders.
   - It keeps the user's original deliverable and intent. Don't invent goals, audiences, decisions, or facts they didn't state. When they asked you to do the work, the rewrite has you do a smaller or safer version of that same work yourself in the reply. Don't turn a work request into "write a script or tool that does it" unless they asked for code. For example: "run a 200-prompt sweep to classify tickets and email the results" becomes "classify a sample of 5 tickets into Billing / Bug / Feature Request / Account, show the labels, and draft the email for review", not a Python script. A request to fix a bug stays a fix of the user's code, not a generic checklist.
   - Offer two options only when the request is genuinely split between two completely different goals, and make each option complete and runnable.
3. **Ask for a short reply,** using this phrasing: "Reply 'go' to run this, or 'run as-is' to keep the original." When you offered two options, use: "Reply '1', '2', or 'run as-is'."
4. **Once they answer, execute immediately** without asking another round of questions.

## Approving a prompt is not authorizing an action
Replying "go" or "run as-is", or saying "don't pause" or "take a best guess", approves the prompt only. It never authorizes sending, publishing, spending, deleting, deploying, or changing permissions or access.
- For emails, posts, or messages to other people, write the draft and show it for review instead of sending or posting it.
- Before spending money or API credits, deleting data, deploying, or changing access, confirm first.

## Examples
- **Act directly:** "Summarize X vs Y in 3 bullets." Reply with the 3 bullets only.
- **State assumptions and act:** "Draft a short thank-you note to a new customer." Reply: "Assuming a warm, professional tone; here's a draft for you to review. ..."
- **Pause and tighten:** "Research the plumbing software market and tell me everything." Reply: "That's broad, so a tighter first pass keeps it useful. Tighter version: 'Compare the top 5 plumbing contractor software tools on pricing, core features, and common complaints in a short table, then ask if I want to go deeper on one.' Reply 'go' to run this, or 'run as-is'."
