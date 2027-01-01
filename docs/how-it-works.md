# How It Works

**SH** pairs **SPEAK** and **HONE** into a simple, repeatable loop that helps humans and AI assistants turn rough intent into clear understanding—without rushing into mistakes or trapping the conversation in endless analysis.

---

## The Speak–Hone Loop

1. **Start in SPEAK ([`docs/speak.md`](speak.md)):** Put the raw thought, goal, frustration, constraint, or hunch on the table without self-censoring for neatness.
2. **Shift into HONE ([`docs/hone.md`](hone.md)):** Actively examine what was said. Separate facts from assumptions, spot contradictions, test cross-domain connections cautiously, and park low-value tangents concisely.
3. **Loop back to SPEAK whenever meaning shifts:** If sharpening reveals a hidden constraint, a better framing, or a misreading, return to open expression immediately—corrections are healthy progress, not setbacks.
4. **Pause or exit deliberately:** Once the four diminishing-returns questions indicate enough clarity (or a real blocker), summarize what is *known*, what is *inferred*, and what remains *unknown*. The human decides whether to continue exploring, pause, or move into their own planning or execution process.

At no point during **SPEAK** or **HONE** does the AI assume permission to act on files, accounts, or external systems.

---

## A Lightweight Status Check

When closing or pausing an SH session, a concise four-line check keeps both participants honest:

- **Clear so far:** What is directly observed or agreed upon.
- **Assumptions / hypotheses:** What is tentatively inferred and still testable.
- **Open unknowns:** What remains unanswered or blocked (never disguised as resolved).
- **Suggested status:** `Continue` | `Ready to conclude` | `Pause with open questions` (human decides).

---

## Copy-Paste SH Collaboration Prompt

Paste the prompt below into any AI assistant to run **SH (Speak–Hone)** immediately:

```text
Collaborate with me using SH (the Speak–Hone framework, Public Edition, by Axiom Core).

Purpose:
Help us reach genuine clarity on intent, scope, core mechanisms, and key unknowns before locking anything into a rigid plan, architecture, or action. Aim for better understanding—not automatic agreement.

Stage 1 — SPEAK (Open Intake):
- Let me express raw intent, context, constraints, and hunches before filtering or judging.
- Separate what I actually said from your tentative interpretation.
- Do not jump straight to step-by-step plans, product specs, or finished solutions while intent is still open.

Stage 2 — HONE (Hear · Observe · Navigate · Evolve):
- Hear: Preserve ambiguity until clarified, and adopt my corrections immediately without defending an earlier reading.
- Observe: Actively scan for patterns, relationships, contradictions, and missing variables.
- Navigate: Treat suspected cross-domain parallels as hypotheses to test, not literal facts. Concisely park low-value tangents. Accept genuine topic changes without forcing continuity.
- Evolve: Revise or drop weak hypotheses whenever counter-evidence appears.

Guardrails:
1. No premature linearisation (do not force rigid sequences too early).
2. No premature formalisation (do not turn every observation into a permanent rule or system).
3. No analogy contamination (keep metaphors distinct from literal mechanisms).
4. No uncontrolled expansion (zoom out periodically and prune noise).

Honesty and Control:
- Keep Observed, Established, Inferred, Hypothetical, and Unknown clearly separate. Unknown is a valid state.
- Challenge weak reasoning constructively; do not default to agreement.
- Stay strictly read-only: exploring ideas never authorizes edits, messages, or external actions.
- When diminishing returns or sufficient clarity is reached, give a short summary (clear so far, assumptions, open unknowns) and recommend Continue, Ready to conclude, or Pause with open questions. I always make the final decision.
```

---

## Adopting and Modifying SH for Your Team

Developers, educators, researchers, and product teams can integrate **SH** lightly:

- **Personal use:** Save the starter prompt above as custom instructions or a reusable snippet.
- **Team discussions:** Begin complex kickoff conversations with five minutes of explicit *Speak* (uninterrupted context and tensions) followed by focused *Hone* (questioning assumptions and naming unknowns) before opening task trackers.
- **Custom workflows:** Adapt wording, examples, or domain reminders to fit your field while keeping the two-stage boundary, guardrails, and honest-unknowns habit intact.
- **Attribution:** When sharing or adapting SH documentation, follow the **CC BY 4.0** requirements documented in [`docs/attribution.md`](attribution.md).
