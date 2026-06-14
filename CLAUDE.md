# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A **high school biology homework grading and study assistant** web application. Students upload homework images for OCR-based auto-grading, AI-powered answer analysis, and personalized question recommendations. Teachers manage students, assignments, and review analytics.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Spring Boot 3.5.15, Java 21 |
| ORM | MyBatis-Plus (with `@TableLogic` for logical delete) |
| AI/LLM | LangChain4j (for answer explanations, encouragement messages) |
| Auth | JWT + custom `HandlerInterceptor` + Redis (NO Spring Security) |
| Database | MySQL 8.0 |
| Cache/Queue | Redis 7 |
| Build | Maven (wrapper included: `mvnw`) |

## Build & Run Commands

```bash
# Build the project
./mvnw clean compile

# Run tests
./mvnw test

# Run a single test class
./mvnw test -Dtest=BiologyStudyAsistantApplicationTests

# Run the application (port 8808, profile: local)
./mvnw spring-boot:run

# Package as JAR
./mvnw clean package -DskipTests
```

The server runs on **port 8808**. Active profile defaults to `local` (see `application.yaml`).

## Mandatory Database Conventions

Every table **must** include these three columns:
- `create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP`
- `update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`
- `is_delete TINYINT NOT NULL DEFAULT 0` (logical delete: 0 = normal, 1 = deleted)

Use MyBatis-Plus `@TableLogic` on `isDelete` in entity classes. All Entities should extend a common `BaseEntity` with these fields plus `id`.

## Key Design Decisions (from requirements)

1. **No Spring Security** — Auth is JWT + a custom `HandlerInterceptor` that validates tokens against Redis. Use `@RequireRole` custom annotation for role-based access (STUDENT / TEACHER / ADMIN).
2. **Async grading pipeline** — Homework submission → OCR → grading → analysis → recommendation runs asynchronously via Spring `@Async` + Redis for status tracking. The upload endpoint returns immediately with a `submissionId`.
3. **Grading strategy** — Multiple-choice: exact match; fill-in-blank/short-answer: keyword matching + AI assistance. LangChain4j is used for generating explanations and encouragement text, not for scoring.
4. **Recommendation engine** — Always 3–5 questions. ~80% from wrong-answer-related topics, ~20% from correct-answer consolidation. Difficulty adjusts based on performance level (≥80% correct → stretch, <60% → remedial).
5. **Three-tier performance classification**: HIGH (≥80%), MEDIUM (60–79%), LOW (<60%), each with different feedback and recommendation strategies.

## Architecture

The requirements spec (`requirements/requirements.md`) defines a planned multi-module Maven structure:

```
bio-common/     → constants, enums, exceptions, Result<T>, utilities
bio-model/      → entity (extends BaseEntity), DTO, VO
bio-mapper/     → MyBatis-Plus mappers
bio-service/    → auth, student, teacher, assignment, submission, grading, analysis, recommendation, ai
bio-api/        → controllers, config, async tasks, application entry point
```

**Current state**: The project is in the earliest bootstrap phase — only `BiologyStudyAssistantApplication.java` and a context-load test exist. The full multi-module structure, database schema, and all business logic are yet to be implemented.

**Core service flow**: `SubmissionService` → (async) `GradingService` (OCR + scoring) → `AnalysisService` → `RecommendationService`, with `AiExplanationService` (LangChain4j) called by both grading and analysis stages. Submission status progresses through: PENDING → OCR → GRADING → ANALYZING → COMPLETED/FAILED.

## Full Design Reference

`requirements/requirements.md` contains the complete system design including:
- Mermaid flowcharts for all business processes
- Full ER diagram with 18 tables and column definitions
- System architecture diagram (client → gateway → services → AI layer → data layer)
- Submission state machine
- Recommendation engine decision tree
- API endpoint inventory by module
- MVP phased plan (P0–P3)
- Teacher dashboard analytics views