# Duck Shop

A rubber duck shop that serves as a shared project for two Kotlin topics.

## TL;DR

This repository contains **two separate topics** based on the same duck shop:

1. [**Backend Development.**](https://docs.google.com/presentation/d/1LdJ8HJXkCEq74YSbtMKktJQNr0BiKaKQUPgIZU4W1no) Build a REST API with Spring Boot and compare it with Ktor.
   The project is located in `server/`, `ktor-server/` and `frontend/`.
2. [**Test-Driven and Spec-Driven Development.**](https://docs.google.com/presentation/d/1wPiDvZ_OrC_ycSwiMfZTzhkEvtbvjQrg13is6wDMhwg) Write specifications and tests, ask an AI agent to implement a feature, and check whether the implementation is correct.
   The materials are located in `spec-test-driven/` and the two related folders.

**You can study the second topic without completing the first one.** It uses the same ducks and shops, but you don't need the server or any code from the first topic.

> **Why are there two topics here?**
>
> The Test-Driven and Spec-Driven Development topic was originally designed as a continuation of the Backend Development topic. By reusing the same domain, students who are already familiar with ducks, accessories, and shops can focus on something new: defining correct behaviour and checking whether the code follows it.
>
> Both topics share the same repository and domain, but they are independent of each other.

Jump to: [Backend Development](#backend-development) ·
[Test-Driven and Spec-Driven Development](#test-driven-and-spec-driven-development)

## Layout

```
server/                     Spring Boot 4 / Kotlin / JVM 21 — REST API at /api/ducks (the main app)
ktor-server/                Ktor 3 / Kotlin / JVM 21 — a subset of /api/ducks for comparison with Spring
frontend/                   React + TypeScript (the design stays the same; only the API layer changes)

spec-test-driven/           Test-Driven and Spec-Driven Development: student exercises
spec-test-driven-capstone/  Test-Driven and Spec-Driven Development: the capstone, provided separately
spec-test-driven-grading/   Test-Driven and Spec-Driven Development: teacher-only materials (answers and grading)
```

---

# Backend Development

A small full-stack project for learning backend development with Kotlin. It includes a rubber duck shop with a REST API and a React frontend with a fixed design. Both the API and the UI are served by the same application artifact.

## Stack & features

- **Spring Boot 4.0** · Kotlin 2.2 · JVM 21
- **REST** resource `/api/ducks` (GET/POST/PUT/PATCH/DELETE), with state managed on the server
- **JPA** persistence — `Duck` ↔ `Accessory` (`@ManyToMany`), file-based **H2** (data is preserved after restart)
- **Spring Security** — public GET requests, authentication required for changes, `PUT` requires ADMIN access (HTTP Basic, development users)
- **Tests** — unit tests, web tests (MockMvc + security), and PostgreSQL tests with Testcontainers
- **Actuator** + Prometheus metrics; optional GraalVM native build

## Run

```bash
cd server
./gradlew bootRun                 # dev (also builds the frontend into the app)
# or
./gradlew bootJar && java -jar build/libs/duck-shop-server-0.0.1-SNAPSHOT.jar
```

Open <http://localhost:8080> for the UI, use `GET /api/ducks` for the API, or `/actuator/health` to check the application status.

Development credentials (HTTP Basic): `admin/admin` (ADMIN), `user/user` (USER).

## Ktor (comparison)

A smaller version of the Spring API implemented with Ktor. It covers a **subset** of `/api/ducks` (`GET` / `GET /state` / `PUT` / `POST`) and is used to compare Spring and Ktor in four areas: routing, serialization, database access, and authentication.

It provides only the API, runs on a separate port, and uses its own H2 database file. You can run both applications at the same time.

```bash
cd ktor-server
./gradlew run                     # starts on http://localhost:8081
```

- Routing DSL · **kotlinx.serialization** · **Exposed** (file-based H2 with persistent data) · **Ktor Authentication** (Basic).
- ADMIN access is checked manually because Ktor has no built-in `hasRole`: `PUT` requires ADMIN access, `POST` is available to any authenticated user, and `GET` is public.
- The development credentials are the same as in Spring. `PATCH`/`DELETE` and the `Duck ↔ Accessory` relationship are intentionally left out.

---

# Test-Driven and Spec-Driven Development

AI agents are becoming better at writing code, but how do we know if the code they generate is correct?

In this topic, **you write the specification and tests, an AI agent implements the feature, and you check the result.** 
The main goal is not to practise writing Kotlin code, but to learn how to describe the expected behaviour and verify that the implementation matches it.

The topic is **agent-agnostic**: you can use any AI agent, local or hosted. 
The checks do not depend on the model used to generate the code. You don't need to run the server either, as everything is checked through tests.

## Quick start

```bash
cd spec-test-driven
./gradlew :core:test              # all tests should pass before you start
```

Then open [`spec-test-driven/README.md`](spec-test-driven/README.md) and start with the first exercise.

## Three folders, three audiences

| Folder | Who it's for | What's inside |
|---|---|---|
| [`spec-test-driven/`](spec-test-driven/README.md) | Students | Exercises on writing tests and specifications, including more advanced exercises. |
| [`spec-test-driven-capstone/`](spec-test-driven-capstone/README.md) | Students at the end of the topic | The capstone: an existing specification, implementation, and tests for a franchise of duck shops. |
| [`spec-test-driven-grading/`](spec-test-driven-grading/README.md) | Teachers only | Reference implementations, answers, grading tools, and the teacher guide. |

## Why three separate folders?

Students work with an AI agent, and **the agent can read everything in its working folder.** 
If the answers were stored alongside the exercises, the agent could find and use them instead of solving the exercises. 
In that case, passing the tests would not tell us much.

This is why the answers are stored outside the student folder. The capstone also has its own folder because it contains code that would reveal the solution to an earlier exercise.

The dependencies between the folders go in only one direction: the capstone and teacher folders use code from `spec-test-driven/`, but not the other way around.

All materials are available in the same public repository, so students and agents can still access the answers.

**The checks are only meaningful if neither you nor your agent has seen the answers.** Following this rule is part of the learning process.

If you're teaching this topic, start with
[`spec-test-driven-grading/teacher/README.md`](spec-test-driven-grading/teacher/README.md).