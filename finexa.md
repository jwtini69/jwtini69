[← Back to the arcade](./README.md)

# Finexa

**Cloud cost monitoring** · [Source code](https://github.com/jwtini69/Finexa) · [Live demo](https://finexa-phi.vercel.app/)

A spike at noon might be routine. The same spike at 3 a.m. could wake someone up. I built Finexa to compare each tenant’s spending with its seasonal patterns.

<img src="./art/cloud.svg" width="100%" alt="Cost events flow into aggregates, anomaly detection and webhook alerts.">

**Kafka → TimescaleDB.** My Spring Boot service consumes cost events and rolls them up by hour and day. It checks those totals against a seasonal baseline to flag unusual spending.

**From detection to delivery.** I used a transactional outbox to save alerts and delivery work together. The service makes up to three delivery attempts with exponential backoff. A database constraint prevents duplicate delivery records.

<details>
<summary><strong>Can a customer still get the same alert twice?</strong></summary>

Yes. The receiver might process an alert and lose the connection before its reply reaches Finexa. The sender sees a timeout. That’s the failure you’ll face in [level two](./play/echo.md).

</details>

I wrote **12 integration tests** with JUnit 5 and Testcontainers and deployed Finexa on AWS EC2 with Docker.

[Next project · Synthara](./synthara.md) · [Play Night Shift](./play/ticket.md)
