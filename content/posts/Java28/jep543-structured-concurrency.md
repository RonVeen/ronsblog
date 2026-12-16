---
title: "JEP 543: Structured Concurrency"
date: "2026-12-12"
draft: false
tags: ["Java", "Java 28", "JEP", "Concurrency", "structured concurrency", "Virtual Threads"]
series: ["Java 28"]
series_order: 80
cover:
   image: "/images/jep543-structured-concurrency.png"
   alt: "JEP 543: Structured Concurrency"
description: "Structured Concurrency is finally permanent in Java 28 after nine releases. Here is what changed since Java 19 and how the final API works."
---

I wrote one of the [first books]({{< relref "books.md#project-loom" >}}) available on Structured Concurrency, back in Java 19 when it was still an incubator module. Since then, a lot has changed. `fork()` used to return a `Future` before switching to `Subtask` in JDK 21. In JDK 25, the public constructors and subclasses like `ShutdownOnFailure` disappeared in favor of static `open()` factory methods and `Joiner`. In JDK 27, `join()` gained a type parameter for the exception it can throw.

With **JEP 543**, JDK 28 finalizes Structured Concurrency without further changes from JEP 533 in JDK 27. If you waited for the API to stop moving before learning it, the wait is over.

## The problem ExecutorService leaves you with

Virtual threads (JEP 444) made it cheap to dedicate a thread to every blocking I/O call. Managing what happens when a request fans out across multiple virtual threads is still awkward with `ExecutorService` and `Future`.

Suppose a server method submits `findUser()` and `fetchOrder()` to an executor and calls `get()` on both futures in sequence. If `fetchOrder()` fails in 15 milliseconds while `findUser()` takes two seconds, the caller stays blocked on `user.get()` until `findUser()` finishes before discovering the failure. If `findUser()` fails instead, `fetchOrder()` keeps running in the background unless you manually cancel it. Interrupting the caller thread does not automatically propagate to the subtasks either.

Thread dumps reflect the same lack of structure. Because `ExecutorService` lets any thread submit work and any thread with a `Future` reference call `get()`, the runtime has no record that `findUser()` and `fetchOrder()` belong to `handle()`. They show up on unrelated call stacks.

## Confining subtasks to a code block

Structured concurrency ties the lifetime of concurrent subtasks to a lexical block, the same way single-threaded method calls already work. If a task splits into concurrent subtasks, they all finish and return inside that block before execution moves on.

In `java.util.concurrent`, the core type is `StructuredTaskScope`. Here is the rewritten `handle()` method:

```java
Response handle() throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open()) {
        Subtask<String> user = scope.fork(() -> findUser());
        Subtask<Integer> order = scope.fork(() -> fetchOrder());

        scope.join();

        return new Response(user.get(), order.get());
    }
}
```

The thread that calls `open()` owns the scope. Each `fork()` starts a virtual thread by default and returns a `Subtask` rather than a `Future`. That distinction matters because `Subtask::get()` is meant to be called only after `join()` returns, when the subtask is already complete. Calling `get()` before joining throws an exception.

By default, `open()` cancels the remaining subtasks if any single subtask fails, and `join()` throws an `ExecutionException`. If the owner thread is interrupted before or during `join()`, the `try-with-resources` block cancels the scope and waits for all subtasks to terminate before exiting. No subtask outlives the block.

## Choosing a policy with Joiner

For other coordination patterns, you pass a `StructuredTaskScope.Joiner` to `StructuredTaskScope.open(joiner)`. The `Joiner` interface includes factory methods for common cases:

- `allSuccessfulOrThrow()` returns a `List<T>` once every subtask succeeds, cancelling the rest if any fails.
- `anySuccessfulOrThrow()` returns the first successful result and cancels the slower subtasks, useful when racing redundant services.
- `awaitAllSuccessfulOrThrow()` waits for all subtasks to succeed without building a combined list, which fits heterogeneous return types.
- `allUntil(Predicate<? super Subtask<T>>)` cancels the scope and returns all subtasks once every task finishes or the predicate returns `true` for a completed subtask.

The `anySuccessfulOrThrow()`, `allSuccessfulOrThrow()`, and `awaitAllSuccessfulOrThrow()` factories also have overloads taking a `Function` if you want `join()` to throw a domain exception instead of `ExecutionException`.

```java
<T> T race(Collection<Callable<T>> tasks)
        throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open(Joiner.<T>anySuccessfulOrThrow())) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}
```

Do not reuse a `Joiner` across scopes. Create a fresh instance for each `StructuredTaskScope`.

## Writing a custom Joiner

When the built-in policies are not enough, you can implement `Joiner<T, R, R_X>` directly. Here is the pattern from the JEP that collects successful results while ignoring failures:

```java
class CollectingJoiner<T> implements Joiner<T, List<T>, CompletionException> {

    private final Queue<T> results = new ConcurrentLinkedQueue<>();

    @Override
    public boolean onComplete(Subtask<T> subtask) {
        if (subtask.state() == Subtask.State.SUCCESS) {
            results.add(subtask.get());
        }
        return false;
    }

    @Override
    public List<T> result() {
        return List.copyOf(results);
    }

    @Override
    public List<T> timeout() {
        throw new CompletionException(new CancelledByTimeoutException());
    }
}
```

Because `onComplete` can be invoked concurrently by multiple subtask threads, any mutable state inside a custom `Joiner` has to be thread-safe. Returning `true` from `onComplete` (or `onFork`) tells the scope to cancel remaining work; returning `false` lets it keep running.

## Timeouts, naming, and observability

`StructuredTaskScope.open()` has overloads accepting a `UnaryOperator` to configure the scope with a name, a custom `ThreadFactory`, and a `Duration` timeout:

```java
<T> List<T> runConcurrently(Collection<Callable<T>> tasks,
                            ThreadFactory factory,
                            Duration timeout)
        throws ExecutionException, InterruptedException {
    try (var scope = StructuredTaskScope.open(
            Joiner.<T>allSuccessfulOrThrow(),
            cf -> cf.withThreadFactory(factory)
                    .withName("order-fanout")
                    .withTimeout(timeout))) {
        tasks.forEach(scope::fork);
        return scope.join();
    }
}
```

If the timeout expires before or during `join()`, the scope cancels any incomplete subtasks and invokes the joiner's `timeout()` method. For the built-in joiners, `join()` throws `ExecutionException` wrapping a `CancelledByTimeoutException`.

The runtime also records this hierarchy for debugging. Generating a JSON thread dump with `jcmd <pid> Thread.dump_to_file -format=json <file>` groups forked threads under their owning `StructuredTaskScope`, along with its configured name and parent scope reference. Subtasks forked in a scope also inherit any `ScopedValue` bindings (JEP 506) from the owner thread automatically.

## Things to watch out for

Cancellation still relies on standard Java thread interruption. If a subtask blocks inside an API that ignores interrupts, `close()` waits for that thread to finish anyway, which can stall exiting the scope indefinitely.

Structured usage is enforced at runtime as well. Only the owner thread can call `fork()`, `join()`, or `close()`. Closing scopes out of order or forgetting to close one before leaving the method can trigger a `StructureViolationException`. That strictness is also why `StructuredTaskScope` does not implement `ExecutorService`: existing libraries expect unstructured freedom, which would clash with those rules.

So, with the specification now finalized, I guess I should consider if I want to update my book ...