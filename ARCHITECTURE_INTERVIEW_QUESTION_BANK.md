# MarketPulse — Architecture Interview Question Bank

> **Purpose:** Prepare to explain, defend and improve the MarketPulse architecture in project reviews, technical interviews and system-design discussions.  
> **Based on:** `ARCHITECTURE.md` in this repository.  
> **Format:** Basic → Intermediate → Advanced → Expert/scenario-based.  
> **Note:** Questions are grounded in the current architecture. Where the architecture records a decision as open, the question deliberately asks you to identify the gap instead of inventing an answer.

---

## How to use this question bank

For every design question, practise answering in this order:

1. **Define it:** Explain the concept in simple technical language.
2. **Connect it:** Explain where it appears in MarketPulse.
3. **Justify it:** State why the architecture uses this approach and what alternatives exist.
4. **Discuss trade-offs:** Explain limitations, risks and costs.
5. **Validate it:** Mention how you would test or monitor the design.

For scenario questions, state your assumptions before proposing a solution. Do not claim that a future capability (such as multi-tenancy, a queue, Redis or AI integration) already exists in the initial architecture.

## Coverage map

| Area | Question sections |
|---|---|
| Product scope and architecture fundamentals | 1–2 |
| MERN, modular monolith and project structure | 3–4 |
| Frontend, API and backend request lifecycle | 5–6 |
| Authentication, RBAC and security | 7–8 |
| MongoDB, Mongoose, collections and relationships | 9–10 |
| REST APIs, validation and error handling | 11 |
| Company, contact and lead workflows | 12 |
| Website activity, idempotency and intent scoring | 13 |
| Campaigns and audience targeting | 14 |
| Tasks, scheduled jobs and notifications | 15 |
| Analytics and performance | 16 |
| Reliability, testing, deployment and operations | 17–18 |
| Scalability, trade-offs and future evolution | 19 |
| Integrated interview scenarios | 20 |

---

# Level 1 — Basic foundations

## 1. Product understanding and architecture fundamentals

1. What problem is MarketPulse designed to solve?
2. Who are the primary users of MarketPulse?
3. Explain the main business flow of MarketPulse from company creation to dashboard reporting.
4. What is software architecture?
5. What is the difference between software architecture and application implementation?
6. What is a client-server architecture?
7. What is the difference between frontend, backend and database?
8. What does the MERN acronym stand for?
9. What is the responsibility of React in this application?
10. What is the responsibility of Node.js?
11. What is Express.js, and why is it used?
12. What is MongoDB?
13. What is Mongoose, and how is it different from MongoDB?
14. What is an API?
15. What is the difference between an API and a user interface?
16. What is the difference between REST communication and real-time communication?
17. Why does MarketPulse have a separate demonstration ERP website?
18. Which MarketPulse features are core requirements, and which are optional future extensions?
19. What does single-tenant mean in the current MarketPulse design?
20. What does it mean to preserve business history?

## 2. Architecture principles and trade-offs

21. What are separation of concerns and single responsibility?
22. Why should business rules not be implemented only in the React frontend?
23. What does it mean for the backend to be authoritative?
24. Why should companies be archived instead of permanently deleted?
25. What is idempotency? Why is it important for website activity ingestion?
26. Why should a notification be saved before it is sent through Socket.IO?
27. What is a module boundary?
28. What is coupling? What is cohesion?
29. How can unclear module boundaries make a project difficult to maintain?
30. Which architectural decisions in MarketPulse are finalized, and which remain open?

---

# Level 2 — Intermediate architecture and implementation

## 3. Architecture style and technology choices

31. What is a monolithic architecture?
32. What is a modular monolith?
33. What are microservices?
34. What is the difference between a traditional monolith, modular monolith and microservices?
35. Why did we choose a modular monolith for MarketPulse?
36. What additional operational problems could microservices introduce at this project's current size?
37. How can modules communicate inside the modular monolith?
38. Why should one module call another module through its public service interface?
39. Under what conditions might a module be extracted into a separate service?
40. Why is it useful to document the reasons behind an architecture decision?
41. Why did we select React Router?
42. Why might Axios or Fetch be used?
43. What is the role of Recharts or Chart.js?
44. Why is Socket.IO included?
45. What is Multer used for, and why is it optional in this design?

## 4. Backend structure and request lifecycle

46. Explain the purpose of the `config`, `modules`, `middleware`, `sockets`, `jobs` and `shared` directories.
47. What is the responsibility of `app.js` versus `server.js`?
48. What is the role of a route file?
49. What is the role of a controller?
50. What is the role of a service?
51. What is the role of a repository?
52. What is the role of a Mongoose model?
53. Explain the complete request lifecycle from an incoming HTTP request to the MongoDB response.
54. Why should a controller not contain all business logic?
55. Does every module need a repository? Explain the trade-off.
56. What is middleware in Express?
57. In what order should authentication, authorization and request validation run?
58. What is centralized error handling?
59. How would you avoid circular dependencies between modules?
60. What should a service return to its controller, and what should the controller send to the client?

## 5. Frontend architecture and API communication

61. Why separate pages, reusable components, layouts and feature modules in React?
62. What is the purpose of a shared API client such as `apiClient.js`?
63. What should the frontend do when an API request is loading?
64. How should the frontend display validation errors returned by the backend?
65. What is a protected frontend route?
66. Why is a frontend route guard not sufficient for security?
67. How should role-specific navigation work?
68. How does the React application receive analytics data?
69. How does the React application receive a live notification?
70. What should happen in the UI if the Socket.IO connection is lost?

## 6. REST API design and HTTP

71. What is REST?
72. Why does MarketPulse use a versioned API prefix such as `/api/v1`?
73. Explain GET, POST, PATCH, PUT and DELETE.
74. What is the difference between PUT and PATCH?
75. Which HTTP method should be used to create a company? Why?
76. Which HTTP method should be used to archive a company in the documented API design?
77. What is the purpose of pagination?
78. What is the difference between client-side and server-side pagination?
79. Why should list endpoints support filters and sorting on the server?
80. Why must the backend whitelist allowed sort fields and filters?
81. Why should an API never accept an arbitrary MongoDB query object from the client?
82. What is a request body? What are query parameters and route parameters?
83. What is a consistent API response format?
84. When would you return 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500 or 503?
85. What is the difference between 401 Unauthorized and 403 Forbidden?
86. When might an API return 409 Conflict?
87. How should an API represent validation errors?
88. Why should production API responses not expose stack traces or database internals?

## 7. Authentication and authorization

89. What is authentication?
90. What is authorization?
91. What is the difference between authentication and authorization?
92. What is JWT, and what information should a token contain?
93. Explain the login flow in MarketPulse.
94. What happens when a protected API request arrives?
95. Why should passwords be hashed?
96. What is bcrypt?
97. Why should passwords never be stored in plaintext?
98. What is role-based access control (RBAC)?
99. Explain the permissions of Admin, Sales Manager, Sales Representative and Marketing Manager.
100. What is record-level authorization?
101. Why is checking a user's role alone insufficient for a Sales Representative?
102. How should a Sales Manager's team scope be enforced?
103. How would you prevent a Sales Representative from reading another representative's company by changing the company ID in a URL?
104. What is the difference between hiding a button and enforcing permission on the backend?
105. What is an HTTP-only cookie?
106. What are SameSite cookie settings?
107. What is CSRF, and why does it matter when using cookies?
108. What are the security considerations if bearer tokens are used instead?
109. What should happen when an administrator deactivates a user?
110. Which authentication session decisions are still open in the architecture document?

---

# Level 3 — Database and business-domain design

## 8. MongoDB, Mongoose and data modeling

111. What is a document database?
112. What is a MongoDB collection?
113. What is a MongoDB document?
114. What is the difference between embedding and referencing?
115. Why does MarketPulse use references for several independently managed entities?
116. What is an ObjectId?
117. What is the purpose of a Mongoose schema?
118. What is schema validation?
119. What is the difference between application-level validation and database constraints?
120. Why should a referenced company or user be checked before creating a lead or task?
121. What is a unique index?
122. What is a compound index?
123. Why is the email field in Users unique?
124. Why does CampaignAccounts need a unique compound index on campaignId and companyId?
125. What is a database index?
126. How does an index improve reads?
127. What is the cost of creating too many indexes?
128. What is a query execution plan, and how can explain plans help?
129. Why should indexes be selected from actual query patterns?
130. What is the purpose of timestamps such as createdAt and updatedAt?

## 9. MarketPulse collections and relationships

131. Name all nine collections in the MarketPulse architecture.
132. What data belongs in the Users collection?
133. What data belongs in the Companies collection?
134. Why can one company have multiple contacts?
135. Why is contactId optional on a lead?
136. Why must a lead have a companyId?
137. Why is assignedTo stored on a lead?
138. Why does a company have one primary assigned representative in the initial design?
139. Why is CampaignAccounts a separate collection?
140. Explain the many-to-many relationship between campaigns and companies.
141. Why can a task refer to a company, a lead, or both?
142. What validation rule must a task satisfy before it is saved?
143. What data should an Activity record contain?
144. Why should Notifications store a recipientId?
145. What is the purpose of relatedEntityType and relatedEntityId in a notification?
146. Why is company archival safer than deleting company documents that have related leads and activities?
147. Explain the relationship between Users and Users through managerId.
148. What is the difference between a company's annualRevenue and a lead's opportunityValue?
149. Why should revenue pipeline be calculated from lead opportunity values?
150. Walk through the ER diagram and explain each relationship.

## 10. Company, contact and lead workflows

151. What operations should company management support?
152. What does archiving a company mean in this system?
153. How should search, filters, sorting and pagination work for companies?
154. How would you assign a primary representative to a company?
155. What validation is needed when creating a contact?
156. What validation is needed when creating a lead?
157. Explain the lead statuses: New, Contacted, Qualified, Proposal, Negotiation, Converted and Lost.
158. What is a lead status transition?
159. Why might a formal lead transition map be useful?
160. What should happen if a lead references a contact that belongs to a different company?
161. How should lead reassignment affect access and notifications?
162. How can notes and follow-up tasks support the sales workflow?
163. Which lead status transition rules are still undecided in the architecture?

---

# Level 4 — Advanced system design and business workflows

## 11. Website activity tracking and intent scoring

164. What is website activity tracking in MarketPulse?
165. Which pages and events does the demo ERP website track?
166. What is a visitorId?
167. What is a sessionId?
168. What is the purpose of metadata in an activity event?
169. How can the demo associate an activity with a company?
170. What are the two company-association methods supported by the demo design?
171. Why should we not claim reliable company identification from anonymous website traffic?
172. Explain the complete activity ingestion sequence.
173. What is an idempotency key?
174. How does a unique idempotency key prevent duplicate activity records?
175. What could go wrong if the same activity request is retried and points are added twice?
176. Why should the browser not calculate and submit the authoritative intent score?
177. Explain the intent scoring weights for homepage, product, pricing, brochure and contact form events.
178. How are Low, Medium and High intent categories defined?
179. Why is the final score capped at 100?
180. Calculate the score for homepage + product + pricing + brochure + contact form.
181. What happens when a company's score moves from 35 to 80?
182. How should the system produce an explainable score breakdown?
183. Why should the score be recalculated from valid stored activities?
184. What is the repeated-visit scoring rule in the current architecture?
185. Why is the repeated-visit rule intentionally still open?
186. Which questions must the team answer before implementing the +10 repeated-visit score?
187. What is score decay or recency weighting?
188. Why should score decay not be implemented before its business rule is agreed?
189. How would you test score boundaries such as 39, 40, 69, 70 and 100?
190. How would you handle an invalid or unsupported activity event?

## 12. Campaigns and audience targeting

191. What is a campaign in MarketPulse?
192. Which user role manages campaigns?
193. Explain Draft, Active and Completed campaign statuses.
194. Which audience filters are supported in the initial design?
195. Why should the backend preview matching companies before adding them to a campaign?
196. How does CampaignAccounts represent campaign membership?
197. How do you prevent the same company from being added to a campaign twice?
198. What is a configurable campaign target metric?
199. Why should targetValue and targetMetric be stored per campaign?
200. Which campaign performance metrics are required?
201. How would you calculate campaign conversion rate?
202. Why should simulated campaign engagement be clearly labeled as demo data?
203. Why are email and advertising delivery integrations not required for the initial release?
204. What happens if a company is archived after being added to a campaign?

## 13. Tasks, scheduled jobs and notifications

205. What is the purpose of the Tasks module?
206. Explain Pending, In Progress, Completed and Overdue task statuses.
207. Why must a task have at least one related company or lead?
208. What is a scheduled job?
209. Why is a scheduled job needed for approaching due-date reminders?
210. Why is Socket.IO not a replacement for scheduled jobs?
211. What is a real-time notification?
212. Which business events can generate notifications in MarketPulse?
213. How does the notification service decide who should receive a notification?
214. Why should notification recipient rules be explicit?
215. Explain the sequence: business event → persist notification → emit through Socket.IO.
216. What happens if a user is offline when a notification is generated?
217. How does the frontend recover missed notifications after reconnecting?
218. What is the difference between notification persistence and notification delivery?
219. How could duplicate notification generation be prevented?
220. What should happen if MongoDB saves a notification but the Socket.IO emit fails?
221. What should happen if the database write fails before notification delivery?

## 14. Analytics and dashboards

222. Which summary metrics are required on the MarketPulse dashboard?
223. Which charts are required?
224. What is a MongoDB aggregation pipeline?
225. Why use aggregation pipelines instead of loading all records into Node.js?
226. How would you calculate leads grouped by status?
227. How would you calculate companies grouped by industry?
228. How would you calculate monthly lead generation?
229. How would you calculate high-intent account counts?
230. How would you calculate sales representative performance?
231. How would you calculate revenue pipeline correctly?
232. Why must analytics queries enforce the same access scope as normal APIs?
233. How should dashboard endpoints handle empty datasets?
234. How can date-range filters affect analytics?
235. When should caching or pre-aggregated summaries be considered?
236. How would you investigate a dashboard query that takes 15 seconds?

---

# Level 5 — Expert topics: security, reliability and scale

## 15. Security, reliability and error handling

237. What security risks exist in a role-based B2B application?
238. What is input validation, and where should it happen?
239. What is input sanitization?
240. Why should sensitive endpoints such as login and public activity ingestion be rate-limited?
241. What is CORS?
242. Why should production CORS allow only known frontend origins?
243. What is the purpose of environment variables?
244. Why should a real .env file never be committed to GitHub?
245. What security checks are needed for file uploads?
246. Why should logs never contain passwords, tokens or sensitive secrets?
247. What is a database transaction?
248. When might a multi-document transaction be needed in MarketPulse?
249. What happens if MongoDB becomes unavailable?
250. Why must the API not report a successful write if the database did not persist it?
251. How should the API distinguish validation errors, authorization errors and server failures?
252. When should an endpoint return 503 Service Unavailable?
253. How can the application avoid exposing whether a protected record exists to an unauthorized user?
254. What reliability problems can occur when a request succeeds in one module but fails in another?

## 16. Performance and scalability

255. What is server-side pagination, and why is it important for large company lists?
256. What is debounced search?
257. What is a narrow database projection?
258. What is an N+1 query problem?
259. Why can excessive Mongoose populate calls hurt performance?
260. How would you optimize a company list with filters by industry, status and intent score?
261. How would you optimize a lead pipeline query?
262. How would you optimize a company activity timeline?
263. How would you process 500 activity events for one company in a minute?
264. What could become a bottleneck if 10,000 users access MarketPulse simultaneously?
265. How would you identify whether the frontend, API server or database is the bottleneck?
266. What is caching?
267. Where might Redis help in a future version?
268. Why is a queue/worker system a possible future addition for high-volume activity processing?
269. What are the trade-offs of adding a queue?
270. What is horizontal scaling?
271. What changes may be needed to scale Socket.IO across multiple backend instances?
272. Why should a team measure bottlenecks before adding infrastructure?
273. How could expensive analytics workloads affect transactional APIs?
274. What is a read model, and when might a separate analytics read model help?

## 17. Testing, deployment and operations

275. What is the difference between unit, integration and end-to-end testing?
276. Which MarketPulse services deserve unit tests?
277. Which workflows need integration tests?
278. How would you test RBAC for all four roles?
279. How would you test that one representative cannot access another representative's records?
280. How would you test duplicate activity submissions?
281. How would you test intent-score category boundaries?
282. How would you test that offline users can still retrieve notifications?
283. How would you verify dashboard numbers against database records?
284. What is Postman used for in this project?
285. What should an API test collection contain?
286. What is a health-check endpoint?
287. What should be included in a production deployment?
288. Why does the production frontend URL need to be configured in backend CORS?
289. What should be included in .env.example?
290. Why should seed/demo data avoid real credentials?
291. What documentation should accompany the deployed project?
292. What evidence would convince an interviewer that the application is actually tested?

---

# Level 6 — Expert architecture decisions and future evolution

## 18. Multi-tenancy and architecture evolution

293. The current architecture is single-tenant. What does multi-tenancy mean?
294. What data model changes might be required to support multiple organizations?
295. Why would tenantId need to be included in authorization and data-access rules?
296. What risks arise if one tenant can query another tenant's records?
297. How would you migrate existing single-organization data to a multi-tenant model?
298. What signals would justify extracting a module from the modular monolith?
299. Which MarketPulse modules might become independent services first, and what evidence would you need?
300. What new failure modes appear when services communicate over a network?
301. What is distributed tracing?
302. What is eventual consistency?
303. When might asynchronous messaging be useful?
304. What would be the cost of splitting the Intent module into a separate service?
305. How would you preserve data consistency if intent processing became asynchronous?
306. Why should a future AI assistant integrate through a service boundary instead of being tightly coupled to controllers?
307. How could an AI provider be replaced without rewriting core company or lead workflows?

## 19. Trade-off and design-review questions

308. Why use MongoDB rather than a relational database for this version? What trade-offs should be acknowledged?
309. When might a relational database be a better fit?
310. Why use references for campaign membership instead of embedding every company into a campaign document?
311. What are the trade-offs of recalculating an intent score from all stored activities?
312. When might incremental scoring be preferable, and what correctness risks would it introduce?
313. What are the trade-offs between JWT bearer tokens and secure HTTP-only cookie sessions?
314. What are the trade-offs between emitting notifications immediately and using a durable outbox/queue pattern?
315. What are the trade-offs of storing a denormalized analytics summary?
316. What are the trade-offs of archiving versus deleting companies?
317. Which indexes could improve a query but slow down writes?
318. What would you simplify if the project had to be delivered in four weeks?
319. What would you improve first if the product grew to one million companies?
320. Which architecture decisions should be revisited as actual usage data becomes available?

---

# Level 7 — Integrated interview scenarios

For each scenario, explain the sequence of operations, components involved, failure cases, security boundaries and tests.

## 20. Real-world scenarios

321. **Unauthorized company access:** A Sales Representative changes the company ID in a request URL and attempts to access another representative's account. Trace how the request should be rejected.
322. **Duplicate website event:** A visitor's browser retries a pricing-page event three times because of a network timeout. How do you ensure only one activity is stored and scored?
323. **High-intent transition:** A company's score changes from 35 to 80. Explain how the company record and notification should be updated without creating duplicate notifications.
324. **Offline notification:** A representative is offline when a lead is assigned. Explain how the notification is stored and retrieved later.
325. **Database outage:** MongoDB becomes unavailable while the demo website is sending activities. What should the API return, and how should the client behave?
326. **Campaign with 50,000 accounts:** Would you process the entire audience in one request? Design a safer workflow for preview, confirmation, insertion and performance reporting.
327. **Slow dashboard:** The dashboard takes 15 seconds to load. Describe your investigation from browser network timing to API profiling and MongoDB explain plans.
328. **Task reminder:** A task is due tomorrow, but its assignee is offline. Explain how a scheduled job finds the task and how the reminder remains available.
329. **Company archival:** A company with contacts, leads, activities and campaign history must be archived. Explain what changes and what history must remain.
330. **Invalid lead relationship:** A client submits a lead with a contactId belonging to a different companyId. Where and how should this be rejected?
331. **Manager scope:** A Sales Manager tries to view a representative who reports to another manager. How should team scope be checked?
332. **Campaign duplicate:** Two requests attempt to add the same company to the same campaign at nearly the same time. How does the database protect membership uniqueness?
333. **Activity burst:** Thousands of activity events arrive in a short period. What would you measure first, and at what point would you consider background workers or a queue?
334. **Socket connection loss:** A user loses their Socket.IO connection during a notification event. How does the system avoid losing the notification?
335. **Score rule ambiguity:** The product owner asks you to implement repeated-visit +10 scoring, but has not defined what counts as a repeat. What questions do you ask before coding?
336. **Multi-tenant request:** A customer asks for separate organizations on the same platform. What changes are needed in the data model, API authorization, queries and tests?
337. **AI integration:** The team wants AI-generated company summaries. How would you add this as an optional capability without making core company CRUD depend on one AI provider?
338. **Microservices proposal:** A teammate wants to split every module into a microservice immediately. How would you evaluate and respond to the proposal?
339. **Security review:** Before launch, how would you review authentication, RBAC, input validation, CORS, rate limits, secrets and file uploads?
340. **Architecture walkthrough:** Explain the entire MarketPulse architecture in five minutes, from browser request to database, event processing, notifications and analytics.

---

# Quick revision — facts you should know without hesitation

| Topic | MarketPulse architecture answer |
|---|---|
| Architecture style | Modular monolith |
| Application stack | MERN |
| Initial tenant model | Single organization |
| Backend modules | Auth, users, companies, contacts, leads, activities, intent, campaigns, analytics, tasks, notifications |
| Database | MongoDB with Mongoose |
| Collections | 9 |
| User roles | Admin, Sales Manager, Sales Representative, Marketing Manager |
| Company ownership | One primary representative |
| Lead relationship | Company required; contact optional |
| Campaign/company relationship | Many-to-many through CampaignAccounts |
| Company deletion | Archive and preserve history |
| API prefix | `/api/v1` |
| Realtime delivery | Socket.IO |
| Notification persistence | MongoDB |
| Due-date processing | Scheduled job |
| Intent score cap | 100 |
| Intent categories | 0–39 Low, 40–69 Medium, 70–100 High |
| Repeated-visit score | +10 proposed; exact rule still open |
| Revenue pipeline | Sum of eligible lead opportunity values |
| Campaign audience | Industry, location, minimum intent, size, status |
| Analytics | Backend MongoDB aggregation |
| Future scaling | Optimize and measure first; extract services only when justified |

## Important open decisions — do not bluff in an interview

The architecture intentionally leaves these items unresolved:

1. Repeated-visit definition, time window and award frequency.
2. Whether and how intent scores decay with time.
3. Exact campaign target metrics and their measurement rules.
4. Allowed lead status transitions.
5. Exact notification recipient matrix for each event.
6. Final authentication session policy, token expiration and refresh/logout behavior.

A strong interview response is: **“That rule is not finalized in the current architecture. Here are the decisions I would clarify with the product owner before implementing it…”** Then explain the options and trade-offs.

---

# Self-assessment scorecard

Use this after a mock interview. Score each area from 1 to 5.

| Skill | What a strong answer demonstrates |
|---|---|
| Fundamentals | Correctly explains architecture and MERN concepts |
| Design reasoning | Explains why modular monolith and the chosen boundaries fit |
| Database design | Understands all nine collections, references and indexes |
| API design | Understands REST conventions, validation and errors |
| Security | Explains authentication, RBAC and record-level access |
| Business workflows | Can trace leads, activities, intent and campaigns |
| Reliability | Handles retries, outages, persistence and offline users |
| Performance | Uses pagination, indexes, aggregation and measurement |
| Scalability | Understands when future infrastructure is justified |
| Communication | Gives structured answers, trade-offs and test plans |

**Suggested practice:** Answer Levels 1–2 aloud first. Then draw the high-level architecture and ER diagram from memory. Move to Levels 3–7 when you can explain the design choices without reading the document.

**Interview reminder:** Do not just memorize definitions. For every answer, connect the concept to a real MarketPulse component, explain the reason for the design, and mention at least one trade-off or test.
