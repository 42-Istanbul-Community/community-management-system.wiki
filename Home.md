# Club Management System

details

# Our Team and Git Documentation

## Our Team
- **Tech Lead:** İsmail Han Duman
- **Project Manager:** Yunus Emre Can Sümeralp
- **Project Owner:** 
- **Developer:** Yunus Emre Ayçiçek, Ali Abbas Koşaca, Vedat Zeybek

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
