# Assignment blueprint

## Goal and scope

Build a general-purpose forum you can explain, debug, and demonstrate in English. The specific theme and target audience are not yet decided. The assignment does not require a campus or student focus.

Required: registration, username/password login, logout, and Create/Read/Update/Delete operations for topics, posts, and comments. Users may edit/delete only their own posts/comments, enforced on the backend. Decide and document topic permissions.

Proposed topic policy: any authenticated user can create a topic; only its creator can edit/delete it. Proposed deletion policy: reject deletion of a topic containing posts; deleting a post removes its comments. These are design choices to review before implementation, not handout requirements.

Defer likes, nested replies, media uploads, password reset, social login, Redux, and other extras until the required application and submission documents are complete. Deployment is optional in the handout but strongly recommended.

## How the parts connect

Browser -> React interface -> HTTP/JSON REST API -> Go handlers and business rules -> relational database.

The response returns through Go to React, which updates the screen. The browser never connects directly to the database. The backend validates input, determines the authenticated user, and enforces permissions.

Example: when publishing a post, React sends the title, body, and topic ID. Go determines the author from the login credential, validates the request, inserts the post, and returns the saved data. React then displays it. A client-provided author ID is not proof of identity.

## Small initial data model

- User: ID, unique username, password hash, created time.
- Topic: ID, title, description, creator ID, created/updated times.
- Post: ID, topic ID, author ID, title, body, created/updated times.
- Comment: ID, post ID, author ID, body, created/updated times.

A user can create many topics/posts/comments. A topic contains many posts. A post contains many comments. Foreign keys link these records. Exact SQL types, constraints, indexes, and deletion rules will be chosen during database design. The final README needs a graphical schema, not only this list.

## Screens

1. Topic list and create-topic form.
2. Topic detail with post list and topic edit/delete actions.
3. Post detail with comments and permitted edit/delete actions.
4. Create/edit post form.
5. Registration and login forms; logout action.

Every relevant screen handles loading, empty data, validation failures, and server errors.

## Suggested API shape

- POST /api/auth/register, POST /api/auth/login, POST /api/auth/logout, GET /api/me.
- GET/POST /api/topics; GET/PATCH/DELETE /api/topics/{id}.
- GET/POST /api/topics/{id}/posts; GET/PATCH/DELETE /api/posts/{id}.
- GET/POST /api/posts/{id}/comments; PATCH/DELETE /api/comments/{id}.

These are planning examples, not implemented endpoints. Choose one session/token approach after learning its lifecycle, storage, expiry, and logout behavior. Never store or log plaintext passwords; use a maintained password-hashing library.

## Learning and delivery stages

### December 7–10: web foundations
Learn: browser/server/database roles, HTTP, JSON, HTML, CSS, and basic Git.
Build: a static forum page and a repository learning log.
Exit check: explain the request/response journey without notes.

### December 11–15: JavaScript and TypeScript
Learn: functions, arrays, objects, modules, asynchronous requests, errors, and types.
Build: small in-memory post creation/edit/deletion exercises and typed models.
Exit check: explain map/filter, a Promise, and the purpose of TypeScript.

### December 16–20: React
Learn: components, props, state, events, forms, navigation, and API-loading states.
Build: forum screens with mock data.
Exit check: explain which component owns each piece of state and why.

### December 21–25: Go, SQL, and integration
Learn: Go structs/functions/errors, HTTP handlers, JSON, SQL CRUD, keys, and relationships.
Build: database-backed topic reading and creation through the frontend.
Exit check: records survive a restart; trace the full request path.

### December 26–29: mid-submission
Learn: user stories, scope decisions, data modeling, and explaining tradeoffs.
Deliver: user stories plus execution plan; PDF <= 3 A4 pages, 12pt Georgia or equivalent. Filename: YourFullName MatriculationNumber.pdf.
Exit check: submit by December 29 and verify the submission. Official deadline January 3.

### December 30–January 3: authentication and authorization
Learn: password hashing, credentials, sessions/tokens, identity versus permissions.
Build: registration/login/logout, current user, protected actions, ownership checks.
Exit check: a second account cannot modify the first account's content, even through direct API requests.

### January 4–9: complete required CRUD
Learn: input validation, consistent errors, data integrity, and UI synchronization.
Build: all topic/post/comment operations and permission rules.
Exit check: demonstrate all required operations with two users and handle invalid input.

### January 10–13: deployment and verification
Learn: configuration, frontend builds, cross-origin requests, logs, persistent data.
Build: deployed application where feasible; verify local setup from written instructions.
Exit check: core flows work in Chrome and Firefox; layout works at phone width; credentials stay out of Git.

### January 14–16: documentation and polish
Deliver: README, graphical schema, AI record, reflection, short user manual, exhaustive feature appendix.
Exit check: another person can set up the app and understand its limitations. Only consider extras if all required work is stable.

### January 17–19: freeze and submit
Deliver: final reviewed repository, optional deployment URL, final PDF <= 3 A4 pages excluding the feature appendix, 12pt Georgia or equivalent. Filename: YourFullName MatriculationNumber FinalWriteup.pdf.
Exit check: submit by January 19; verify links and submission contents.

### January 20–24: contingency buffer
Only fix defects, deployment failures, or submission omissions. Keep documentation consistent. Do not push commits after the official deadline. The supplied handout does not state an exact cutoff time.

## Collaboration and interview preparation

Use English for approximately 90% of our work, with short Chinese explanations when a difficult concept needs clarification.

For each feature: explain the concept -> agree on expected behavior -> attempt a small implementation -> review/debug -> explain it back in English -> log progress.

If AI generates code, record its actual contribution, review every part, test it, and explain the design and failure cases. Understanding code does not remove the handout's warning: AI-written code is strongly discouraged, and unvetted/inappropriate generated code can disqualify a submission.

Keep answers to these questions for each feature:
1. What problem does it solve?
2. How does data move through the system?
3. Why did I choose this design?
4. What invalid input or unauthorized action can occur?
5. How did I verify the behavior?

## Daily routine and recovery

Assumption: about three hours per day. Spend roughly 45 minutes learning, two hours building/testing, and 15 minutes documenting and committing. Adjust after confirming prior programming experience and available time.

If behind schedule, drop optional features first, simplify styling next, and retain required CRUD, backend permissions, and submission documents. Never use the five-day buffers as planned feature-development time.

## Day 1

- Read the required scope and explain frontend/backend/database in your own words.
- Confirm GitHub repository, programming background, and daily availability. Decide the forum theme and target audience later.
- Write three user stories using: As a [user], I want [action], so that [benefit].
- Draft a paper sketch of topic list, post list, and post detail.
- Complete today's learning log truthfully and commit the planning documents after review.

## Sources

CVWO_Assignment_2027.pdf supplied by the user, especially pages 5–14 and 21–27, plus the assignment announcement email. The schedule, API shape, and proposed permission/deletion policies are planning recommendations, not additional official requirements. The forum theme and target audience remain undecided.
