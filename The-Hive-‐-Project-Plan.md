# The Hive - Project Plan

## Tech Stack
- **Backend**: FastAPI, SQLModel, PostgreSQL, JWT auth, pytest
- **Frontend**: React 18, TypeScript, Vite, Material-UI, TanStack Query, Leaflet maps
- **Infrastructure**: Docker Compose, nginx

## Phase 1: Foundation
1. **Project Setup**
   - Initialize monorepo structure (`app/`, `frontend/`, `tests/`, `scripts/`, `infra/`)
   - Set up Docker Compose with PostgreSQL, backend, frontend services
   - Configure dependencies (pyproject.toml, package.json)

2. **Database & Core Models**
   - Design database schema (Users, Offers, Needs, Participants, Ledger, Tags)
   - Implement SQLModel models with validation
   - Set up Alembic migrations
   - Create database initialization script

3. **Authentication System**
   - JWT authentication with role-based access (User/Moderator/Admin)
   - User registration/login endpoints
   - Password hashing with bcrypt
   - Protected route middleware

## Phase 2: Core Features
4. **Offers & Needs**
   - CRUD endpoints for Offers and Needs
   - Capacity management
   - Location support (remote/in-person with coordinates)
   - Time slot availability system

5. **Tag System**
   - Tag creation and management
   - Semantic hierarchy (parent-child relationships)
   - Tag synonyms and aliases
   - Search by tags

6. **Handshake Workflow**
   - Participant model (PENDING → ACCEPTED → COMPLETED)
   - Proposal/acceptance endpoints
   - Status transitions with validation

## Phase 3: TimeBank & Ledger
7. **TimeBank Ledger**
   - Double-entry bookkeeping implementation
   - Balance calculation (start: 5h, limit: -10h)
   - Transaction types (EXCHANGE, TRANSFER, ADJUSTMENT, PENALTY)
   - Ledger entry creation on handshake completion

8. **User Balance Management**
   - Real-time balance tracking
   - Transaction history
   - Reciprocity limit enforcement

## Phase 4: Frontend Core
9. **Frontend Setup**
   - React + TypeScript + Vite configuration
   - Material-UI theme setup
   - React Router navigation
   - TanStack Query for API calls
   - Auth context provider

10. **Key Pages**
    - Landing page / Home
    - Login/Register
    - Offers list & detail
    - Needs list & detail
    - User profile
    - Map view (Leaflet integration)

## Phase 5: Advanced Features
11. **Community Features**
    - Forum (Discussions & Events)
    - Comments and replies
    - Rating system
    - Badge system

12. **Moderation**
    - Comment moderation endpoints
    - Reporting system
    - Moderator dashboard
    - Penalty system

13. **Search & Discovery**
    - Search by tags, location, keywords
    - Map-based browsing
    - Filtering and sorting

## Phase 6: Testing & Polish
14. **Testing**
    - Backend pytest suite (auth, offers, needs, handshake, ledger, moderation)
    - Golden path tests

15. **Documentation & Deployment**
    - API documentation (FastAPI auto-docs)
    - README with setup instructions
    - Database seeding scripts
    - Environment configuration
