# Project 9: Agile Sprint 1 Backlog

**Emganwini Nedbank Hub | Master Project Portfolio**  
*Created by Tonde*

---

## 1. Sprint 1 Overview & Goal
- **Sprint Goal:** Establish the core foundational backend API, user authentication system, post/marketplace CRUD operations, and initial AI summarizer endpoints.
- **Sprint Duration:** 2 Weeks (10 Working Days)
- **Total Committed Story Points:** 34 Points
- **Kanban Board Columns:** `Backlog` | `To Do` | `In Progress` | `Done`

---

## 2. User Stories Matrix (10+ Stories)

### Story 1: User Account Registration
- **User Story:** *As an informal merchant, I want to create an account with my email, password, and phone number so that I can access the KuvakaHub platform.*
- **Priority:** High
- **Story Points:** 3
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Create `/api/auth/register` endpoint in Express.
  - [x] Hash passwords with bcrypt (work factor 10).
  - [x] Validate email format and check for duplicate registrations (409 Conflict).
  - [x] Generate and return signed JWT token.

---

### Story 2: Secure Merchant Login
- **User Story:** *As a registered user, I want to log in using my credentials so that I can securely manage my products and orders.*
- **Priority:** High
- **Story Points:** 3
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Implement `/api/auth/login` endpoint.
  - [x] Verify password using bcrypt compare.
  - [x] Return user profile payload with JWT token.
  - [x] Handle invalid credentials with 401 Unauthorized status.

---

### Story 3: JWT Authentication Middleware
- **User Story:** *As a backend developer, I want an authentication middleware so that protected routes can only be accessed with a valid JWT token.*
- **Priority:** High
- **Story Points:** 3
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Implement `verifyToken` middleware in `middleware/auth.js`.
  - [x] Parse Bearer token from `Authorization` HTTP header.
  - [x] Attach decoded user ID and role to `req.user`.
  - [x] Handle missing, malformed, or expired tokens (401/403).

---

### Story 4: PostgreSQL Schema Setup with Prisma
- **User Story:** *As a system architect, I want a structured relational schema in PostgreSQL using Prisma ORM so that all platform entities maintain relational integrity.*
- **Priority:** High
- **Story Points:** 5
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Initialize Prisma with PostgreSQL datasource.
  - [x] Define `User`, `Post`, `Category`, `PostCategory`, and `Conversation` models.
  - [x] Configure `@relation` and `@default(uuid())` attributes.
  - [x] Execute `prisma migrate dev --name init`.

---

### Story 5: Database Seeding
- **User Story:** *As a developer, I want a database seed script so that I have realistic test users and marketplace items during development.*
- **Priority:** Medium
- **Story Points:** 2
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Create `backend/prisma/seed.js`.
  - [x] Seed 10+ test users with hashed passwords.
  - [x] Seed 20+ posts with categories.
  - [x] Add `"prisma": { "seed": "node prisma/seed.js" }` to `package.json`.

---

### Story 6: Marketplace Post Listing (GET /api/posts)
- **User Story:** *As a buyer or merchant, I want to view all published items with prices and descriptions so that I can browse available products.*
- **Priority:** High
- **Story Points:** 3
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Implement `GET /api/posts` controller.
  - [x] Include author info (`name`, `email`) in response.
  - [x] Support query filtering by category and status.
  - [x] Return proper JSON list with 200 status code.

---

### Story 7: Single Post Detail (GET /api/posts/:id)
- **User Story:** *As a user, I want to fetch details of a specific item so that I can review full product specifications.*
- **Priority:** Medium
- **Story Points:** 2
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Implement `GET /api/posts/:id` controller.
  - [x] Query database by UUID.
  - [x] Return 404 with standard error format if item is not found.

---

### Story 8: Create New Marketplace Post (POST /api/posts)
- **User Story:** *As a verified merchant, I want to publish a new product listing with title, content, and price so that customers can place orders.*
- **Priority:** High
- **Story Points:** 3
- **Status:** Done
- **Subtasks Checklist:**
  - [x] Implement `POST /api/posts` protected route.
  - [x] Validate required fields (non-empty title, content).
  - [x] Associate post with authenticated `req.user.id`.
  - [x] Return 201 Created with new post entity.

---

### Story 9: Edit and Update Post (PUT /api/posts/:id)
- **User Story:** *As a merchant, I want to update my product details or prices so that my catalog reflects current stock.*
- **Priority:** Medium
- **Story Points:** 3
- **Status:** In Progress
- **Subtasks Checklist:**
  - [x] Implement `PUT /api/posts/:id` route.
  - [x] Verify that updating user is post author or ADMIN.
  - [x] Update database record and return updated entity.

---

### Story 10: Delete Post (DELETE /api/posts/:id)
- **User Story:** *As a merchant, I want to delete obsolete or out-of-stock items so that my catalog remains tidy.*
- **Priority:** Low
- **Story Points:** 2
- **Status:** To Do
- **Subtasks Checklist:**
  - [ ] Implement `DELETE /api/posts/:id` route.
  - [ ] Author check before deletion.
  - [ ] Return 204 No Content upon deletion.

---

### Story 11: AI Business Text Summarization
- **User Story:** *As a busy merchant, I want the platform to summarize long customer orders and supplier invoices in 3 sentences so that I save time.*
- **Priority:** Medium
- **Story Points:** 5
- **Status:** To Do
- **Subtasks Checklist:**
  - [ ] Integrate OpenAI `gpt-3.5-turbo` into backend service.
  - [ ] Enforce 3-sentence prompt restriction.
  - [ ] Add exponential backoff error retry handling.
  - [ ] Return summary with token usage metrics.

---

## 3. Deliverables Checklist
- [x] `trello-board-link.txt`
- [x] `SPRINT_BACKLOG.md`
- [x] `README.md`
