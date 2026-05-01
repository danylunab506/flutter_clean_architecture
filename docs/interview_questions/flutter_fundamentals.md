# Flutter Fundamentals

The widget lifecycle, the difference between Ephemeral and App State, and Dart generators (`sync*`/`async*`). These are the warm-up questions in almost every Flutter interview.

---

## Basic

**1. What is the difference between `StatelessWidget` and `StatefulWidget`?**

> `StatelessWidget` is built once from its constructor parameters and never changes during its lifetime. If anything has to change, the parent rebuilds it with new parameters. `StatefulWidget` has an associated `State` object that survives across rebuilds and can call `setState()` to trigger a rebuild with new internal data. Use stateful only when you have local state that the parent shouldn't own (animations, controllers, form fields).

---

**2. What does `createState()` do?**

> It is called by Flutter once when the `StatefulWidget` is inserted into the tree. It returns the `State` object that will hold the mutable data and the lifecycle methods. After this, Flutter owns the lifecycle and you don't call `createState()` yourself again — even if the widget is rebuilt many times, the same `State` instance is reused.

---

**3. What does `initState()` do?**

> It runs once, right after the `State` is created and before the first `build()`. It's where you do one-time setup: subscribing to a stream, creating a `TextEditingController`, kicking off an async load, dispatching a BLoC event. You cannot use `BuildContext` for things that need an ancestor (like `Theme.of(context)`) here — for that, use `didChangeDependencies()` instead.

---

**4. What does `build(BuildContext context)` do?**

> It returns the widget tree to render. It can run *many* times — every `setState`, every parent rebuild, every dependency change. It must be cheap and pure: no API calls, no `setState`, no controller mutations. Treat it as a function from current state to UI.

---

**5. What does `setState(fn)` do?**

> It synchronously runs `fn` to mutate state, then schedules a rebuild of this widget. The rebuild happens at the next frame, not immediately. Calling `setState` outside of `build` (e.g. in `initState` after a `Future`) is fine, but calling it after the widget is unmounted throws — which is why you usually guard with `if (mounted)`.

---

**6. What does `dispose()` do?**

> It runs once when the `State` is permanently removed from the tree. This is where you free resources: `controller.dispose()`, `streamSubscription.cancel()`, `animationController.dispose()`. Forgetting this is the most common source of memory leaks in Flutter — the controller keeps the widget tree alive long after it should be gone.

---

**7. What is the difference between Ephemeral State and App State?**

> Ephemeral State (also called UI state) is local to one widget and meaningless to the rest of the app: the current page in a `PageView`, whether a checkbox is checked, the text typed into a field that hasn't been submitted yet. App State is shared across multiple widgets or persists across screens: the logged-in user, the cart, the list of team members. Ephemeral state belongs in `setState`; app state belongs in BLoC, Provider, or another state-management solution.

---

## Intermediate

**8. What's the difference between `initState` and `didChangeDependencies`?**

> Both run before the first `build`, but `didChangeDependencies` *also* runs every time an `InheritedWidget` this `State` depends on changes — for example when the locale or theme changes upstream. It's the right place to read `Theme.of(context)`, subscribe to an inherited stream, or re-fetch data that depends on a route argument. `initState` runs once; `didChangeDependencies` can run many times.

---

**9. When does `build()` run more times than expected, and how do you debug it?**

> Common causes: a parent's `setState` rebuilding the entire subtree, missing `const` constructors, a `MediaQuery` change (rotation, keyboard) bubbling rebuilds down, or a `Provider`/`BlocBuilder` listening to a stream that emits too often. Debug it with `debugRepaintRainbowEnabled = true` (paints a different color on each repaint) or with the "Track widget rebuilds" toggle in DevTools, which highlights widgets that rebuild on each frame.

---

**10. What's the difference between `sync*` and `async*` generators?**

> `sync*` returns an `Iterable<T>` and produces values synchronously, on demand, via `yield`. There's no `await` inside. Use it when you'd otherwise build a list eagerly but only need each value once (lazy enumeration). `async*` returns a `Stream<T>` and produces values over time, with `await` between yields. Use it for reactive sources: paginated downloads, websocket events, search results.

---

**11. Why do you need to call `dispose` on controllers, and what happens if you don't?**

> Controllers like `TextEditingController`, `AnimationController`, `ScrollController`, and `StreamSubscription` hold references that prevent garbage collection of the widget and its state. If the route is popped but the controller is still subscribed, you keep memory allocated and may keep doing work (animation ticks, listener callbacks) on a screen the user can't see. Over time the app's memory grows and CPU spikes for no visible reason. The fix is one line of `dispose`.

---

## Advanced

**12. When would you choose `setState` over BLoC for app-wide state?**

> When the state truly is local. A toggle that controls a single dialog, a tap counter inside a card, an expanded/collapsed flag for an accordion item — none of those need a BLoC. `setState` is faster to write, easier to read, and trivial to remove. The cost of BLoC is a file, a state class, an event class, and a registration. Pay it when at least two widgets need to read or react to the value, or when you need testability of the state transitions.

---

**13. Explain the widget tree, element tree, and render tree.**

> The widget tree is the immutable description you write in `build()` — cheap to recreate. The element tree is mutable and persists across rebuilds — each `Element` holds the link between a widget and a render object, and Flutter reuses elements when widgets at the same position have the same `runtimeType` and `key`. The render tree is what actually paints — `RenderObject` instances that handle layout and painting. The reason `const` widgets are fast is that Flutter can compare them by identity and skip reconciliation entirely.

---

**14. Why does `Future.delayed(...).then(setState)` sometimes throw "setState called after dispose"?**

> If the user navigates away before the future completes, the `State` is disposed but your `then` callback still runs and calls `setState` on a dead state. Always guard with `if (!mounted) return;` before `setState` in any async continuation. With BLoC this is less common because the BLoC owns the lifecycle independently — but you still need to close the BLoC in `dispose()` or `BlocProvider` does it for you.
