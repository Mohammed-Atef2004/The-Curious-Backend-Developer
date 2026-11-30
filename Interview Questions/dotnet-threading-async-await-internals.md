# .NET Threading and async/await Internals: From Processes to the State Machine

> **Note for the converting tool (PowerPoint generation):** every `##` heading is a section divider slide. Every `###` heading is one or two slides. Keep code blocks as monospaced code slides, and keep each **Output** block and its **Why the output looks like this** explanation next to the code it belongs to. Tables can become comparison slides. All code targets modern .NET (6 or later) with implicit usings enabled; each snippet is an independent program (top-level statements). Thread IDs and timings shown in outputs are **illustrative** unless stated otherwise, because they differ on every machine and run.

## Roadmap

1. Process vs Thread
2. The `Thread` class: `Start`, `ParameterizedThreadStart`, `Join`
3. Foreground vs Background threads
4. The ThreadPool: what problem it solves
5. The `Task` object: what it is and what it represents
6. Synchronization and asynchrony
7. The compiler-generated state machine
8. async/await end-to-end flow: who does what, when, and how

---

## 1. Process vs Thread

### 1.1 What is a process?

A **process** is the operating system's container for a running program. The OS gives each process:

- Its own **virtual address space** (memory that other processes cannot read or write directly).
- Its own set of **handles** (files, sockets, synchronization objects).
- A **security context** (the user and permissions it runs under).
- **At least one thread**. A process with no threads is finished.

Because processes are isolated, a crash in one process does not corrupt the memory of another. The cost of this isolation is that processes are heavy to create, and communicating between them requires inter-process communication (pipes, sockets, shared memory, message queues).

### 1.2 What is a thread?

A **thread** is the unit of execution that the OS schedules onto a CPU core. It is the thing that actually runs code. Each thread has:

- Its **own stack** (local variables and the call chain). Typically on the order of 1 MB of reserved memory per thread, depending on the platform.
- Its **own CPU state** (registers and instruction pointer).
- Its own thread-local storage.

All threads in the same process **share** the process's memory (the heap, static fields, open handles).

### 1.3 Process vs thread at a glance

| | Process | Thread |
|---|---|---|
| Role | Isolated container for a running program | Unit of execution inside a process |
| Memory | Own address space | Shares the process's memory; has its own stack |
| Creation cost | High | Lower, but still significant (stack, kernel object) |
| Communication | IPC (pipes, sockets, files) | Directly through shared memory |
| Failure impact | A crash usually affects only that process | An unhandled exception can bring down the whole process |
| Main risk | Overhead and complexity of IPC | Race conditions and data corruption from shared state |

### 1.4 Code: one process, many threads

```csharp
using System.Diagnostics;

Process p = Process.GetCurrentProcess();
Console.WriteLine($"Process      : {p.ProcessName} (PID {p.Id})");
Console.WriteLine($"Main thread  : managed ID {Environment.CurrentManagedThreadId}");

var worker = new Thread(() =>
{
    Console.WriteLine($"Worker       : PID {Environment.ProcessId}, managed ID {Environment.CurrentManagedThreadId}");
});
worker.Start();
worker.Join();

Console.WriteLine($"Main again   : PID {Environment.ProcessId}");
```

**Output (illustrative):**

```
Process      : MyApp (PID 12840)
Main thread  : managed ID 1
Worker       : PID 12840, managed ID 7
Main again   : PID 12840
```

**Why the output looks like this:**

- The process ID (PID) is identical on every line. The worker is **not** a new process. It is a second thread inside the same process.
- The managed thread IDs are different. Each thread is a separate execution path. The exact worker ID varies from run to run.

### 1.5 Code: threads share memory

```csharp
int shared = 0;

var t = new Thread(() => shared = 42);   // the worker writes to a local captured by the lambda
t.Start();
t.Join();

Console.WriteLine($"Main sees: {shared}");
```

**Output:**

```
Main sees: 42
```

**Why the output looks like this:** both threads live in the same address space, so the value written by the worker is visible to the main thread without any copying or messaging. A separate process would have its own copy of the variable. This convenience is also the root of every threading bug in the next sections: shared mutable state needs coordination.

### 1.6 Trade-offs

- **Processes:** strong isolation and fault containment, at the price of heavy startup and awkward communication.
- **Threads:** cheap sharing and fast communication, at the price of races, deadlocks, and the fact that one unhandled exception can terminate the whole process.

---

## 2. The `Thread` Class

### 2.1 Creating and starting a thread

`System.Threading.Thread` wraps an OS thread. Two things happen separately:

1. **Construction** (`new Thread(...)`) creates the managed object and stores the delegate to run. No code runs yet.
2. **`Start()`** asks the OS to create/schedule the thread and returns **immediately**. The new thread begins running the delegate concurrently with the caller.

The constructor accepts one of two delegate types:

| Delegate | Signature | Used with |
|---|---|---|
| `ThreadStart` | `void ThreadStart()` | `Start()` |
| `ParameterizedThreadStart` | `void ParameterizedThreadStart(object? obj)` | `Start(object? obj)` |

### 2.2 Code: `ThreadStart` and the fact that `Start` returns immediately

```csharp
var t = new Thread(() => Console.WriteLine("Worker running"));
t.Start();
Console.WriteLine("Main after Start");
t.Join();
```

**Output (typical, not guaranteed):**

```
Main after Start
Worker running
```

**Why the output looks like this:**

- `Start()` does not run the delegate on the caller's thread and does not wait for it. It only requests that the new thread begin.
- Starting an OS thread takes a little time, so the main thread usually reaches its next line first. But the two lines are running **concurrently**, so the opposite order is also possible. Never depend on this order.
- `Join()` at the end keeps the main thread from finishing before the worker prints.

### 2.3 Code: `ParameterizedThreadStart` and `Start(object)`

`ParameterizedThreadStart` lets you hand **one** argument to the thread. The type of that argument is `object`, so you must cast it back inside the thread.

```csharp
class Job
{
    public string Name { get; init; } = "";
    public int DelayMs { get; init; }
}

static void Work(object? state)
{
    var job = (Job)state!;                       // cast back from object
    Console.WriteLine($"{job.Name}: started");
    Thread.Sleep(job.DelayMs);
    Console.WriteLine($"{job.Name}: finished after {job.DelayMs} ms");
}

var t = new Thread(Work);                        // method group converts to ParameterizedThreadStart
t.Start(new Job { Name = "Report", DelayMs = 300 });
t.Join();
```

**Output:**

```
Report: started
Report: finished after 300 ms
```

**Why the output looks like this:**

- The compiler picks `ParameterizedThreadStart` because `Work` takes an `object?` parameter.
- `Start(new Job{...})` passes the argument through to `Work`. The thread starts, prints, sleeps, prints again. `Join()` ensures the program waits.

**Mismatch behavior (do not do this in production):**

- Calling `t.Start(arg)` on a thread created with a parameterless `ThreadStart` throws `InvalidOperationException`.
- Passing the wrong type and casting it inside the thread throws `InvalidCastException` **inside the new thread**, which is an unhandled exception there.

### 2.4 Code: the closure alternative (and its classic trap)

Instead of `ParameterizedThreadStart`, most modern code captures data in a lambda. This is type-safe and allows multiple values.

```csharp
string name = "Report";
int delay = 300;

var t = new Thread(() =>
{
    Console.WriteLine($"{name}: working for {delay} ms");
    Thread.Sleep(delay);
});
t.Start();
t.Join();
```

**Output:**

```
Report: working for 300 ms
```

The trap appears with loop variables:

```csharp
// BUG: all lambdas capture the same variable i
var threads = new List<Thread>();
for (int i = 0; i < 3; i++)
{
    var t = new Thread(() => Console.WriteLine($"i = {i}"));
    threads.Add(t);
    t.Start();
}
threads.ForEach(t => t.Join());
```

**Output (typical, values vary):**

```
i = 3
i = 3
i = 3
```

**Why the output looks like this:** a `for` loop declares **one** variable `i` for the whole loop. The lambdas capture that single variable, not a snapshot of its value. By the time the threads actually read it, the loop has often already finished and `i` is `3`. The fix is to copy the value into a variable declared **inside** the loop body (`int copy = i;`) and capture `copy`, so each thread gets its own variable.

### 2.5 `Join()`, `Join(timeout)`, and `IsAlive`

`Join()` blocks the **calling** thread until the target thread terminates. `Join(int milliseconds)` waits at most that long and returns `true` if the thread finished, `false` if it timed out.

```csharp
var t = new Thread(() => Thread.Sleep(2000));
t.Start();

bool finished = t.Join(500);
Console.WriteLine($"Finished within 500 ms? {finished}");
Console.WriteLine($"IsAlive: {t.IsAlive}");

t.Join();
Console.WriteLine($"IsAlive after full Join: {t.IsAlive}");
```

**Output:**

```
Finished within 500 ms? False
IsAlive: True
IsAlive after full Join: False
```

**Why the output looks like this:**

- The worker sleeps for 2000 ms, so after 500 ms it is still running. `Join(500)` returns `false`, and `IsAlive` is `true`.
- The second, unlimited `Join()` waits for the thread to really terminate. After it returns, the thread is dead, so `IsAlive` is `false`.

### 2.6 Who blocks when `Join` is called

> **The thread that calls `Join()` is the thread that blocks.** The target thread is not stopped, paused, or told to do anything. It keeps running.

```csharp
Thread t2 = new Thread(() =>
{
    Console.WriteLine("T2: Working...");
    Thread.Sleep(3000);
    Console.WriteLine("T2: Finished.");
});

t2.Start();      // T1 (the main thread) starts T2 and continues
t2.Join();       // T1 blocks here until T2 terminates

Console.WriteLine("T1: Continued.");
```

**Output:**

```
T2: Working...
T2: Finished.
T1: Continued.
```

The second line appears about three seconds after the first.

**Timeline:**

1. T1 calls `t2.Start()`. T2 begins running; T1 continues.
2. T1 calls `t2.Join()`. **T1 is blocked** and makes no progress.
3. T2 keeps working and sleeps for three seconds.
4. T2 finishes and terminates.
5. **T1 is unblocked** and runs the line after `Join()`.

**Why the output looks like this:** `Join()` returns only after the target has terminated, so "T2: Finished." is always printed before "T1: Continued.".

### 2.7 Worked exercise: a thread joining another thread

```csharp
// Version people often write first. It has two real problems:
Thread t1 = new Thread(() =>
{
    Console.WriteLine("T1 Started");
    t2.Join();                         // problem 1: t2 is declared below this line
    Console.WriteLine("T1 Finished");
});

Thread t2 = new Thread(() =>
{
    Console.WriteLine("T2 Started");
    Thread.Sleep(2000);
    Console.WriteLine("T2 Finished");
});

t1.Start();
t2.Start();                            // problem 2: T1 may reach Join before this runs
```

- **Problem 1, compile error:** the lambda uses `t2` before it is declared. Declare `t2` first.
- **Problem 2, race condition:** `t1.Start()` runs before `t2.Start()`. If T1 reaches `t2.Join()` before T2 has been started, `Join` throws `ThreadStateException` because the thread has not been started. Start `t2` first.

Corrected version:

```csharp
Thread t2 = new Thread(() =>
{
    Console.WriteLine("T2 Started");
    Thread.Sleep(2000);
    Console.WriteLine("T2 Finished");
});

Thread t1 = new Thread(() =>
{
    Console.WriteLine("T1 Started");
    t2.Join();                         // T1 blocks here, waiting for T2
    Console.WriteLine("T1 Finished");
});

t2.Start();
t1.Start();
```

**Output:**

```
T2 Started
T1 Started
T2 Finished
T1 Finished
```

The first two lines can swap places (both threads start almost simultaneously). The last two lines are always in this order.

**Why the output looks like this:** T1 is the thread that called `t2.Join()`, so **T1 blocks**. T2 is completely unaffected and finishes its two-second sleep. Only after T2 terminates does T1 print "T1 Finished".

### 2.8 Exceptions and other limits of raw threads

- An **unhandled exception inside a thread terminates the entire process**. A `try/catch` around `t.Start()` in the caller does **not** catch it, because the exception happens later, on another thread's stack. The `try/catch` must be inside the thread's delegate.
- A thread delegate **cannot return a value**. You have to write to shared state or use another mechanism.
- Threads cannot be **composed** (there is no built-in "when this finishes, then do that").
- Each thread is **expensive**: a stack, a kernel object, and scheduling overhead. Creating one per small operation does not scale.

### 2.9 Trade-offs of using `Thread` directly

| Advantage | Disadvantage |
|---|---|
| Full control (priority, name, foreground/background, stack size) | Expensive to create; does not scale to thousands of short operations |
| Predictable dedicated worker for long-running loops | No return value, no built-in error propagation, no continuations |
| Simple mental model | Easy to introduce races, leaks, and process-killing exceptions |

---

## 3. Foreground vs Background Threads

### 3.1 The rule

Every managed thread is either a **foreground** thread or a **background** thread, controlled by `Thread.IsBackground`.

- **The process stays alive as long as at least one foreground thread is running.**
- When the last foreground thread ends, the runtime **terminates all remaining background threads abruptly** and the process exits. Background threads get no chance to finish their work, and `finally` blocks are not guaranteed to run.

| | Foreground | Background |
|---|---|---|
| Keeps process alive | Yes | No |
| Default for `new Thread(...)` | **Yes** | No |
| Main thread | Foreground | N/A |
| ThreadPool threads (and therefore `Task.Run`) | No | **Yes** |
| Typical use | Work that must complete | Housekeeping, monitoring, optional work |

### 3.2 Code: a foreground thread keeps the process alive

```csharp
var t = new Thread(() =>
{
    Thread.Sleep(2000);
    Console.WriteLine("Worker done");
});
t.IsBackground = false;   // this is the default
t.Start();

Console.WriteLine("Main exiting");
```

**Output:**

```
Main exiting
Worker done
```

"Worker done" appears about two seconds after "Main exiting", and only then does the process exit.

**Why the output looks like this:** the main thread finished immediately, but the worker is a foreground thread, so the runtime keeps the process alive until it completes.

### 3.3 Code: a background thread is killed when the process exits

```csharp
var t = new Thread(() =>
{
    Thread.Sleep(2000);
    Console.WriteLine("Worker done");
});
t.IsBackground = true;
t.Start();

Console.WriteLine("Main exiting");
```

**Output:**

```
Main exiting
```

**Why the output looks like this:** when the main thread (the last foreground thread) returns, the process ends and the background worker is terminated mid-sleep. "Worker done" is never printed.

### 3.4 Code: `finally` blocks of background threads are not guaranteed

```csharp
var t = new Thread(() =>
{
    try
    {
        Thread.Sleep(5000);
    }
    finally
    {
        Console.WriteLine("Cleanup");
    }
})
{ IsBackground = true };

t.Start();
Console.WriteLine("Main exiting");
```

**Output:**

```
Main exiting
```

**Why the output looks like this:** the process is torn down while the thread is still inside the `try`. The cleanup code never runs. If a thread's work **must** be flushed, saved, or cleaned up, it should be a foreground thread, or the application should explicitly wait for it (for example with `Join`).

### 3.5 Code: thread pool threads and `Task.Run` are background threads

```csharp
Task.Run(() =>
{
    Console.WriteLine($"Is pool thread background? {Thread.CurrentThread.IsBackground}");
    Thread.Sleep(1000);
    Console.WriteLine("Task finished");
});

Thread.Sleep(200);
Console.WriteLine("Main exiting");
```

**Output (typical):**

```
Is pool thread background? True
Main exiting
```

**Why the output looks like this:**

- The task starts on a pool thread, and pool threads are always background threads, so the first line prints `True`.
- Main waits only 200 ms, then exits. The task still has about 800 ms of sleep left, so the process ends and "Task finished" is never printed.
- This is the most common beginner surprise with `Task.Run` in console applications: **work started with `Task.Run` does not keep the process alive.** If the result matters, wait for the `Task` (`await task` or `task.Wait()`).

### 3.6 When to use which

- Use a **foreground** thread for work that must complete (finishing a file write, finishing a transaction).
- Use a **background** thread for work that is only useful while the application is running (a heartbeat, a cache refresher, a log flusher where losing the last entry is acceptable).

**Trade-offs:** foreground threads can prevent an application from exiting if they hang or loop forever (a very common cause of "my console app never closes"). Background threads let the app exit promptly but offer no completion guarantee.

---

## 4. The ThreadPool: The Problem It Solves

### 4.1 The old problem: one new thread per operation

Before the thread pool, the straightforward way to run something concurrently was `new Thread(...).Start()` for every piece of work. That approach has serious costs:

- **Creation cost.** Creating and destroying an OS thread involves a kernel object, a stack allocation (on the order of 1 MB reserved), and scheduling setup. For short work items, the setup can cost more than the work itself.
- **Unbounded growth.** If 10,000 requests arrive, nothing stops the application from creating 10,000 threads. Memory use explodes.
- **Context-switching overhead.** When there are far more runnable threads than CPU cores, the OS spends a growing share of its time switching between threads instead of running code.
- **No reuse.** Every thread is created, used once, and thrown away.

### 4.2 The idea: reuse a managed set of worker threads

The **ThreadPool** keeps a set of already-created worker threads. You submit **work items** to a queue; idle pool threads pick them up, run them, and go back to waiting for more. Threads are reused, and the pool controls how many exist.

How the .NET pool works (simplified):

- A **global queue** holds submitted work items, and each worker thread also has a **local queue**. Idle workers can **steal** work from other queues.
- The pool starts with a minimum number of threads (by default, the number of CPU cores) and can grow up to a large maximum.
- When work items are queued faster than threads can process them, the pool **injects additional threads gradually** using an adaptive algorithm (it does not create a thread instantly for every queued item). This is deliberate: it avoids the thread explosion of the old model.
- Pool threads are **background threads**.

### 4.3 Code: submitting work with `ThreadPool.QueueUserWorkItem`

```csharp
var ids = new System.Collections.Concurrent.ConcurrentBag<int>();
using var done = new CountdownEvent(10);

for (int i = 0; i < 10; i++)
{
    ThreadPool.QueueUserWorkItem(_ =>
    {
        ids.Add(Environment.CurrentManagedThreadId);
        done.Signal();
    });
}

done.Wait();
Console.WriteLine($"Work items: 10, distinct threads used: {ids.Distinct().Count()}");
```

**Output (illustrative):**

```
Work items: 10, distinct threads used: 3
```

**Why the output looks like this:** ten work items were submitted, but they were short, so a handful of pool threads processed all of them, each thread picking up several items one after another. With `new Thread` per item, there would have been ten threads. The exact number varies from run to run, but it is typically much smaller than ten.

### 4.4 Limits of raw `QueueUserWorkItem`

The pool solves the creation-cost problem, but the raw API is still primitive:

- **No handle.** It returns nothing you can wait on, so you cannot ask "is it finished?" or "wait for it" without building your own signaling (like the `CountdownEvent` above).
- **No result.** The callback returns `void`.
- **No error propagation.** An unhandled exception in a pool work item crashes the process.
- **No cancellation** and **no continuations** ("when this finishes, run that").

These gaps are what the `Task` abstraction was introduced to fill (Section 5).

### 4.5 Thread pool starvation: the price of blocking pool threads

The pool is efficient only if its threads are **not blocked**. When work items block a pool thread (`Thread.Sleep`, `Task.Wait`, a synchronous call that waits on I/O), the pool has fewer threads available than work waiting, and it must inject new threads slowly. This is called **thread pool starvation**.

```csharp
using System.Diagnostics;

ThreadPool.SetMinThreads(2, 2);   // force a small pool so the effect is visible

var sw = Stopwatch.StartNew();
var tasks = Enumerable.Range(0, 6)
    .Select(_ => Task.Run(() => Thread.Sleep(1000)))
    .ToArray();

Task.WaitAll(tasks);
Console.WriteLine($"Elapsed: {sw.ElapsedMilliseconds} ms");
```

**Output (illustrative):**

```
Elapsed: 2530 ms
```

**Why the output looks like this:**

- Six tasks each block a thread for one second. With enough threads, all six would overlap and the total would be about 1000 ms.
- Only two threads are available immediately. The pool detects that the queue is not draining and adds further threads **gradually** (roughly one per half second), so the later tasks start late. The total grows to about 2.5 seconds in this setup.
- This effect is the practical reason that blocking inside pool threads is discouraged, and a main motivation for real asynchronous I/O (Section 8), where waiting does not occupy a thread at all.

### 4.6 Trade-offs

| Advantage | Disadvantage |
|---|---|
| Thread reuse removes creation cost | Blocking pool threads causes starvation and latency spikes |
| Bounded, adaptive thread count | Work-item order and timing are not controllable |
| Simple fire-and-forget API | Raw API has no result, no handle, no cancellation, no composition |
| Efficient for many short CPU-bound items | Not suitable for very long-running work (it holds a pool thread; use a dedicated thread or `TaskCreationOptions.LongRunning`) |

---

## 5. The `Task` Object

### 5.1 What a `Task` is

A `Task` (or `Task<TResult>`) is a **reference-type object that represents an operation**: something that has started, may still be running, and will eventually finish with a **result**, a **failure**, or a **cancellation**.

The most important mental model:

> A **thread** is a worker that executes code. A **`Task`** is a tracker for an operation. It answers: has it finished? What is its state? Did it succeed, fail, or get canceled? What is the result?

A `Task` is **not** a thread, and it does not always involve a thread. There are two broad kinds:

| Kind | Examples | Is a thread executing it? |
|---|---|---|
| **Delegate task** (represents code to run) | `Task.Run(...)`, `Task.Factory.StartNew(...)` | Yes, a thread (usually a pool thread) runs the delegate |
| **Promise task** (represents a future completion) | `Task.Delay`, `HttpClient.GetStringAsync`, `TaskCompletionSource<T>.Task`, the `Task` returned by an `async` method | No thread is dedicated to it. Something external completes it |

### 5.2 What is inside a `Task`

Conceptually, a `Task` object holds:

- **State/status:** one of `Created`, `WaitingForActivation`, `WaitingToRun`, `Running`, `WaitingForChildrenToComplete`, `RanToCompletion`, `Canceled`, `Faulted`. Convenience properties: `IsCompleted`, `IsCompletedSuccessfully`, `IsFaulted`, `IsCanceled`.
- **Result** (for `Task<T>`): the value, available once the task has completed successfully.
- **Exception(s):** stored in an `AggregateException` if the task faulted.
- **Continuations:** the list of callbacks to run when the task completes (this is how `await` resumes your method).
- **Metadata:** `Id`, creation options, the scheduler to run on (for delegate tasks), and optional state.

### 5.3 Code: the life of a delegate task

```csharp
var t = new Task<int>(() => 42);

Console.WriteLine($"Status after creation : {t.Status}");

t.Start();                         // hand it to the scheduler (the thread pool)
t.Wait();

Console.WriteLine($"Status after Wait    : {t.Status}");
Console.WriteLine($"Result               : {t.Result}");
```

**Output:**

```
Status after creation : Created
Status after Wait    : RanToCompletion
Result               : 42
```

**Why the output looks like this:**

- `new Task<int>(...)` only builds the object. Nothing is scheduled, so the status is `Created`.
- `Start()` queues the delegate to the pool. After `Wait()` returns, the delegate has finished and the task holds its result, so the status is `RanToCompletion` and `Result` is `42`.
- In everyday code you almost never use `new Task` + `Start`. `Task.Run(...)` creates and starts a task in one step.

### 5.4 Code: a promise task is not executing anything

```csharp
var tcs = new TaskCompletionSource<int>();
Task<int> task = tcs.Task;

Console.WriteLine($"Status before: {task.Status}");
Console.WriteLine($"IsCompleted  : {task.IsCompleted}");

tcs.SetResult(42);                 // someone external completes the promise

Console.WriteLine($"Status after : {task.Status}");
Console.WriteLine($"Result       : {task.Result}");
```

**Output:**

```
Status before: WaitingForActivation
IsCompleted  : False
Status after : RanToCompletion
Result       : 42
```

**Why the output looks like this:**

- No delegate exists and no thread is running anything. The `Task` is a **promise**, waiting for a value.
- `WaitingForActivation` is the status of a task that will be completed by something other than a scheduler. That includes tasks produced by I/O, timers, and suspended `async` methods.
- `SetResult` is the moment of completion. The task never "detected" anything. It was **told**. This is exactly how asynchronous I/O completes tasks, which is central to Section 8.

### 5.5 Code: failures are stored in the `Task`

```csharp
static void Fail() => throw new InvalidOperationException("boom");

Task t = Task.Run(Fail);

try
{
    t.Wait();                                   // blocks and throws AggregateException
}
catch (AggregateException ex)
{
    Console.WriteLine($"Wait threw AggregateException, inner: {ex.InnerException!.Message}");
}

Console.WriteLine($"Status: {t.Status}");

try
{
    await t;                                    // await unwraps the first inner exception
}
catch (Exception ex)
{
    Console.WriteLine($"await threw {ex.GetType().Name}: {ex.Message}");
}
```

**Output:**

```
Wait threw AggregateException, inner: boom
Status: Faulted
await threw InvalidOperationException: boom
```

**Why the output looks like this:**

- The exception did not crash the process and did not appear at `Task.Run`. It was **captured and stored** in the `Task`, which became `Faulted`.
- `Wait()` and `.Result` surface the failure wrapped in an `AggregateException` (because a task can hold several exceptions).
- `await` rethrows the **original** exception type directly, which is why `try/catch` around `await` is much more natural.

### 5.6 Code: continuations

```csharp
Task<int> first = Task.Run(() => 20);

Task<int> second = first.ContinueWith(t => t.Result + 22);

Console.WriteLine($"Result: {second.Result}");
```

**Output:**

```
Result: 42
```

**Why the output looks like this:** `ContinueWith` registers a callback **on `first`**. When `first` completes, the callback runs and its return value becomes the result of `second`. `await` is the compiler-supported, much more readable version of this same mechanism (Sections 7 and 8).

### 5.7 `Thread` vs `Task`

| | `Thread` | `Task` |
|---|---|---|
| What it represents | A worker (execution resource) | An operation (state + result) |
| Return value | None | `Task<TResult>.Result` |
| Exceptions | Crash the process if unhandled | Stored in the task, observed via `Wait`/`await` |
| Composition | None | Continuations, `WhenAll`, `WhenAny`, `await` |
| Scheduling | Always a new OS thread | Usually the pool; may require no thread at all |
| Cancellation | Manual | `CancellationToken` support |
| Cost | High per instance | Low per instance (an object allocation) |

### 5.8 Trade-offs

- A `Task` is an object, so it costs an allocation (mitigated in hot paths by `ValueTask` and by the runtime's cached completed tasks).
- Blocking on a task (`Wait()`, `.Result`) holds the calling thread and can cause starvation, or deadlocks in contexts with a `SynchronizationContext` (Section 8.7).
- `Task.Run` puts work on the pool, which is ideal for short CPU-bound work but not for work that blocks for a long time.

---

## 6. Synchronization and Asynchrony

These words are often mixed up. There are two separate ideas.

### 6.1 Thread synchronization: coordinating shared state

When several threads touch the same data, the result depends on timing. This is a **race condition**. **Synchronization** is the set of tools that make shared access safe: `lock`, `Monitor`, `Interlocked`, `SemaphoreSlim`, `ManualResetEventSlim`, concurrent collections, and so on.

```csharp
// BUG: counter++ is not atomic (read, add, write)
int counter = 0;

var threads = Enumerable.Range(0, 4).Select(_ => new Thread(() =>
{
    for (int i = 0; i < 100_000; i++)
        counter++;
})).ToList();

threads.ForEach(t => t.Start());
threads.ForEach(t => t.Join());

Console.WriteLine($"Expected 400000, got {counter}");
```

**Output (illustrative):**

```
Expected 400000, got 237815
```

**Why the output looks like this:** `counter++` compiles to three steps: read the value, add one, write it back. Two threads can read the same old value, both add one, and both write the same result, so one increment is lost. The final number is lower than expected and changes on every run.

Fix with `Interlocked` (atomic) or `lock` (mutual exclusion):

```csharp
int counter = 0;
object gate = new();

var threads = Enumerable.Range(0, 4).Select(_ => new Thread(() =>
{
    for (int i = 0; i < 100_000; i++)
    {
        Interlocked.Increment(ref counter);      // atomic read-modify-write
        // or: lock (gate) { counter++; }
    }
})).ToList();

threads.ForEach(t => t.Start());
threads.ForEach(t => t.Join());

Console.WriteLine($"Expected 400000, got {counter}");
```

**Output:**

```
Expected 400000, got 400000
```

**Why the output looks like this:** each increment is now indivisible, so no update can be lost. The cost is that threads must coordinate, which adds overhead and can reduce parallel speed. Locks held too long, or acquired in inconsistent order, can also cause **deadlocks**.

### 6.2 Synchronous vs asynchronous execution

This is a different question: **what does a call do while the work it started is in progress?**

- **Synchronous:** the caller **waits**. The calling thread cannot do anything else until the call returns. The thread is occupied (blocked) for the entire duration.
- **Asynchronous:** the call **returns before the work is finished** and hands back a handle (a `Task`). The caller's thread is free. The result is delivered later, through the handle.

| Term | Meaning |
|---|---|
| **Blocking** | The calling thread is stuck waiting and does no useful work |
| **Non-blocking** | The calling thread is free while the work is in progress |
| **Concurrency** | Multiple operations are in progress at overlapping times (they may share one thread) |
| **Parallelism** | Multiple operations are literally executing at the same instant on different cores |
| **Multithreading** | Using multiple threads to achieve concurrency or parallelism |
| **Asynchrony** | Starting an operation and continuing without waiting for it; it does not by itself imply extra threads |

### 6.3 CPU-bound vs I/O-bound work

The right tool depends on **what the work is waiting on**:

| | CPU-bound | I/O-bound |
|---|---|---|
| Example | Image processing, hashing, parsing | Database query, HTTP call, file/disk read |
| What limits speed | The CPU | A disk, network, or remote system |
| During the wait | A thread is actively computing | **Nothing on this machine is running your code** |
| Right tool | Threads/`Task.Run`/`Parallel` (more cores help) | `async`/`await` with true async I/O APIs (no thread needed while waiting) |

For I/O-bound work, a blocked thread would do nothing but sit idle. Asynchronous I/O lets the thread go back to doing other work and be notified when the result arrives.

### 6.4 Code: synchronous wait vs asynchronous wait

```csharp
using System.Diagnostics;

// Synchronous: three one-second waits, one after another, each blocking the thread
var sw = Stopwatch.StartNew();
Thread.Sleep(1000);
Thread.Sleep(1000);
Thread.Sleep(1000);
Console.WriteLine($"Sequential blocking waits : {sw.ElapsedMilliseconds} ms");

// Asynchronous: three one-second waits started together, no thread blocked
sw.Restart();
await Task.WhenAll(Task.Delay(1000), Task.Delay(1000), Task.Delay(1000));
Console.WriteLine($"Concurrent async waits    : {sw.ElapsedMilliseconds} ms");
```

**Output (illustrative):**

```
Sequential blocking waits : 3004 ms
Concurrent async waits    : 1012 ms
```

**Why the output looks like this:**

- The three `Thread.Sleep` calls block the same thread one after another, so the times add up.
- The three `Task.Delay` calls each return an incomplete `Task` immediately. All three timers run at the same time, `Task.WhenAll` completes when the last one finishes, and **no thread is blocked while waiting**. The total is about one second.
- Important: this speed-up came from **overlapping waits**, not from extra threads.

### 6.5 Common misconceptions

- "`async` means multithreaded." **No.** `async` is about not blocking while waiting. A pure I/O wait uses no thread at all.
- "`Task.Run` makes code asynchronous." It moves **synchronous** work to another thread. That keeps the caller responsive, but the pool thread is still blocked doing the work.
- "Asynchronous code is always faster." No. It improves **scalability and responsiveness** (more concurrent operations per thread). A single operation does not become faster.

---
