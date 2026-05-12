# AGENTS.md

## Project Overview

University Laboratory Equipment Reservation and Management System (高校实验室设备预约和管理系统).

**Intended tech stack** (per README): Spring Boot (SSM — Spring + SpringMVC + MyBatis), Vue.js + Axios + Element Plus, ECharts for data visualization.

**Current state**: The repository is an empty stub with only a `README.md`. No application code, build files, or configuration exist yet.

## Cursor Cloud specific instructions

### Available Development Tools

| Tool        | Version   | Notes                                        |
|-------------|-----------|----------------------------------------------|
| Java (JDK)  | 21        | OpenJDK, includes `javac`                    |
| Maven       | 3.8.7     | Installed via `apt`; used for Spring Boot     |
| Node.js     | 22.x      | Managed via `nvm`                            |
| npm         | 10.x      | Bundled with Node.js                         |
| pnpm        | 10.x      | Available globally via nvm                   |

### Running the Backend (Spring Boot)

Once backend code is added, use:
```
mvn spring-boot:run
```
Default port: 8080. For tests: `mvn test`.

### Running the Frontend (Vue.js)

Once frontend code is added, use:
```
npm install   # or pnpm install
npm run dev   # starts Vite dev server, default port 5173
```

### Key Caveats

- Maven is installed via `apt` (system package). The update script reinstalls it idempotently on each session to ensure availability.
- The repository currently has **no code** — any future build/test/lint commands depend on project scaffolding being added first.
- When the project adds a database (MySQL/MariaDB for MyBatis), the Cloud VM does not have MySQL pre-installed. You may need to install it via `apt` or use Docker.
