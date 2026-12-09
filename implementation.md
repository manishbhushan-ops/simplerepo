# MarketPulse — Implementation Plan

> **Project:** MarketPulse — AI-Powered B2B Sales & Marketing Intelligence Platform  
> **Implementation approach:** Incremental, dependency-first delivery  
> **Architecture:** MERN modular monolith  
> **Initial deployment scope:** Single organization / single tenant  
> **Status:** Working implementation roadmap

This document translates the system architecture into an actionable build plan. Follow the phases in order, complete the acceptance checks, and keep the application runnable after every milestone. Do not build all modules at once or skip backend authorization in favor of frontend-only controls.

For architecture decisions, entity relationships and API design, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## 1. Product outcome and implementation boundaries

MarketPulse will allow a B2B sales and marketing team to:

1. Manage users and role-based access.
2. Maintain company accounts and their contacts.
3. Track leads, assignments, pipeline stages and opportunity values.
4. Record engagement from a separate demonstration ERP website.
5. Calculate and explain company intent scores from recorded activity.
6. Create campaigns and select target companies.
7. Assign follow-up tasks and receive persisted notifications.
8. Review sales, marketing and account analytics.

### In scope for the first release

- React + JavaScript frontend.
- Node.js + Express REST API.
- MongoDB + Mongoose data layer.
- Authentication and backend RBAC.
- The nine collections defined in `ARCHITECTURE.md`.
- A separate, simple demo ERP website that sends activity events.
- Socket.IO for live notification delivery, with MongoDB persistence.
- A scheduled task-reminder process.
- API tests, documentation and deployment.

### Not required for the first release

- Microservices.
- Real advertising or email campaign delivery.
- Commercial-grade anonymous visitor/company identification.
- AI features that are not needed for the core workflows.
- Multi-tenant organization management.
- Redis, Kafka or a separate message broker before a measured need exists.

If demo metrics or simulated engagement are used, label them clearly. Do not present simulated activity as real customer behavior.

---

## 2. Delivery principles

- **Build in dependency order:** foundation → data → auth → core records → activity/intent → campaigns → tasks/notifications → analytics.
- **Keep a working main branch:** use small feature branches and pull requests where practical.
- **Finish vertical slices:** implement model, API, authorization, UI and tests for a workflow before moving on.
- **Backend owns business rules:** the browser must never decide permissions, intent scores, campaign membership or opportunity totals.
- **Validate at boundaries:** validate request bodies, query parameters, IDs and referenced records.
- **Preserve history:** archive companies instead of deleting records that are referenced by other modules.
- **Make event processing safe:** prevent duplicate activity ingestion and duplicate scoring.
- **Persist before emitting:** save notifications before sending Socket.IO events.
- **Record decisions:** do not silently invent the unresolved scoring, lead-transition or notification-recipient rules.
- **Avoid premature infrastructure:** add caching, queues or service separation only when evidence supports them.

---

## 3. Repository and project structure

Recommended repository layout:

```text
simplerepo/
  client/
    src/
      app/
      components/
      layouts/
      pages/
      features/
      services/
      hooks/
      routes/
      utils/
    public/
    package.json
  server/
    src/
      config/
      modules/
        auth/
        users/
        companies/
        contacts/
        leads/
        activities/
        intent/
        campaigns/
        analytics/
        tasks/
        notifications/
      middleware/
      sockets/
      jobs/
      shared/
      app.js
      server.js
    tests/
    package.json
  docs/
    api/
    database/
  README.md
  ARCHITECTURE.md
  implementation.md
  .gitignore
```

The exact directory layout can evolve, but keep the boundaries between frontend, backend, documentation and shared infrastructure clear.

### Backend module pattern

A typical module can contain:

```text
companies/
  company.model.js
  company.routes.js
  company.controller.js
  company.service.js
  company.repository.js
  company.validation.js
```

Use a repository only when it provides a useful abstraction for data access. Avoid creating empty layers just to follow a pattern.

### Git workflow

Suggested branch naming:

- `feature/project-foundation`
- `feature/authentication-rbac`
- `feature/company-management`
- `feature/contacts-leads`
- `feature/activity-intent`
- `feature/campaign-management`
- `feature/tasks-notifications`
- `feature/analytics-dashboard`
- `test/integration-and-release`

Suggested commit style:

- `chore: initialize client and server workspaces`
- `feat(auth): add login and protected routes`
- `feat(companies): add company CRUD and filtering`
- `test(leads): cover lead status transitions`
- `docs: document API setup and environment variables`

Keep commits focused. Never commit `.env`, API keys, database credentials, JWT secrets or real user data.

---

## 4. Phase 0 — Confirm requirements and decisions

**Goal:** Resolve decisions that affect data structures and business logic before they become expensive to change.

### Tasks

1. Review the requirements and [ARCHITECTURE.md](./ARCHITECTURE.md).
2. Confirm the initial four roles:
   - Admin
   - Sales Manager
   - Sales Representative
   - Marketing Manager
3. Confirm single-organization scope for the first release.
4. Confirm one primary sales representative per company.
5. Confirm company archival rather than destructive deletion.
6. Confirm the campaign audience fields and supported target metrics.
7. Define the lead status transition policy.
8. Define the notification recipient matrix for each event.
9. Select the browser authentication/session approach.
10. Define repeated-visit and score-recency behavior before implementing those scoring rules.

### Decisions that must be written down

| Decision | Questions to answer | Blocks |
|---|---|---|
| Repeated visit | Same page or any page? Same session or new session? What time window? How often is +10 awarded? | Final intent scoring |
| Score recency | Do older events lose influence? What is the decay window? | Final intent scoring |
| Lead transitions | Can a lead move between any statuses, or must it follow an allowed transition map? | Lead update API |
| Campaign targets | Which target metrics exist and how is each measured? | Campaign progress notifications |
| Notification recipients | Who receives each event: owner, manager, marketing manager, admin? | Notification service |
| Session policy | Cookie or bearer token? Expiration, refresh and logout behavior? | Auth implementation |

**Acceptance checks**

- The project scope is documented.
- The decisions above are either resolved or explicitly marked as deferred.
- No developer has to guess a business rule hidden in the requirements.

---

## 5. Phase 1 — Project foundation

**Goal:** Create a working React frontend, Express backend and MongoDB connection.

### 1.1 Initialize the repository structure

- Create `client/` and `server/`.
- Initialize a React application using Vite in `client/`.
- Initialize Node.js in `server/`.
- Add root-level documentation and a useful `.gitignore`.
- Keep client and server dependencies separate.

### 1.2 Configure the backend

Install and configure the initial dependencies:

- `express` — HTTP server.
- `mongoose` — MongoDB object modeling.
- `dotenv` — environment configuration.
- `cors` — allow the configured frontend origin.
- `cookie-parser` — only if cookie-based sessions are selected.
- `helmet` — secure HTTP headers.
- `morgan` or a structured logger — development/request logging.
- `nodemon` — development restart workflow.

Create:

- `src/app.js` to configure Express and middleware.
- `src/server.js` to connect to MongoDB and start listening.
- `src/config/env.js` to validate required environment variables.
- `src/config/db.js` to connect to MongoDB.
- `GET /api/v1/health` for a basic health check.

Do not start accepting traffic before required configuration and database connection behavior are handled.

### 1.3 Configure the frontend

- Create the React entry point and initial App component.
- Add React Router.
- Add the selected UI framework (Tailwind CSS or Bootstrap).
- Create a shared API client in `services/apiClient.js`.
- Add a basic application layout and a not-found page.

### 1.4 Configure environment variables

Example `server/.env.example`:

```dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=
CLIENT_URL=http://localhost:5173
JWT_SECRET=
JWT_EXPIRES_IN=
```

Add real `.env` files to `.gitignore`. Keep placeholders in the example file; never add actual secrets.

### 1.5 Verify local development

- Start MongoDB or configure a MongoDB Atlas database.
- Start the backend.
- Start the frontend.
- Call the health endpoint using a browser or Postman.
- Verify the frontend can reach the backend.
- Verify a failed database connection is reported clearly.

**Acceptance checks**

- Client and server start independently.
- Backend connects to the configured database.
- Health endpoint returns a predictable response.
- CORS permits the configured client origin and rejects unintended origins.
- No secret is tracked by Git.

**Deliverable:** Running project skeleton with documented setup instructions.

---

## 6. Phase 2 — Database models and seed data

**Goal:** Implement the nine collections and verify their relationships before building business workflows.

### 2.1 Implement models in dependency order

Recommended order:

1. User
2. Company
3. Contact
4. Lead
5. Activity
6. Campaign
7. CampaignAccount
8. Task
9. Notification

### 2.2 Model requirements

| Model | Core fields and rules |
|---|---|
| User | name, unique normalized email, passwordHash, role, optional managerId, isActive |
| Company | name, website, industry, location, employeeCount, annualRevenue, size, status, intentScore, intentLevel, assignedTo, archive field |
| Contact | companyId, firstName, lastName, email, phone, designation |
| Lead | companyId, optional contactId, assignedTo, status, opportunityValue, notes |
| Activity | optional companyId, visitorId, sessionId, eventType, page, metadata, unique idempotencyKey, occurredAt |
| Campaign | name, status, createdBy, audience criteria, targetValue, targetMetric, startDate, endDate |
| CampaignAccount | campaignId, companyId, unique compound membership |
| Task | assignedTo, optional companyId, optional leadId, title, description, dueDate, status |
| Notification | recipientId, type, message, related entity reference, isRead |

Use Mongoose schema validation, enums, references and timestamps where appropriate. Normalize email addresses before storing and comparing them.

### 2.3 Add indexes

Start with query-driven indexes:

- User: unique email.
- Company: assignedTo/status, industry/intentScore, archive state/createdAt.
- Contact: companyId.
- Lead: assignedTo/status and companyId.
- Activity: companyId/occurredAt and unique idempotencyKey.
- CampaignAccount: unique compound index on campaignId + companyId.
- Task: assignedTo/status/dueDate.
- Notification: recipientId/isRead/createdAt.

Review actual filters and sort operations before adding more indexes. Indexes have write and storage costs.

### 2.4 Add seed data

Create a development-only seed script that can insert:

- One Admin.
- One Sales Manager.
- Two Sales Representatives linked to the manager.
- One Marketing Manager.
- Several companies across multiple industries and sizes.
- Multiple contacts per company.
- Leads in different pipeline statuses.
- A few activities, campaigns and tasks for UI development.

Seed credentials must be documented as local demo credentials only and must never be production credentials. Hash seeded passwords using the same password hashing utility as normal users.

### 2.5 Verify data integrity

Test:

- Required fields and enum validation.
- Unique email behavior.
- Valid references.
- Invalid ObjectId handling.
- CampaignAccount duplicate prevention.
- Task relationship validation.
- Activity idempotency uniqueness.

**Acceptance checks**

- All nine models compile and connect.
- Seed data can be created repeatably without accidental duplication.
- Relationship and validation tests pass.
- Indexes are created and documented.

**Deliverable:** Tested Mongoose data layer and development seed data.

---

## 7. Phase 3 — Authentication and authorization

**Goal:** Establish secure identity and enforce role plus record-level access before exposing business data.

### 3.1 Authentication utilities

Implement:

- Password hashing and comparison with bcrypt.
- Email normalization.
- Login credential validation.
- Token/session creation using the selected policy.
- Logout and session invalidation/clearing.
- Current-user lookup.
- Inactive-user rejection.

Never return passwordHash in API responses.

### 3.2 Authentication endpoints

Implement:

| Method | Endpoint | Expected behavior |
|---|---|---|
| POST | `/api/v1/auth/register` | Create an allowed user account |
| POST | `/api/v1/auth/login` | Verify credentials and establish session |
| POST | `/api/v1/auth/logout` | End/clear the session |
| GET | `/api/v1/auth/me` | Return current authenticated user |

Decide whether public registration is allowed. If the product is admin-provisioned, do not expose unrestricted role selection in public registration.

### 3.3 Middleware

Implement:

- `authenticate` — verify identity/session and load active user.
- `authorize` — check allowed roles for a route.
- Record-scope helpers — enforce assigned company, assigned lead and manager team scope.
- `validateRequest` — validate request body, params and query.
- Central error handler.

### 3.4 User management

Implement authorized operations for:

- Listing users.
- Creating users.
- Updating user details.
- Activating/deactivating users.
- Assigning Sales Representatives to a Sales Manager.
- Preventing unauthorized role escalation.

### 3.5 Frontend authentication

- Login and permitted registration screens.
- Auth state/current-user loading.
- Protected route handling.
- Role-aware navigation.
- Logout.
- Session-expired handling.

Frontend route guards are for user experience only. The backend must independently enforce every permission.

### 3.6 Permission test matrix

At minimum, verify:

- Admin can manage users and access organization records.
- Sales Manager can access only authorized team scope.
- Sales Representative cannot access another representative's company or lead by changing an ID.
- Marketing Manager can access the information required for campaign work but cannot perform restricted sales/admin actions.
- Inactive users cannot continue using protected endpoints.
- Missing/invalid authentication returns 401; authenticated but disallowed actions return 403 (or a documented resource-concealment 404 policy).

**Acceptance checks**

- Passwords are hashed.
- Login/logout/current-user flows work.
- Every protected API is authenticated.
- Role and record-level authorization tests pass.
- Secrets and password hashes never appear in API responses or logs.

**Deliverable:** Secure authentication foundation and tested RBAC.

---

## 8. Phase 4 — Company/account management

**Goal:** Deliver the first complete business-data workflow.

### 4.1 Backend

Implement:

- Create company.
- List companies.
- Read company details.
- Update company.
- Archive company.
- Assign primary representative.
- Search, filter, sort and paginate.

Suggested query support:

```http
GET /api/v1/companies?search=jewellery&industry=Jewellery&size=Medium&sortBy=intentScore&order=desc&page=1&limit=10
```

Whitelist supported query fields and sort keys. Apply user data scope before returning results. Set a maximum page size.

### 4.2 Company rules

- Validate company name and supported enum values.
- Validate assignedTo references and role eligibility.
- Do not accept intentScore from ordinary company create/update requests.
- Exclude archived companies from normal lists unless explicitly requested by an authorized user.
- Archive rather than hard-delete companies with historical references.
- Ensure a representative can only view and update records permitted by policy.

### 4.3 Frontend

Build:

- Companies list page.
- Search input with debounce.
- Industry, size and status filters.
- Sort controls.
- Pagination.
- Create/edit company form.
- Company detail page.
- Archive confirmation.
- Assignment control for authorized users.
- Loading, empty, error and success states.

**Acceptance checks**

- Company CRUD/archive works through the API.
- Search/filter/sort/pagination work server-side.
- Unauthorized users cannot retrieve or mutate out-of-scope records.
- Archived companies preserve leads, contacts, activities and campaign history.

**Deliverable:** Working company/account management module.

---

## 9. Phase 5 — Contacts and leads

**Goal:** Implement the core sales workflow using company and contact relationships.

### 5.1 Contacts backend

Implement:

- Create contact for a valid company.
- List contacts with server-side pagination and filters.
- Get/update/delete contact according to business rules.
- List contacts for a company.
- Validate email format and referenced company.
- Enforce the caller's company access scope.

### 5.2 Leads backend

Implement:

- Create lead for a valid company.
- Optionally link a contact belonging to that same company.
- Assign lead to an eligible representative.
- List and filter leads.
- Get and update lead.
- Change lead status through a dedicated operation.
- Store notes and opportunityValue.
- Track conversion status/date where required by the reporting design.

Initial statuses:

- New
- Contacted
- Qualified
- Proposal
- Negotiation
- Converted
- Lost

Do not finalize transition restrictions until the Phase 0 lead-transition decision is made. If all transitions are allowed for the MVP, document that choice and test it.

### 5.3 Frontend

Build:

- Contacts list and create/edit forms.
- Company contacts section.
- Leads list with filters.
- Lead creation form with company/contact selection.
- Lead details and notes.
- Status update control.
- Assignment control for authorized roles.
- Pipeline summary or status grouping.

### 5.4 Business validation

- A contact must belong to the selected company.
- A lead's contact, when provided, must belong to the same company.
- Assigned users must be eligible Sales Representatives.
- Opportunity value must be a valid non-negative amount.
- A representative cannot reassign or modify records outside their scope.

**Acceptance checks**

- Company → contacts → lead creation flow works.
- Invalid cross-company contact references are rejected.
- Lead status and assignment changes are authorized and validated.
- Sales representatives only see permitted leads.
- Opportunity value is stored on the lead, not inferred from company annual revenue.

**Deliverable:** End-to-end contacts and lead pipeline.

---

## 10. Phase 6 — Demo ERP website, activity tracking and intent scoring

**Goal:** Demonstrate how account engagement becomes an explainable intent score.

This phase has two connected parts: the demonstration website and the MarketPulse activity/intent backend.

### 6.1 Build the demo ERP website

Create a small, clearly separate frontend experience with:

- Homepage.
- Product page.
- Pricing page.
- About page.
- Contact page.
- Brochure download action.
- Contact form.

The demo should identify a test company through a company-selection flow or a preconfigured visitor identity. Do not imply that the project can reliably identify arbitrary anonymous businesses from IP addresses.

### 6.2 Define event contract

Each event should carry the relevant fields:

- companyId when known.
- visitorId.
- sessionId.
- eventType.
- page.
- occurredAt or server-assigned timestamp.
- metadata appropriate to the event.
- idempotencyKey.

Validate allowed event types and page values on the server. Do not trust the client to provide a company intent score or point value.

### 6.3 Activity ingestion API

Implement:

- POST `/api/v1/activities` to accept a valid event.
- GET `/api/v1/activities` for authorized activity queries.
- GET `/api/v1/companies/:id/activities` for a company timeline.

Processing order:

1. Validate event payload.
2. Validate company/visitor association.
3. Check idempotency key.
4. Ignore or safely acknowledge duplicate events.
5. Persist a new activity.
6. Trigger intent recalculation for the associated company.
7. Return a response that distinguishes accepted and duplicate events.

### 6.4 Implement agreed scoring rules

Initial event weights:

| Event | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10, after the rule is defined |

Intent levels:

| Score | Level |
|---:|---|
| 0–39 | Low |
| 40–69 | Medium |
| 70–100 | High |

Final score must be capped at 100.

The documented example of homepage + product + pricing + brochure + contact form equals 80 points.

**Do not implement the repeated-visit award until the repeat definition and award frequency are agreed.** Likewise, do not add score decay until the recency policy is defined.

### 6.5 Intent service

Create a dedicated service responsible for:

- Reading eligible activity records.
- Applying the agreed event weights.
- Applying repeated-visit/recency rules only after approval.
- Calculating a score from 0 to 100.
- Mapping score to Low, Medium or High.
- Updating the company.
- Returning a score breakdown for UI display.
- Detecting a transition into High intent for notification triggering.

Keep scoring logic out of the HTTP controller.

### 6.6 Frontend integration

- Add an activity timeline to company details.
- Display intent score and level.
- Display the score breakdown.
- Add a simple demo flow that generates website events.
- Show clear success/error feedback if an event cannot be recorded.

### 6.7 Tests

- Each event weight is correct.
- Boundary scores 39/40 and 69/70 map to the correct levels.
- Scores above 100 are capped.
- Duplicate idempotency keys do not award points twice.
- Unassociated or invalid events are rejected or handled according to the documented policy.
- A high-intent notification is generated only on the agreed transition/event condition.
- Repeated visits and decay tests are added only after their rules are finalized.

**Acceptance checks**

- Demo website events reach the backend.
- Events are persisted.
- Duplicate requests do not double-count.
- Company intent is recalculated on the server.
- Users can inspect why a company has its score.

**Deliverable:** Demonstrable website-to-activity-to-intent workflow.

---

## 11. Phase 7 — Campaign management and audience targeting

**Goal:** Let Marketing Managers define campaigns and target companies using account criteria.

### 7.1 Campaign backend

Implement:

- Create campaign.
- List campaigns.
- Read campaign.
- Update campaign.
- Archive/delete according to lifecycle rules.
- Manage Draft, Active and Completed status.
- Store startDate and endDate.
- Store audience criteria.
- Store configurable targetValue and targetMetric.

### 7.2 Audience preview and selection

Implement:

- POST `/api/v1/campaigns/:id/targets/preview`.
- POST `/api/v1/campaigns/:id/targets`.
- GET `/api/v1/campaigns/:id/performance`.

Initial audience criteria may include:

- Industry.
- Location.
- Minimum intent score.
- Company size.
- Company status.

The preview must use backend filters and apply the user's permitted data scope. Confirmed company membership is stored in CampaignAccounts. The unique compound index prevents duplicate company membership in a campaign.

### 7.3 Campaign analytics

Where data is available, calculate:

- Targeted companies.
- Targeted contacts.
- Enquiries.
- Converted leads.
- Conversion rate.

Clearly distinguish real database-derived metrics from demo/simulated engagement. Define the target metric semantics before using them for completion notifications.

### 7.4 Frontend

Build:

- Campaign list.
- Create/edit campaign form.
- Audience criteria builder.
- Target preview.
- Selected target companies view.
- Campaign details.
- Campaign performance charts/cards.

### 7.5 Tests

- Only authorized roles can manage campaigns.
- Audience criteria are validated.
- Preview results respect user scope.
- Duplicate company targeting is prevented.
- Campaign date and status rules are enforced.
- Performance metrics match stored data or are explicitly marked simulated.

**Acceptance checks**

- Campaign lifecycle works.
- Audience preview and confirmation work.
- CampaignAccounts membership is consistent.
- Performance endpoint returns defensible metrics.

**Deliverable:** Campaign and account-targeting module.

---

## 12. Phase 8 — Tasks and notifications

**Goal:** Support follow-up work and reliable notifications, including when users are offline.

### 8.1 Task backend

Implement:

- Create task.
- List tasks for the authorized user/scope.
- Read/update task.
- Mark task completed.
- Assign task to an eligible user.
- Link task to a company, lead, or both.
- Validate dueDate and status.

Task statuses:

- Pending
- In Progress
- Completed
- Overdue

Validate that at least one of companyId or leadId is present and that referenced records are accessible and consistent.

### 8.2 Due-date processing

Implement a scheduled job that:

- Finds tasks approaching their due date.
- Marks eligible incomplete tasks Overdue according to the agreed rule.
- Creates reminders for the correct recipients.
- Avoids creating the same reminder repeatedly.

Define the reminder window and repeat policy before enabling production scheduling. A Socket.IO connection cannot replace a scheduled job because users may be offline.

### 8.3 Notification service

Initial notification events:

- Company becomes High intent.
- Lead is assigned.
- Task due date is approaching.
- Lead status changes.
- Campaign reaches its configured target.

Before implementing each event, use the Phase 0 recipient matrix to determine who should receive it.

Implement:

- Persist notification in MongoDB.
- List current user's notifications.
- Mark one notification as read.
- Mark all as read.
- Associate a notification with its related entity where appropriate.

### 8.4 Socket.IO

- Attach Socket.IO to the HTTP server.
- Authenticate socket connections.
- Join each connection to a user-specific room.
- Emit only to authorized recipient rooms.
- Persist notification before emitting.
- Fetch persisted notifications after reconnect.
- Handle disconnect/reconnect safely.

Never trust a client-provided userId to decide which private notification room it can join.

### 8.5 Frontend

Build:

- Task list and filters.
- Create/edit task form.
- Task detail or related entity link.
- Notification inbox.
- Read/unread state.
- Realtime notification indicator/toast.
- Re-fetch persisted notifications after reconnect.

### 8.6 Tests

- Task requires an assignee and at least one valid related entity.
- Users cannot access tasks outside their scope.
- Scheduled reminders are not duplicated.
- Notification is saved before realtime emission.
- Offline users can retrieve notifications later.
- Users cannot read or mark another user's notification as read.

**Acceptance checks**

- Task lifecycle works.
- Due-date processing runs independently of user sessions.
- Notification history survives disconnects.
- Socket events are delivered only to authenticated recipients.

**Deliverable:** Task management and persistent realtime notification system.

---

## 13. Phase 9 — Analytics and dashboards

**Goal:** Provide useful, accurate dashboards using backend aggregation and authorization scope.

### 9.1 Dashboard metrics

Implement:

- Total companies.
- Total contacts.
- Total leads.
- High-intent accounts.
- Active campaigns.
- Converted leads.
- Conversion rate.
- Revenue pipeline.

Revenue pipeline must use the sum of eligible Lead `opportunityValue` values, not Company `annualRevenue`.

### 9.2 Required charts

- Leads by status.
- Companies by industry.
- Monthly lead generation.
- Campaign performance.
- High-intent companies.
- Sales representative performance.

### 9.3 Backend

- Implement `GET /api/v1/analytics/dashboard`.
- Implement `GET /api/v1/analytics/sales`.
- Implement `GET /api/v1/analytics/marketing`.
- Use MongoDB aggregation pipelines for grouped metrics.
- Apply role/record scope before aggregating.
- Support sensible date filters.
- Return zero/empty values safely when no data exists.
- Avoid loading all documents into application memory for simple counts/groupings.

### 9.4 Frontend

- Create role-aware dashboard sections.
- Use Recharts or Chart.js.
- Display loading, empty and error states.
- Ensure chart labels, date ranges and units are clear.
- Avoid hard-coded sample values in production views.

### 9.5 Tests

- Compare aggregate values with known fixture records.
- Test empty database behavior.
- Test date boundaries.
- Verify a representative's analytics exclude other representatives' records.
- Verify Marketing Manager analytics expose only permitted information.

**Acceptance checks**

- All required metrics are API-driven.
- Charts render from real API responses.
- Authorization scope is reflected in every dashboard result.
- Revenue pipeline is calculated from lead opportunity values.

**Deliverable:** Role-aware analytics dashboard.

---

## 14. Phase 10 — Integration, quality and release

**Goal:** Verify the complete business journey, harden the application and prepare it for demonstration.

### 10.1 End-to-end workflow

Test this complete scenario:

1. Admin creates users and assigns Sales Representatives to a Sales Manager.
2. Admin or authorized user creates company accounts.
3. Contacts are linked to companies.
4. Sales Representative creates and manages leads for assigned accounts.
5. Demo ERP website records activity for a selected test company.
6. Backend stores the events and calculates intent.
7. High-intent company is surfaced to the authorized user.
8. Marketing Manager previews an audience and creates a campaign.
9. Campaign targets are saved.
10. Users create and complete follow-up tasks.
11. Notifications are persisted and delivered in real time where users are connected.
12. Dashboards reflect the database records.

### 10.2 Security review

Verify:

- Passwords are hashed.
- Authentication is required for private endpoints.
- Role and record-level permissions are enforced.
- Input validation is applied.
- Query filters and sort keys are whitelisted.
- CORS is restricted to intended origins.
- Secrets are environment-based.
- Sensitive endpoints have rate limits.
- File uploads, if implemented, validate type and size.
- Production errors do not expose stack traces or database internals.
- Logs do not contain passwords, tokens or secrets.

### 10.3 Reliability review

Verify:

- Database connection failures are handled.
- API errors use a consistent response format.
- Invalid IDs and missing references are handled.
- Duplicate activity events are safe.
- Notification persistence precedes emission.
- Scheduled jobs do not duplicate reminders.
- Multi-document operations use transactions where atomicity is required and supported.

### 10.4 Performance review

- Confirm list endpoints use server-side pagination.
- Add indexes based on real query patterns.
- Inspect slow queries and aggregations.
- Avoid unnecessary Mongoose population.
- Return only fields required by each screen.
- Debounce frontend search.
- Apply reasonable request and response limits.
- Do not add Redis or a queue unless measurements justify them.

### 10.5 Documentation and release assets

Prepare:

- Root README with project overview and setup steps.
- Architecture document.
- This implementation plan.
- Database schema and relationship documentation.
- API documentation.
- Postman collection and environment template.
- `.env.example`.
- Seed/demo data instructions.
- Deployment instructions.
- Screenshots for the portfolio.
- Demo script and short demo video.
- Presentation slides if required.

### 10.6 Deployment checklist

- Deploy React frontend.
- Deploy Express backend.
- Configure MongoDB Atlas or supported MongoDB hosting.
- Configure environment variables in hosting provider.
- Set production CORS and cookie/security settings.
- Enable HTTPS.
- Configure health checks and logs.
- Run migrations/index creation or model initialization deliberately.
- Seed only safe demo data.
- Test the deployed application with all roles.
- Confirm no secrets are committed.

**Acceptance checks**

- Complete end-to-end workflow passes.
- Core API and authorization tests pass.
- Production deployment is accessible and configured securely.
- Documentation allows another developer to run the project.
- Demo data is clearly identified.
- No secrets or private data are present in the repository.

**Deliverable:** Tested, documented and deployed MarketPulse MVP.

---

## 15. Suggested 10-week schedule

This is a planning estimate, not a guaranteed deadline. Adjust it to available study time and the complexity discovered during implementation.

| Week | Main focus | Expected milestone |
|---|---|---|
| 1 | Phase 0 decisions + Phase 1 foundation | Client, server and database run locally |
| 2 | Phase 2 data layer | Nine models, indexes and seed data |
| 3 | Phase 3 authentication/RBAC | Secure login and role/record permissions |
| 4 | Phase 4 companies | Company management complete |
| 5 | Phase 5 contacts and leads | Sales workflow complete |
| 6 | Phase 6 demo website/activity/intent | Website events update explainable intent |
| 7 | Phase 7 campaigns | Audience preview and targeting work |
| 8 | Phase 8 tasks/notifications | Tasks, scheduled reminders and realtime inbox |
| 9 | Phase 9 analytics | Role-aware dashboards use real data |
| 10 | Phase 10 integration/release | Testing, deployment and documentation |

### Weekly review questions

At the end of each week, answer:

1. What user-visible workflow is now working?
2. Which API endpoints were added and tested?
3. Which permissions were verified?
4. What tests are passing?
5. What is still incomplete or blocked?
6. Did any implementation decision change? If yes, was the documentation updated?

---

## 16. Definition of done for every feature

A feature is not complete merely because its UI renders.

Use this checklist:

- [ ] Data model and validation are correct.
- [ ] API route and controller are implemented.
- [ ] Business rules live in the service layer.
- [ ] Authentication and record-level authorization are enforced.
- [ ] Request input and referenced records are validated.
- [ ] Success, empty, loading and error states are handled in the UI.
- [ ] Automated tests cover normal and failure cases.
- [ ] API behavior is checked in Postman or an automated integration test.
- [ ] No secrets or sensitive information are exposed.
- [ ] Documentation is updated.
- [ ] The feature works with seeded data and the full application still starts.

---

## 17. Risk register and mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Building UI before permissions | Can expose records across users | Implement backend auth and scope checks before business screens |
| Unclear repeated-visit rule | Produces inconsistent intent scores | Agree repeat definition and frequency before coding the rule |
| Duplicate website events | Inflates intent scores | Use idempotency keys and unique indexes |
| Hard deletion of companies | Breaks historical references | Archive companies |
| Inconsistent campaign metrics | Makes target progress misleading | Define target metric semantics and calculation |
| Duplicate reminders | Annoys users and pollutes inbox | Use deterministic reminder keys/state and test scheduled job retries |
| Realtime-only notifications | Offline users miss messages | Persist in MongoDB before Socket.IO emit |
| Unscoped analytics | Leaks other teams' performance | Apply authorization scope inside aggregation queries |
| Overengineering | Slows delivery and increases bugs | Start with modular monolith and add infrastructure only when justified |
| Secrets committed to Git | Can compromise services/data | Use environment variables, .gitignore and secret rotation if exposed |

---

## 18. API implementation checklist

Use this as a progress tracker while implementing endpoints.

### Auth and users

- [ ] POST `/auth/register`
- [ ] POST `/auth/login`
- [ ] POST `/auth/logout`
- [ ] GET `/auth/me`
- [ ] PATCH `/users/me`
- [ ] PATCH `/users/me/password`
- [ ] GET `/users`
- [ ] POST `/users`
- [ ] PATCH `/users/:id`
- [ ] PATCH `/users/:id/status`

### Companies, contacts and leads

- [ ] GET / POST `/companies`
- [ ] GET / PATCH / DELETE `/companies/:id` (DELETE archives)
- [ ] PATCH `/companies/:id/assign`
- [ ] GET `/companies/:id/activities`
- [ ] GET / POST `/contacts`
- [ ] PATCH / DELETE `/contacts/:id`
- [ ] GET / POST `/leads`
- [ ] GET / PATCH `/leads/:id`
- [ ] PATCH `/leads/:id/assign`
- [ ] PATCH `/leads/:id/status`

### Activities and intent

- [ ] POST / GET `/activities`
- [ ] GET `/companies/:id/intent`
- [ ] Optional restricted intent recalculation endpoint

### Campaigns

- [ ] GET / POST `/campaigns`
- [ ] GET / PATCH `/campaigns/:id`
- [ ] POST `/campaigns/:id/targets/preview`
- [ ] POST `/campaigns/:id/targets`
- [ ] GET `/campaigns/:id/performance`

### Tasks, notifications and analytics

- [ ] GET / POST `/tasks`
- [ ] PATCH `/tasks/:id`
- [ ] PATCH `/tasks/:id/complete`
- [ ] GET `/notifications`
- [ ] PATCH `/notifications/:id/read`
- [ ] PATCH `/notifications/read-all`
- [ ] GET `/analytics/dashboard`
- [ ] GET `/analytics/sales`
- [ ] GET `/analytics/marketing`

---

## 19. Final release checklist

### Product and workflows

- [ ] All four roles have the intended navigation and permissions.
- [ ] Company, contact and lead workflows work end to end.
- [ ] Demo website events are recorded and linked to test companies.
- [ ] Intent scores and score breakdowns are correct.
- [ ] Campaign audience selection and performance work.
- [ ] Tasks and notifications work for online and offline users.
- [ ] Dashboard metrics match stored records.

### Engineering quality

- [ ] Backend modules have clear responsibilities.
- [ ] Request validation and centralized error handling are in place.
- [ ] Database indexes support real query patterns.
- [ ] API pagination and limits are enforced.
- [ ] Critical tests pass.
- [ ] No secrets are committed.
- [ ] Logs and production error responses are safe.

### Portfolio handoff

- [ ] README setup instructions are complete.
- [ ] Architecture and implementation docs are current.
- [ ] API documentation and Postman collection are included.
- [ ] `.env.example` is present.
- [ ] Demo account instructions are safe and clear.
- [ ] Deployment link works.
- [ ] Screenshots and demo video are ready.

---

## 20. Recommended next action

Start with **Phase 0 and Phase 1 only**. Confirm the open business rules, create the client/server foundation, connect MongoDB, and verify the health endpoint. Do not begin the nine feature modules until the foundation is reproducible on your machine.

**Implementation rule:** Finish one tested vertical slice at a time. A smaller working system is more valuable than a large collection of unfinished screens.
