# BLoC and Dependency Injection (`get_it`)

The four BLoC widgets (`BlocBuilder`, `BlocListener`, `BlocConsumer`, `BlocSelector`) and the three `get_it` registration types (`registerSingleton`, `registerLazySingleton`, `registerFactory`).

---

## Basic — BLoC widgets

**1. What is `BlocBuilder` and when do you use it?**

> Rebuilds a widget every time the BLoC emits a new state. Used when the UI shape depends directly on the state — show a loading spinner, show a list, show an error widget. It exposes two key parameters: `builder` (returns the widget tree) and `buildWhen` (a predicate that decides whether this state change should trigger a rebuild).

---

**2. What is `BlocListener` and when do you use it?**

> Reacts to state changes *without* rebuilding any UI. Used for side effects: showing a `SnackBar`, navigating to another route, opening a dialog, triggering haptic feedback. It exposes `listener` and `listenWhen`. If you find yourself doing `if (state is X) Navigator.push(...)` inside a `BlocBuilder`, you should be using `BlocListener` instead.

---

**3. What is `BlocConsumer` and when do you use it?**

> The combination of `BlocBuilder` and `BlocListener`. Same widget reacts (listener) and rebuilds (builder) on the same state stream. Use it only when both are needed for the same widget — otherwise prefer the specialized widgets. In this project, `MembersErrorConsumer` uses it because the error state both shows a snackbar (side effect) and replaces the body with an error view (rebuild).

---

**4. What is `BlocSelector` and when do you use it?**

> Subscribes to a derived value extracted from the state, and rebuilds only when that derived value changes. `BlocBuilder` rebuilds for every state change unless you write `buildWhen` manually; `BlocSelector` makes the comparison automatic. Used when the widget cares about *one field* of a complex state — for example, a badge that shows the member count, not the full list.

---

**5. What's the difference between `buildWhen` and `listenWhen`?**

> `buildWhen` is a predicate `(previous, current) => bool` for `BlocBuilder` and `BlocConsumer`. Returning `false` skips the rebuild. `listenWhen` is the same predicate for `BlocListener` and `BlocConsumer`. Returning `false` skips the listener call. Both are used to filter noise — for example, "only rebuild when the member count actually changes" or "only show a snackbar on error states".

---

## Basic — `get_it`

**6. What is dependency injection and why use it?**

> A pattern where a class receives the objects it needs from outside instead of constructing them inside. The benefit is testability and decoupling: the BLoC doesn't know which `TeamMemberRepository` implementation it gets, so in tests you pass a fake. In Flutter the most common DI tools are `get_it` (service locator) and `provider` / `riverpod` (constructor / inherited).

---

**7. What's the difference between `registerSingleton`, `registerLazySingleton`, and `registerFactory` in `get_it`?**

> - `registerSingleton<T>(instance)` — instance is created **at registration time** and shared. One instance for the whole app.
> - `registerLazySingleton<T>(() => instance)` — instance is created **the first time you `get<T>()`** and shared after that. One instance for the whole app, deferred.
> - `registerFactory<T>(() => instance)` — a **new instance every time** you `get<T>()`. Used for short-lived objects like BLoCs that should not be shared across screens.

---

**8. When would you use each of the three?**

> `registerSingleton` for things that must exist *eagerly* — for example a logger or analytics client that should start before any code uses it. `registerLazySingleton` for shared services with non-trivial setup cost (Dio client, repositories, datasources) — same single-instance behavior, but you don't pay for them until something asks. `registerFactory` for stateful objects that should be reset per screen — most BLoCs fit here, otherwise navigating back to a screen would show stale state from the previous visit.

---

## Intermediate

**9. Why does this project register repositories as `LazySingleton` but BLoCs as `Factory`?**

> Repositories are stateless and expensive to construct (they pull in a Dio client, a datasource, possibly a cache). Sharing one instance across the app is cheap and correct. BLoCs are stateful and tied to a screen — if you reuse the same `TeamMembersBloc` across two visits to the screen, the second visit sees the first visit's state. Registering BLoCs as `Factory` ensures each `BlocProvider` gets a fresh instance.

---

**10. What's the trade-off between BLoC and Cubit?**

> A `Bloc` takes events and emits states; transitions are explicit and named. A `Cubit` takes method calls and emits states directly. Cubit is shorter, less boilerplate, and easier to read. BLoC is more verbose but the event log is invaluable for debugging — `BlocObserver` shows you exactly which event triggered which state, which is hard to reconstruct with Cubit. Use Cubit when transitions are simple; use BLoC when you have a real state machine or analytics needs to track every interaction.

---

**11. How do you test a BLoC?**

> With the `bloc_test` package. You provide an initial state, mock the dependencies, dispatch an event, and assert the sequence of states emitted. Example:
> ```dart
> blocTest<TeamMembersBloc, TeamMembersState>(
>   'emits [Loading, Loaded] when GetTeamMembers succeeds',
>   build: () {
>     when(() => useCase()).thenAnswer((_) async => members);
>     return TeamMembersBloc(useCase);
>   },
>   act: (bloc) => bloc.add(TeamMembersLoadRequested()),
>   expect: () => [TeamMembersLoading(), TeamMembersLoaded(members)],
> );
> ```
> The unit tests in `test/unit_testing/` follow this exact pattern.

---

**12. What's the trade-off of using `get_it` vs `Provider` / `Riverpod`?**

> `get_it` is a service locator — you ask for a dependency by type from a global registry. Pros: works without a `BuildContext`, decouples DI from the widget tree, easy to use from non-widget code (use cases, datasources). Cons: the dependency graph is implicit; if `getIt<X>()` is called somewhere, you can't know without searching. `Provider`/`Riverpod` make dependencies explicit through the widget tree (or a global container), which is better for traceability but couples DI to context. Many projects use both: `get_it` for repositories and use cases, `BlocProvider` for BLoCs.

---

## Advanced

**13. How do you avoid memory leaks when using BLoCs registered as singletons?**

> If a BLoC is shared across the app (rare, but happens for things like `AuthBloc`), it must `close()` only when the app exits, otherwise its `Stream` keeps emitting and subscribers keep being called. The right pattern is: register `AuthBloc` as `lazySingleton` if it really needs to be app-wide, and never wrap it in a `BlocProvider` that calls `close` on dispose. For all other BLoCs, register as `factory` and use `BlocProvider(create: (_) => getIt<X>())` so `BlocProvider` handles `close` for you.

---

**14. What is `BlocObserver` and when is it useful?**

> A global observer that receives every event, transition, change, and error from every BLoC in the app. Set with `Bloc.observer = MyObserver()` in `main`. Useful for logging, crash analytics, or feeding a debugger. The trap: if the observer logs synchronously and you have many BLoCs emitting often, it can become a bottleneck. Keep it cheap or batch.

---

**15. When does `BlocSelector` not save you anything compared to `BlocBuilder` + `buildWhen`?**

> When the selector function is not pure or returns a complex object. `BlocSelector` compares the returned value with `==`. If you select a `List<TeamMember>` instead of `int memberCount`, the comparison is reference equality (or `equatable` deep equality if implemented), and you'll rebuild every time a new list is emitted, even if the content is the same. Either select a primitive (count, id, status enum), or implement a proper equality on the selected type, or use `BlocBuilder` with an explicit `buildWhen`.
