# Networking and Testing

`dio` vs `http`, Retrofit (Dart), interceptors, mocking with Mockoon, Golden tests, and the offline-queue / conflict-resolution problem.

---

## Basic

**1. What's the difference between `http` and `dio`?**

> `http` is the official, minimal HTTP client. It does the request, returns a `Response`, end of story. `dio` is a third-party client that adds: interceptors, request/response transformers, FormData, file upload progress, request cancellation, retry, and per-request timeouts. For a tiny app `http` is enough; for anything with auth, refresh tokens, logging, or error handling, `dio` saves a lot of glue code.

---

**2. What is Retrofit (in the Dart/Flutter context)?**

> A code-generation library (`retrofit` package) that turns an annotated abstract class into a fully-implemented API client on top of `dio`. You declare endpoints with `@GET`, `@POST`, etc., and `build_runner` generates the implementation. The benefit is type-safe, declarative API definitions instead of hand-written `dio.get(...)` calls scattered around. Comes from the Java/Square library of the same name.

---

**3. What is a `dio` Interceptor and what would you use it for?**

> An object with `onRequest`, `onResponse`, and `onError` hooks that runs in a chain for every request. Common uses: attaching the auth token, logging requests in debug builds, retrying on 5xx, and triggering a token refresh on 401. Each interceptor decides whether to pass control to the next via `handler.next(...)` or to short-circuit with `handler.resolve(...)` / `handler.reject(...)`.

---

**4. What is Mockoon and what is it useful for?**

> A free desktop app that lets you stand up a fake REST API in seconds — define routes, response bodies, status codes, latency, and templating with no backend. The Flutter app points its base URL at `http://localhost:3000` (or whatever) and gets a controllable backend. Useful when the real API isn't ready, when you need to reproduce edge cases (slow responses, 500s, malformed JSON), or for offline development.

---

**5. What is a Golden test in Flutter?**

> A widget test that renders a widget and compares the output against a reference image (the "golden file") stored in the repo. If the rendered pixels don't match, the test fails. Run with `flutter test --update-goldens` to refresh the reference. Used to catch unintended visual regressions in widgets that are hard to assert on with finders alone — custom paints, charts, complex layouts.

---

## Intermediate

**6. How do you implement a refresh-token flow with `dio`?**

> Add an `Interceptor` to the `Dio` instance:
> 1. `onRequest` — attach the access token from `TokenStorage` to the `Authorization` header.
> 2. `onError` — if the response is `401` and we haven't already retried, call the refresh endpoint, store the new tokens, retry the original request once, and return its result.
> 3. Concurrency control — if multiple requests fail with `401` simultaneously, only run the refresh once and queue the others until the new token is available. A `Completer<void>` or a `Future` cached on the interceptor handles this.
> 4. If the refresh itself fails, clear the session and navigate to login.

---

**7. Why is it bad to retry on 401 without concurrency control?**

> If the user has five requests in flight when the access token expires, all five hit `401` at once. Without coordination, each interceptor will independently call `refresh()`, which means five refresh calls — and the backend usually invalidates the previous refresh token when issuing a new one, so four of those refreshes will fail and you'll log the user out for nothing. Use a single shared `Future<void> _refreshing` that all retrying requests `await`.

---

**8. How do you mock an API in widget tests?**

> Three layers, depending on how deep you go:
> - **Inject a fake repository** into the BLoC and assert state transitions. Simplest, what `bloc_test` is built around.
> - **Inject a fake datasource** that returns fixtures. Tests the repository's mapping/cache logic.
> - **Inject a fake `Dio` client** with a `MockAdapter`. Tests the actual JSON parsing.
> Pick the highest layer that gives you confidence — going deeper means more setup and more coupling between test and implementation.

---

**9. When would you use a Golden test instead of a finder-based test?**

> When the assertion is "does this look right" and not "is this text there". Charts, gradients, custom `CustomPainter`s, complex `Stack`s, screens with many widgets where you'd otherwise need 30 finders. Don't golden-test text — finders are clearer. Goldens are also platform-sensitive: a font rendering tweak between Flutter versions can break them, so prefer them for components that have test-only fonts loaded.

---

## Advanced

**10. How do you implement an offline queue for POST/PUT requests with conflict resolution?**

> The shape of the solution:
> 1. Persist outgoing mutations in a local queue (Hive, sqflite, Drift) with a stable client ID, the operation, the payload, and a timestamp.
> 2. A background worker reads the queue when connectivity is available (`connectivity_plus`) and replays each request in order.
> 3. On success, mark the entry as synced and remove it.
> 4. On `409 Conflict`, the server returns its current version of the resource. The client decides:
>    - **Last-write-wins** — overwrite with our version (simple, dangerous).
>    - **Server-wins** — discard our local change.
>    - **Merge** — present a UI that lets the user resolve.
>    - **CRDT / vector clock** — for collaborative apps (Notion, Linear), but heavy.
> 5. Every entry needs a retry policy with exponential backoff to avoid hammering the server.

---

**11. How do you handle request cancellation when a user navigates away?**

> `dio` provides `CancelToken`. Pass one per request from the BLoC, and call `token.cancel('reason')` in the BLoC's `close()`/`dispose`. The interceptor sees the cancellation and aborts the underlying socket. Without this, a slow request started on screen A can finish and emit state into a BLoC that the user has already left, sometimes triggering the "setState/emit after close" assertion.

---

**12. When does `flutter test` not catch a regression that production hits?**

> Three classic gaps:
> - **Network is mocked**, so real timing/error shapes never appear in tests. Solve with integration tests using `patrol` or with contract tests against a Mockoon snapshot of the real API.
> - **Platform channels are mocked**, so a native crash (camera, biometrics) never appears. Solve with platform-specific integration tests on real devices.
> - **`flutter test` runs in a fake clock and a fake renderer**, so animation frames, fonts, and image decoding behave differently. Goldens partially cover this; integration tests cover it fully.
