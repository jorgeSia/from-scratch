# FromScratch — MVP Specification

## 1. Goal

Build a simplified CodeCrafters-like web application where users learn by completing staged “Build Your Own X” projects.

Each project is divided into steps. A user can only access the current unlocked step and previously completed steps. Future steps remain locked until progress is made.

The platform should encourage learning by building, testing, failing, and iterating — not by reading full solutions upfront.

## 2. Core User Flow

A user can:

1. Register an account.
2. Log in.
3. See all available projects.
4. View their progress for each project.
5. Start a project.
6. Read the current unlocked step.
7. Reveal hints one at a time.
8. Complete the step by submitting a validation token.
9. Unlock the next step.
10. Continue until the project is completed.

## 3. MVP Product Decisions

For the MVP, use the following choices:

- Backend: Go
- Frontend: server-rendered HTML templates
- Interactivity: HTMX where useful
- Database: PostgreSQL
- Authentication: email/password with session cookies
- Project content: Markdown/YAML files loaded into the database
- Code validation: local tests that generate completion tokens
- Remote code execution: not included
- Admin UI: not included
- Payments, leaderboards, comments, AI tutor: not included

## 4. Main Pages

### Landing Page

A simple public page explaining the idea behind FromScratch.

### Register Page

Allows users to create an account.

Required fields:

- Email
- Password

### Login Page

Allows users to log in.

### Dashboard

Shows all available projects.

Each project card shows:

- Title
- Short description
- Difficulty
- Language
- Progress
- Status

Example:

```text
Demo Project
Go / Demo / Beginner
Progress: 1 / 3 stages
Status: In progress
[Continue]
```

### Project Page

Shows:

- Project title
- Description
- Progress meter
- Completed stages
- Current unlocked stage
- Locked future stages

Future stages should appear as locked placeholders. Their contents should not be visible.

### Stage Page

Shows the currently unlocked stage.

Each stage includes:

- Goal
- Required behavior
- Example input/output
- Constraints
- Local test instructions
- Completion token submission form
- Progressive hints

## 5. Stage Unlocking Rules

The backend must enforce access rules.

- Stage 1 is unlocked when a user starts a project.
- A user can view completed stages.
- A user can view the current unlocked stage.
- A user cannot view future locked stage content.
- Completing Stage N unlocks Stage N + 1.
- Completing the final stage marks the project as completed.

These rules must be enforced by the backend, not only by the frontend.

## 6. Hints

Each stage may have multiple hints.

Hints are hidden by default.

Users reveal hints one at a time:

```text
Reveal Hint 1
Reveal Hint 2
Reveal Hint 3
```

The platform stores which hints a user has revealed.

Hints should guide the user without giving a full solution.

## 7. Completion Tokens

For the MVP, users complete stages by running local tests.

A test script prints a completion token when the stage passes:

```text
FROMSCRATCH:DEMO:STAGE-01:PASS
```

The user pastes this token into the platform.

The backend verifies:

- The token matches the project and stage.
- The user has access to the stage.
- The stage is not already completed.
- The previous stage is completed, unless this is Stage 1.

If valid, the stage is marked completed and the next stage is unlocked.

This is not intended to be secure against cheating. It is an MVP mechanism to support the learning loop without running untrusted code remotely.

## 8. Data Model

### User

```text
id
email
password_hash
created_at
updated_at
```

### Project

```text
id
slug
title
description
language
difficulty
estimated_duration
is_published
created_at
updated_at
```

### Stage

```text
id
project_id
stage_number
title
summary
content_markdown
completion_token_hash
is_published
created_at
updated_at
```

### Hint

```text
id
stage_id
hint_number
content_markdown
created_at
updated_at
```

### UserProjectProgress

```text
id
user_id
project_id
current_stage_number
completed_stage_count
status
started_at
completed_at
updated_at
```

Status values:

```text
not_started
in_progress
completed
```

### UserStageProgress

```text
id
user_id
project_id
stage_id
status
completed_at
attempt_count
created_at
updated_at
```

Status values:

```text
locked
unlocked
completed
```

### UserHintReveal

```text
id
user_id
stage_id
hint_id
revealed_at
```

## 9. Project Content Format

Project content should live in files and be loaded into the database.

Example structure:

```text
content/
  projects/
    demo-project/
      project.yml
      stages/
        01-first-stage.md
        02-second-stage.md
        03-third-stage.md
      hints/
        01.yml
        02.yml
        03.yml
```

Example `project.yml`:

```yaml
slug: demo-project
title: Demo Project
language: Go
difficulty: Beginner
estimated_duration: 30 minutes
published: true
```

Example stage front matter:

```yaml
stage_number: 1
title: First Stage
summary: Complete the first demo stage.
completion_token: FROMSCRATCH:DEMO:STAGE-01:PASS
```

The rest of the file is Markdown content shown to the user.

## 10. API Routes

### Authentication

```http
POST /register
POST /login
POST /logout
```

### Dashboard and Projects

```http
GET /dashboard
GET /projects
GET /projects/:slug
POST /projects/:slug/start
```

### Stages

```http
GET /projects/:slug/stages/:stageNumber
POST /projects/:slug/stages/:stageNumber/complete
```

### Hints

```http
POST /projects/:slug/stages/:stageNumber/hints/:hintNumber/reveal
```

## 11. Demo Project

For the MVP, include only a small dummy project for demo purposes.

Project:

```text
Demo Project
```

Purpose:

- Seed the database.
- Demonstrate the project catalog.
- Demonstrate stage locking.
- Demonstrate hint revealing.
- Demonstrate completion-token validation.
- Demonstrate progress tracking.

Suggested dummy stages:

1. First Stage
2. Second Stage
3. Third Stage

The demo project does not need to teach a real technical concept. It only needs to exercise the product flow.

## 12. MVP Milestones

### Milestone 1 — Basic App

- Go web server
- PostgreSQL connection
- HTML layout
- Landing page

### Milestone 2 — Authentication

- Register
- Login
- Logout
- Session cookies
- Protected dashboard

### Milestone 3 — Project Catalog

- Seed demo project from files
- Show project cards
- Show project detail page

### Milestone 4 — Progress Tracking

- Start project
- Unlock Stage 1
- Track completed stages
- Show progress meter
- Lock future stages

### Milestone 5 — Stage Pages

- Render Markdown stage content
- Show only unlocked/completed stages
- Hide locked stage content

### Milestone 6 — Hints

- Reveal hints progressively
- Store revealed hints per user

### Milestone 7 — Completion Tokens

- Submit token
- Validate token
- Complete stage
- Unlock next stage
- Mark project completed after final stage

## 13. Non-Goals for MVP

Do not implement:

- Real educational project content
- Remote code execution
- Docker sandbox workers
- GitHub/GitLab integration
- Browser code editor
- Admin UI
- Payments
- Leaderboards
- Comments
- AI tutor
- Public profiles

## 14. Summary

FromScratch should implement this loop:

```text
Register → Pick project → Read stage → Build locally → Run tests → Submit token → Unlock next stage
```

The first version should validate the platform mechanics with a dummy demo project before committing to the first real learning project.
