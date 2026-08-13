# Example Feature Tracker

Date: 2026-08-13
Scope: demonstrate how a feature tracker can act as persistent working memory

## Problem Statement

An agent-assisted development workflow loses continuity when sessions end or a different agent resumes the feature later.

## Delivery Goal

Preserve enough project-owned state that a fresh agent can reconstruct the active feature boundary without replaying full chat history.

## Epic A: Define The Continuity Boundary

Story Points: 5
Priority: Critical
Status: Partial

### A1. Decide the unit of persistence
Points: 2
Status: Completed

- Chosen unit: feature tracker rather than per-message transcript replay.

### A2. Define tracker sections
Points: 3
Status: Partial

- objective
- completed
- pending
- parked
- decisions
- verification

## Epic B: Add Behavioral Memory

Story Points: 5
Priority: High
Status: Pending

### B1. Record repeated workflow lessons
Points: 2
Status: Pending

- capture patterns that should apply across sessions

### B2. Define rule precedence
Points: 3
Status: Pending

- repo-local over workspace-global
- code over tracker when facts conflict

## Acceptance Criteria

- a fresh agent can identify what is done
- a fresh agent can identify what remains
- parked items remain separated from active scope
