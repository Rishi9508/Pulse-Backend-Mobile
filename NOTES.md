# NOTES

## Key design decisions

1. **Server owns billing:** the Android app never calculates a debit. It sends a heartbeat every 15 seconds and renders the balance, elapsed time, and call status returned by the API.
2. **Charge once per started minute:** the server calculates `ceil(elapsed_seconds / 60)` and compares it with `billed_minutes` already recorded on that call. Only the difference is charged, making duplicate heartbeats idempotent for billing.
3. **Debit on heartbeat, not call start:** no hold is taken. The first heartbeat charges the first started minute. This choice is documented in README.md.
4. **One active call per caller:** the API rejects a second call while a call is connected. The client also disables the call action while its request is in progress to protect against double taps.
5. **Mock media:** the app models call connection state only. No audio SDK or WebRTC is included, as required.
6. **In-memory persistence:** permitted by the brief; a server restart resets the account state.

## AI-assisted implementation review / manual correction

The first draft of the call snapshot helper used the machine wall clock directly. That would make elapsed-time results inconsistent under a controlled test clock. I changed the helper to receive the injected server clock, so billing and returned elapsed time use the same time source. I also verified that a repeated heartbeat after a call has ended returns the final state without another debit.

## Follow-up topics to be ready to explain

- Why `ceil(elapsed_seconds / 60)` implements started-minute billing.
- Why `billed_minutes` is stored per call to prevent duplicate charges.
- Why the API is authoritative and the client is only a display/controller.
- Why in-memory storage is acceptable for this exercise but not for production.
