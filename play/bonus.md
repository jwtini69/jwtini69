<img width="100%" src="../art/bonus.svg" alt="You found the secret room.">

### You found the cat’s test bench.

Here’s a bug I like to test for. A bank confirms a refund, the connection drops, and the bank sends its confirmation again. What should the ledger look like?

<details>
<summary><strong>Reveal the test</strong></summary>

I’d send both callbacks at the same time and check that the ledger records the refund once. Debits and credits must still balance. A double refund can balance perfectly, so the test needs **both** assertions.

At Zorrro Services, I wrote 11 integration tests covering cases like duplicate refunds and conflicting callbacks. I ran them against PostgreSQL with restricted roles and Go’s race detector.

</details>

[Skip to the last level](./report.md) · [Start Night Shift](./ticket.md) · [Back to profile](../README.md)
