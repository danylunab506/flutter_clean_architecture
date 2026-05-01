# Concurrency: Isolates, `compute()`, Zones

Dart's concurrency model is single-threaded with an event loop. To do real parallel work you need Isolates. Plus `Zone`, which is a less-asked but still relevant topic.

---

## Basic

**1. What is an Isolate?**

> An isolated execution context in Dart with its own memory, event loop, and microtask queue. Two isolates do not share variables — they communicate by passing messages through `SendPort` / `ReceivePort`. They're called "isolates" instead of "threads" precisely because of the no-shared-state property: there is no race condition because there is no shared mutable memory.

---

**2. What is `compute()` and how does it relate to Isolates?**

> `compute()` is a Flutter helper that spawns a one-shot isolate, runs a function on a piece of data, and returns the result. It's a convenience wrapper around `Isolate.spawn` for the common case "I have a CPU-bound function, run it off the UI thread once and give me the answer". Signature: `Future<R> compute<Q, R>(R Function(Q) callback, Q message)`. Both `Q` and `R` must be primitive types or types that can be sent across isolates (no closures, no `BuildContext`).

---

**3. When do you reach for `Isolate` instead of `compute()`?**

> When you need ongoing communication or a long-lived worker. `compute` is one input → one output. If you have a streaming source (downloading + parsing chunks of data, processing video frames, running a long algorithm with progress updates), you need a manual `Isolate.spawn` with two-way ports so the worker and the main isolate can keep talking. Long-lived isolates also avoid the cost of spawning every time.

---

**4. What is a `Zone` in Dart?**

> An execution context that wraps a piece of code and intercepts its async behavior — uncaught errors, `print` calls, timers. The most common use case is `runZonedGuarded` to catch unhandled exceptions in async code and forward them to a crash reporter. Less commonly, you can override `print` to add a prefix, or attach zone-local values that travel with the async chain.

---

## Intermediate

**5. Walk through a real-world Isolate use case.**

> Profile-photo upload during signup: the user picks several photos and the upload would otherwise block the signup flow. Move the upload to an isolate. The main isolate sends `{photos, accessToken}` over a `SendPort`; the worker uploads, posts progress messages back, and posts `{done: true}` when finished. The UI shows a small progress indicator and lets the user navigate while the upload runs. If the user kills the app, the isolate dies with it — for true reliability across app kills you need a platform-level background task (WorkManager / BGTaskScheduler), not just an isolate.

---

**6. Why can't you pass a `BuildContext` or a closure that captures one to an Isolate?**

> Isolates don't share heap memory. The message you send is *copied* (or transferred for `TransferableTypedData`). A `BuildContext` is tied to the element tree of its isolate — copying it to another isolate would point at memory that doesn't exist there. Closures that capture non-sendable references hit the same wall. Only sendable types cross: primitives, `String`, `List`/`Map` of sendable values, `SendPort`, `Uint8List`, and types that explicitly support transfer.

---

**7. What's the cost of spawning an isolate, and when does it not pay off?**

> Spawning an isolate costs tens of milliseconds (it sets up a new heap, event loop, and microtask queue). For tasks that take less than ~10ms, you've added more overhead than you saved. `compute` is profitable for parsing big JSON, image manipulation, encryption/decryption, and CPU-bound algorithms — not for "I want this to feel async" with cheap work. For the cheap case, `Future.microtask` or yielding to the event loop is enough.

---

**8. Use case for `runZonedGuarded`?**

> Catching async errors that escape every `try/catch` in your app and forwarding them to Crashlytics / Sentry:
> ```dart
> runZonedGuarded(() async {
>   await initApp();
>   runApp(MyApp());
> }, (error, stack) {
>   FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
> });
> ```
> Without it, an uncaught error in a `Future` you didn't await would crash the isolate silently. The `Zone` intercepts those.

---

## Advanced

**9. How do you implement a long-lived background isolate?**

> ```dart
> final receivePort = ReceivePort();
> final isolate = await Isolate.spawn(_worker, receivePort.sendPort);
> // First message from the worker is its own SendPort (handshake).
> final workerPort = await receivePort.first as SendPort;
> // Now both sides have ports; send messages back and forth.
> ```
> The worker function listens on its own `ReceivePort` for incoming jobs and replies on the main `SendPort`. To stop, you send a poison message ('done') and the worker calls `Isolate.exit(replyPort, result)` or kills itself. Wrap this in a class so consumers don't deal with ports — they call `worker.send(job)` and get back a `Future`.

---

**10. What's the difference between `Isolate.spawn` and `Isolate.run`?**

> Both run a function on a new isolate. `Isolate.run<R>(() => f())` (added in Dart 2.19) is the modern, ergonomic version: it spawns, runs, returns the result, and disposes the isolate, all in one call. It's basically a typed `compute`. `Isolate.spawn` is the lower-level primitive that gives you a `SendPort` and lets you keep the isolate alive for back-and-forth communication. Reach for `run` for fire-and-forget; reach for `spawn` for long-lived workers.

---

**11. Two isolates need to update the same database. How do you avoid corruption?**

> Don't share the connection. SQLite open in two processes is a known foot-gun on mobile. Options:
> - **One writer**: a single isolate owns the database. Other isolates send "do this write" messages over a port and get a result back. The DB is reduced to a single-writer queue, no contention.
> - **Use a thread-safe library**: `sqflite` is single-isolate; `drift` (formerly Moor) supports a "background isolate" mode where reads/writes are serialized through a single isolate behind the scenes.
> - **Locking**: cross-isolate locks via `package:synchronized` work but add latency and don't protect against the SQLite-level "database is locked" error.

---

**12. When does an isolate not actually run in parallel?**

> On Flutter Web, isolates compile to Web Workers if you opt in, but most code runs single-threaded by default. On native platforms, two isolates *can* run on different OS threads, but if you spawn dozens, the OS scheduler decides — they're not pinned. CPU-bound work scales best with a small worker pool (one per physical core). Spawning 100 isolates for 100 small jobs will be slower than running them serially.
