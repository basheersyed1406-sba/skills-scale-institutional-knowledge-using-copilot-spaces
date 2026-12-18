# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the delivery team work effectively by facilitating agreed team practices and addressing impediments. This role supports delivery; it does not replace the Project Manager's accountability for the overall plan or the Product Manager's accountability for product priorities.

### Responsibilities
- Facilitate standups, planning, reviews, and retrospectives when the team uses them
- Help the team identify and resolve impediments, escalating cross-team blockers when needed
- Encourage continuous improvement and make working agreements visible
- Help keep work flowing by surfacing dependencies and delivery risks early

### Goals
- Help the team deliver consistently and improve its ways of working
- Reduce the impact of blockers and unnecessary process overhead
- Support a safe, collaborative environment

### Typical Communication
- Team ceremonies, board updates, and blocker tracking
- Coordination with the Project Manager on delivery risks and dependencies
- Feedback and improvement actions from retrospectives

### Interactions with Existing Roles
- Works with the Project Manager to surface schedule risks and coordinate cross-team impediments, while the Project Manager retains ownership of the project plan and stakeholder reporting.
- Helps Developers raise and resolve blockers without directing technical implementation.
- Coordinates with the Product Manager on backlog readiness and team capacity, while the Product Manager retains prioritization authority.

---

## Engineering Leads / Technical Leads

### Role Summary
Engineering Leads or Technical Leads guide technical direction and help ensure that solutions are feasible, maintainable, and aligned with quality expectations.

### Responsibilities
- Guide architecture and technical design decisions
- Identify technical risks, integration dependencies, and engineering effort
- Support code quality, engineering standards, and technical decision records
- Help Developers break down work and plan implementation

### Goals
- Deliver reliable, maintainable technical solutions
- Make technical trade-offs and risks visible early
- Support engineering consistency across the project

### Typical Communication
- Technical design discussions and decision records
- Estimates, dependency updates, and risk reviews with the Project Manager
- Implementation and code review discussions with Developers

### Interactions with Existing Roles
- Partners with Developers on design, implementation, and technical problem solving; the Developers remain responsible for their work and collaboration.
- Advises the Product Manager on technical feasibility and trade-offs so product decisions account for delivery constraints.
- Provides the Project Manager with engineering estimates, dependencies, and technical risks for planning.
- Coordinates with QA/Testing on testability and technical quality needs.

---

## UX / Product Designers

### Role Summary
UX or Product Designers research user needs and shape accessible, usable product experiences that support the intended outcomes.

### Responsibilities
- Explore user needs and map key journeys or workflows
- Create and validate interaction designs, prototypes, and design specifications
- Identify usability and accessibility considerations
- Incorporate user feedback and communicate design rationale

### Goals
- Make product experiences useful, understandable, and accessible
- Reduce usability risks before and during implementation
- Align design decisions with user needs and product outcomes

### Typical Communication
- Research findings, prototypes, and design reviews
- Collaboration with Product Managers on user problems and outcome measures
- Design handoffs and implementation reviews with Developers

### Interactions with Existing Roles
- Partners with Product Managers to frame user problems and align design work to product goals and success measures.
- Works with Developers and Engineering Leads to assess feasibility and resolve implementation questions.
- Coordinates with QA/Testing to include usability and accessibility expectations in acceptance and validation.
- Shares research insights with stakeholders to inform prioritization and trade-offs.

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers or DevOps Leads coordinate deployment readiness and the operational practices needed to release changes safely. Depending on team structure, this responsibility may be shared with engineering or operations staff.

### Responsibilities
- Coordinate release schedules, readiness checks, and deployment activities
- Ensure monitoring, rollback, and mitigation plans are prepared
- Support reliable build and deployment pipelines and operational practices
- Track post-deployment verification and communicate release status

### Goals
- Make releases predictable and observable
- Reduce deployment risk and time to recovery
- Ensure operational teams are ready to support changes

### Typical Communication
- Release plans, readiness reviews, and deployment status updates
- Coordination with QA/Testing on smoke tests and verification
- Operational handoffs and post-release monitoring updates

### Interactions with Existing Roles
- Coordinates release timing and stakeholder communications with the Project Manager, who retains ownership of the overall project schedule and status.
- Works with Developers and Engineering Leads on release candidates, deployment pipelines, and technical rollback options.
- Partners with QA/Testing on smoke tests and release verification.
- Coordinates with Customer Support / Operations Representatives on support readiness, known issues, and post-release escalation.

---

## Security Leads

### Role Summary
Security Leads help projects identify and address security requirements and risks throughout delivery, consulting the organization's security specialists and incident processes as needed.

### Responsibilities
- Identify applicable security requirements, threats, and risk mitigations
- Advise on secure design, implementation, and handling of sensitive data
- Coordinate security reviews and track findings to resolution
- Support security incident escalation through the established incident process

### Goals
- Reduce security risk without obscuring delivery trade-offs
- Make security ownership and required controls clear
- Ensure security issues are addressed through appropriate channels

### Typical Communication
- Security requirements and review findings
- Risk register updates and mitigation tracking
- Escalations through the security incident runbook and Security on-call

### Interactions with Existing Roles
- Advises Developers and Engineering Leads on secure design and implementation; those roles incorporate applicable controls into delivery.
- Works with QA/Testing to plan security tests and verify resolved findings.
- Coordinates with the Project Manager to make security risks, dependencies, and schedule impacts visible.
- Partners with the Product Manager and stakeholders when security requirements affect scope or product trade-offs.

---

## Data Analysts / Analytics Leads

### Role Summary
Data Analysts or Analytics Leads help teams define how to measure outcomes and interpret evidence from product usage and project delivery.

### Responsibilities
- Translate success metrics into measurable events, data sources, and analysis plans
- Advise on instrumentation, data quality, and reporting needs
- Analyze results and explain limitations or uncertainty
- Share insights that inform product and project decisions

### Goals
- Make outcomes measurable and interpretable
- Enable evidence-informed prioritization and iteration
- Improve confidence in reporting and decisions

### Typical Communication
- Metric definitions and analytics plans
- Instrumentation requirements with Developers
- Findings and dashboards with Product Managers and stakeholders

### Interactions with Existing Roles
- Partners with Product Managers to define success measures and interpret results against product goals.
- Works with Developers and Engineering Leads to plan event tracking and ensure data is collected appropriately.
- Coordinates with the Project Manager on reporting cadence and delivery of measurement dependencies.
- Communicates findings and caveats to stakeholders so decisions reflect the evidence and its limitations.

---

## Customer Support / Operations Representatives

### Role Summary
Customer Support or Operations Representatives bring customer-facing and operational perspectives into planning, release readiness, and ongoing improvement.

### Responsibilities
- Share recurring customer questions, pain points, and operational constraints
- Prepare support teams with release information, known issues, and escalation paths
- Help triage and reproduce customer-reported issues after launch
- Feed customer and operational learnings back into the backlog and retrospectives

### Goals
- Help customers adopt and use changes successfully
- Reduce avoidable support burden and improve issue resolution
- Ensure operational feedback informs future improvements

### Typical Communication
- Support readiness materials and release announcements
- Issue reports, incident updates, and escalation channels
- Customer feedback summaries with Product Managers and Project Managers

### Interactions with Existing Roles
- Works with Product Managers to communicate customer needs and inform prioritization.
- Coordinates with Developers and QA/Testing to reproduce, investigate, and verify fixes for reported issues.
- Partners with Release Managers / DevOps Leads on support readiness, known issues, and operational handoffs.
- Keeps the Project Manager informed about customer-impacting blockers and communication needs.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

