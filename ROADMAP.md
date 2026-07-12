# ROADMAP.md — Zero → Spring Boot Expert

Curriculum is **Chapters → Phases → Steps**, all threaded through **one project**:
`<PROJECT>` (set at first-run bootstrap — see `CLAUDE.md`).

> Rule for the tutor: confirm every version, starter name, annotation, and config key
> via `context7` *at teaching time* — the outlines below are the shape of the journey,
> not a version-pinned spec. Update this file's `<PROJECT>` and any project-specific
> notes once the idea is chosen. Tick steps in `HANDOFF.md`, not here.

Legend: each chapter has a **Goal**, **Why it matters**, **Phases → Steps**, and a
**Done when** bar the learner must clear before advancing.

---

## Chapter 0 — Setup & Toolchain
- **Goal:** A running, empty Spring Boot app the learner built themselves.
- **Why:** You can't learn a framework you can't run.
- **Phases → Steps:**
  1. Install & verify (JDK LTS, build tool, IDE) — confirm versions via `context7`.
  2. Generate the project at Spring Initializr; understand every field chosen.
  3. Walk the generated structure; run it; hit the default endpoint.
- **Done when:** app starts on `:8080` and the learner can explain the folder layout.

## Chapter 1 — Java for Spring
- **Goal:** Enough modern Java to read and write Spring code confidently.
- **Why:** Spring is "just" Java — annotations, generics, and OOP are the foundation.
- **Phases → Steps:** classes/objects/interfaces → generics & collections →
  exceptions → annotations & how they work → records, streams, `Optional`, lambdas.
- **Done when:** the learner writes a small multi-class program with an interface and
  a stream, and explains each keyword.

## Chapter 2 — Spring Core: IoC, DI & Beans
- **Goal:** Understand the container that powers everything.
- **Why:** Every Spring feature is a bean wired by the container; grasp this and the
  "magic" disappears.
- **Phases → Steps:** the IoC container → `@Component`/`@Service`/`@Repository` →
  constructor injection → `@Configuration`/`@Bean` → bean scopes & lifecycle.
- **Done when:** the learner wires two beans by hand and explains the injection.

## Chapter 3 — Web Layer: REST APIs
- **Goal:** A working REST API for `<PROJECT>`.
- **Why:** The primary way Spring Boot services expose functionality.
- **Phases → Steps:** `@RestController` & routes → path/query/body binding → DTOs →
  `ResponseEntity` & status codes → REST conventions for the project's resources.
- **Done when:** full CRUD over the project's core resource, tested with curl/Postman.

## Chapter 4 — Persistence: JPA & Databases
- **Goal:** The project's data survives restarts in a real database.
- **Why:** Real apps have state.
- **Phases → Steps:** JPA/Hibernate concepts → `@Entity` & mappings → `Repository`
  interfaces → relationships (1:N, N:M) → schema/migrations → H2 for dev, real DB after.
- **Done when:** CRUD is persisted, relationships work, and the learner can read the SQL.

## Chapter 5 — Validation & Error Handling
- **Goal:** The API rejects bad input cleanly and returns useful errors.
- **Why:** Robustness separates a demo from a service.
- **Phases → Steps:** Bean Validation (`@Valid`, constraints) →
  `@ExceptionHandler`/`@ControllerAdvice` → consistent error responses (Problem Detail).
- **Done when:** invalid requests return correct 4xx with a structured error body.

## Chapter 6 — Testing
- **Goal:** The project is covered by trustworthy automated tests.
- **Why:** Experts prove their code works; they don't hope.
- **Phases → Steps:** JUnit basics → unit tests with Mockito → slice tests
  (`@WebMvcTest`, `@DataJpaTest`) → full `@SpringBootTest` → Testcontainers for the DB.
- **Done when:** green test suite covering controller, service, and repository layers.

## Chapter 7 — Security
- **Goal:** Endpoints are authenticated and authorized.
- **Why:** No real service ships open.
- **Phases → Steps:** Spring Security model → auth vs authz →
  users/roles → JWT (or session) auth → method-level security → password hashing.
- **Done when:** protected routes require a valid token; roles gate access correctly.

## Chapter 8 — Config, Profiles & Observability
- **Goal:** The app is configurable per environment and observable in production.
- **Why:** Operating software is half the job.
- **Phases → Steps:** `application.yml` & `@ConfigurationProperties` → profiles
  (dev/prod) → secrets handling → Actuator → health, metrics, structured logging.
- **Done when:** the app runs differently under `dev` vs `prod` and exposes health/metrics.

## Chapter 9 — Packaging, Docker & CI/CD
- **Goal:** The project builds into an image and ships via a pipeline.
- **Why:** Code that isn't deployed isn't done.
- **Phases → Steps:** executable jar → Dockerfile / buildpacks → docker-compose with the
  DB → a CI pipeline (build + test) → environment config in the pipeline.
- **Done when:** `docker compose up` runs the full stack; CI is green on push.

## Chapter 10 — Performance: Caching, Messaging & Async
- **Goal:** The project scales beyond a single synchronous request path.
- **Why:** Expert services handle load and decouple work.
- **Phases → Steps:** caching (`@Cacheable`, Redis) → async (`@Async`, `CompletableFuture`)
  → messaging (Kafka or RabbitMQ) → an event-driven flow in the project.
- **Done when:** one project workflow runs asynchronously via a message broker, with caching.

## Chapter 11 — Microservices & Cloud Deploy
- **Goal:** Split the project into services and run them in the cloud.
- **Why:** The architecture most senior Spring roles expect.
- **Phases → Steps:** split a bounded context into a 2nd service → service-to-service
  calls (REST/OpenFeign) → API gateway & discovery → resilience (retry/circuit breaker)
  → deploy to a cloud target.
- **Done when:** two services communicate and are reachable running in the cloud.

## Chapter 12 — Capstone & Mastery
- **Goal:** The learner independently designs, builds, tests, secures, and ships a new
  feature end-to-end across the whole stack.
- **Why:** Expertise = doing it alone.
- **Phases → Steps:** pick a substantial feature → design it → implement across all
  layers with tests & security → deploy → review trade-offs with the tutor.
- **Done when:** the feature ships and the learner can defend every architectural choice.
