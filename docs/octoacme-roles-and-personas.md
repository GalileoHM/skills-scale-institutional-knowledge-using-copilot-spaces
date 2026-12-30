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
Scrum Masters or delivery facilitators help the delivery team use its agreed ways of working effectively. They facilitate team ceremonies and address impediments without taking ownership of product priorities or project commitments.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help the team surface and resolve delivery impediments
- Coach the team on its working agreements and continuous improvement
- Identify recurring process problems and bring them to the appropriate owner

### Goals
- Enable sustainable, predictable team delivery
- Make blockers visible and shorten time to resolution
- Help the team improve its process over time

### Typical Communication
- Ceremony notes, action items, and team working agreements
- Blocker updates with the Project Manager and relevant owners
- Retrospective outcomes and follow-up actions

### Interactions with Existing Roles
- Partners with the Project Manager on delivery risks, dependencies, and escalations; the Project Manager remains accountable for the overall plan and stakeholder reporting
- Helps Developers coordinate day-to-day work and raise impediments
- Works with the Product Manager to ensure planning and review activities reflect agreed priorities, while the Product Manager retains backlog prioritization decisions

---

## Engineering Leads / Tech Leads

### Role Summary
Engineering Leads guide technical implementation and help the team make maintainable, secure, and reliable engineering decisions. They provide technical direction but do not replace the Product Manager's priority decisions or the Project Manager's delivery coordination.

### Responsibilities
- Guide architecture and technical design decisions
- Support estimation, technical sequencing, and dependency identification
- Review technical risks and propose mitigations
- Help Developers maintain engineering standards and resolve complex technical issues

### Goals
- Deliver maintainable solutions that meet product and quality needs
- Identify technical constraints and risks early
- Support consistent implementation across components and teams

### Typical Communication
- Technical designs, architecture decision records, and code reviews
- Estimates and engineering dependency updates
- Technical risk updates with the Project Manager and Product Manager

### Interactions with Existing Roles
- Works with Developers on design, implementation, review, and technical problem-solving
- Advises the Product Manager on feasibility and trade-offs so priorities and acceptance criteria reflect technical constraints
- Coordinates with the Project Manager on engineering dependencies and schedule risks; the Project Manager owns the integrated plan
- Partners with QA/Testing on testability and technical quality requirements

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers investigate user needs and shape accessible, usable product experiences. They connect product goals to evidence-based design and implementation guidance.

### Responsibilities
- Plan and conduct user research or usability validation
- Create user flows, interaction designs, and design specifications
- Identify accessibility and usability risks
- Share findings and validate designs as features are implemented

### Goals
- Ensure solutions address user needs and are understandable to use
- Reduce usability issues discovered late in delivery
- Make design decisions traceable to research and product outcomes

### Typical Communication
- Research plans, findings, and usability reports
- Design prototypes, specifications, and accessibility guidance
- Design reviews and implementation feedback

### Interactions with Existing Roles
- Partners with the Product Manager to validate problems, shape outcomes, and align design work to product priorities
- Works with Developers and the Engineering Lead to assess feasibility and clarify design intent during implementation
- Collaborates with QA/Testing to turn usability and accessibility expectations into testable acceptance checks
- Shares research findings with Stakeholders and the Project Manager when they affect scope, risks, or milestones

---

## Release Managers / Deployment Owners

### Role Summary
Release Managers or deployment owners coordinate release readiness and execution. They ensure release responsibilities and go/no-go inputs are clear; final business or product decisions remain with the designated decision-makers.

### Responsibilities
- Coordinate release scope, readiness checks, and deployment timing
- Confirm release notes, rollback or mitigation plans, and verification steps are prepared
- Track release blockers and coordinate responses during deployment
- Record release outcomes and follow-up actions

### Goals
- Reduce release risk and avoid preventable deployment failures
- Make readiness, ownership, and release status visible
- Ensure post-deployment verification and communication happen

### Typical Communication
- Release checklists, schedules, and readiness summaries
- Deployment and rollback plans
- Post-release verification results and follow-up items

### Interactions with Existing Roles
- Coordinates timing and stakeholder updates with the Project Manager
- Confirms technical readiness and deployment steps with Developers and the Engineering Lead
- Works with QA/Testing on acceptance evidence and smoke-test results
- Aligns launch and known-issue communications with Support/Customer Success and the Product Manager

---

## Site Reliability Engineers / Operations Owners

### Role Summary
Site Reliability Engineers or operations owners help ensure services can be operated reliably and incidents can be detected and managed. They define operational expectations alongside the delivery team rather than assuming ownership of product scope.

### Responsibilities
- Define and review operational readiness, observability, and service-level expectations
- Identify reliability, capacity, and operational risks and recommend mitigations
- Prepare or maintain operational runbooks and incident response guidance
- Support incident triage and post-incident improvement actions

### Goals
- Improve service reliability and recovery readiness
- Detect production issues quickly and make their impact visible
- Address operational risks before release

### Typical Communication
- Service-level objectives, dashboards, and readiness reviews
- Runbooks, incident updates, and post-incident action items
- Operational risk and dependency updates

### Interactions with Existing Roles
- Partners with Developers and the Engineering Lead on reliability requirements, observability, and service design
- Coordinates operational dependencies and readiness risks with the Project Manager
- Works with QA/Testing and the Release Manager on monitoring and post-deployment verification
- Provides incident and service-health context to the Product Manager and Support/Customer Success

---

## Support / Customer Success

### Role Summary
Support and Customer Success represent customer-facing service needs, recurring issues, adoption barriers, and support readiness. They connect customer feedback to product and delivery teams.

### Responsibilities
- Share customer issues, feedback, and adoption needs with the product team
- Identify supportability and documentation gaps before launch
- Prepare support teams for changes, known issues, and customer communication
- Track post-release feedback and escalate significant customer impact

### Goals
- Help customers adopt and use delivered changes successfully
- Reduce avoidable support friction and repeated issues
- Ensure customer impact informs product decisions and follow-up work

### Typical Communication
- Support trends, customer feedback, and escalation summaries
- Help content, FAQs, and launch-readiness notes
- Post-release feedback and known-issue updates

### Interactions with Existing Roles
- Provides customer evidence to the Product Manager to inform outcomes and backlog prioritization
- Coordinates release preparation and customer-facing communications with the Release Manager and Project Manager
- Shares reproducible issues and supportability gaps with Developers, QA/Testing, and the Engineering Lead
- Escalates significant customer-impacting risks through the Project Manager and relevant product or engineering owners

---

## Security Champions / Security Leads

### Role Summary
Security Champions or Security Leads help teams identify and address security risks throughout delivery. They advise on secure design and escalation while security policy and incident-response ownership remain with the designated security function.

### Responsibilities
- Facilitate threat modeling and identify security requirements and risks
- Advise on secure design, implementation, and vulnerability remediation
- Coordinate security reviews and verify that findings have accountable owners
- Escalate suspected security incidents through the established security incident process

### Goals
- Detect and mitigate security risks early in the delivery lifecycle
- Make security requirements and remediation ownership clear
- Support consistent security practices across teams

### Typical Communication
- Threat models, security review findings, and remediation tracking
- Secure implementation guidance and risk-register updates
- Security escalation and incident-response communications

### Interactions with Existing Roles
- Works with Developers and the Engineering Lead to incorporate secure design and resolve technical findings
- Partners with QA/Testing on security-related validation and evidence
- Coordinates security risks and remediation dependencies with the Project Manager, who tracks delivery impact
- Advises the Product Manager on customer or scope implications without replacing product decisions
- Follows the security incident runbook and notifies Security on-call for security incidents

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
