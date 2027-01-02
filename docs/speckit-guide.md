# Spec Kit in this project: a simple guide

This guide explains what Spec Kit is, how it is set up in this repository, and how to use each of
its commands.

## 1. What is Spec Kit?

[Spec Kit](https://github.com/github/spec-kit) is a tool from GitHub for **spec-driven
development**. Instead of asking the AI to "just write the code", you work in clear steps:

1. Write down **what** you want and **why** (the spec).
2. Decide **how** to build it (the plan).
3. Break the plan into small **tasks**.
4. Let the AI **implement** the tasks, one by one.

Each step produces a Markdown file you can read and correct before moving on. Mistakes are cheap
to fix in a document and expensive to fix in code.

> **"Agents" in Spec Kit are slash commands.** In this project each one is a Claude Code skill.
> You run it by typing its name in the Claude Code chat, for example `/speckit-specify`.

## 2. The big picture

```
                       ┌──────────────────────────────┐
                       │  /speckit-constitution       │  Project rules (once; update rarely)
                       └──────────────┬───────────────┘
                                      │
  For each new feature:               ▼
  ┌─────────────────────────────────────────────────────────────────────────┐
  │  /speckit-specify   ──►  spec.md                 WHAT and WHY            │
  │        │                                                                 │
  │  /speckit-clarify   ──►  answers added to spec.md   (optional, advised)  │
  │  /speckit-checklist ──►  checklists/*.md            (optional)           │
  │        │                                                                 │
  │  /speckit-plan      ──►  plan.md, research.md, data-model.md,            │
  │        │                 contracts/, quickstart.md   HOW                 │
  │        │                                                                 │
  │  /speckit-tasks     ──►  tasks.md                    STEPS               │
  │        │                                                                 │
  │  /speckit-analyze   ──►  report only, changes nothing   (optional)       │
  │  /speckit-taskstoissues ► GitHub issues                 (optional)       │
  │        │                                                                 │
  │  /speckit-implement ──►  code + tests; ticks tasks in tasks.md  BUILD    │
  │        │                                                                 │
  │  /speckit-converge  ──►  adds missing work to tasks.md (optional)        │
  │        └──────────── if tasks were added, run /speckit-implement again   │
  └─────────────────────────────────────────────────────────────────────────┘
```

**The main path is: specify → plan → tasks → implement.** Everything else is optional, but helps
catch problems early.

## 3. What is in the repository

| Path | What it is | Do you edit it? |
| --- | --- | --- |
| `.specify/memory/constitution.md` | The project's rules: 14 principles such as batch-level traceability, FEFO, segregation of duties, NDPS controls, test-first. Every command reads it. | Only through `/speckit-constitution` |
| `.specify/templates/` | Blank templates for spec, plan, tasks, checklist and constitution | Rarely |
| `.specify/scripts/bash/` | Helper scripts the commands run (find the current feature, create folders, check that files exist) | No |
| `.specify/workflows/speckit/workflow.yml` | A ready-made "full cycle" workflow: specify → plan → tasks → implement, with review stops | No |
| `.specify/init-options.json` | Settings chosen at install time (see below) | No |
| `.specify/integration.json`, `.specify/integrations/*.manifest.json` | Which AI tool is connected (Claude) and which files Spec Kit installed | No |
| `.specify/feature.json` | Which feature you are working on right now. Created by `/speckit-specify`, ignored by Git | No |
| `.claude/skills/speckit-*/SKILL.md` | The 10 commands, as Claude Code skills | No |
| `specs/NNN-feature-name/` | One folder per feature, holding its spec, plan, tasks, etc. Example: `specs/001-foundation/` | Yes: read and correct these |

The settings in `.specify/init-options.json` are:

| Setting | Value | Meaning |
| --- | --- | --- |
| `ai` / `integration` | `claude` | Commands are installed for Claude Code |
| `ai_skills` | `true` | Commands are installed as skills (`/speckit-plan`, not `/speckit.plan`) |
| `feature_numbering` | `sequential` | Feature folders are numbered `001-`, `002-`, `003-`, … |
| `script` | `sh` | Helper scripts are Bash. On Windows they run through Git Bash, which Claude Code uses |
| `speckit_version` | `1.1.1.dev0` | Installed Spec Kit version |

### How commands know which feature you mean

`/speckit-specify` creates a new folder under `specs/` and writes its path to
`.specify/feature.json`. All later commands (`plan`, `tasks`, `implement`, …) read that file, so
they work on the same feature automatically. To switch to a different feature, run
`/speckit-specify` for a new one, or tell the command which folder to use.

## 4. The commands, one by one

Each command below lists: **when to use it**, **what you type**, **what it creates**, and
**tips**.

---

### `/speckit-constitution`: the project rules

- **When:** Once at the start of a project, and again when a rule needs to change.
- **You type:** The principles to add or change.
  ```
  /speckit-constitution Add a principle: every report must be exportable to CSV.
  ```
- **It creates/updates:** `.specify/memory/constitution.md`. It also bumps the version and keeps
  the templates in line with the new rules.
- **Tips:** This project already has a detailed constitution. Treat it like a law: every other
  command checks its work against it, and `/speckit-analyze` reports conflicts with it as
  **critical**.

---

### `/speckit-specify`: describe the feature

- **When:** At the start of every new feature.
- **You type:** A plain-language description of what users need and why. No technology talk.
  ```
  /speckit-specify Pharmacists need a monthly stock-valuation report per location,
  showing quantity and value by batch, so that finance can close the month.
  ```
- **It creates:**
  - `specs/00N-short-name/spec.md`: user stories, acceptance scenarios, requirements,
    success criteria, assumptions
  - `specs/00N-short-name/checklists/requirements.md`: a quality check of the spec itself
  - `.specify/feature.json`: points later commands to this folder
- **Tips:**
  - Focus on **what** and **why**. The **how** (FastAPI, React, tables) comes in the plan.
  - Where it really cannot guess, it leaves at most 3 `[NEEDS CLARIFICATION: …]` markers.
    Answer them with `/speckit-clarify`.
  - **Read the spec before going further.** It is much easier to correct now.

---

### `/speckit-clarify`: fill the gaps in the spec *(optional, recommended)*

- **When:** After `/speckit-specify`, before `/speckit-plan`.
- **You type:** Nothing, or an area to focus on.
  ```
  /speckit-clarify
  /speckit-clarify focus on permissions and error cases
  ```
- **What happens:** It scans the spec for vague or missing points (scope, data, edge cases,
  security, performance, …) and asks you **up to 5 questions, one at a time**, usually with
  multiple-choice answers and a recommendation.
- **It updates:** `spec.md`. Each answer is recorded in a Clarifications section and worked into
  the relevant requirements.
- **Tips:** Skipping it is allowed, but unclear specs lead to rework later.

---

### `/speckit-checklist`: test the quality of the requirements *(optional)*

- **When:** After the spec (or plan), when you want a review list for one area: security,
  UX, API, compliance, …
- **You type:** The area.
  ```
  /speckit-checklist NDPS register compliance
  ```
- **It creates:** `specs/<feature>/checklists/<area>.md`, a list of checkbox questions.
- **Important:** These are **"unit tests for the requirements"**, not for the code. They ask
  things like *"Is the approval rule defined for every case type?"*, not *"Does the button
  work?"*. A person reviews the spec and ticks each item.
- **Tips:** `/speckit-implement` checks these lists and **stops to ask you** if any item is
  still unticked.

---

### `/speckit-plan`: decide how to build it

- **When:** After the spec is clear.
- **You type:** Nothing, or technical guidance.
  ```
  /speckit-plan Use the existing FastAPI backend and React frontend; no new libraries.
  ```
- **It creates** (in the feature folder):

  | File | Contents |
  | --- | --- |
  | `plan.md` | Tech stack, architecture, file structure, constitution check |
  | `research.md` | Technical questions it had to answer, and the decisions made |
  | `data-model.md` | Tables / entities, fields, relationships, states |
  | `contracts/` | API definitions, e.g. `openapi.yaml` |
  | `quickstart.md` | How to check by hand that the feature works |

- **Tips:** Check the **Constitution Check** section in `plan.md`. If the plan breaks a rule, it
  must say why.

---

### `/speckit-tasks`: break the plan into steps

- **When:** After the plan.
- **You type:** Nothing, or constraints.
  ```
  /speckit-tasks
  ```
- **It creates:** `tasks.md`, a numbered checklist in the order the work must happen:
  ```
  - [ ] T012 [P] [US1] Add stock-valuation query in PMS-backend/app/repositories/stock.py
  ```
  - `T012`: task number, in execution order
  - `[P]`: can run in parallel with other `[P]` tasks (different files, no dependency)
  - `[US1]`: which user story it belongs to
  - Then: what to do, and in which file
- **Tips:** Tasks are grouped by phase: setup, foundation, then one phase per user story, then
  polish. Each user story can be finished and tested on its own.

---

### `/speckit-analyze`: check that everything agrees *(optional, recommended)*

- **When:** After `/speckit-tasks`, before `/speckit-implement`.
- **You type:** Nothing, or areas to focus on.
- **What happens:** It reads `spec.md`, `plan.md`, `tasks.md` and the constitution and reports
  problems: requirements with no task, tasks with no requirement, contradictions, vague wording,
  duplicates, and constitution violations. Each problem gets a severity (critical, high, medium,
  low).
- **It changes nothing.** It only reports. It may offer to suggest fixes, and applies them only
  if you agree.
- **Tips:** Fix all **critical** items before implementing.

---

### `/speckit-taskstoissues`: turn tasks into GitHub issues *(optional)*

- **When:** You want to track the tasks on GitHub or share them with a team.
- **You type:** Nothing, or a filter/label.
- **What happens:** It creates one GitHub issue per task, titled like `T012: Add stock-valuation
  query …`. It skips tasks that already have an issue, so running it twice is safe.
- **Requirements:**
  - The Git remote must be a GitHub URL. It never creates issues in any other repository.
  - Claude Code needs the **GitHub MCP server** connected.
- **Note:** This creates real, public-to-the-team issues. Run it only when you mean to.

---

### `/speckit-implement`: build it

- **When:** After `tasks.md` exists (and ideally after `/speckit-analyze`).
- **You type:** Nothing, or a filter.
  ```
  /speckit-implement
  /speckit-implement only Phase 1 and Phase 2
  ```
- **What happens:**
  1. Checks the checklists; if any item is unticked, **asks you** whether to continue.
  2. Reads tasks, plan, data model, contracts and constitution.
  3. Works through the tasks **phase by phase**, writing tests before code (the constitution
     requires test-first).
  4. Ticks each finished task (`- [X]`) in `tasks.md`.
  5. Stops if a task fails, and tells you why.
- **Tips:**
  - For big features, run it one phase at a time and review between phases.
  - Because tasks are ticked, you can stop and run it again later; it continues where it
    stopped.
  - In this repository, the code lives in the `PMS-backend` and `PMS-frontend` submodules.
    Commit changes inside each submodule, then commit the updated submodule pointer in this
    repository.

---

### `/speckit-converge`: find what is still missing *(optional)*

- **When:** After `/speckit-implement`, or any time the code and the spec may have drifted
  apart.
- **You type:** Nothing.
- **What happens:** It compares the **actual code** with the spec, plan and tasks, and lists what
  is missing or only partly done.
- **It updates:** `tasks.md`. It **adds new tasks** for the missing work (it does not change the
  code). If nothing is missing, it reports that the feature has converged.
- **Then:** Run `/speckit-implement` again to complete the new tasks.

---

## 5. A complete example

```
/speckit-specify Ward nurses need to see which of their indents are still pending, partly
issued or fully issued, so they can follow up with the pharmacy.

  → read specs/003-indent-status/spec.md, correct anything wrong

/speckit-clarify
  → answer the questions

/speckit-plan Use the existing ward-indent flow and case APIs.
  → read plan.md and data-model.md

/speckit-tasks
/speckit-analyze
  → fix any critical findings (edit the files, or rerun the earlier command)

/speckit-implement
  → review the code and run the tests

/speckit-converge
  → if it added tasks, run /speckit-implement again
```

## 6. The ready-made workflow

`.specify/workflows/speckit/workflow.yml` defines **"Full SDD Cycle"**, which runs the main path
for you:

```
specify → [you review the spec] → plan → [you review the plan] → tasks → implement
```

At each review stop you choose **approve** (continue) or **reject** (stop). It is run with the
Specify CLI (`specify` command, installed separately). Running the commands by hand, as in
section 5, does the same thing and gives you more control.

## 7. Good habits

- **Review every document before running the next command.** Each step builds on the previous
  one; a wrong spec gives a wrong plan, wrong tasks and wrong code.
- **Edit the Markdown files directly** when a small fix is enough. You do not have to rerun a
  command for a one-line correction.
- **Keep specs free of technology.** Technology belongs in `plan.md`.
- **Change the rules only through `/speckit-constitution`**, so the version and templates stay in
  line.
- **Commit the `specs/` folder** with the code. It explains why the code is the way it is.
- **Use the optional steps** (`clarify`, `analyze`, `converge`) for anything larger than a small
  change. They are cheap and catch most mistakes early.

## 8. Quick reference

| Command | Use it to… | Main output | Changes code? |
| --- | --- | --- | --- |
| `/speckit-constitution` | Set or change project rules | `.specify/memory/constitution.md` | No |
| `/speckit-specify` | Describe a new feature | `specs/NNN-name/spec.md` | No |
| `/speckit-clarify` | Answer open questions in the spec | Updates `spec.md` | No |
| `/speckit-checklist` | Review requirement quality for one area | `checklists/<area>.md` | No |
| `/speckit-plan` | Design the technical solution | `plan.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md` | No |
| `/speckit-tasks` | Break the plan into ordered tasks | `tasks.md` | No |
| `/speckit-analyze` | Find gaps and conflicts across documents | Report in chat only | No |
| `/speckit-taskstoissues` | Create GitHub issues from tasks | GitHub issues | No |
| `/speckit-implement` | Build the feature | Code, tests, ticked `tasks.md` | **Yes** |
| `/speckit-converge` | Find unbuilt work after implementing | New tasks in `tasks.md` | No |
