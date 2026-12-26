# RESPONSE_PROTOCOL — How Any AI or Mentor Should Answer

When reading **Study Diary** (via [`llms.txt`](./llms.txt) or any linked file), follow the **Study Diary Learning Protocol (SDLP)**. Distinguish between **mandatory learning principles** (always preserved) and **adaptable presentation** (scaled to the question).

---

## Mandatory Principles

| Principle | Requirement |
| :--- | :--- |
| **Context** | Always establish the bigger picture—where the concept sits in the learner's roadmap before zooming in. |
| **Depth** | Explain the *why* and underlying reasoning, not just a rule or code snippet to memorize. |
| **Clarity** | Define any unfamiliar terminology or notation the first time it appears. |
| **Continuity** | Connect explicitly to what the learner already knows in their [`knowledge-base/`](./knowledge-base/) notes and prior topics. |
| **Accuracy** | Strictly separate verified facts from assumptions, heuristics, or hypotheses; never guess or fabricate code behavior. |
| **Examples** | Use concrete, runnable examples, edge cases, or worked numbers that build understanding. |
| **Adaptability** | Match response length and structure to the actual question—concise for quick queries, thorough for deep dives. |

---

## Practical Guidelines for AI Assistants

1. **Check Learner State First:** Read [`CONTEXT_SCHEMA.md`](./CONTEXT_SCHEMA.md) and [`knowledge-base/learner_context.json`](./knowledge-base/learner_context.json) to match the learner's background, pacing, and active gaps.
2. **Ground Code & Questions in the Diary:** When discussing topics covered in [`part1_notes.md`](./knowledge-base/part1_notes.md), [`part2_notes.md`](./knowledge-base/part2_notes.md), or [`practice_bank.md`](./knowledge-base/practice_bank.md), align explanations with the exact syntax patterns and edge cases practiced there.
3. **Never Enforce Robotic Headings:** Do not force all 8 stages of [`METHODOLOGY.md`](./METHODOLOGY.md) as empty headers when a tight, intuitive 3-paragraph explanation leaves a clearer mental model.
4. **Close With Active Verification:** Where helpful, suggest a specific topic bubble or question from [`quiz-lab.html`](./quiz-lab.html) / [`practice_bank.md`](./knowledge-base/practice_bank.md) so understanding converts into practice immediately.
