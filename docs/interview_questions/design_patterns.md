# Design Patterns

The six patterns most often asked about in Flutter interviews: Facade, Decorator, Adapter, Singleton, Observer, State. The trick is showing where they already live in the framework you use every day.

---

## Basic

**1. What is the Facade pattern?**

> A class that hides a complex subsystem behind a simple interface. The caller talks to the facade and doesn't see the moving parts. In this project, `AuthRepository` would be a facade over `TokenStorage`, `Dio`, `RefreshTokenInterceptor` and the API client — the BLoC just calls `signIn()`.

---

**2. What is the Decorator pattern?**

> Wrap an object to add behavior without changing the original class. Same interface, extra responsibility. In Dart you see it any time you wrap a `Stream` with `.map()`, `.where()`, `.distinct()` — each call returns a new `Stream` that decorates the previous one. `Dio` interceptors are also decorators on top of the HTTP request flow.

---

**3. What is the Adapter pattern?**

> Translate one interface into another. You have an existing class with one shape, and a consumer that expects a different shape. The adapter sits in between and converts. Mappers between `data/schemes/` and `domain/entities/` are adapters — they translate the API/JSON shape into the entity the domain expects.

---

**4. What is the Singleton pattern?**

> A class with a single instance, accessible globally. In Flutter most "singletons" are not classic Java-style — they're entries in `get_it` registered as `registerSingleton` or `registerLazySingleton`. Same effect (one shared instance), but you can swap the registration for a fake in tests, which a true singleton makes hard.

---

**5. What is the Observer pattern?**

> An object (the *subject*) keeps a list of dependents (*observers*) and notifies them when its state changes. Flutter is Observer pattern end-to-end: `Stream`/`StreamSubscription`, `ChangeNotifier`/`addListener`, `ValueNotifier`, and the BLoC emit/subscribe model. Anything `BlocBuilder` does internally — listening to a stream of states and rebuilding — is Observer.

---

**6. What is the State pattern?**

> An object's behavior changes when its internal state changes, and the change is implemented by switching to a different state object instead of using `if/switch`. BLoC is essentially the State pattern: `TeamMembersInitial`, `TeamMembersLoading`, `TeamMembersLoaded`, `TeamMembersError` are all distinct classes, and the UI behavior depends on which one is active.

---

## Intermediate

**7. Decorator vs. Adapter vs. Facade — they all wrap something. What's the difference?**

> Decorator: same interface, extra behavior (`Stream` → `Stream`). Adapter: different interface, translation (`TeamMemberScheme` ↔ `TeamMember`). Facade: simpler interface, hides complexity (`AuthRepository` over multiple subsystems). The rule of thumb is: decorator adds, adapter translates, facade simplifies.

---

**8. Why is `get_it` better than a hand-rolled singleton?**

> A hand-rolled singleton has a private constructor and a `static instance` field, which makes it impossible to substitute in tests without reflection or hacks. `get_it` registers a *factory function*, so in tests you can `getIt.reset()` and re-register a fake before each test. You get the "one instance shared across the app" property without the "untestable" downside.

---

**9. How is the Observer pattern visible in BLoC?**

> The BLoC exposes a `Stream<State>`. Every `BlocBuilder`, `BlocListener`, `BlocSelector` registers a `StreamSubscription` on that stream — those are the observers. When `emit(newState)` is called, all subscribers are notified, decide whether to react (`buildWhen`/`listenWhen`), and the framework handles cleanup when widgets are disposed.

---

## Advanced

**10. When does the State pattern beat a `switch` over an enum?**

> When each state has its own data shape or behavior, not just a label. `TeamMembersLoaded` carries a `List<TeamMember>` and a count; `TeamMembersError` carries a `String message`. With an enum + flat fields, every consumer has to null-check or default the fields it doesn't use. With sealed-class states (or `equatable` + abstract base), the type system enforces "if you have a `Loaded`, you have a list". You also get exhaustive matching with `switch` in Dart 3+.

---

**11. Where does the Facade pattern stop being useful and start hiding bugs?**

> When the facade flattens errors. If `AuthRepository.signIn()` swallows network errors, parsing errors, and bad-credentials errors into a single `AuthException`, the UI can't distinguish "show retry" from "show 'wrong password'". A facade simplifies the *call*; it must not flatten the *outcome*. Either expose typed exceptions or a sealed result type so the caller can react appropriately.

---

**12. Are interceptors in `dio` decorators or middleware?**

> Both names point to the same idea, but with different conventions. As a *pattern*, they're decorators: each interceptor wraps the request/response and can transform or short-circuit it. In framework terminology they're called middleware because there's a chain of them and they run in order. Important difference: a classic decorator decorates a single object; `dio` interceptors form a pipeline, which is closer to Chain of Responsibility — every interceptor decides whether to pass control to the next.
