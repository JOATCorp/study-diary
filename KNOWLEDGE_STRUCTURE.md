# KNOWLEDGE_STRUCTURE — Concepts, Prerequisites & Navigation

This document explains how subjects, entries, prerequisites, and practice sets are organized inside **Study Diary**, and how to expand it cleanly to new subjects (`Physics`, `Chemistry`, `Mathematics`, etc.).

---

## 1. Repository Layout

```text
study-diary/
├── llms.txt                   # Master AI entry point (protocol + resource index)
├── index.html                 # Human landing hub
├── PHILOSOPHY.md              # Core learning philosophy (SDLP)
├── METHODOLOGY.md             # 8-stage Study Diary Learning Framework
├── RESPONSE_PROTOCOL.md       # Mandatory AI explanation principles
├── CONTEXT_SCHEMA.md          # 5-layer context architecture & schema
├── KNOWLEDGE_STRUCTURE.md     # This file: concept graph & repo organization
│
├── knowledge-base/            # Static single-fetch AI endpoints
│   ├── learner_context.json   # Portable learner background & active focus
│   ├── part1_notes.md         # Consolidated Part 1 notes & skill guides
│   ├── part2_notes.md         # Consolidated Part 2 notes & skill guides
│   ├── practice_bank.md       # All 67 practice sets + verified keys
│   └── practice_bank.json     # Structured JSON bank (sessions, questions, keys)
│
├── part-1/                    # Domain entries 01-37 (Python, Data, Stats, AV Intro)
├── part-2/                    # Domain entries 01-28 (ML, Metrics, ROS, Navigation)
│
├── quiz-lab.html              # Interactive mock-test runner & performance tracker
├── roadmap-flow.html          # Two-stream visual dependency flowchart
├── diary-index.html           # Searchable 65-entry log & notebooks portal
└── study-schedule.html        # Printable A4 study checklist
```

---

## 2. Two-Stream Dependency Graph (AI & ML Domain)

Topics are linked by prerequisite flow rather than calendar dates alone:

```text
MAIN LINEAR STREAM (Sequential Prerequisites):
  1. Python Core (Entries 1-5)
       └── Variables, operators, conditionals, loops, functions, file I/O
  2. Quantitative Foundations (Entries 6-7)
       └── Descriptive stats, mean vs median, variance, conditional probability
  3. Numerical & Tabular Data (Entries 8, 10, 11, 13-16)
       └── NumPy arrays/axes -> Pandas loc/iloc & cleaning -> Matplotlib -> EDA
  4. Supervised & Unsupervised ML (Entries 17-21, 23, 25-26, 28, 31, 33)
       └── Leakage-free train/test split -> Linear Reg & Metrics -> Logistic Reg
           -> Decision Trees -> Random Forests -> Classification Metrics
           -> K-Means & PCA -> Sklearn Pipelines

PARALLEL DOMAIN STREAM (Applied Robotics & AV Systems):
  Pair A: AV Stack & Mobile Robots (Bubbles 9, 22)
  Pair B: Sensors, Activations, Actuation & Nav2 (Bubbles 12, 24)  <-- Bridges to ML Split & Sigmoid
  Pair C: ROS 1 & ROS 2 Middleware (Bubbles 27, 29)
  Pair D: Navigation, SLAM, A*, UKF, MPC & Kinematics (Bubbles 30, 32)
```

---

## 3. Anatomy of Each Diary Entry Folder

Inside `part-1/` or `part-2/`, each topic folder contains:
- `summary.md` — Structured explanation and notes for the topic
- `skill.md` — Core concepts, code patterns, and common traps/misconceptions
- `links.md` — Previous/Next chronological links and local resource pointers
- `resources/` — Runnable Jupyter notebooks (`.ipynb`) and local reading notes
- `assignments/` — `objective.md`, `subjective.md`, optional `coding_practice.md`, and datasets (`.csv`)

---

## 4. Extending Study Diary to New Subjects

When adding a new domain (e.g., `physics/`, `chemistry/`, `mathematics/`):
1. Keep the global **SDLP files** (`PHILOSOPHY.md`, `METHODOLOGY.md`, `RESPONSE_PROTOCOL.md`, `CONTEXT_SCHEMA.md`) untouched at root.
2. Add a subject folder (`<subject>/`) following the `summary.md` + `skill.md` + `assignments/` pattern.
3. Map its prerequisites in this file and append its static endpoints to [`llms.txt`](./llms.txt) and [`knowledge-base/`](./knowledge-base/).
