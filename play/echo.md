<img width="100%" src="../art/echo.svg" alt="Night Shift, level 2 of 3. Echo alert.">

> **Previous bug fixed.** The bank recognizes the key and returns the original receipt. One seat, one charge.

**01:18 · Kolkata** &nbsp; A Finexa webhook arrives twice. Both deliveries carry the event ID `cost_42`. Two workers pick them up at the same instant. You want exactly one inbox row per tenant and event.

### Which change closes the race?

[**A** · Add a unique constraint on tenant and event ID. Insert with conflict handling.](./report.md)

[**B** · Have each worker check for an existing row before inserting.](./echo-retry.md)

---

[Exit to profile](../README.md) · [Restart](./ticket.md)
