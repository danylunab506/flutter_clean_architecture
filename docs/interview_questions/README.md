# Interview Questions — Topic Index

Topic-based interview questions covering the concepts most often asked in Flutter interviews. Each file is self-contained and groups questions by difficulty (**Basic** → **Intermediate** → **Advanced**) so you can focus on the level that fits the role.

If you want **project-specific** questions (Clean Architecture decisions, why this BLoC widget, why a `_cache` in the repo, etc.), see the original [`../interview_questions.md`](../interview_questions.md) and [`../interview_questions_advanced.md`](../interview_questions_advanced.md) instead.

## Topics

| File | What's inside |
|---|---|
| [`solid.md`](solid.md) | SOLID principles (SRP, OCP, LSP, ISP, DIP) — definitions, Flutter examples, and where this project applies them |
| [`design_patterns.md`](design_patterns.md) | Facade, Decorator, Adapter, Singleton, Observer, State — what each one solves and how it shows up in Flutter / BLoC / `get_it` |
| [`flutter_fundamentals.md`](flutter_fundamentals.md) | `StatefulWidget` lifecycle (`createState`, `initState`, `build`, `setState`, `dispose`), Ephemeral vs App State, `sync*`/`async*` generators |
| [`bloc_and_di.md`](bloc_and_di.md) | `BlocBuilder` / `BlocListener` / `BlocConsumer` / `BlocSelector` differences, `buildWhen` / `listenWhen`, and `get_it` registration types (`registerSingleton`, `registerLazySingleton`, `registerFactory`) |
| [`networking_and_testing.md`](networking_and_testing.md) | `dio` vs `http`, Retrofit, interceptors, Mockoon, Golden tests, offline queue and conflict resolution |
| [`security.md`](security.md) | `flutter_secure_storage`, encryption at rest, SSL Pinning, code obfuscation, root/jailbreak detection, JWT structure and refresh-token flow |
| [`concurrency.md`](concurrency.md) | Isolates vs `compute()`, `SendPort`/`ReceivePort`, `Zone`, real-world background-upload example |
| [`performance.md`](performance.md) | Jank, the 16ms rule, UI thread vs Raster thread, `RepaintBoundary`, `ListView.builder`, image caching, DevTools |
| [`ai_integration.md`](ai_integration.md) | AI use cases in mobile apps: chatbots (OpenAI / Dialogflow), on-device vs cloud image recognition (TensorFlow Lite, Google Vision), recommendation systems |

## How to use this for an interview

1. **Skim the index above** and pick the topic you're weakest on.
2. Inside each file, **start with the Basic section** — those are the warm-up questions every interviewer opens with.
3. Move to **Intermediate** if you need to cover the kinds of questions asked at mid/senior level (trade-offs, "when would you not use X").
4. **Advanced** sections target staff/senior interviews where the interviewer goes into edge cases and architecture decisions.
5. Answers are intentionally short — they're the *minimum* you should be able to say out loud. Use them as a checklist, not a script.
