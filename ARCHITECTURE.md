# MarketPulse — System Architecture

> **Project:** MarketPulse — AI-Powered B2B Sales & Marketing Intelligence Platform  
> **Architecture style:** Modular monolith  
> **Application stack:** MERN (MongoDB, Express.js, React, Node.js)  
> **Deployment model for the initial release:** Single organization / single tenant  
> **Document status:** Architecture baseline for implementation

---

## 1. Purpose and scope

MarketPulse helps a B2B sales and marketing team identify potential business customers, understand their engagement, prioritize accounts using intent signals, manage leads and campaigns, and monitor performance through dashboards.

The initial product is a focused educational/portfolio SaaS implementation inspired by account-based marketing platforms. It is **not** intended to reproduce the full feature set of a commercial enterprise platform.

### Primary business flow

1. An administrator creates users and company accounts.
2. Contacts are added to company accounts.
3. Sales representatives manage leads and follow-up activities for their assigned companies.
4. A separate demonstration ERP website records visitor events.
5. The backend stores valid activities and calculates company intent scores.
6. High-intent accounts are prioritized and can generate notifications.
7. Marketing managers create campaigns and select target companies using audience criteria.
8. Users manage tasks and notifications.
9. Dashboards summarize sales, marketing, company, lead, and campaign performance.

### In-scope modules

- Authentication and user management
- Company/account management
- Contacts and leads
- Website activity tracking
- Intent scoring
- Campaign management and company targeting
- Tasks and notifications
- Analytics and dashboards
- Role-based and record-level access control

AI-powered summaries and assistants are optional future extensions, not dependencies for the core application.

---

## 2. Architecture principles

1. **Modular monolith first:** Keep one deployable backend while separating business capabilities into clear modules.
2. **Separation of concerns:** Routes handle HTTP mapping, controllers handle request/response flow, services own business rules, and repositories isolate data access where useful.
3. **Backend is authoritative:** Authorization, validation, lead transitions, intent scoring, and campaign calculations must not rely on frontend enforcement.
4. **Preserve business history:** Archive companies instead of hard-deleting records that may be referenced by leads, activities, campaigns, or tasks.
5. **Explicit relationships:** Use MongoDB references for independently managed entities and many-to-many relationships.
6. **Idempotent event handling:** Replayed activity requests must not award intent points more than once.
7. **Persist before notifying:** Store notifications in MongoDB before attempting real-time delivery.
8. **Build for the agreed scope:** Start with one organization and design clean boundaries so multi-tenancy can be added later without pretending it is already implemented.

---

## 3. High-level system architecture

```mermaid
flowchart TB
    U[Sales and Marketing Users] --> FE[React Web Application]
    V[Demo ERP Website] --> API

    FE -->|HTTPS REST / JSON| API[Node.js + Express API]
    FE <-->|Socket.IO| WS[Realtime Notification Gateway]
    API --> AUTH[Authentication and RBAC]
    API --> MOD[Business Modules]
    MOD --> DB[(MongoDB)]
    MOD --> JOBS[Scheduled Jobs]
    MOD --> WS
    JOBS --> DB
    JOBS --> WS
    WS --> FE
```

### Main components

| Component | Responsibility |
|---|---|
| React application | User interface, navigation, forms, tables, charts, client-side validation and API calls |
| Demo ERP website | Simulates website visits, brochure downloads and contact form submissions |
| Express API | REST endpoints, middleware, request validation and response handling |
| Authentication/RBAC | Identifies users and enforces role and record-level permissions |
| Business modules | Companies, contacts, leads, activities, intent, campaigns, tasks and analytics |
| MongoDB | Persistent storage for application entities and event history |
| Socket.IO gateway | Sends persisted notifications to connected users in real time |
| Scheduled jobs | Processes due-task reminders and other time-based work |

---

## 4. Selected architecture: modular monolith

The initial backend is one Node.js/Express application, organized into modules around business capabilities.

### Why this choice?

- The project has a shared domain: companies, contacts, leads, activities, campaigns and tasks are closely related.
- One deployment and one database are simpler to build, test and operate for the initial scope.
- Modules establish boundaries without adding distributed-system complexity.
- A module can later be extracted into a separate service if scale, team ownership, or independent deployment genuinely requires it.

### Why not microservices initially?

Microservices would introduce service discovery, inter-service communication, distributed tracing, network failure handling, data consistency decisions, multiple deployment pipelines and more operational overhead. Those costs are not justified by the initial requirements.

### Architectural rule

A module may call another module through its public service interface. Avoid importing another module's internal repository or model implementation directly. Keep cross-module dependencies explicit.

---

## 5. Technology stack

| Layer | Technology | Use |
|---|---|---|
| Frontend | React + JavaScript | Interactive web application |
| UI | HTML, CSS, Tailwind CSS or Bootstrap | Responsive interface |
| Routing | React Router | Client-side navigation |
| HTTP | Axios or Fetch | REST API communication |
| Charts | Recharts or Chart.js | Analytics visualizations |
| Backend | Node.js | JavaScript runtime |
| API framework | Express.js | REST API and middleware |
| Database | MongoDB | Document database |
| ODM | Mongoose | Schemas, validation, references and queries |
| Authentication | JWT + bcrypt | Authentication token and password hashing |
| Realtime | Socket.IO | Live notification delivery |
| File handling | Multer, only if needed | Upload handling |
| Development/testing | Git, GitHub, Postman | Version control and API testing |

Use environment variables for configuration and secrets. Do not commit real credentials, tokens, database passwords or private keys.

---

## 6. Backend project structure

Recommended structure:

```text
server/
  src/
    config/
      db.js
      env.js
    modules/
      auth/
        auth.routes.js
        auth.controller.js
        auth.service.js
        auth.validation.js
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
      authenticate.js
      authorize.js
      validateRequest.js
      errorHandler.js
      notFound.js
    sockets/
      index.js
      notification.socket.js
    jobs/
      taskReminder.job.js
    shared/
      errors/
      utils/
      validators/
    app.js
    server.js
  tests/
  .env.example
  package.json
```

A typical business module may contain:

```text
companies/
  company.model.js
  company.routes.js
  company.controller.js
  company.service.js
  company.repository.js
  company.validation.js
```

Not every module needs a repository file on day one. Add one when it meaningfully isolates complex data access.

### Request flow

```mermaid
flowchart LR
    A[HTTP Request] --> B[Route]
    B --> C[Authentication Middleware]
    C --> D[Authorization Middleware]
    D --> E[Request Validation]
    E --> F[Controller]
    F --> G[Service]
    G --> H[Repository / Mongoose]
    H --> I[(MongoDB)]
    I --> G
    G --> F
    F --> J[HTTP Response]
```

- **Route:** Declares the endpoint and middleware sequence.
- **Middleware:** Handles authentication, authorization, validation and shared request concerns.
- **Controller:** Reads validated input, calls the service and maps the result to an HTTP response.
- **Service:** Implements business rules and coordinates operations.
- **Repository:** Encapsulates reusable or complex database access when appropriate.
- **Model:** Defines the Mongoose schema, indexes and model-level validation.

---

## 7. Frontend structure

```text
client/
  src/
    app/
      App.jsx
      router.jsx
    components/
      common/
      forms/
      tables/
      charts/
    layouts/
      AppLayout.jsx
      AuthLayout.jsx
    pages/
      Login.jsx
      Register.jsx
      Dashboard.jsx
      Companies.jsx
      CompanyDetails.jsx
      Contacts.jsx
      Leads.jsx
      Campaigns.jsx
      CampaignDetails.jsx
      Tasks.jsx
      Notifications.jsx
      UserManagement.jsx
      Profile.jsx
    features/
      auth/
      companies/
      contacts/
      leads/
      activities/
      campaigns/
      analytics/
      tasks/
      notifications/
    services/
      apiClient.js
    hooks/
    routes/
    utils/
```

Frontend responsibilities:

- Display pages and reusable UI components.
- Perform basic input validation for user experience.
- Call backend APIs and display loading, success and error states.
- Hide navigation items that are not relevant to the current role.
- Render server-provided analytics.
- Connect to Socket.IO for live notification updates.

Frontend route guards improve navigation but are **not** a security boundary. Every protected operation must be authorized by the backend.

---

## 8. User roles and authorization

The application starts as a single organization with four roles.

| Role | Main permissions |
|---|---|
| Admin | Manage users and roles; access all companies, leads, campaigns and global analytics |
| Sales Manager | Access team sales data; manage company accounts and assign work to representatives |
| Sales Representative | Access assigned companies and leads; manage activities, lead statuses, notes and follow-up tasks |
| Marketing Manager | Manage campaigns, target audiences, selected companies and marketing analytics |

### Record-level access rules

- Admin can access all organization records.
- Sales Manager can access the records within the manager's authorized team scope.
- Sales Representative can access only assigned companies and leads, plus records explicitly permitted by policy.
- Marketing Manager can access company and engagement information required for campaign operations; sensitive sales operations remain restricted unless explicitly granted.
- A user's role alone is not enough: the backend must also check ownership, assignment or team scope.

### Authorization flow

```mermaid
flowchart TD
    A[Incoming protected request] --> B[Verify JWT]
    B --> C{User active?}
    C -- No --> X[Reject request]
    C -- Yes --> D[Check role permission]
    D --> E{Role allowed?}
    E -- No --> X
    E -- Yes --> F[Check record ownership or team scope]
    F --> G{Record access allowed?}
    G -- No --> X
    G -- Yes --> H[Execute service]
```

Use a consistent authentication strategy. For a browser application, prefer secure, HTTP-only cookies with appropriate SameSite and CSRF protections. If bearer tokens are used instead, document storage and refresh-token handling carefully. Never store passwords in plaintext.

---

## 9. Database design

MongoDB is the persistent data store. The initial domain uses nine collections.

### Entity relationship overview

```mermaid
erDiagram
    USERS ||--o{ COMPANIES : assigned_to
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ CAMPAIGNS : created_by
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ USERS : manages
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : has
    CONTACTS o|--o{ LEADS : relates_to
    COMPANIES ||--o{ ACTIVITIES : records
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
    COMPANIES o|--o{ TASKS : relates_to
    LEADS o|--o{ TASKS : relates_to

    USERS {
      ObjectId _id PK
      string name
      string email UK
      string passwordHash
      string role
      ObjectId managerId FK
      boolean isActive
    }
    COMPANIES {
      ObjectId _id PK
      string name
      string website
      string industry
      string location
      number employeeCount
      number annualRevenue
      string size
      string status
      number intentScore
      string intentLevel
      ObjectId assignedTo FK
      date archivedAt
    }
    CONTACTS {
      ObjectId _id PK
      ObjectId companyId FK
      string firstName
      string lastName
      string email
      string phone
      string designation
    }
    LEADS {
      ObjectId _id PK
      ObjectId companyId FK
      ObjectId contactId FK
      ObjectId assignedTo FK
      string status
      number opportunityValue
      string notes
    }
    ACTIVITIES {
      ObjectId _id PK
      ObjectId companyId FK
      string visitorId
      string sessionId
      string eventType
      string page
      string idempotencyKey UK
      date occurredAt
    }
    CAMPAIGNS {
      ObjectId _id PK
      string name
      string status
      ObjectId createdBy FK
      number targetValue
      string targetMetric
      date startDate
      date endDate
    }
    CAMPAIGN_ACCOUNTS {
      ObjectId _id PK
      ObjectId campaignId FK
      ObjectId companyId FK
    }
    TASKS {
      ObjectId _id PK
      ObjectId assignedTo FK
      ObjectId companyId FK
      ObjectId leadId FK
      string status
      date dueDate
    }
    NOTIFICATIONS {
      ObjectId _id PK
      ObjectId recipientId FK
      string type
      string message
      string relatedEntityType
      ObjectId relatedEntityId
      boolean isRead
      date createdAt
    }
```

### Collection responsibilities

#### 1. Users

Stores authentication identity, role and reporting relationship.

Suggested fields:
- `name`, `email` (unique), `passwordHash`
- `role`: Admin, SalesManager, SalesRepresentative, MarketingManager
- `managerId`: optional reference to the managing user
- `isActive`, timestamps

#### 2. Companies

Stores business accounts.

Suggested fields:
- `name`, `website`, `industry`, `location`
- `employeeCount`, `annualRevenue`
- `size`: Small, Medium, Large
- `status`: Prospect, Customer, Inactive
- `intentScore` (0–100), `intentLevel` (Low, Medium, High)
- `assignedTo`: one primary sales representative
- `archivedAt` or `isArchived`, timestamps

#### 3. Contacts

Stores people associated with a company.

Suggested fields:
- `companyId`, `firstName`, `lastName`
- `email`, `phone`, `designation`, timestamps

A company can have multiple contacts. A contact may be linked to multiple leads over time.

#### 4. Leads

Stores sales opportunities and their pipeline state.

Suggested fields:
- `companyId` (required)
- `contactId` (optional)
- `assignedTo`
- `status`: New, Contacted, Qualified, Proposal, Negotiation, Converted, Lost
- `opportunityValue`, `notes`, timestamps

Keep opportunity value on the lead. Do not use a company's annual revenue as the value of its sales opportunity.

#### 5. Activities

Stores website engagement events.

Suggested fields:
- `companyId` (when known), `visitorId`, `sessionId`
- `eventType`, `page`, `metadata`
- `idempotencyKey`, `occurredAt`, timestamps

The demo can associate visitors with companies through a demo company-selection form or a preconfigured demo visitor identity. Do not claim that the MVP performs reliable real-world company identification from anonymous traffic.

#### 6. Campaigns

Stores campaign configuration.

Suggested fields:
- `name`, `status`: Draft, Active, Completed
- `createdBy`, `targetValue`, `targetMetric`
- `startDate`, `endDate`, audience criteria, timestamps

The target metric is configurable per campaign.

#### 7. CampaignAccounts

Join collection connecting campaigns and targeted companies.

Suggested fields:
- `campaignId`, `companyId`, timestamps

Create a unique compound index on `{ campaignId: 1, companyId: 1 }` to prevent adding the same company to one campaign more than once.

#### 8. Tasks

Stores assigned follow-up work.

Suggested fields:
- `assignedTo`, optional `companyId`, optional `leadId`
- `title`, `description`, `dueDate`
- `status`: Pending, In Progress, Completed, Overdue
- timestamps

A task must relate to at least one company or lead. Validate this rule in the service/schema layer.

#### 9. Notifications

Stores durable user notifications.

Suggested fields:
- `recipientId`, `type`, `message`
- `relatedEntityType`, `relatedEntityId`
- `isRead`, `createdAt`

MongoDB is the source of truth for notification history. Socket.IO is only the live-delivery mechanism.

### Relationships and data modeling decisions

- One company has many contacts.
- One company has many leads.
- A lead belongs to one company and may optionally reference a contact.
- A company has one primary assigned representative in the initial design.
- One campaign targets many companies through CampaignAccounts.
- A company can be targeted by many campaigns.
- A task can relate to a company, a lead, or both.
- Company archival preserves referenced historical records.

### Indexing baseline

Create indexes based on actual query patterns and validate them with query explain plans. Initial candidates:

| Collection | Candidate index | Purpose |
|---|---|---|
| Users | `{ email: 1 }` unique | Login lookup and duplicate prevention |
| Companies | `{ assignedTo: 1, status: 1 }` | Representative account lists |
| Companies | `{ industry: 1, intentScore: -1 }` | Filter and prioritize accounts |
| Companies | `{ isArchived: 1, createdAt: -1 }` | Active account listing |
| Contacts | `{ companyId: 1 }` | Company contact listing |
| Leads | `{ assignedTo: 1, status: 1 }` | Sales pipeline views |
| Leads | `{ companyId: 1 }` | Company lead listing |
| Activities | `{ companyId: 1, occurredAt: -1 }` | Company activity timeline |
| Activities | `{ idempotencyKey: 1 }` unique | Duplicate event prevention |
| CampaignAccounts | `{ campaignId: 1, companyId: 1 }` unique | Campaign membership |
| Tasks | `{ assignedTo: 1, status: 1, dueDate: 1 }` | Task queues and reminders |
| Notifications | `{ recipientId: 1, isRead: 1, createdAt: -1 }` | User notification inbox |

Do not create every possible index automatically. Indexes consume storage and add write overhead; confirm they support real filters, sorts and joins.

---

## 10. REST API design

Use a versioned base path:

`/api/v1`

Return consistent JSON responses and appropriate HTTP status codes. Validate query parameters and request bodies. Never accept arbitrary MongoDB query objects directly from clients.

### Authentication and users

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register a permitted user |
| POST | `/auth/login` | Authenticate |
| POST | `/auth/logout` | End session / clear cookie |
| GET | `/auth/me` | Current user |
| PATCH | `/users/me` | Update own profile |
| PATCH | `/users/me/password` | Change password |
| GET | `/users` | List users (authorized roles) |
| POST | `/users` | Create user (authorized roles) |
| PATCH | `/users/:id` | Update user |
| PATCH | `/users/:id/status` | Activate/deactivate user |

### Companies, contacts and leads

| Method | Endpoint | Purpose |
|---|---|---|
| GET / POST | `/companies` | List / create companies |
| GET / PATCH | `/companies/:id` | Read / update company |
| DELETE | `/companies/:id` | Archive company, not destructive deletion |
| PATCH | `/companies/:id/assign` | Assign primary representative |
| GET | `/companies/:id/activities` | Company activity timeline |
| GET / POST | `/contacts` | List / create contacts |
| PATCH / DELETE | `/contacts/:id` | Update / remove contact under business rules |
| GET / POST | `/leads` | List / create leads |
| GET / PATCH | `/leads/:id` | Read / update lead |
| PATCH | `/leads/:id/assign` | Reassign lead |
| PATCH | `/leads/:id/status` | Change lead status |

### Activities and intent

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/activities` | Record a website activity |
| GET | `/activities` | Query authorized activity records |
| GET | `/companies/:id/intent` | Read intent score and breakdown |
| POST | `/companies/:id/intent/recalculate` | Optional restricted recalculation endpoint |

### Campaigns

| Method | Endpoint | Purpose |
|---|---|---|
| GET / POST | `/campaigns` | List / create campaigns |
| GET / PATCH | `/campaigns/:id` | Read / update campaign |
| POST | `/campaigns/:id/targets/preview` | Preview matching companies |
| POST | `/campaigns/:id/targets` | Add selected companies |
| GET | `/campaigns/:id/performance` | Campaign metrics |

### Tasks, notifications and analytics

| Method | Endpoint | Purpose |
|---|---|---|
| GET / POST | `/tasks` | List / create tasks |
| PATCH | `/tasks/:id` | Update task |
| PATCH | `/tasks/:id/complete` | Complete task |
| GET | `/notifications` | List current user's notifications |
| PATCH | `/notifications/:id/read` | Mark one as read |
| PATCH | `/notifications/read-all` | Mark all as read |
| GET | `/analytics/dashboard` | Dashboard summary |
| GET | `/analytics/sales` | Sales analytics |
| GET | `/analytics/marketing` | Marketing analytics |

### Example filtered company request

```http
GET /api/v1/companies?search=jewellery&industry=Jewellery&size=Medium&sortBy=intentScore&order=desc&page=1&limit=10
```

The backend must whitelist supported filters and sort fields, apply the user's data scope, and enforce a maximum page size.

---

## 11. Website activity tracking and intent scoring

### Demo tracking scope

A separate demonstration ERP website exposes pages such as:
- Homepage
- Product
- Pricing
- About
- Contact
- Brochure download

It sends activity events to the MarketPulse backend. The demo supports company association through either a company selection form or a preconfigured demo visitor identity.

### Event processing flow

```mermaid
sequenceDiagram
    participant Site as Demo ERP Website
    participant API as Express API
    participant Service as Activity Service
    participant DB as MongoDB
    participant Intent as Intent Service
    participant Notify as Notification Service

    Site->>API: POST activity event
    API->>Service: Validate and process event
    Service->>DB: Check idempotency key
    alt Duplicate event
        DB-->>Service: Existing event
        Service-->>API: Duplicate ignored
    else New event
        Service->>DB: Store activity
        Service->>Intent: Recalculate company intent
        Intent->>DB: Read valid activities
        Intent->>DB: Update company score and level
        opt Company crosses high-intent threshold
            Intent->>Notify: Create notification
            Notify->>DB: Persist notification
        end
        Service-->>API: Activity accepted
    end
    API-->>Site: Response
```

### Initial scoring weights

| Event | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10 (rule to be finalized) |

### Intent categories

| Score | Category |
|---:|---|
| 0–39 | Low |
| 40–69 | Medium |
| 70–100 | High |

The final score is capped at 100.

The documented example totals 80 points for homepage + product + pricing + brochure + contact form. This is consistent with the weights above.

### Important scoring rule still open

The exact definition of a **repeated visit** has not yet been decided. Before implementing that rule, define:
- What counts as a repeat: same page, any tracked page, or a new session?
- What time window applies?
- Is the +10 award once per company, once per session, or once per defined window?
- How should old activity affect score over time?

Do not silently invent this rule. The initial schema can support it, but the final scoring service and tests need an agreed definition.

### Scoring implementation principles

- Calculate scores on the backend, never trust a score sent by the browser.
- Use stored valid events as the basis for recalculation.
- Ensure duplicate events do not award points twice.
- Store or return a score breakdown so users can understand the result.
- Cap the final score at 100 and map it to the agreed categories.
- Consider recency/decay only after the business rule is defined.

---

## 12. Campaign management

Campaigns let a Marketing Manager define an audience and select target companies.

### Audience criteria

Initial supported criteria can include:
- Industry
- Location
- Minimum intent score
- Company size
- Company status

The campaign target metric is configurable per campaign. The exact metric and target value should be stored with the campaign rather than hard-coded globally.

### Campaign flow

1. Authorized user creates a Draft campaign.
2. User defines audience criteria and dates.
3. Backend previews matching companies.
4. User confirms the target set.
5. Selected companies are saved in CampaignAccounts.
6. Campaign becomes Active or remains Draft according to its status.
7. Performance endpoint aggregates targeted companies, contacts, enquiries, converted leads and conversion rate where those metrics are available.

Email/ad delivery integrations are not required for the initial implementation. Campaign engagement can be simulated, but simulated metrics must be clearly identified as demo data.

---

## 13. Tasks and notifications

### Task behavior

Tasks can be assigned to users and linked to a company, a lead, or both.

Statuses:
- Pending
- In Progress
- Completed
- Overdue

Due-date processing requires a scheduled job. Socket.IO alone cannot discover tasks becoming due while users are offline.

### Notification events

Initial event types:
- Company becomes high intent
- Lead is assigned
- Task due date is approaching
- Lead status changes
- Campaign reaches its configured target

### Notification delivery flow

1. A business event occurs.
2. The relevant service determines the recipients using role and ownership rules.
3. A notification record is persisted in MongoDB.
4. Socket.IO emits the notification to connected recipient(s).
5. When a user reconnects, the frontend fetches unread/persisted notifications from the REST API.

**Reliability rule:** A real-time emit is not a substitute for persistence. If the recipient is offline, the notification must still be available later.

---

## 14. Analytics and dashboards

Dashboard values must be derived from backend data, not hard-coded frontend numbers.

### Required metrics

- Total companies
- Total contacts
- Total leads
- High-intent accounts
- Active campaigns
- Converted leads
- Conversion rate
- Revenue pipeline (sum of eligible lead opportunity values)

### Required visualizations

- Leads by status
- Companies by industry
- Monthly lead generation
- Campaign performance
- High-intent companies
- Sales representative performance

### Implementation guidance

- Use MongoDB aggregation pipelines for grouped metrics.
- Apply authorization scope before aggregation.
- Add date-range filters where useful.
- Avoid loading every raw record into Node.js just to calculate counts.
- Inspect slow aggregations with explain plans and add suitable indexes.
- Introduce caching or pre-aggregated summaries only when measured query load justifies it.

Revenue pipeline is based on lead `opportunityValue`, not company annual revenue.

---

## 15. Security and reliability

### Security baseline

- Hash passwords with bcrypt; never store plaintext passwords.
- Protect private endpoints with authentication middleware.
- Enforce role and record-level authorization on the backend.
- Validate and sanitize request data.
- Whitelist query filters and sort fields.
- Keep secrets in environment variables.
- Configure CORS for known frontend origins.
- Use secure cookie settings and CSRF protection if cookie-based authentication is selected.
- Rate-limit sensitive endpoints such as login and public activity ingestion.
- Avoid exposing password hashes or internal secrets in API responses and logs.
- Apply file type and size validation if uploads are enabled.

### Reliability baseline

- Centralize error handling and use consistent API error responses.
- Validate ObjectId values and referenced records.
- Use database transactions for multi-document operations when atomicity is required and supported by the deployment topology.
- Make activity ingestion idempotent.
- Persist notifications before real-time emission.
- Log operational errors without logging passwords, tokens or sensitive data.
- Handle database unavailability with clear service errors; do not report successful writes that were not persisted.

---

## 16. Performance and growth strategy

Start with straightforward, measurable optimizations:

1. Server-side pagination for companies, contacts, leads and activities.
2. Debounced search on the frontend.
3. Indexes aligned to real query patterns.
4. Narrow projections: return only fields required by a page.
5. MongoDB aggregation for analytics.
6. Avoid N+1 query patterns and excessive population.
7. Add limits to activity and list endpoints.
8. Monitor response time and database query performance.

### Potential future scaling path

```mermaid
flowchart TD
    A[Initial modular monolith] --> B[Measure bottlenecks]
    B --> C{Is a specific capability a proven bottleneck?}
    C -- No --> D[Optimize indexes, queries and application]
    C -- Yes --> E[Extract a well-bounded capability]
    E --> F[Add async messaging where justified]
    F --> G[Operate independently with monitoring]
```

Possible future additions, only when justified:
- Redis for caching, rate limits or Socket.IO horizontal scaling.
- A queue/worker system for high-volume activity processing and background tasks.
- Separate analytics read models for expensive reporting.
- Multi-tenant organization model and tenant-scoped authorization.
- Dedicated services for independently scaled capabilities.

Do not introduce these components before the product demonstrates a need.

---

## 17. Error handling and API conventions

Use appropriate HTTP status codes:
- `200 OK`: successful read/update
- `201 Created`: resource created
- `204 No Content`: successful operation with no response body
- `400 Bad Request`: malformed or invalid request
- `401 Unauthorized`: missing or invalid authentication
- `403 Forbidden`: authenticated but not permitted
- `404 Not Found`: resource does not exist or is intentionally concealed by access policy
- `409 Conflict`: duplicate or conflicting state
- `422 Unprocessable Entity`: semantically invalid input, if used consistently
- `429 Too Many Requests`: rate limit exceeded
- `500 Internal Server Error`: unexpected server failure
- `503 Service Unavailable`: required dependency temporarily unavailable

Example response shape:

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "companyId",
      "message": "A valid company is required"
    }
  ]
}
```

Do not expose stack traces or internal database details in production responses.

---

## 18. Testing strategy and acceptance criteria

### Authentication and permissions
- A user can log in with valid credentials.
- Invalid credentials are rejected.
- Inactive users cannot access protected routes.
- Each role is restricted to its permitted actions.
- A representative cannot access another representative's company or lead by guessing an ID.

### Companies, contacts and leads
- Authorized users can create, update, search and archive companies.
- Archived companies retain historical relationships.
- Contacts belong to valid companies.
- Leads belong to valid companies and may optionally reference a contact.
- Lead status transitions are validated.

### Activities and intent
- Valid demo website events are recorded.
- Duplicate idempotency keys do not create duplicate scoring.
- Score weights and category boundaries are tested.
- Score is capped at 100.
- Repeated-visit behavior is not considered complete until its rule is agreed and tested.

### Campaigns
- Authorized marketing users can create and update campaigns.
- Audience preview respects configured criteria.
- Duplicate company membership in one campaign is prevented.
- Performance metrics are based on stored records or clearly labeled demo data.

### Tasks and notifications
- Tasks require a valid assignee and at least one related company or lead.
- Due tasks are detected by scheduled processing.
- Notifications remain available after a recipient disconnects.
- Realtime delivery does not create duplicate persisted notifications.

### Analytics
- Dashboard metrics match the underlying database records.
- Aggregations respect each user's data access scope.
- Empty datasets return safe zero/empty values.

Use Postman for API verification and automated tests for core services, authorization and critical workflows.

---

## 19. Implementation sequence

Build in dependency order rather than starting every module at once.

| Phase | Work | Completion evidence |
|---|---|---|
| 1. Foundation | Repository, React app, Express app, MongoDB connection, environment config, health endpoint | Frontend and backend start; database connects |
| 2. Data layer | Nine Mongoose models, references, validation, indexes, seed data | Models and relationships tested |
| 3. Authentication | Register/login/logout, password hashing, JWT/session, RBAC and record scope | Protected endpoints and role tests pass |
| 4. Companies | CRUD/archive, assignment, filters, pagination | Company workflows work for authorized roles |
| 5. Contacts and leads | Relationships, lead status, assignment, notes and opportunity value | Sales workflow works end to end |
| 6. Activity and intent | Demo website, visitor association, event API, idempotency, scoring | Events update company intent correctly |
| 7. Campaigns | Audience criteria, preview, target membership and performance | Campaign lifecycle works |
| 8. Tasks and notifications | Task lifecycle, due-date job, persisted notifications, Socket.IO | Online and offline notification behavior works |
| 9. Analytics | Aggregation endpoints and dashboard charts | Metrics match database records |
| 10. Integration and release | Security testing, bug fixing, deployment, docs and demo | Reproducible deployed application |

A possible planning estimate is ten weeks, subject to available time and implementation pace. Treat it as a planning baseline, not a guaranteed delivery date.

---

## 20. Deployment and environment configuration

Keep configuration in environment variables. Example `.env.example`:

```dotenv
NODE_ENV=development
PORT=5000
MONGODB_URI=
JWT_SECRET=
JWT_EXPIRES_IN=
CLIENT_URL=http://localhost:5173
```

The real `.env` file must be ignored by Git and must never be committed.

Deployment should include:
- React frontend hosting
- Node/Express backend hosting
- MongoDB Atlas or another supported MongoDB deployment
- Correct production CORS and cookie settings
- HTTPS
- Health check endpoint
- Production logging and error handling
- Seed/demo data process that does not expose real credentials

---

## 21. Decisions recorded and open questions

### Decisions already agreed

| Topic | Decision |
|---|---|
| Tenant model | Single organization for the initial release |
| Backend architecture | Modular monolith |
| Company ownership | One primary assigned representative |
| Campaign target | Configurable per campaign |
| Visitor association | Demo company selection and preconfigured demo visitor identity |
| Company deletion | Archive companies and preserve history |
| Notification persistence | MongoDB; Socket.IO for live delivery |
| Revenue pipeline | Sum of lead opportunity values |

### Open decisions to resolve before finalizing affected behavior

1. **Repeated visit rule:** Define the repeat condition, time window and award frequency before implementing the +10 rule.
2. **Score recency/decay:** Decide whether older activity loses influence and over what period.
3. **Campaign target semantics:** Define the supported target metrics and how each is measured.
4. **Lead status transitions:** Confirm whether all transitions are allowed or whether a formal transition map is required.
5. **Notification recipient matrix:** Specify exact recipients for each event and role.
6. **Authentication session policy:** Finalize cookie/JWT strategy, expiration and refresh/logout behavior.

These open items should be resolved explicitly rather than hidden inside implementation assumptions.

---

## 22. Definition of done

The architecture is considered implemented for the initial release when:

- All required modules are integrated through documented APIs.
- Database relationships and indexes are in place.
- Authentication and backend authorization are tested.
- Company, contact and lead workflows work end to end.
- Demo website events are persisted and processed idempotently.
- Intent score weights, caps and categories are tested; unresolved repeat behavior is finalized before release.
- Campaigns can define audiences and target companies.
- Tasks and persisted notifications work for online and offline users.
- Analytics are generated from authorized backend data.
- Core workflows have automated or repeatable API tests.
- Deployment configuration, API documentation, Postman collection and `.env.example` are included.
- No secrets are committed to the repository.

---

## 23. Related documentation

- `README.md` — project overview, setup and run instructions.
- `ARCHITECTURE.md` — this document; architecture decisions and system design.
- API documentation / Postman collection — endpoint details and request examples.
- Database documentation — detailed schema and index specifications, if maintained separately.

**Architecture principle to remember:** Start with the simplest design that satisfies the requirements, enforce clear module boundaries, measure real bottlenecks, and add distributed infrastructure only when the evidence justifies it.
