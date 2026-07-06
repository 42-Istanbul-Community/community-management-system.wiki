# Club Management System

details

# Our Team and Git Documentation

## Our Team
- **Tech Lead:** İsmail Han Duman
- **Project Manager:** Yunus Emre Can Sümeralp
- **Project Owner:** Yunus Emre Ayçiçek
- **Developer:** Ali Abbas Koşaca, Vedat Zeybek

## Git Documentation
### Main Branches
- prod
  - Default main branch for end user.
- dev
  - Development/integration branch. The main development branch where changes from the frontend, backend and devops branches are integrated.
  - Accepts merges from `frontend`, `backend`, and `devops` with approval from the Tech Lead and Project Manager.
- frontend
  - Branch used for frontend development (`frontend-dev`).
- backend
  - Branch used for backend development (`backend-dev`).
- devops
  - Branch used for infrastructure, CI/CD, Docker, Docker Compose and deployment-related changes (`devops-dev`).

### Git Pattern Design
```mermaid
flowchart TD
    A(frontend-dev)
    B1[backend-mission] --> B(backend-dev)
    B2[backend-mission] --> B(backend-dev)
    C(devops-dev)
    A --> |Tech Lead & Project Manager|D{dev}
    B --> |Tech Lead & Project Manager|D{dev}
    C --> |Tech Lead & Project Manager|D{dev}
    D --> |CI / CD & Project Owner|E{prod}
```

# Major & Minor Modules
## IV.1 Web
- Minor: Use a frontend framework (React, Vue, Angular, Svelte, etc.).
- Minor: Use a backend framework (Express, Fastify, NestJS, Django, etc.).
- Minor: Use an ORM for the database.
- Minor: A complete notification system for all creation, update, and deletion actions.
- Minor: Progressive Web App (PWA) with offline support and installability.
- Minor: Custom-made design system with reusable components, including a proper
color palette, typography, and icons (minimum: 10 reusable components).
- Major: A public API to interact with the database with a secured API key, rate
limiting, documentation, and at least 5 endpoints:
  - GET /api/{something}
  - POST /api/{something}
  - PUT /api/{something}
  - DELETE /api/{something}
- Minor: File upload and management system.
  - Support multiple file types (images, documents, etc.).
  - Client-side and server-side validation (type, size, format).
  - Secure file storage with proper access control.
  - File preview functionality where applicable.
  - Progress indicators for uploads.
  - Ability to delete uploaded files.
## IV.2 Accessibility and Internationalization
- Minor: Support for multiple languages (at least 3 languages).
  - Implement i18n (internationalization) system.
  - At least 3 complete language translations.
  - Language switcher in the UI.
  - All user-facing text must be translatable.
- Minor: Right-to-left (RTL) language support.
  - Support for at least one RTL language (Arabic, Hebrew, etc.).
  - Complete layout mirroring (not just text direction).
  - RTL-specific UI adjustments where needed.
  - Seamless switching between LTR and RTL.
## IV.3 User Management
- Minor: Implement remote authentication with OAuth 2.0 (Google, GitHub, 42,
etc.).
- Major: Advanced permissions system:
  - View, edit, and delete users (CRUD).
  - Roles management (admin, user, guest, moderator, etc.).
  - Different views and actions based on user role.
- Major: An organization system:
  - Create, edit, and delete organizations.
  - Add users to organizations.
  - Remove users from organizations.
  - View organizations and allow users to perform specific actions within an organization (minimum: create, read, update).
## IV.7 Devops
- Minor: Health check and status page system with automated backups and disaster
recovery procedures.
- Major: Infrastructure for log management using ELK (Elasticsearch, Logstash,
Kibana).
  - Elasticsearch to store and index logs.
  - Logstash to collect and transform logs.
  - Kibana for visualization and dashboards.
  - Implement log retention and archiving policies.
  - Secure access to all components.
- Major: Monitoring system with Prometheus and Grafana.
  - Set up Prometheus to collect metrics.
  - Configure exporters and integrations.
  - Create custom Grafana dashboards.
  - Set up alerting rules.
  - Secure access to Grafana.
## IV.8 Data and Analytics
- Minor: Data export and import functionality.
  - Export data in multiple formats (JSON, CSV, XML, etc.).
  - Import data with validation.
  - Bulk operations support.
## IV.10 Modules of choice
- Major: Implement a custom module that is not listed above.
  - The module must be substantial and demonstrate technical complexity.
  - You must provide proper justification in your README.md explaining:
    - Why you chose this module.
    - What technical challenges it addresses.
    - How it adds value to your project.
    - Why it deserves Major module status (2 points).
  - Taking shortcuts or implementing trivial features will result in rejection.
  - Be creative and think outside the box.
  - The module should be relevant to your project context.
---
## Yellow Parts (Optional)
- Minor: Implement advanced search functionality with filters, sorting, and pagination.
- Major: Complete accessibility compliance (WCAG 2.1 AA) with screen reader
support, keyboard navigation, and assistive technologies.
- Major: Complete accessibility compliance (WCAG 2.1 AA) with screen reader
- Major: Backend as microservices.
  - Design loosely-coupled services with clear interfaces.
  - Use REST APIs or message queues for communication.
  - Each service should have a single responsibility
- Major: Standard user management and authentication.
  - Users can update their profile information.
  - Users can upload an avatar (with a default avatar if none provided).
  - Users can add other users as friends and see their online status.
  - Users have a profile page displaying their information.
- Major: Implement real-time features using WebSockets or similar technology.
  - Real-time updates across clients.
  - Handle connection/disconnection gracefully.
  - Efficient message broadcasting.