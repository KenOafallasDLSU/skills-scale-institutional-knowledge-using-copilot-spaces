# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

## Role Coordination Hierarchy

The diagram shows common coordination paths across a project. Arrows indicate primary collaboration and escalation, not formal reporting lines; adapt the roles and connections to the project, and combine responsibilities where appropriate.

```mermaid
flowchart TD
    S["Sponsors and Stakeholders"] --> PM["Project Manager"]
    S --> PdM["Product Manager"]

    PM --> SM["Scrum Master / Delivery Facilitator"]
    PM --> RM["Release Manager"]
    PM --> CS["Customer Support / Operations Representative"]

    PdM --> BA["Business Analyst"]
    PdM --> UX["UX / Design Lead"]

    SM --> DEV["Developers"]
    BA --> DEV
    BA --> QA["QA / Testing"]
    UX --> DEV
    UX --> QA

    RM --> DEVOPS["DevOps / Platform Engineer"]
    RM --> QA
    DEV --> DEVOPS

    SEC["Security / Compliance Lead"] -. "cross-cutting guidance" .-> PM
    SEC -.-> PdM
    SEC -.-> DEV
    SEC -.-> DEVOPS
```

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

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and Delivery Facilitators enable effective team delivery by facilitating ceremonies, reinforcing working agreements, and helping the team resolve impediments. This role complements the Project Manager's broader coordination, scheduling, and cross-team risk responsibilities.

### Responsibilities
- Facilitate standups, sprint planning, reviews, retrospectives, and team decision-making
- Remove or escalate team-level impediments and promote sustainable delivery practices
- Maintain clarity around team workflows, working agreements, and continuous improvement
- Surface delivery risks and dependencies to the Project Manager
- Help the Product Manager keep backlog discussions focused and priorities clear

### Goals
- Improve team flow and predictability
- Reduce avoidable blockers and meeting overhead
- Build a healthy, collaborative delivery environment

### Typical Communication
- Daily team standups and delivery ceremonies
- Impediment and dependency updates with the Project Manager
- Backlog readiness discussions with the Product Manager
- Workflow and blocker follow-up with Developers

---

## Business Analyst

### Role Summary
Business Analysts translate stakeholder needs into clear requirements and process models. They help ensure that delivery work reflects the intended business outcome and remains feasible for the implementation team.

### Responsibilities
- Analyze stakeholder needs and document requirements, processes, and data flows
- Clarify business rules and support the creation of acceptance criteria
- Trace requirements to backlog items and validate that solutions meet them
- Help the Product Manager evaluate trade-offs and prioritize work
- Partner with QA to define scenarios that verify business behavior

### Goals
- Reduce ambiguity between business needs and delivered solutions
- Improve requirements quality and traceability
- Ensure delivery decisions are grounded in measurable business outcomes

### Typical Communication
- Requirements workshops and stakeholder reviews
- Acceptance criteria discussions with the Product Manager
- Feasibility and implementation clarifications with Developers
- Test scenario reviews with QA/Testing

---

## Release Manager

### Role Summary
Release Managers coordinate release readiness, deployment activities, rollback planning, and release communications. They provide a clear owner for release gates and production handoffs.

### Responsibilities
- Coordinate release schedules, approvals, and deployment windows
- Verify release notes, rollback plans, smoke tests, and stakeholder communications
- Track unresolved release risks and readiness gaps
- Coordinate technical verification with Developers, QA, and DevOps/Platform Engineering
- Align release scope and customer impact with the Product Manager

### Goals
- Deliver production releases predictably and safely
- Reduce failed deployments and unplanned downtime
- Ensure stakeholders and support teams are prepared for each release

### Typical Communication
- Go/no-go meetings with the Project Manager and technical leads
- Deployment readiness checks with Developers and QA
- Automation and environment coordination with DevOps/Platform Engineering
- Release scope and impact alignment with the Product Manager

---

## DevOps / Platform Engineer

### Role Summary
DevOps and Platform Engineers build and maintain the delivery platform, including CI/CD pipelines, environments, observability, and deployment tooling. They enable reliable, repeatable delivery while sharing operational responsibilities with developers.

### Responsibilities
- Build and maintain CI/CD pipelines, environments, and infrastructure automation
- Provide monitoring, logging, and operational diagnostics
- Improve deployment, rollback, and recovery procedures
- Support Developers with engineering workflows and self-service tooling
- Partner with QA and Release Managers on test environments and release automation

### Goals
- Reduce deployment friction and lead time
- Improve system reliability, security, and observability
- Make delivery and recovery processes repeatable

### Typical Communication
- Pipeline and environment planning with Developers
- Test environment and automation reviews with QA/Testing
- Deployment automation and rollback coordination with the Release Manager
- Security and operational risk discussions with the Security/Compliance Lead

---

## Security / Compliance Lead

### Role Summary
Security and Compliance Leads define security, privacy, and regulatory expectations for projects. They provide guidance and accountable review so that delivery teams address controls, evidence, and incident readiness throughout the lifecycle.

### Responsibilities
- Identify applicable security, privacy, and compliance requirements
- Review designs and releases for control and policy requirements
- Advise on threat, vulnerability, and compliance risks
- Coordinate remediation and incident readiness with technical teams
- Support the Project Manager and Product Manager with approvals and risk reporting

### Goals
- Prevent avoidable security and compliance gaps
- Make regulatory and security responsibilities visible early
- Improve risk decisions and incident preparedness

### Typical Communication
- Security reviews and risk discussions with Developers and DevOps/Platform Engineering
- Regulatory scope and constraints with the Product Manager
- Risk status and approval needs with the Project Manager
- Evidence and verification reviews with QA/Testing

---

## Customer Support / Operations Representative

### Role Summary
Customer Support and Operations Representatives bring operational and customer-facing experience into planning and delivery. They help the team anticipate support needs, validate launch readiness, and feed real customer outcomes back into the backlog.

### Responsibilities
- Represent common customer questions, incidents, and operational constraints
- Validate support documentation, knowledge articles, escalation paths, and readiness
- Capture recurring issues and communicate them to Product and Delivery teams
- Partner with QA on known issues and support scenarios
- Support the Project Manager with launch readiness and stakeholder communication

### Goals
- Improve customer readiness for releases
- Reduce avoidable support demand and recurring incidents
- Ensure customer feedback influences prioritization and improvement

### Typical Communication
- Customer need and issue trends with the Product Manager
- Known issues and support scenarios with QA/Testing
- Launch and communication planning with the Project Manager
- Support expectations and operational impacts with Developers

---

## UX / Design Lead

### Role Summary
UX and Design Leads ensure that project solutions meet user needs, usability expectations, accessibility requirements, and consistent interaction patterns. They collaborate across discovery, implementation, and validation.

### Responsibilities
- Conduct or synthesize user research and translate findings into design decisions
- Create interaction designs, prototypes, and accessibility specifications
- Define UX acceptance criteria and review implementation for fidelity
- Partner with the Product Manager on scope and user outcomes
- Collaborate with Developers on feasibility and QA/Testing on usability validation

### Goals
- Improve usability and accessibility
- Align implementation with validated customer needs
- Reduce late-stage design changes and rework

### Typical Communication
- Discovery and outcome reviews with the Product Manager
- Design feasibility and implementation reviews with Developers
- Usability and accessibility acceptance checks with QA/Testing
- Scope and milestone updates with the Project Manager

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

