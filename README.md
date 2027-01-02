<img width="100%" src="./assets/overview.svg" alt="Hey, I’m Jatin Hati. Backend engineer in Kolkata, India.">

<p align="center">
  <a href="https://jwtinn-me.vercel.app/"><strong>Portfolio</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/jatin69/"><strong>LinkedIn</strong></a> &nbsp; / &nbsp;
  <a href="mailto:jatinhati851@gmail.com"><strong>Email me</strong></a>
</p>

I build payment and identity verification services at **Zorrro Services** with **Go** and **PostgreSQL**. I’m especially interested in what happens when a bank approves a payment but the reply never reaches us.

Outside work, I use **Java** and **Spring Boot** to explore cloud costs, code search, and AI research tools.

## What I’ve built

[**Finexa**](https://github.com/jwtini69/Finexa)  ·  Cloud cost monitoring<br>
A midday traffic spike might be routine. The same spike at 3 a.m. might deserve an alert. Finexa uses Kafka and TimescaleDB to compare cloud spending with seasonal patterns. [See the architecture](https://github.com/jwtini69/Finexa/blob/master/docs/architecture.svg)

[**DevPilot**](https://github.com/jwtini69/CodeSage)  ·  Codebase search<br>
Ask a question about a GitHub repository and get a streamed answer with citations to the exact lines of code. [Read the technical notes](https://github.com/jwtini69/CodeSage/blob/main/PROJECT_DOCUMENTATION.md)

[**Synthara**](https://github.com/jwtini69/Synthara)  ·  AI research<br>
An eight-stage workflow searches the web, checks for overlap between sources, and produces a cited competitor analysis. If PDF export fails, the Markdown report is still available.

[**Financial anomaly detector**](https://github.com/jwtini69/Continuous-Controls-Monitoring-and-Financial-Anomaly-Detector)  ·  Audit analytics<br>
I combined PostgreSQL rules with Isolation Forest and SHAP to flag unusual transactions and explain why they stood out. I tested the pipeline on **107,788 synthetic ERP records**.

## Where I’ve worked

**Zorrro Services** · Junior Backend Developer · Aug 2026–present

I built the core of a multi-tenant payment switch with two-phase holds, partial refunds, and a double-entry ledger. I used idempotency keys to prevent duplicate bank requests and wrote **11 integration tests** for concurrency and recovery scenarios.

<details>
<summary><strong>Can a ledger balance and still refund someone twice?</strong></summary>

Yes. Post the same refund twice and each entry can still have matching debits and credits.

I’d send two identical confirmations at the same time and check two things independently. Do the books balance? Did the customer’s balance increase by exactly one refund?

That second check catches the bug.

</details>

**Kartbuddy** · Software Developer Intern · Oct 2025–Jan 2026

I built and tested 8+ REST APIs serving **5,000+ daily requests**. Tuning SQL queries and indexes cut application load time by about **10%**.

**Chargeworks** · Backend Developer Intern · May–Aug 2025

I traced production failures through logs, added health checks, and documented **20+ endpoints** with OpenAPI and Swagger.

<details>
<summary><strong>My day-to-day toolkit</strong></summary>

- **Backend** · Go, Java, Spring Boot, Gin, SQL, Python
- **Data and messaging** · PostgreSQL, TimescaleDB, Redis, Kafka, Protobuf
- **Infrastructure and testing** · AWS, Docker, GitHub Actions, Prometheus, JUnit 5, Testcontainers

</details>

---

Based in Kolkata and open to relocation across India. [Get in touch](mailto:jatinhati851@gmail.com)
