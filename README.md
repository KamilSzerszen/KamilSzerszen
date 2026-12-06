## Kamil Szerszeń · Java Backend Developer

📍 Rzeszów, Poland · open to Java backend roles (Rzeszów, Kraków, Lublin or remote) · [LinkedIn](https://www.linkedin.com/in/kamilszer)

**Stack:** Java 21 · Spring Boot · Spring Security · Spring Cloud Gateway · JPA/Hibernate · PostgreSQL · MySQL · Flyway/Liquibase · Keycloak · Docker · JUnit 5 · Mockito · Testcontainers · GitHub Actions

### 🔨 Now building: [Kajeto](https://github.com/KamilSzerszen/kajeto-backend)

Backend for a mobile app for tradespeople (jobs, clients, payments, shopping lists).

- microservices behind Spring Cloud Gateway, auth with Keycloak (OAuth2 / JWT)
- tenant isolation: one tradesperson never sees another's data, with an isolation test on every resource
- offline-ready data model: client-generated ids, optimistic locking (409), soft delete
- architecture rules enforced by ArchUnit, 80% coverage gate in CI, every decision recorded as an ADR

The thin client for it is [kajeto-web](https://github.com/KamilSzerszen/kajeto-web): a mobile PWA in React and TypeScript with Keycloak login (Authorization Code + PKCE, tokens in `sessionStorage` only), API types generated from the backend's OpenAPI, and an end-to-end test that checks one tradesperson cannot see another's jobs.

Built with AI pair programming (Claude Code): I own the scope, the architecture and the review of every change.

### Earlier projects

- [car-sharing-app](https://github.com/KamilSzerszen/car-sharing-app): car rental API with Stripe payments, Telegram notifications and scheduled jobs
- [online-book-store-app](https://github.com/KamilSzerszen/online-book-store-app): bookstore API with JWT roles, cart and orders

### Background

3.5 years of commercial Spring Boot work (workforce, payroll and production systems) and several years in B2B sales, so I'm comfortable talking to the business side.
