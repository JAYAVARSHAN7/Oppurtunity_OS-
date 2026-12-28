# OpportunityOS

> A career operating system for students who want to turn opportunity discovery into real career progress.

**Status:** Planned / pre-development · **Build kickoff:** 1 January 2027

## Why OpportunityOS?

Finding an internship is not the same as finding an internship you can actually take. Students spend hours switching between career portals, LinkedIn posts, job aggregators and spreadsheets, only to discover that their graduation year, degree, location or availability doesn't match the role. Even after applying, it is difficult to remember the company, recruiter, application status and next follow-up.

OpportunityOS is designed to solve that entire workflow: discover opportunities, check eligibility, understand the evidence, build relationships, track applications and learn the skills that are missing.

The first version is intentionally small, reliable and built around structured data rather than trying to automate everything with an LLM.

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
| **March** | Usable web application | React interface, company detail, job search, Talent Graph, application tracker and follow-up queue. |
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

No API, dashboard, LLM integration or automatic mail sending is required on day one. Build understanding first.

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
