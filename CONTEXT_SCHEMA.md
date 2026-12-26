# CONTEXT_SCHEMA — Multi-Layer Context Architecture

Study Diary separates context into five clean layers so knowledge stays organized, reusable across subjects, and readable by any AI system.

---

## Context Hierarchy

```text
GLOBAL LEARNING METHODOLOGY (PHILOSOPHY.md · METHODOLOGY.md · RESPONSE_PROTOCOL.md)
   ├── Subject Context     (Domain taxonomy, syllabus map, core mental models)
   ├── Learner Context     (Prior mastery, pacing, learning style, active gaps)
   ├── Knowledge Resources (Notes, Jupyter notebooks, question banks, schedules)
   └── Session Context     (Current question, immediate goal, constraints)
         │
         ▼
CONTEXT-AWARE RESPONSE
(Consistent methodology · Personalized depth · Connected understanding)
```

---

## Layer Definitions & Schema

### 1. Global Methodology Layer
- **Files:** [`PHILOSOPHY.md`](./PHILOSOPHY.md), [`METHODOLOGY.md`](./METHODOLOGY.md), [`RESPONSE_PROTOCOL.md`](./RESPONSE_PROTOCOL.md)
- **Scope:** Subject-independent rules governing how explanations are constructed.

### 2. Subject Context (`subject_context`)
Represents the domain being studied (e.g., `ai_ml`, `python`, `physics`, `chemistry`, `mathematics`, `robotics`):
```json
{
  "subject_id": "ai_ml_foundations",
  "title": "Python, Data Science, Machine Learning & Robotics",
  "tracks": ["python_core", "data_science_viz", "machine_learning", "av_robotics"],
  "prerequisite_graph": "./KNOWLEDGE_STRUCTURE.md"
}
```

### 3. Learner Context (`learner_context`)
Tracked in [`knowledge-base/learner_context.json`](./knowledge-base/learner_context.json) so any new AI session starts without re-explaining background:
```json
{
  "learner_profile": {
    "background": "Class 12 PCM graduate preparing for undergraduate CSE / AI-ML & research",
    "learning_style": "Builds from scratch step-by-step; prefers intuition, structured flowcharts, and active practice over passive videos",
    "pacing": "Thorough pace (~2.5-3 hours per deep lecture); protects 7-7.5h sleep"
  },
  "mastered_or_covered": ["python_basics", "types_operators", "conditionals_loops", "functions_file_handling"],
  "active_focus": ["numpy", "pandas", "matplotlib", "scikit_learn_ml", "robotics_navigation"],
  "known_constraints": {
    "skip_unnecessary_oop": true,
    "focus_traps": ["floor_division_negative", "loc_vs_iloc", "train_test_leakage", "precision_recall_f1"]
  }
}
```

### 4. Knowledge Resources (`knowledge_resources`)
- Consolidated static endpoints in [`knowledge-base/`](./knowledge-base/) (`part1_notes.md`, `part2_notes.md`, `practice_bank.md`, `practice_bank.json`).
- Chronological entry folders in [`part-1/`](./part-1/00_journal_and_guides/README.md) and [`part-2/`](./part-2/00_journal_and_assignments/README.md).
- Interactive tools (`quiz-lab.html`, `roadmap-flow.html`, `diary-index.html`, `study-schedule.html`).

### 5. Session Context (`session_context`)
Dynamic per-conversation context provided by the user's current prompt:
- `current_question`: What is being asked right now
- `objective`: Quick answer vs. deep conceptual build vs. exam drill
- `time_budget`: Available hours / deadline constraints
- `prior_turns`: Decisions and progress made earlier in the session
