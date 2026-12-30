importance: 4

---

# Unit-test the server

Spawning a child process for every test is slow and needs the file system. The client SDK has an `InMemoryTransport` whose `createLinkedPair()` returns two connected transports, one for each side, in the same process.

Write `server.test.ts` with `node:test` that connects a `Client` to `createServer()` in memory and checks:

1. `tools/list` returns exactly `get_order` and `find_orders_by_email`.
2. `get_order` for `A-10234` returns structured content with status `delivered` and no `customerEmail`.
3. `get_order` for `A-99999` returns `isError: true` with a message mentioning the ID.
4. `get_order` for `10234` (wrong format) is rejected by input validation.

Hint: `serveStdio` accepts a `transport` option, so it can serve over the in-memory transport instead of the real stdin and stdout.
