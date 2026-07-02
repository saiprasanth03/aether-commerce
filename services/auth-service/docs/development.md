# Developer Setup & Standards

Welcome to the contributor guide for the Auth Service. Follow these instructions to set up your local development environment and maintain architectural compliance.

## Prerequisites
- **Node.js**: v20.x LTS or higher
- **Package Manager**: npm (v10.x+)
- **Docker**: Local container runtime to spin up databases, caches, and event brokers.

---

## Getting Started

### 1. Initialize Docker Dependencies
Navigate to the root project or infrastructure configuration and launch background instances:
```bash
docker compose -f infrastructure/docker-compose/docker-compose.yml up -d db redis kafka
```

### 2. Install Workspace Dependencies
Install dependencies from the service folder:
```bash
npm install
```

### 3. Setup Environment Variables
Copy the template configuration into a local file:
```bash
cp .env.example .env
```
Ensure secrets (`DB_PASSWORD`, `JWT_PRIVATE_KEY`) are populated locally.

### 4. Run Migrations
Run schema migration synchronization to build tables in the PostgreSQL database:
```bash
npm run db:migrate:dev
```

### 5. Start Development Server
Launch the application server with hot-reload enabled:
```bash
npm run dev
```

---

## Coding Standards & Quality Checks

To maintain code styling standards, formatting rules are enforced via linting configurations.

### Code Style Guidelines
- **Formatter**: Prettier (config rules defined in root `.prettierrc`).
- **Linter**: ESLint (enforcing strict TypeScript rules, forbidding raw `any` types).
- **Rule of Isolation**: The Domain layer (`src/domain/`) must **never** import any module from `src/infrastructure/` or external libraries except basic utilities. This is verified by architectural checks.

### Pre-Commit Checks
Execute lint tests and tests suites before pushing code adjustments:
```bash
# Run lint verification
npm run lint

# Run unit and integration tests
npm run test
```
