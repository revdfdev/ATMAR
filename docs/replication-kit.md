# Replication Kit

## Purpose

This document explains the minimum artifact set needed to try `ATMAR` in another repository.

## Minimum Kit

You need:

- one feature tracker
- one behavior-rules file
- one runtime memory store or retrieval layer
- one clear rule saying repository state outranks memory when they conflict
- one evaluation checklist

## Recommended Layout

```text
project-root/
├── TRACKERS/
│   └── feature-name-tracker.md
├── RULES/
│   └── behavioral-rules.md
├── MEMORY/
│   ├── runtime-notes.md
│   └── lessons.md
└── docs/
    └── evaluation-checklist.md
```

## Minimum Process

1. Pick one active feature.
2. Create a tracker with objective, completed, pending, parked, decisions, and verification sections.
3. Record 5 to 10 repeated behavioral rules that matter in that repository.
4. Store short runtime notes after meaningful work slices.
5. Resume the feature from a fresh session or a different agent.
6. Measure reconstruction quality against a simpler baseline.

## What To Keep Small

Do not start by building a heavy platform.

Start with:

- one feature
- one tracker
- one rules file
- one retrieval source

## Success Condition

The kit is working if a fresh agent can continue the active feature with less re-explanation and less drift than a repository-only baseline.
