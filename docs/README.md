# OctoAcme Project Management Processes

## Introduction

This directory contains comprehensive guides for managing projects at OctoAcme. Our approach emphasizes customer value, iterative delivery, clear ownership, and data-informed decisions. Whether you're starting a new project, onboarding to a team, or looking up a specific process, these documents serve as your single source of truth for how we work.

## Core Principles

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named PM and Product Lead
- **Data-informed**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## OctoAcme Project Management Overview

OctoAcme follows a structured, customer-first project management methodology that emphasizes iterative delivery, clear ownership, and data-informed decisions. The project lifecycle spans five phases: **Initiation** (validating business need and aligning stakeholders), **Planning** (breaking work into shippable increments), **Execution** (building and testing), **Release** (deploying to production), and **Close & Retrospective** (capturing learnings).

Key workflows include daily standups, weekly delivery syncs, and sprint-based planning. Work flows through a GitHub Projects board with small PRs (≤400 lines) requiring automated CI checks and approvals. Cross-functional dependencies and risks are tracked in a Risk Register and escalated through team, PM, and sponsor levels. Quality is enforced through multiple gates: unit and integration tests, end-to-end smoke tests, security scanning, and manual QA. After each phase, the team conducts retrospectives to identify improvements and drive continuous iteration based on evidence.

## Project Lifecycle & Process Guides

### 1. Initiation → [Project Initiation Guide](octoacme-project-initiation.md)

Validate business need, confirm measurable outcomes, align stakeholders, and decide go/no-go for planning. Creates a lightweight Project One-pager and stakeholder communication plan.

**Key deliverables**: One-pager, stakeholder list, initial risk list, resource needs

---

### 2. Planning → [Project Planning](octoacme-project-planning.md)

Turn an approved initiative into an actionable plan and backlog for delivery. Break work into shippable increments, identify dependencies, and align timelines.

**Key deliverables**: Prioritized backlog, release plan, Definition of Done, milestone map

---

### 3. Execution → [Execution & Tracking](octoacme-execution-and-tracking.md)

Manage day-to-day execution and track progress toward milestones. Use GitHub Projects board, conduct standups and reviews, ensure quality through testing and CI/CD.

**Key activities**: Daily standups, weekly syncs, demos, PR reviews, testing

---

### 4. Release → [Release & Deployment Guide](octoacme-release-and-deployment.md)

Standardize how OctoAcme releases features to production to reduce risk and improve observability. Includes pre-release requirements, deployment checklists, and rollback procedures.

**Key deliverables**: Release notes, deployment verification, incident playbook

---

### 5. Close & Learn → [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)

Capture learnings and convert them into actionable improvements. Conduct retrospectives after sprints, releases, or milestones to identify what went well and what to improve.

**Key activities**: Blameless retrospectives, action item tracking, measuring impact

---

## Supporting Resources

- **[Project Management Overview](octoacme-project-management-overview.md)** — High-level introduction to roles, artifacts, communication cadence, and lifecycle
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Risk Register, escalation paths, and stakeholder communication strategies
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Definitions and responsibilities of Project Managers, Product Managers, Developers, and QA

## Key Roles

| Role | Responsibility |
|------|-----------------|
| **Project Manager** | Coordinates delivery, manages schedule, risks, and communications |
| **Product Manager** | Defines outcomes, prioritizes backlog, measures success |
| **Developers** | Implement features, write tests, collaborate on design |
| **QA/Testing** | Validate quality and acceptance criteria |
| **Stakeholders** | Provide inputs, approvals, and strategic direction |

## Quick Start

**New to OctoAcme?** Start with [Project Management Overview](octoacme-project-management-overview.md)

**Starting a new project?** Follow this sequence:
1. [Project Initiation Guide](octoacme-project-initiation.md) — Create your One-pager
2. [Project Planning](octoacme-project-planning.md) — Build your backlog and timeline
3. [Roles & Personas](octoacme-roles-and-personas.md) — Align your team structure

**In active delivery?** Reference:
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Daily workflows and quality gates
- [Risk Management & Communication](octoacme-risks-and-communication.md) — Managing blockers and stakeholder updates

**Preparing to ship?** Consult:
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Pre-release checklist and deployment procedure

**Project complete?** Don't forget:
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and drive next improvements

---

## How to Use These Docs

- Keep the Project Charter updated in your project repo
- Add process-specific docs into `.copilot/` if you want Copilot Spaces to use them as context
- Reference specific sections and checklists during your project phases
- Update these docs as OctoAcme's practices evolve; capture learnings in retrospectives
