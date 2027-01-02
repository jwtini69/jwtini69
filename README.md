# Jatin Hati

**Backend Engineer** · Kolkata, India · Open to relocation across India

[Portfolio](https://jwtinn-me.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/jatin69/) · [Email](mailto:jatinhati851@gmail.com)

I build payment and identity verification services at **Zorrro Services** using Go and PostgreSQL. My work focuses on keeping ledgers accurate, isolating tenant data, and recovering safely when a bank API times out.

## Experience

**Zorrro Services** · Junior Backend Developer · Aug 2026–present

- Built the core of a multi-tenant payment switch with two-phase holds, partial refunds, and a double-entry ledger. Added PostgreSQL constraints that reject unbalanced transactions at commit.
- Used idempotency keys to prevent duplicate bank requests during retries and crash recovery.
- Wrote **11 integration tests** covering concurrent credit draws, duplicate refunds, and conflicting callbacks. Ran them against PostgreSQL with restricted database roles and Go’s race detector.

<details>
<summary>Engineering note · How can a balanced ledger hide a duplicate refund?</summary>

A refund posted twice can still balance if each posting has matching debits and credits. To test for that failure, I’d deliver the same confirmation concurrently and check two independent conditions. The ledger must balance, and the customer’s balance must increase by exactly one refund amount.

</details>

**Kartbuddy** · Software Developer Intern · Oct 2025–Jan 2026

Built and tested 8+ REST APIs serving **5,000+ daily requests**. Tuned SQL queries and indexes to reduce application load time by approximately **10%**.

**Chargeworks** · Backend Developer Intern · May–Aug 2025

Investigated production failures, added health checks and structured logging, and documented **20+ API endpoints** with OpenAPI and Swagger.

## Selected projects

| Project | Engineering work |
| --- | --- |
| [Finexa](https://github.com/jwtini69/Finexa) | Aggregates cloud usage events with Kafka and TimescaleDB, detects spending spikes against seasonal baselines, and delivers alerts through a transactional outbox. [Architecture diagram](https://github.com/jwtini69/Finexa/blob/master/docs/architecture.svg) |
| [DevPilot](https://github.com/jwtini69/CodeSage) | Indexes GitHub repositories for semantic search and streams answers with citations to specific lines of code. [Technical documentation](https://github.com/jwtini69/CodeSage/blob/main/PROJECT_DOCUMENTATION.md) |
| [Synthara](https://github.com/jwtini69/Synthara) | Runs an eight-stage research workflow in Spring Boot, from web search and source analysis to cited reports. Preserves Markdown output if PDF export fails. |
| [Financial anomaly detector](https://github.com/jwtini69/Continuous-Controls-Monitoring-and-Financial-Anomaly-Detector) | Combines PostgreSQL audit rules with Isolation Forest and SHAP to flag and explain anomalies. Evaluated on **107,788 synthetic ERP records**. |

## Tools I use

**Backend** · Go, Java, Spring Boot, Gin, SQL, Python<br>
**Data and messaging** · PostgreSQL, TimescaleDB, Redis, Kafka, Protobuf<br>
**Infrastructure and testing** · AWS, Docker, GitHub Actions, Prometheus, JUnit 5, Testcontainers
