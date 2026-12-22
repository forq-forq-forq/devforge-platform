# DevForge Platform

Educational LMS web application for learning algorithms and data structures with interactive courses, quizzes, in-browser Java code execution, gamification, and AI-assisted code feedback.

- **Live Demo:** https://devforge-platform.onrender.com
- **Repository:** https://github.com/forq-forq-forq/devforge-platform

## Architecture

Monolithic layered Spring Boot application structured by domain module.

```mermaid
graph TD
    User((User))
    Browser[Web Browser / Thymeleaf]

    subgraph "DevForge Application"
        Security[Spring Security Chain]
        Controller[Controllers / REST API]
        Service[Service Layer]
        Compiler[In-Memory Java Compiler]
        Repo[Spring Data JPA]
    end

    DB[(PostgreSQL 15)]
    AI[Google Gemini API]

    User --> Browser
    Browser -->|HTTP| Security
    Security --> Controller
    Controller --> Service
    Service --> Repo
    Service -->|javax.tools.JavaCompiler| Compiler
    Service -->|REST| AI
    Repo -->|JDBC| DB
```

### Module Layout

```text
src/main/java/com/devforge/platform/
├── common/         # Shared utilities & Gemini AI facade
├── course/         # Course & lesson lifecycle (draft, edit, publish)
├── enrollment/     # Progress tracking & certificate generation
├── practice/       # In-memory Java compilation & test-case runner
├── quiz/           # Multiple-choice quizzes & grading
├── review/         # Course ratings & feedback
├── security/       # Spring Security config, BCrypt, RBAC
└── user/           # Profiles, leaderboards, XP gamification
```

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 21, Spring Boot 4.0.0, Spring WebMVC, Spring Data JPA, Spring Validation, Lombok |
| **Security** | Spring Security, BCrypt password hashing, method-level security (`@EnableMethodSecurity`) |
| **Frontend** | Thymeleaf, Bootstrap 5, Monaco Editor, CommonMark 0.21 |
| **Database** | PostgreSQL 15 (Docker), H2 (local/dev) |
| **AI Integration** | Google Gemini API |
| **Infrastructure** | Multi-stage Dockerfile (`maven:3.9.6-eclipse-temurin-21` → `eclipse-temurin:21-jdk`), Docker Compose |

## Data Model

```mermaid
erDiagram
    USER ||--o{ COURSE : "authors"
    USER ||--o{ ENROLLMENT : "learns"
    COURSE ||--|{ LESSON : "contains"
    LESSON ||--o| PROBLEM : "has"
    LESSON ||--o{ QUIZ_QUESTION : "has"
    ENROLLMENT ||--o{ LESSON_PROGRESS : "tracks"

    USER {
        Long id
        String email
        String role "STUDENT/TEACHER"
        Integer xp
    }
    COURSE {
        Long id
        String title
        Enum status "DRAFT/PUBLISHED"
    }
    LESSON {
        Long id
        Enum type "LECTURE/PRACTICE/QUIZ"
    }
```

## Key Implementation Notes

- **In-Memory Java Execution (`CodeExecutionService`):** Compiles submitted Java code in memory via `javax.tools.JavaCompiler`, loads bytecode with a custom `ClassLoader`, invokes solution methods via Reflection against test cases, and captures `System.out`.
- **Gamification (`GamificationService`):** Uses the Strategy pattern (`XpAwardStrategy` map keyed by `LessonType`) to calculate XP for lectures, quizzes, and coding practice.
- **AI Mentorship (`GeminiService`):** Facade over Google Gemini API for lecture summaries, compiler error explanations, and code review hints.
- **LMS Core:** Course authoring, student enrollment, quiz grading, global leaderboards, and completion certificates.

## Quick Start

### Prerequisites

- Docker and Docker Compose (recommended), or Java 21 + PostgreSQL 15 locally
- Google Gemini API key (optional; required for AI features)

### Run with Docker Compose

```bash
git clone https://github.com/forq-forq-forq/devforge-platform.git
cd devforge-platform
```

Set `GEMINI_API_KEY` in your shell or `.env` file, then start the stack:

```bash
docker compose up --build
```

The application starts at `http://localhost:8080`.

### Default Demo Accounts

- **Teacher:** `teacher@devforge.com` / `password`
- **Student:** `student@devforge.com` / `password`

## Known Limitations

- **Code Execution Sandboxing:** Student Java code currently runs inside the application JVM rather than an isolated container; untrusted code is not sandboxed against destructive calls (e.g., `System.exit(0)`) or CPU/memory abuse.
- **Synchronous Compilation:** Compilation runs synchronously on request threads.
- **MVP Security Settings:** `SecurityConfig` currently permits `/h2-console/**`, disables `X-Frame-Options`, and exempts `/api/**` from CSRF for local development.
- **Test Coverage:** Currently limited to a Spring context smoke test (`PlatformApplicationTests`).
