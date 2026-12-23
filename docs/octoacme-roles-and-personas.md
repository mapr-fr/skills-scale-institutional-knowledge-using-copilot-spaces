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

## Design/UX Leads

### Role Summary
Design/UX Leads ensure that solutions address user needs and are usable, accessible, and testable.

### Responsibilities
- Plan user research and translate findings into workflows, prototypes, and design requirements
- Define usability and accessibility considerations for acceptance criteria
- Validate designs with users and incorporate feedback through delivery

### Collaboration with Existing Roles
- Partner with Product Managers on user problems, priorities, and acceptance criteria
- Coordinate design milestones and stakeholder feedback with Project Managers
- Work with Developers and QA to make designs feasible and usability checks testable

### Goals
- Deliver accessible experiences that solve validated customer problems
- Reduce rework by resolving design questions before implementation

### Typical Communication
- Research findings, prototypes, and design specifications
- Design reviews with Product Managers, Developers, QA, and stakeholders

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects guide the technical approach and make system-level decisions so teams can deliver maintainable solutions safely.

### Responsibilities
- Define and communicate architecture, technical standards, and integration approaches
- Identify technical dependencies, non-functional requirements, and engineering risks
- Support estimation, work breakdown, and technical design and code reviews

### Collaboration with Existing Roles
- Align technical risks, dependencies, and estimates with Project Managers
- Explain technical options and trade-offs to Product Managers
- Guide Developers on implementation and partner with QA on testability
- Coordinate security and privacy controls with the Security & Privacy Champion

### Goals
- Keep technical decisions clear, maintainable, and aligned with project outcomes
- Surface integration and reliability risks early

### Typical Communication
- Technical design documents and architecture reviews
- Dependency, estimation, and risk updates during planning and delivery

---

## Security & Privacy Champions

### Role Summary
Security & Privacy Champions coordinate security and privacy requirements throughout planning, delivery, and release. The responsibility can be assigned to an existing team member in consultation with Security.

### Responsibilities
- Identify security and privacy requirements and help perform threat and risk reviews
- Track security scan findings, remediation owners, and verification
- Escalate security incidents through the security incident runbook and notify Security on-call

### Collaboration with Existing Roles
- Work with Developers and QA to define and verify controls and security acceptance criteria
- Keep Project Managers informed of security risks, mitigations, and release readiness
- Coordinate remediation and release checks with Technical Leads / Architects and Release / Operations Owners
- Consult Security on-call for incidents or decisions requiring security expertise

### Goals
- Make security and privacy ownership visible before release
- Reduce unresolved vulnerabilities and ensure timely incident escalation

### Typical Communication
- Threat review notes, scan findings, and remediation status
- Security readiness updates and incident escalation through the established runbook

---

## Release / Operations Owners (SRE / DevOps)

### Role Summary
Release / Operations Owners prepare and operate reliable deployments, including monitoring and recovery.

### Responsibilities
- Coordinate CI/CD pipelines, environment readiness, and deployment windows
- Prepare rollback or mitigation steps and confirm monitoring and observability
- Run or coordinate post-deployment verification and operational handoffs

### Collaboration with Existing Roles
- Align release timing, risk, and stakeholder communications with Project Managers
- Coordinate deployment requirements and incident response with Developers and Technical Leads / Architects
- Partner with QA on smoke tests and with Security & Privacy Champions on release checks
- Share customer-impact and support-readiness information with Support / Success Representatives

### Goals
- Deploy safely and detect or recover from production issues quickly
- Make release ownership and operational readiness explicit

### Typical Communication
- Release checklists, deployment status, dashboards, and incident updates
- Release-readiness reviews with Project Managers, Developers, QA, and Support

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help teams define trustworthy measures of success and use evidence to evaluate outcomes.

### Responsibilities
- Define instrumentation, event requirements, data-quality checks, and dashboards
- Ensure success metrics can be measured before implementation and release
- Analyze results and communicate findings and limitations

### Collaboration with Existing Roles
- Agree on outcome metrics and interpretation with Product Managers
- Coordinate instrumentation with Developers and event validation with QA
- Provide progress and outcome reporting for Project Managers and stakeholders

### Goals
- Make product and project decisions data-informed
- Ensure reported outcomes are based on reliable, understood data

### Typical Communication
- Metric definitions, instrumentation requirements, and dashboards
- Outcome readouts and data-quality issues in product and stakeholder reviews

---

## Customer Support / Success Representatives

### Role Summary
Customer Support / Success Representatives bring customer needs into planning and prepare support teams for releases and incidents.

### Responsibilities
- Share customer questions, feedback, and support trends with the project team
- Prepare support guidance and identify training or communication needs before release
- Report customer impact and recurring issues during incident response and after launch

### Collaboration with Existing Roles
- Help Product Managers prioritize customer problems and validate proposed solutions
- Coordinate stakeholder updates and support readiness with Project Managers
- Work with Release / Operations Owners on rollout communications and with Developers and QA on issue triage and follow-up

### Goals
- Support smooth customer adoption and consistent service
- Ensure customer feedback and impact inform future planning and improvement

### Typical Communication
- Support-readiness checklists, customer feedback summaries, and known-issue guidance
- Incident updates and post-release feedback with Product Managers and Project Managers

---

## Applying Roles to Projects

Project Managers and Product Managers should identify which roles are needed during initiation or planning and record an owner for each relevant responsibility and handoff. One person may cover multiple roles on a smaller project, but critical responsibilities should not be left unassigned.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

