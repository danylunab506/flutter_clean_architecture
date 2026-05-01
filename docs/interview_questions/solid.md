# SOLID Principles

Five object-oriented design principles. They are not Flutter-specific, but every "explain your architecture" question lands here sooner or later.

---

## Basic

**1. What does SOLID stand for?**

> S — Single Responsibility, O — Open/Closed, L — Liskov Substitution, I — Interface Segregation, D — Dependency Inversion. They are five guidelines from Robert C. Martin to write code that's easy to extend without breaking existing behavior.

---

**2. Explain the Single Responsibility Principle.**

> A class should have one reason to change. If a class loads JSON, parses it, caches it and renders it, four different requirements can force you to modify it. Splitting those into a `Datasource`, a `Repository`, a `UseCase` and a `Widget` means each one changes for one reason. In this project, `TeamMemberLocalDatasourceImpl` only loads and parses JSON — it does not cache, route or render.

---

**3. Explain the Open/Closed Principle.**

> A class should be open for extension but closed for modification. You should be able to add new behavior without editing existing code. The classic Flutter example is a repository that depends on an abstract `Datasource` interface — switching from a local datasource to a remote one means writing a new class, not modifying the repository.

---

**4. Explain Liskov Substitution.**

> A subclass must be usable wherever the parent class is used, without breaking the caller's expectations. If `TeamMemberRepositoryImpl implements TeamMemberRepository`, the BLoC should not care which implementation it gets — return types, exceptions and side effects must match the contract. A subclass that throws where the base didn't, or returns a narrower type, violates LSP.

---

**5. Explain Interface Segregation.**

> Don't force a client to depend on methods it doesn't use. Better to have several small interfaces than one fat one. Dart doesn't have an `interface` keyword — every class is an implicit interface — so in practice this means: if a use case only needs `getTeamMembers`, don't make it depend on a `TeamMemberRepository` that also exposes `removeTeamMember`, `addTeamMember`, etc. when the codebase grows.

---

**6. Explain Dependency Inversion.**

> High-level modules should not depend on low-level modules — both should depend on abstractions. The BLoC should not import `TeamMemberLocalDatasourceImpl`; it should depend on `TeamMemberRepository` (an abstract class). The wiring of the concrete implementation happens in the DI module. That's why `core/di/features/team_members_module.dart` exists.

---

## Intermediate

**7. What's the difference between Dependency Inversion and Dependency Injection?**

> Dependency Inversion is the *principle* — depend on abstractions. Dependency Injection is one *technique* to achieve it — passing dependencies in instead of `new`-ing them inside a class. You can inject a concrete class and still violate DIP if the consumer is typed against that concrete class. The interesting part is the type, not the constructor argument.

---

**8. Give a Flutter example where the Open/Closed Principle is violated.**

> A widget that switches on an enum to choose what to render: `if (type == A) AWidget() else if (type == B) BWidget() ...`. Every new variant means editing the widget. A polymorphic version — each type implements `Widget build()` itself — adds new types by creating new classes. Same pattern applies to BLoC events: handling them with a `switch` on event type vs. registering handlers with `on<Event>()`.

---

**9. How does Clean Architecture map to SOLID?**

> The dependency rule (outer layers depend on inner ones, never the reverse) is Dependency Inversion at architecture scale. Each layer's single concern (entities, business rules, presentation) is Single Responsibility at module scale. The fact that you can swap a datasource without changing the use case is Open/Closed. Layers exist precisely so each principle has a place to live.

---

## Advanced

**10. SOLID has been criticized as outdated. What's the steel-man for the criticism?**

> The principles were formulated for static-OO codebases (Java, C++) before generics, sum types, and functional patterns became mainstream. SRP is vague — "one reason to change" depends on who's asking. ISP matters less in languages like Dart where every class is its own interface. LSP is a special case of contract-respecting subtyping, which most modern type systems enforce. The defensible core is "depend on abstractions and keep responsibilities small"; the ceremony around it (one interface per class, layers for layers' sake) is the part that ages badly. Use them as a checklist, not as law.

---

**11. When does adding an abstraction (DIP) hurt more than it helps?**

> When there is exactly one implementation that will ever exist, and it's not crossing a layer boundary. An abstract `EmailValidator` with a single `EmailValidatorImpl` and no test seam adds a file and indirection for nothing. Add the abstraction when you cross a boundary (data ↔ domain, infra ↔ logic), when you need to mock for tests, or when you genuinely have multiple implementations. Otherwise it's premature.
