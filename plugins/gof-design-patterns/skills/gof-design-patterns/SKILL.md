---
name: "gof-design-patterns"
description: "Use when designing, generating, writing, refactoring or reviewing code in any language, new or existing projects. Picks the right Gang of Four design pattern (Strategy, Factory, Observer, Adapter, State, Builder, Decorator, Command, etc.) for the scenario and flags pattern misuse."
---

# Gang of Four Design Patterns: When to Use What

This skill helps you pick the right GoF pattern (out of the 23 classic ones) for a real design problem, apply it in the target language's own style, and avoid adding patterns where they don't help. It covers three situations: generating new code from a request, refactoring existing code, and reviewing code.

## Core rule: problem first, pattern second

Never start from "which pattern can I use?" Start from the design pressure you see, either in the request (when generating code) or in the code (when refactoring or reviewing). Only use a pattern when it removes a real problem: duplication, rigid conditionals, tight coupling, change that ripples across many files, or a variation the request explicitly asks for. If a plain function, a dictionary or one `if` statement solves it, use that instead.

## Workflow

1. **Name the pressure.** What changes, or will soon change? What is painful right now? Examples: "the request says more payment types are coming", "a new payment type means editing five files", "this class has a 200-line switch on status".
2. **Check the simplest fix.** A function, a parameter, a lookup table or a small refactor. If that works, stop.
3. **Look up the pressure.** When generating code from a request, use the **Requirement Guide**. When working on existing code, use the **Code Signal Guide**. Get candidate patterns.
4. **Rule out look-alikes** with the Commonly Confused section.
5. **Apply the project rules** in "New vs. existing projects".
6. **Implement it in the language's own style** (see Language Idioms). Many patterns shrink to a few lines in modern languages.
7. **Name it.** Use pattern vocabulary in class names or a short comment (`PaymentStrategy`, `OrderState`, `// Adapter for legacy billing API`) so the next reader knows what's going on.
8. **Run the Final Checklist.**

## Requirement Guide: what the request says → pattern

Use this when generating new code. Match the wording or intent of the user's request.

| The request says something like... | Consider |
|---|---|
| "support X, Y and Z, and more later", "switchable", "configurable algorithm", "pluggable provider" | **Strategy** |
| "statuses", "workflow", "lifecycle", "goes from A to B to C", "can be cancelled at any stage" | **State** |
| "undo/redo", "history", "replay", "queue these actions", "schedule jobs", "macro" | **Command** (plus **Memento** for state snapshots) |
| "save point", "checkpoint", "restore previous version", "rollback" | **Memento** |
| "notify when", "subscribe", "react to changes", "send email and SMS when X happens", "event" | **Observer** |
| "integrate this third-party / legacy / external API", "wrap this SDK" | **Adapter** |
| "simple API over this complex subsystem", "one call that does all the setup" | **Facade** |
| "lazy load", "load only when opened", "cache results", "check permissions before access", "remote service client" | **Proxy** |
| "optional add-ons", "toppings", "combine features like logging + retries + compression" | **Decorator** |
| "approval levels", "escalate", "middleware", "pipeline of checks/validators", "first handler that can deal with it" | **Chain of Responsibility** |
| "nested", "tree", "folders and files", "menus with submenus", "groups of groups" | **Composite** |
| "themes", "support multiple platforms/vendors where all parts must match" | **Abstract Factory** |
| "create the right type based on config/input", "plugins decide what they create" | **Factory Method** |
| "many optional settings", "step-by-step configuration", "fluent API", "immutable config object" | **Builder** |
| "clone", "copy from a template/preset", "duplicate with small changes" | **Prototype** |
| "independently vary X and Y" (e.g., shapes × renderers, notifications × channels) | **Bridge** |
| "components coordinate with each other", "chat room", "dialog where fields affect each other" | **Mediator** |
| "custom collection", "traverse/stream through items lazily" | **Iterator** |
| "add new operations/exports/analyses over a fixed set of node types" | **Visitor** |
| "same process, different details per type", "standard steps with custom hooks" | **Template Method** |
| "millions of similar objects", "memory is a problem" (measured) | **Flyweight** |
| "small rule/filter/expression language" | **Interpreter** |
| "exactly one shared instance" | **Singleton**, but prefer one instance injected via DI (see Warnings) |

If the request is vague about future variation and the choice would significantly change the design, ask one short question (for example, "Will more payment providers be added?") or state the assumption you made.

## Code Signal Guide: what you see in code → pattern

Use this when refactoring or reviewing existing code.

| You see this problem | Consider |
|---|---|
| A big `if/switch` choosing between algorithms or behaviors | **Strategy** |
| A big `if/switch` on an object's status, where behavior changes with status | **State** |
| Callers need to know concrete classes in order to create objects | **Factory Method** |
| You must create matching *families* of objects (all-Windows or all-Mac widgets) | **Abstract Factory** |
| A constructor with many optional params, or a multi-step setup | **Builder** |
| Creating an object is expensive, and copying a configured one is cheaper | **Prototype** |
| You truly need exactly one shared instance (and DI isn't available) | **Singleton** (be careful: see warnings) |
| A third-party or legacy interface doesn't match what your code expects | **Adapter** |
| Two dimensions vary independently (shape × renderer) and subclasses multiply | **Bridge** |
| A tree where leaves and groups should be treated the same | **Composite** |
| Adding optional features in combinations without a subclass explosion | **Decorator** |
| Clients have to coordinate many subsystem classes for one task | **Facade** |
| Huge numbers of similar objects use too much memory | **Flyweight** |
| You need lazy loading, access control, caching, logging or remote access in front of an object | **Proxy** |
| Several handlers might process a request, and the sender shouldn't care which | **Chain of Responsibility** |
| You need undo/redo, queuing, scheduling or logging of operations | **Command** |
| You need to evaluate a small, stable grammar or rule language | **Interpreter** |
| Clients must traverse a collection without knowing its structure | **Iterator** |
| Many objects talk to each other directly and it has become a tangle | **Mediator** |
| You need to snapshot or restore state without exposing internals | **Memento** |
| Many dependents must react when one object changes | **Observer** |
| Several classes share an algorithm skeleton that differs in a few steps | **Template Method** |
| You keep adding new operations over a *stable* set of node types (ASTs) | **Visitor** |

## New vs. existing projects

### Existing projects

- **Follow existing conventions first.** Before adding a pattern, search the codebase for how it already solves the same kind of problem: its own event bus, DI container, base classes, plugin registry, error-handling style. Reuse those. Don't add a textbook version next to the project's own.
- **Match the project's style.** If the codebase uses functions over classes, or a specific naming scheme (`*Handler`, `*Service`), keep using it.
- **Refactor in small, safe steps.** Make sure tests cover the behavior first, and add characterization tests if they don't. Then introduce the pattern step by step (for example, extract one strategy, run the tests, move the next one) instead of rewriting the module at once.
- **Keep the change scoped.** Apply the pattern where the pain is. Don't convert unrelated code to the new pattern in the same change unless asked.
- **Explain the change.** In the summary or PR description, name the pattern, the problem it solved, and what's now easier (for example, "adding a new provider now needs one new class and no edits elsewhere").

### New projects

- **Use the request as the signal.** There's little code to read, so the Requirement Guide is the main tool. Variations the user names explicitly ("UPI, cards, wallets, and more later") justify a pattern from the start.
- **Don't speculate.** If the request doesn't mention variation, start with the simplest design. A clean function or class is easy to refactor into a pattern later.
- **Ask when it matters.** If one answer (for example, "will there be more providers?") would change the structure, ask once or state the assumption.
- **Set conventions early.** Choosing one approach to events, object creation and dependency injection up front keeps later pattern use consistent.

## Pattern catalog

Each entry lists: Intent · Use when · Avoid when · Signal in code.

### Creational

**Singleton**: one instance, global access point.
- Use when: exactly one instance is truly required (hardware handle, process-wide registry) and dependency injection isn't an option.
- Avoid when: it's only a convenience. It hides dependencies, hurts testability, and causes problems with concurrency. Prefer creating one instance and injecting it.
- Signal: `getInstance()` scattered everywhere is a warning sign.

**Factory Method**: a subclass or method decides which concrete class to create.
- Use when: a framework or base class must create objects whose exact type is decided by subclasses or configuration.
- Avoid when: there's only one concrete type. A constructor is fine.
- Signal: `new ConcreteX()` mixed into business logic, guarded by type checks.

**Abstract Factory**: an interface for creating families of related objects.
- Use when: products must be consistent with each other (theme, platform, database vendor).
- Avoid when: there's only one family, or the products are unrelated.
- Signal: parallel `if (platform == ...)` checks in many creation sites.

**Builder**: separate how a complex object is built from how it's represented.
- Use when: there are many optional parts, construction is step-by-step, or you want an immutable result and readable construction.
- Avoid when: there are only a few params. Named or default arguments are enough.
- Signal: telescoping constructors, or `new X(null, null, true, 0, null)`.

**Prototype**: create objects by cloning a template.
- Use when: construction is costly or complex, and many variants differ slightly from a preset.
- Avoid when: objects are cheap to build. Also watch deep vs. shallow copy bugs.
- Signal: repeated, costly setup that produces near-identical objects.

### Structural

**Adapter**: convert one interface into another that clients expect.
- Use when: integrating third-party, legacy or external APIs behind your own interface.
- Avoid when: you control both sides. Just change the interface.
- Signal: conversion code duplicated at every call site of an external API.

**Bridge**: decouple an abstraction from its implementation.
- Use when: two independent dimensions would otherwise produce an M×N set of subclasses.
- Avoid when: only one dimension varies.
- Signal: class names like `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare`.

**Composite**: tree structures where parts and wholes share one interface.
- Use when: menus, file systems, org charts, UI trees, nested expressions.
- Avoid when: the structure is flat.
- Signal: `if (node is Group) loop children else handle leaf` repeated in many places.

**Decorator**: wrap an object to add behavior at runtime while keeping the same interface.
- Use when: features combine freely (buffering + compression + encryption).
- Avoid when: there's a fixed, small set of combinations, or the order of wrapping becomes confusing.
- Signal: subclass explosion like `EncryptedCompressedBufferedStream`.

**Facade**: one simplified entry point to a subsystem.
- Use when: clients repeat the same multi-step choreography across several classes.
- Avoid when: it turns into a god object that hides everything.
- Signal: the same 6-call sequence copy-pasted in several places.

**Flyweight**: share intrinsic state among many objects.
- Use when: you have huge counts of similar objects (glyphs, particles, map tiles) and memory is measured to be a problem.
- Avoid when: object counts are modest. Don't add it before measuring.
- Signal: memory profiles dominated by duplicate immutable data.

**Proxy**: a surrogate that controls access to a real object.
- Use when: lazy init (virtual proxy), permission checks (protection proxy), remote calls (remote proxy), or caching/logging.
- Avoid when: it adds behavior the client should know about. That's a Decorator.
- Signal: costly or remote objects created eagerly, or access checks scattered around.

### Behavioral

**Chain of Responsibility**: pass a request along handlers until one handles it.
- Use when: middleware pipelines, approval levels, event bubbling, validation chains.
- Avoid when: exactly one handler is always known. Also make sure an unhandled request doesn't get silently dropped.
- Signal: a long `if/else if` deciding who handles a request.

**Command**: encapsulate a request as an object.
- Use when: you need undo/redo, job queues, macros, transactional logs, or UI actions decoupled from the code that receives them.
- Avoid when: a callback is enough and there's no undo, queue or log.
- Signal: an undo feature that's hard to add because operations are just inline calls.

**Interpreter**: represent a grammar as classes and evaluate it.
- Use when: the grammar is small, stable and simple (filters, rule expressions).
- Avoid when: the grammar is complex or performance-critical. Use a parser generator or an existing library.
- Signal: string parsing of a mini-language mixed into business code.

**Iterator**: sequential access without exposing internal structure.
- Use when: you have custom collections or lazy/streaming traversal.
- Avoid when: the language's built-in iteration already covers it (it usually does).
- Signal: callers reaching into `.nodes[i].next` internals.

**Mediator**: central object coordinates interactions between peers.
- Use when: many-to-many communication between components (UI dialogs, chat rooms, workflow coordination).
- Avoid when: the mediator would become a god object. Split it by concern.
- Signal: every component holds references to most other components.

**Memento**: capture and restore internal state while keeping encapsulation.
- Use when: undo, checkpoints, rollback, editor history.
- Avoid when: the state is huge (consider diffs or Command-based undo instead).
- Signal: other classes reading private fields so they can save and restore them.

**Observer**: one-to-many dependency, where dependents get notified of changes.
- Use when: events, reactive UIs, domain events, pub/sub inside a process.
- Avoid when: update order matters a lot or cascades become hard to trace. Always provide unsubscribe, to avoid leaks.
- Signal: an object manually calling `a.refresh(); b.refresh(); c.refresh();` after every change.

**State**: behavior changes with internal state; each state is its own object.
- Use when: there are clear states with different behavior and transitions (orders, connections, documents, game AI).
- Avoid when: there are only two states with trivial differences.
- Signal: the same `switch (status)` repeated across many methods.

**Strategy**: a family of interchangeable algorithms.
- Use when: you choose an algorithm at runtime (pricing, sorting, compression, payment, retry policy).
- Avoid when: there's only one algorithm, or the choice never changes.
- Signal: an `if (type == ...)` switch that picks between computations.

**Template Method**: base class fixes the algorithm skeleton; subclasses override steps.
- Use when: several classes share most of an algorithm's flow and differ in a few hooks.
- Avoid when: inheritance is already deep. Prefer Strategy (composition).
- Signal: copy-pasted methods that differ in two or three lines.

**Visitor**: add operations over an object structure without changing the node classes.
- Use when: node types are stable but operations keep growing (compilers, AST analysis, exporters).
- Avoid when: node types change often. Every new node breaks every visitor.
- Signal: `if (node instanceof X) ... else if (node instanceof Y)` repeated in each operation.

## Commonly confused patterns

- **Adapter vs Facade vs Proxy vs Decorator**: Adapter *changes* the interface. Facade *simplifies* many interfaces into one. Proxy keeps the *same* interface and *controls access*. Decorator keeps the *same* interface and *adds behavior*.
- **Strategy vs State**: Strategy is chosen by the client and usually stays fixed. State changes itself as the object transitions, and the client doesn't pick it.
- **Strategy vs Template Method**: both vary steps of an algorithm. Strategy uses composition (swappable at runtime). Template Method uses inheritance (fixed at compile time). Prefer Strategy unless the skeleton really must be enforced.
- **Factory Method vs Abstract Factory vs Builder**: Factory Method creates one product through subclassing. Abstract Factory creates a consistent family of products. Builder assembles one complex product step by step.
- **Command vs Strategy**: Command packages *what to do* (often with undo or queuing). Strategy packages *how to do* something.
- **Observer vs Mediator**: Observer broadcasts changes to subscribers it doesn't know. Mediator actively coordinates known peers.
- **Composite vs Decorator**: both use recursive composition. Composite aggregates *many* children. Decorator wraps exactly *one* object and adds to it.
- **Memento vs Command for undo**: Memento stores state snapshots. Command stores reversible operations. Pick based on state size and how easily operations can be reversed.

## Language idioms: implement the lightest version

### General

- **First-class functions** (Python, JS/TS, Kotlin, Swift, Go, Rust closures, modern Java/C#): Strategy, Command and Template Method hooks are often just functions or lambdas passed in. Don't build interface hierarchies for single-method behavior.
- **Iterator**: use built-ins (`for...of`, generators, `yield`, `Iterable`/`IEnumerable`, Rust `Iterator`, Go `range`/`iter.Seq`) instead of hand-written iterator classes.
- **Singleton**: a module-level instance (Python, JS) or a DI-container singleton scope beats a hand-rolled `getInstance()`.
- **Builder**: named or default arguments (Python, Kotlin, C#) or object literals (JS/TS) often remove the need for one. Use Builder for validation, immutability or multi-step construction.
- **Observer**: use the platform's event system (EventEmitter, signals, RxJS, `INotifyPropertyChanged`, Kotlin Flow) before writing your own.
- **Decorator**: Python `@decorator` syntax wraps *functions*. It isn't the same thing as the GoF object Decorator, though the idea is related.
- **Visitor**: in languages with sealed types and pattern matching (Kotlin, Scala, Rust, modern Java/C#, TS discriminated unions), an exhaustive `match`/`when`/`switch` often replaces Visitor.
- **Prototype**: use the language's copy mechanisms (`copy.deepcopy`, `structuredClone`, `clone()`, data-class `copy()`) and be explicit about deep vs shallow copies.

### Go

- No inheritance. **Template Method** becomes a struct that takes a small interface or function fields for the varying steps. Don't fake inheritance with struct embedding plus "overrides".
- Keep interfaces small and define them where they're *consumed*. **Strategy**, **Adapter** and **Proxy** are usually a one- or two-method interface.
- **Builder**: prefer functional options (`func WithTimeout(d time.Duration) Option`) or a plain config struct.
- **Observer / Mediator**: channels and goroutines, or a slice of callback funcs. Always handle unsubscribing and closing channels, and use `context.Context` for cancellation.
- **Singleton**: `sync.Once` if you need lazy init, but prefer passing the dependency explicitly.
- **Decorator / Chain of Responsibility**: the `func(http.Handler) http.Handler` middleware style is the idiomatic form.
- **State**: an interface per state, or a simple `switch` on a typed constant when the states are few.

### Rust

- Traits replace interfaces. Choose generics (`impl Trait`, static dispatch) when the type is known at compile time, and `Box<dyn Trait>` when it must vary at runtime.
- **State** and **Visitor**: an `enum` with exhaustive `match` is usually better than trait objects. The typestate pattern (a distinct type per state, consumed on each transition) gives compile-time-checked **State**.
- **Observer / Mediator**: avoid webs of `Rc<RefCell<...>>` that fight the borrow checker. Prefer channels (`std::sync::mpsc`, `tokio::sync`), callbacks stored as `Box<dyn Fn>`, or an event queue processed in one place.
- **Builder**: very common and idiomatic (consuming `self` methods returning `Self`, ending with `build()` that returns `Result`).
- **Decorator / Proxy**: a wrapper struct implementing the same trait, often generic over the inner type (like `BufReader<R: Read>`).
- **Singleton**: `std::sync::OnceLock` or `LazyLock` for true globals. Otherwise pass the value down.
- **Prototype**: `#[derive(Clone)]`.
- **Iterator**: implement the `Iterator` trait and use adapter chains.

### C

- No objects. Emulate interfaces with a struct of function pointers (a "vtable") plus a `void *` context, or an "ops" struct like the Linux kernel's `file_operations`.
- **Strategy / Command / Observer**: function pointers plus a context pointer. Observer is an array or linked list of callback + context pairs.
- **Decorator / Proxy / Adapter**: a wrapper struct that holds the inner object and the same ops table. Document clearly **who owns and frees** the inner object.
- **Factory / Builder**: `create`/`destroy` function pairs that hide the struct layout (opaque pointers in headers). Return error codes, and never leave half-built objects behind.
- **State**: a function-pointer state table or a `switch` on an enum. Both are idiomatic.
- Memory ownership, lifetimes and error paths matter more than pattern purity. Keep it simple.

### Functional languages (Haskell, Elixir, Clojure, F#, Elm, OCaml)

- Most GoF patterns turn into ordinary language features: Strategy and Command are functions, Visitor and Interpreter are algebraic data types with pattern matching, Memento is free with immutable data, Observer is message passing (Elixir processes) or streams.
- Apply the core rule and workflow, but don't force class-based structures into these languages.

## Warnings

- **Pattern-itis**: adding patterns "for future flexibility" (YAGNI). Add one when the request names the variation, or when the second or third variation actually shows up, not before.
- **Singleton abuse**: global mutable state in disguise. Prefer dependency injection.
- **God Facade / God Mediator**: the central object soaks up all the logic. Keep it thin.
- **Deep inheritance from Template Method**: switch to Strategy/composition.
- **Visitor on volatile hierarchies**: every new node type forces changes to every visitor.
- **Observer leaks**: listeners never unsubscribed. Unexpected cascading updates.
- **Parallel patterns in existing code**: adding a second event system, DI approach or factory style next to the one the project already uses.

## Final checklist

Before finishing code that introduces a pattern, confirm all of these:

- [ ] I can state the concrete problem it solves in one sentence, either from the request or from the code.
- [ ] A simpler construct (function, map, parameter) wouldn't solve it equally well.
- [ ] I ruled out the look-alike patterns.
- [ ] In an existing project: I reused the project's existing conventions and refactored in small, tested steps.
- [ ] The implementation uses the language's own idioms and isn't textbook boilerplate.
- [ ] Names or comments reveal the pattern to future readers.
- [ ] It's testable: dependencies are injected, not fetched globally.
- [ ] When reviewing others' code, flag both missing patterns (painful conditionals, duplication) *and* unnecessary ones (single-implementation interfaces, speculative factories).