# Software Lifecycle Guide

A practical, 10-phase playbook for building software end-to-end — from ideation to scaling. Each phase includes goals, example AI prompts, and suggestions to help you ship secure, reliable, well-documented software.

## Table of Contents

- [Phase 1: Ideation and Requirements Gathering](#phase-1-ideation-and-requirements-gathering)
- [Phase 2: Project Setup and Planning](#phase-2-project-setup-and-planning)
- [Phase 3: Design and Architecture](#phase-3-design-and-architecture)
- [Phase 4: Security Standards](#phase-4-security-standards)
- [Phase 5: Development / Coding](#phase-5-development--coding)
- [Phase 6: Testing](#phase-6-testing)
- [Phase 7: Documentation and Logging](#phase-7-documentation-and-logging)
- [Phase 8: Deployment](#phase-8-deployment)
- [Phase 9: Monitoring and Maintenance](#phase-9-monitoring-and-maintenance)
- [Phase 10: Iteration and Scaling](#phase-10-iteration-and-scaling)

---

## Phase 1: Ideation and Requirements Gathering

> Get the big picture right.

### 1. Core Idea and User Personas
Describe the project, users, features, and edge cases.

- **Example Prompt:** *"Define a software project: Create 3–5 user personas and list 5–10 core features. Include edge cases like network failures."*
- **Suggestion:** Brainstorm inclusively (e.g., multi-language for diverse users); test ideas with quick prototypes.

### 2. Validate Feasibility
Check tech, time, and competitors.

- **Example Prompt:** *"Suggest a tech stack and estimate build time. List 3 competitors."*
- **Suggestion:** Factor in costs and sustainability (e.g., free tiers like Supabase).

### 3. Non-Functional Requirements
Set performance and compliance goals.

- **Example Prompt:** *"Define requirements: <1s load time, WCAG accessibility, GDPR compliance."*
- **Suggestion:** Include ethical AI (e.g., bias-free parsing).

---

## Phase 2: Project Setup and Planning

> Lay the groundwork.

### 4. Tech Stack
Choose tools.

- **Example Prompt:** *"Recommend stack: Frontend, backend, database."*
- **Suggestion:** Prioritize AI-friendly (e.g., TypeScript); include CI/CD early.

### 5. Version Control
Set up Git.

- **Example Prompt:** *"Create repo structure and .gitignore."*
- **Suggestion:** Use branches for features; template commits.

### 6. Markdown Docs
Create docs.

- **Example Prompt:** *"Generate README.md, CHANGELOG.md, DEVELOPMENT.md."*
- **Suggestion:** Add CONTRIBUTING.md; auto-gen from code.

### 7. Milestones
Plan phases.

- **Example Prompt:** *"Break into 3–5 milestones with timelines."*
- **Suggestion:** Use Agile; track with GitHub Issues.

---

## Phase 3: Design and Architecture

> Blueprint the system.

### 8. System Architecture
Map components.

- **Example Prompt:** *"Design architecture with diagram."*
- **Suggestion:** Use microservices; include gateways.

### 9. Database Schema
Define data models.

- **Example Prompt:** *"Design schema with tables and indexes."*
- **Suggestion:** Normalize; plan migrations.

### 10. API Design
Define interfaces.

- **Example Prompt:** *"Design REST API with endpoints."*
- **Suggestion:** Use OpenAPI; add limiting/auth.

### 11. UI/UX Wireframing
Sketch interfaces.

- **Example Prompt:** *"Generate wireframes with responsive design."*
- **Suggestion:** Add animations, multi-language; user-test.

---

## Phase 4: Security Standards

> Build secure from the start.

### 12. Authentication / Authorization
Secure access.

- **Example Prompt:** *"Implement JWT and bcrypt."*
- **Suggestion:** Add MFA; OAuth for logins.

### 13. Input Validation
Prevent attacks.

- **Example Prompt:** *"Sanitize inputs for XSS/SQL."*
- **Suggestion:** Validate client/server; use Joi.

### 14. Encryption
Secure data.

- **Example Prompt:** *"Configure HTTPS and AES-256."*
- **Suggestion:** Rotate keys; use TLS 1.3.

### 15. Rate Limiting
Stop abuse.

- **Example Prompt:** *"Limit requests per IP."*
- **Suggestion:** Add CAPTCHA; monitor patterns.

### 16. Dependency Scanning
Check vulnerabilities.

- **Example Prompt:** *"Generate package.json with audit instructions."*
- **Suggestion:** Automate with Dependabot.

### 17. OWASP Compliance
Follow standards.

- **Example Prompt:** *"Ensure Top 10 compliance; create checklist."*
- **Suggestion:** Pen-test regularly; use SAST/DAST.

---

## Phase 5: Development / Coding

> Create the code.

### 18. Frontend Development
Build UIs.

- **Example Prompt:** *"Generate component with responsive design."*
- **Suggestion:** Use libraries like Shadcn; progressive enhancement.

### 19. Backend Development
Server logic.

- **Example Prompt:** *"Create CRUD APIs."*
- **Suggestion:** Loose coupling; serverless where possible.

### 20. Integration
Connect services.

- **Example Prompt:** *"Integrate email API."*
- **Suggestion:** Env vars for keys; monitor performance.

### 21. AI Rules File
Standardize AI.

- **Example Prompt:** *"Generate rules.md for code standards."*
- **Suggestion:** Prompting guidelines; treat as drafts.

### 22. Code Review
Refine code.

- **Example Prompt:** *"Review for DRY and simplicity."*
- **Suggestion:** Peer/AI reviews; linters in PRs.

---

## Phase 6: Testing

> Ensure reliability.

### 23. Unit Testing
Test components.

- **Example Prompt:** *"Write unit tests for core feature."*
- **Suggestion:** 80% coverage; TDD approach.

### 24. Integration Testing
Test flows.

- **Example Prompt:** *"Generate integration tests for user flow."*
- **Suggestion:** Mock services; automate in CI.

### 25. Security Testing
Find vulnerabilities.

- **Example Prompt:** *"Script for OWASP ZAP scans."*
- **Suggestion:** SAST/DAST; manual pen-testing.

### 26. Performance Testing
Optimize speed.

- **Example Prompt:** *"Add caching; test concurrency."*
- **Suggestion:** Use JMeter; profile bottlenecks.

---

## Phase 7: Documentation and Logging

> Make it understandable.

### 27. Inline Documentation
Comment code.

- **Example Prompt:** *"Add JSDoc to functions."*
- **Suggestion:** Auto-gen API docs with JSDoc.

### 28. API Documentation
Document interfaces.

- **Example Prompt:** *"Create OpenAPI YAML."*
- **Suggestion:** Swagger UI for interactive docs.

### 29. Update Logs
Track changes.

- **Example Prompt:** *"Update CHANGELOG.md for new feature."*
- **Suggestion:** Semantic versioning; auto-gen from commits.

---

## Phase 8: Deployment

> Go live.

### 30. CI/CD Pipeline
Automate workflows.

- **Example Prompt:** *"Create GitHub Actions workflow."*
- **Suggestion:** Artifact deployment; rollback strategies.

### 31. Hosting Setup
Configure production.

- **Example Prompt:** *"Generate hosting config."*
- **Suggestion:** Docker for consistency.

---

## Phase 9: Monitoring and Maintenance

> Keep it running.

### 32. Error Monitoring
Track issues.

- **Example Prompt:** *"Integrate Sentry."*
- **Suggestion:** Alerts to Slack; context in logs.

### 33. Backups
Recover data.

- **Example Prompt:** *"Script for daily backups."*
- **Suggestion:** Cron jobs; off-site storage.

### 34. User Feedback Loop
Gather insights.

- **Example Prompt:** *"Integrate PostHog analytics."*
- **Suggestion:** In-app surveys; statistical analysis.

---

## Phase 10: Iteration and Scaling

> Improve and grow.

### 35. A/B Testing
Experiment features.

- **Example Prompt:** *"Set up A/B test for UI."*
- **Suggestion:** Optimizely; statistical significance.

### 36. Refactor for Vibe Debt
Clean code.

- **Example Prompt:** *"Refactor for DRY."*
- **Suggestion:** Regular sprints; code metrics tools.

### 37. Scale and Optimize
Handle growth.

- **Example Prompt:** *"Add pagination and caching."*
- **Suggestion:** Auto-scaling; Prometheus monitoring.

---

## License

This guide is released under the [MIT License](LICENSE).
