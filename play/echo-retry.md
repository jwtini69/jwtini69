<img width="100%" src="../art/fail.svg" alt="Bug escaped. Try again.">

### Echo alert · Incident log

Both workers read an empty inbox before either inserts. Both then write a row. Checking first still leaves a race.

[**Retry this level**](./echo.md) · [Exit to profile](../README.md)
