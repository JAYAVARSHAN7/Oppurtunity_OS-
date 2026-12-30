# OpportunityOS

> An opportunity operating system for students, early-career and experienced job seekers, and independent professionals who want to turn opportunity discovery into meaningful progress.

**Status:** Planned / pre-development · **Build kickoff:** 1 January 2027

## Why OpportunityOS?

Finding an internship is not the same as finding an internship you can actually take. Students spend hours switching between career portals, LinkedIn posts, job aggregators and spreadsheets, only to discover that their graduation year, degree, location or availability doesn't match the role. Even after applying, it is difficult to remember the company, recruiter, application status and next follow-up.

OpportunityOS is designed to solve that entire workflow: discover opportunities, check eligibility, understand the evidence, build relationships, track applications and learn the skills that are missing.

The first version is intentionally small, reliable and built around structured data rather than trying to automate everything with an LLM. Career Scout remains the primary MVP; Client Scout is a separate, optional business-development workflow for users exploring freelance work, portfolios, consulting and small paid projects.

## Product vision

An eligibility-first, evidence-grounded career platform that answers five questions:

1. Is this opportunity worth my time?
2. Am I eligible for it, and what do I still need to verify?
3. Who is the relevant company or recruiting contact, and what has already happened?
4. What should I do next, without duplicating applications or spamming recruiters?
5. What should I learn or build to become a stronger candidate?

## Planned features

| Module | What it does |
| --- | --- |
| Opportunity Radar | Collects jobs from manually entered or permitted sources, links to the original posting, records when it was checked, and deduplicates canonical URLs. |
| Eligibility Engine | Matches graduation window, degree, skills, work mode, location, stipend, and joining availability against a candidate profile. Returns **eligible**, **ineligible**, or **needs verification**, with reasons rather than inventing missing facts. |
| Talent Graph | A personal knowledge base of companies, public professional recruiting contacts, hiring signals, evidence and relationship history. |
| Application Tracker | Records submitted applications, role, date, status and notes. A shortlisted opportunity is never automatically marked as applied. |
| Follow-up Queue | Shows due follow-ups, prevents duplicate interactions, and suppresses closed, declined or opted-out contacts. |
| Client Scout | Tracks prospective freelance clients, relevant public work, permission-aware outreach drafts, follow-ups, proposals, actual receipts and learning from outcomes. Separate from job applications. |
| Career Intelligence | Extracts repeated skill requirements from saved postings, maps them to verified project evidence and proposes focused learning tasks. |
| Application Studio | Later: generates evidence-grounded tailored résumé suggestions, outreach drafts and interview practice, with user review before any external communication. |

### Feature spotlight: Talent Graph

Job search should not reset every time a recruiter posts a new role. Talent Graph connects a company to relevant recruiting contacts, current opportunities and the user's application history.

A company detail page should show:

- Company profile, original hiring source and date checked.
- Relevant professional recruiting contact or official application route, where explicitly published.
- Recent vacancies, eligibility notes and compensation/work-mode uncertainty.
- The user's application and interaction history, with an appropriate next action.
- Prioritized follow-up reminders and a personalized draft that the user can choose to send.

This is a relationship system, not a bulk-email tool. No guessed addresses, automatic résumé sharing or unauthorized outreach.


### Feature spotlight: Client Scout

A separate business pipeline helps users discover and qualify potential customers, connect authentically, and learn which offers generate real demand. A personal portfolio website, small AI workflow automation, and training/workshops are example service categories, not validated market demand.

**Workflow**

1. Discover a potential client from authorized or public professional information; save the original source, date checked and a specific, evidenced fit or stated need. Do not confuse a research prospect with a qualified buyer.
2. Record a connection request and acceptance as separate events. Create a personalized, reviewable pitch that opens with a relevant problem or discovery question and one low-friction next step. Do not pretend the prospect lacks a website or needs a service without verifying it.
3. Attach private concept images, proposal drafts or a demo link where relevant. Mark mockups as concepts; never invent client work, endorsements, metrics or delivery promises.
4. Track the actual outcome: research → connected → pitch sent → reply → discovery call → proposal → accepted/paid → delivered. Declined, dormant and opted-out contacts leave the active queue. Follow-up only on a real interaction with a user-reviewed draft.
5. Track agreed price, actual payments, expenses, delivery hours and repeat business separately. An advertised budget or unaccepted quote is not revenue.

**Interface**: private dashboard with Career and Client pipelines, searchable records, separate statuses, next-action dates, notes, source links, concept assets, follow-up queue and CSV export. A weekly report should show counts by stage, response and conversion rates with denominators, and realized income less actual expenses. A contact may interact in both pipelines but their career and business records must not be conflated.

**First slice**: use five synthetic prospects with distinct stages to build database CRUD and test search, filtering, deduplication, follow-up dates, permission isolation, response logging and payment arithmetic. Keep actual names, addresses, messages, contact histories, proposals and client files in authenticated owner-scoped storage only. No private tracker links, real prospect data, credentials, unauthorized LinkedIn automation, or automatic mail in the public repository.

**MVP boundary**: document this feature now, implement it incrementally after the core eligibility and application-tracker flows are understood. AI may help draft, summarize and suggest a next action later, but does not send outreach, infer interest, or manufacture evidence.

## User journey

```mermaid
flowchart LR
    A[Discover posting] --> B[Normalize and verify]
    B --> C{Eligibility check}
    C -->|Eligible| D[Shortlist]
    C -->|Unknown| E[Verify missing details]
    C -->|Ineligible| F[Archive with reason]
    D --> G[Company and Talent Graph]
    G --> H[Application tracker]
    H --> I[Follow-up queue]
    H --> J[Skill gap insights]
    J --> K[Learning and proof of work]
```

## Proposed technology stack

| Layer | Planned technology |
| --- | --- |
| Frontend | React + TypeScript |
| Backend | Python + FastAPI |
| Database | SQLite for local practice, PostgreSQL for the application |
| AI integration | Provider-agnostic LLM adapter with structured outputs, source evidence and evaluation |
| Testing | Unit and integration tests; frontend acceptance tests as features mature |
| Deployment | To be chosen based on the working MVP; no hosting claim yet |

The stack is proposed, not yet implemented. January begins with SQL, data modeling and deterministic logic. AI comes only after the basic workflow is correct.

## Planned data model

| Entity | Purpose |
| --- | --- |
| users / candidate_profiles | Graduation, degree, skills and role preferences |
| companies | Employer identity and official website |
| sources | Source URL, checked date and evidence |
| job_posts | Role, canonical URL, eligibility facts, location/work mode, stipend, start and deadline |
| contacts | Public professional role and relevant authorized contact route, linked to company and source |
| applications | User-specific submission date and actual confirmed status |
| interactions | User-owned outreach/reply records and next follow-up |
| draft_messages | Reviewable proposed outreach, never a send authorization |
| client_prospects | Owner-scoped contact or business, service category, public evidence, qualification, separate connection and pitch status |
| client_interactions | Owner-scoped connection, pitch, reply, proposal, follow-up and outcome events linked to a prospect |
| client_assets | Private references to concept mockups and approved proposals, with version and access rules |
| client_payments / expenses | Actual received payments and incurred expenses, with currency, date, scope and source evidence; never confuse quotes with revenue |

Relations: each company can have many job posts and contacts; each user owns applications and interactions. The application is linked to a posting. Use foreign keys and unique canonical posting identifiers; avoid duplicating employer or contact information.

## First build: eligibility without AI

Start with five invented job records. Demonstrate that filtering for a remote role is not equivalent to being eligible for it.

| Job | Work mode | Graduation year | Starting month |
| --- | --- | ---: | --- |
| A | Remote | 2028 | March |
| B | Hybrid | 2028 | March |
| C | Unknown | 2028 | March |
| D | Remote | 2027 | March |
| E | Remote | 2028 | February |

For a 2028 student available from March, only A is a confirmed remote and timing match. C must remain **needs verification**. D and E are not suitable under those criteria.

Add search and filters, then write tests before expanding the database.

## Roadmap

| Month | Milestone | Definition of done |
| --- | --- | --- |
| **January** | SQL-first core | Create a small jobs database, independent eligibility queries, add companies/contacts after learning JOIN and foreign keys, and add tests for missing or conflicting facts. |
| **February** | Real backend | FastAPI CRUD and PostgreSQL, validation, error handling and integration tests. |
| **March** | Usable web application | React interface, company detail, job search, Talent Graph, application tracker and follow-up queue; then optional synthetic Client Scout CRUD and dashboard. |
| **April** | Evidence-grounded AI | Add structured extraction and skill-gap suggestions; evaluate against labeled examples; retain sources and uncertainty. |
| **May** | Reliability | User-level access control, deduplication, audit trail, improved UI/UX, testing, deployment and feedback. |
| **June** | Interview-ready flagship | Working demo with synthetic data, clear architecture, documented tradeoffs, and measured user feedback. |

## 1 January kickoff

- [ ] Initialize the repository and document the product scope.
- [ ] Create a local SQLite database with five synthetic jobs.
- [ ] Write the schema and insert the example records.
- [ ] Implement and explain one remote-only query independently.
- [ ] Record expected behavior for unknown work mode and test it.
- [ ] Commit the smallest working change with a meaningful message.

No API, dashboard, Client Scout implementation, LLM integration or automatic mail sending is required on day one. Build understanding first.

## Quality and safety principles

- Use official or permitted sources; retain evidence, verification dates, and source URLs.
- Label inferred details and unknowns rather than fabricating eligibility, pay or deadlines.
- Keep applications, interaction history, notes and personal preferences private to the user; never expose another user's data.
- Use synthetic data in demos. Do not commit real recruiting email lists, private email threads, résumé files, employer-confidential data, credentials or API keys.
- Use an explicit review/approval step for outreach drafts; respect no-contact and opt-out preferences. No mass messaging or automated applications.
- Test duplicate detection, invalid input, missing information, permissions, and completed or paused follow-ups.
- Measure accurate eligibility matching, time saved, duplicate-contact prevention and meaningful interactions. No fake user counts, accuracy claims or placement guarantees.

## Development philosophy

This is a learning-in-public engineering project, not a finished startup. Every new feature should be understandable, testable and demonstrable by the builder. Prefer one working, tested slice over ten half-built features.

**Author:** Jayavarshan R D · B.E. ECE (2028)

*From opportunity discovery to deliberate career growth.*
