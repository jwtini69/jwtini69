<img width="100%" src="../art/ticket.svg" alt="Night Shift, level 1 of 3. Ghost ticket.">

**00:07 · Kolkata** &nbsp; A passenger taps **Pay ₹500**. The bank processes requests by idempotency key for 24 hours. Your request times out after five seconds. The last train leaves in four minutes.

### How do you retry without risking another charge?

[**A** · Generate a fresh key for the same ticket.](./ticket-retry.md)

[**B** · Reuse the original key and identical request.](./echo.md)

---

[Exit to profile](../README.md) · [Restart](./ticket.md)
