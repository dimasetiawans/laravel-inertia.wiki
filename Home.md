# 🗺️ Development Roadmap – Laravel + Inertia + SB Admin Starter Kit

This roadmap defines the progressive milestones for evolving this starter kit into a production-ready internal web application (e.g., IT Service Desk, Knowledge Base, or Portal System).

Each **Milestone** corresponds to a major learning and development phase, with practical outcomes that can be tracked as **GitHub Issues**.

---

## 🧩 Milestone 1 — Inertia Foundation Setup
🎯 *Goal:* Build a solid SPA structure using Laravel + Inertia + Vue 3 with Bootstrap layout.

**Deliverables**
- [ ] Ensure `Inertia::render()` routes use controller classes instead of closures.
- [ ] Set up persistent layouts (`AppLayout`, `AuthLayout`).
- [ ] Implement global shared props (user data, flash messages).
- [ ] Configure navigation between pages (Dashboard, Login, Utilities).
- [ ] Add basic Vue composables.

**Learning Focus**
- Inertia.js lifecycle & shared data  
- Vue 3 `<script setup>` syntax  
- Laravel middleware and route handling

**Labels:** `milestone:foundation`, `topic:inertia`, `type:setup`

---

## 🔐 Milestone 2 — Authentication & Authorization
🎯 *Goal:* Enable secure login, logout, and role-based access.

**Deliverables**
- [ ] Install and configure **Laravel Breeze (Inertia)** for authentication.
- [ ] Customize login/register pages using `AuthLayout`.
- [ ] Integrate **Spatie Laravel Permission** for roles (Admin, Staff, User).
- [ ] Protect dashboard routes with `auth` middleware.
- [ ] Display dynamic sidebar menus based on role.

**Learning Focus**
- Laravel Breeze workflow  
- Middleware and guards  
- Role & permission management

**Labels:** `milestone:auth`, `topic:security`, `type:feature`

---

## 🧱 Milestone 3 — Core CRUD and Database Design
🎯 *Goal:* Model the database structure and CRUD operations for core entities.

**Deliverables**
- [ ] Create models: `Ticket`, `Category`, `Status`, `User`.
- [ ] Build CRUD pages using Inertia forms.
- [ ] Implement Eloquent relationships.
- [ ] Add pagination, search, and filters.
- [ ] Include `TicketStatusLogs` tracking via trigger or observer.

**Learning Focus**
- Eloquent ORM relationships  
- Inertia forms and validation  
- Database migrations and seeders

**Labels:** `milestone:crud`, `topic:database`, `type:feature`

---

## ⚙️ Milestone 4 — Automation & Integration Layer
🎯 *Goal:* Connect the system to external or automated processes.

**Deliverables**
- [ ] Create REST API endpoints for tickets.
- [ ] Add API Resource transformers.
- [ ] Implement Laravel Queues for async tasks.
- [ ] Integrate with **n8n** or **Rasa** via webhook.
- [ ] Add event-listener flow (e.g., on ticket creation).

**Learning Focus**
- Laravel Queues, Events, and Jobs  
- API Resources & Sanctum  
- Webhook integrations

**Labels:** `milestone:integration`, `topic:automation`, `type:api`

---

## 🧠 Milestone 5 — UI & User Experience
🎯 *Goal:* Improve usability, interactivity, and consistency of the UI.

**Deliverables**
- [ ] Create reusable components: modal, confirm dialog, datatable.
- [ ] Add flash messages & toast notifications.
- [ ] Enable sidebar collapse state persistence.
- [ ] Introduce loading states for Inertia navigation.
- [ ] Add breadcrumb and page title components.

**Learning Focus**
- Vue 3 reactivity & component design  
- SB Admin UX patterns  
- State management (optional: Pinia)

**Labels:** `milestone:ui`, `topic:frontend`, `type:enhancement`

---

## 🤖 Milestone 6 — Testing, QA & Performance
🎯 *Goal:* Build confidence in code quality and performance.

**Deliverables**
- [ ] Add **Pest** feature and unit tests.
- [ ] Configure **Laravel Pint** for code formatting.
- [ ] Add caching for heavy queries.
- [ ] Profile app with Laravel Debugbar or Telescope.
- [ ] Prepare `.env.prod` and `.env.dev` configurations.

**Learning Focus**
- Testing with Pest  
- Code style enforcement  
- Performance monitoring

**Labels:** `milestone:testing`, `topic:qa`, `type:maintenance`

---

## ☁️ Milestone 7 — Deployment & CI/CD
🎯 *Goal:* Make the app production-ready with automation and scalability.

**Deliverables**
- [ ] Dockerize the application or deploy with Laravel Forge.
- [ ] Configure Supervisor for queue workers.
- [ ] Set up automated GitHub Actions (tests + build).
- [ ] Configure database backup and .env management.
- [ ] Document deployment workflow in `DEPLOYMENT.md`.

**Learning Focus**
- CI/CD pipelines  
- Laravel Forge or Docker setup  
- Production environment best practices

**Labels:** `milestone:deployment`, `topic:devops`, `type:release`

---

## 🗓️ Suggested Timeline

| Week | Milestone | Focus |
|------|------------|--------|
| 1–2 | Foundation | Inertia setup, layout, routing |
| 3–4 | Authentication | Breeze + roles |
| 5–6 | CRUD + Database | Ticketing system models |
| 7 | Automation | Webhooks & queue |
| 8 | Testing & Deployment | CI/CD + optimization |

---

## 🧾 Notes
- Each milestone can map to a GitHub Milestone.
- Each bullet point should be created as a **GitHub Issue** linked to its milestone.
- Use consistent labels for filtering progress.

**Example Label Set:**  
`type:feature`, `type:bug`, `type:enhancement`, `topic:inertia`, `topic:auth`, `topic:database`, `priority:high`

---

✅ *This roadmap ensures continuous, iterative improvement — aligning your starter kit with enterprise-grade Laravel app standards.*

