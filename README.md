# RMVC

**A C# framework for applications you can still understand, change and own years later.**

[Try it](#get-started-a-complete-counter) · [Guide for coding agents](AGENTS.md) · [NuGet](https://www.nuget.org/packages/seanstardev.RMVC/3.2.0) · [Release notes](Release/README.md) · [MIT](LICENSE)

## When AI writes faster than I can review

A coding agent has rebuilt your catalogue editor. The new screen looks excellent.
You have one question before you merge it.

**Can an invalid catalogue overwrite the last good one?**

In RMVC, start with the command that imports a catalogue. Follow the calls that
read the file, decide whether it’s acceptable and authorise a write. Then check
what the validator accepts and what the storage code actually does on failure.
You have a route through the change, even if you didn’t write it.

Now imagine the agent is unavailable for a week. You need to add a preview,
replace the file reader and change the conditions for saving. The same route
tells you where to make those changes yourself. You don’t need the conversation
that produced the code.

## What makes RMVC different?

### Read a workflow from top to bottom

![ImportCatalogueCmd awaits ReadCatalogueCmd, ValidateCatalogueCmd and SaveCatalogueCmd. The children share progress, cancellation and error history.](assets/readme/commands.svg)

Here’s the body of an illustrative import command. The three child commands and
their result types belong to the application.

```csharp
protected override async Task<RVoid> Run()
{
    var catalogue = await Execute(new ReadCatalogueCmd(source));
    if (ErrorOrAbort)
        return await Complete();

    var review = await Execute(new ValidateCatalogueCmd(catalogue));
    if (ErrorOrAbort || !review.Accepted)
        return await Complete();

    await Execute(new SaveCatalogueCmd(catalogue));
    return await Complete();
}
```

A rejected catalogue is a valid business outcome. A failed read or cancelled
operation is a different outcome. Both stop this route before it reaches Save.
The storage implementation still owns safe replacement of the previous file.

Want a **preview**? Reuse Read and Validate, then present the findings. Want a
**nightly check**? Run the same two operations from a headless host. Neither
workflow needs a second implementation of the validation rules.

- **Composition.** A command can run on its own or as an awaited step in a larger
  operation. Each invocation gets a fresh instance.
- **Progress.** A parent can allocate a share of its progress to each child.
  Each child can divide its share among its own steps.
- **Failure and cancellation.** Awaited children share their root’s error history
  and cooperative cancellation. Check `ErrorOrAbort` before trusting a result.
- **Concurrency.** Independent commands can overlap. If two operations publish to
  the same catalogue, both can declare the same [command lock](#optional-coordination-between-commands).
  Recheck the target version once the lock is held. Other work can continue.

### Give each part a job it can do on its own

![The view reports input and renders results. A mediator submits commands and relays presentation calls. Commands coordinate models and proxies.](assets/readme/actors.svg)

| When you need to… | Start here |
| --- | --- |
| Change which edits are valid | The **model** owns domain state and rules. |
| Read a different file format or call a service | A **proxy** adapts the external system. In RMVC this is a model role. |
| Decide whether to save, ask for review or stop | A **command** coordinates those decisions. |
| Connect a user action to a command | A **mediator** listens to a typed contract and forwards results. |
| Redesign a screen | The **view** owns its controls, interaction and rendering. |
| Add a capability or another application | The **facade** registers actors and exposes deliberate entry points. |
| Supply host behaviour, including a headless policy | The **shell** handles host interaction and observes lifecycle changes. |

Framework actor lookup belongs to commands. An application can give them a shared
`CommandBase` with named, typed accessors such as `Catalogue`, `Storage` and
`ReviewMediator`. Follow those names in your IDE. The model can make decisions
without knowing which window is open. The view can handle a complex drag without
knowing how a catalogue is stored.

**Pass stable facts between them.** If a user approves revision 42, carry that
revision and an owned snapshot of the approved edits in an immutable data transfer
object (DTO). A later selection change must never alter what Save receives.
RMVC leaves ownership of that snapshot to your application.

### Build for the day a technology disappears

My first encounter with this problem was building large Flash applications.
PureMVC influenced how I think about independent components. Losing a platform
made me ask a longer-term question. How much of an application could I keep if
I had to replace everything the user could see?

| Change | What survives | What you supply |
| --- | --- | --- |
| Move a desktop simulation to a browser | The feeding rules and commands | A compatible runtime and a connection to the browser view |
| Replace a Windows Forms editor with Avalonia | Its edit contract, model and undo logic | New controls, drag feedback and UI dispatch |
| Run a validation job without a window | The validation workflow | A shell with explicit unattended decisions and a way to report results |
| Replace local storage with a service | The operation and its data contract | A proxy selected when composing the app, with appropriate failure handling |

These are design choices you can make with the C# library. It targets **.NET Standard 2.0** and has no UI framework dependency. It can sit alongside MVVM.
A platform change still needs integration work and tests on that platform.

### Let an application become part of another one

In Atlas, an Internet Archive tool can run on its own or sit beside Workbench.
When the tool needs account settings, it can run a local command on its own.
Inside Atlas it asks its parent to open the shared settings. The tool has no
reason to know how to find a button in the parent window.

![Standalone and hosted routes to opening account settings](assets/readme/composition.svg)

RMVC supports both directions. A child can ask its immediate parent for a typed
capability. A parent can use a registered bridge to submit work to a direct child.
The destination owns the new operation. Its actors stay private.

Sharing a service is a separate choice. In Atlas the host can own a single Relay
instance and lend it to modules. Closing one borrower must leave the others
connected. A standalone tool can own and clean up its own instance.

## Working with a coding agent

Point your agent to [AGENTS.md](AGENTS.md), or include the relevant guidance
in your application’s own instructions. It works independently of this repository.
Give the agent a behaviour to preserve.

> Add a preview to catalogue import. Reuse the existing reader and validator.
> Preview must never write. Show me where that guarantee lives, prove it with a
> failing input and list any change to the save path.

You can delegate a model, a proxy or a complete screen. Agree on the contract
and let different contributors work behind it. Review the command chain first,
then the behaviour on either side. A validator that now accepts every file can
break the application without changing a single command.

**When you take over**, open the facade to see what’s available. Follow the
import command to change the order of work. Open the validator to change a rule.
Add a proxy and register it to support another source. Those are also the places
to leave the tests and explanations the next contributor will need.

## Is RMVC a good fit?

I’d use it for applications with workflows that span several components, multiple
hosts, or rules I expect to maintain through several generations of UI. For a
short-lived screen with a few local interactions, the extra wiring may cost more
than it saves.

- C# checks the calls. Registration, unique actor matches and attachment still
  need runtime checks. The framework cannot police arbitrary dependencies you add.
- Pure rules can be unit tested directly. Isolating a command can require a real
  facade, registrations and a shell. There is no turnkey test host or in-process
  runtime reset. Better support for unit and integration tests is a goal.
- Select different proxy implementations at setup. Live replacement of an active
  proxy with work in flight remains an open design problem.

## Get started: a complete counter

Install the published package in a compatible project with
`dotnet add package seanstardev.RMVC --version 3.2.0`.

The small example below makes the wiring visible. Start with one command, then
compose it twice without editing the view or model. The repository checks both
variations. Older sample projects still need updating to the current API.

<details>
<summary><strong>Run the counter and compose two commands</strong> · .NET 9 SDK</summary>

From the repository root, create a console host alongside the checkout. The
following commands reference the local framework source. Use this reference
instead of adding the package to the same project.

```sh
dotnet new console --name CounterDemo --output ../RMVC.CounterDemo --framework net9.0
dotnet add ../RMVC.CounterDemo/CounterDemo.csproj reference RMVC/RMVC.csproj
```

### 1. Define the application

Create `CounterApp.cs` in the new console project. The facade registers the actors;
the application `CommandBase` names them; the commands describe what happens.

<!-- quickstart:CounterApp.cs -->
```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using RMVC;

namespace CounterDemo;

public interface ICounterView : IRContract
{
    event Action? IncrementRequested;
    void SetCount(int count);
}

internal sealed class CounterModel : RModel
{
    private int count;
    public int Count => Volatile.Read(ref count);
    public int Increment() => Interlocked.Increment(ref count);
}

internal sealed class CounterMediator : RMediator<ICounterView>
{
    protected override void ActorAttached(ICounterView actor)
        => actor.IncrementRequested += OnIncrement;

    protected override void ActorDetached(ICounterView actor)
        => actor.IncrementRequested -= OnIncrement;

    private void OnIncrement() => Execute(new IncrementCountCmd());

    public void SetCount(int count)
        => WithActor(view => view.SetCount(count));
}

internal abstract class CommandBase<TResult> : RCommand<TResult>
{
    protected CounterModel Counter => Model<CounterModel>();
    protected CounterMediator CounterMediator => Mediator<CounterMediator>();
}

internal sealed class IncrementCountCmd : CommandBase<RVoid>
{
    protected override Task<RVoid> Run()
    {
        int count = Counter.Increment();
        CounterMediator.SetCount(count);
        return Complete();
    }
}

internal sealed class InitialiseCmd : CommandBase<RVoid>
{
    protected override Task<RVoid> Run()
    {
        CounterMediator.SetCount(Counter.Count);
        return Complete();
    }
}

public sealed class CounterFacade : RFacade
{
    protected override IRModel[] RegisterModels()
        => new IRModel[] { new CounterModel() };

    protected override RMediator[] RegisterMediators()
        => new RMediator[] { new CounterMediator() };

    protected override RCommandBase CreateInitialiseCommand(
        IRInitialisation? initialisation) => new InitialiseCmd();
}
```

`RVoid` means the command has no result; `Complete()` supplies the completed task
returned from `Run()`.
The useful centre is `IncrementCountCmd`: update the model, then pass its result to
presentation. It knows the mediator's methods, not the concrete UI. `WithActor`
retains presentation calls until an object is attached; capture immutable data in
those calls. The mediator subscribes on attachment and unsubscribes on detachment,
without retaining another copy of the view.

### 2. Supply a host and a view

Replace `Program.cs` with this. Here, the view prints a number; in a GUI it could
update a label or a richer component. The application file above stays the same.

<!-- quickstart:Program.cs -->
```csharp
using CounterDemo;
using RMVC;

var shell = new ConsoleShell();
RFacade.Create<CounterFacade>(shell);

var view = new ConsoleCounter();
RFacade.RegisterActor<CounterFacade, ICounterView>(view);

Console.WriteLine("Enter: increment. q: quit.");
while (Console.ReadLine() is string input && input != "q")
    view.Increment();

RFacade.UnregisterActor<CounterFacade, ICounterView>(view);
try
{
    await RFacade.Shutdown(5000);
}
catch (Exception error)
{
    Console.Error.WriteLine(error.Message);
    Environment.ExitCode = 1;
}

sealed class ConsoleCounter : ICounterView
{
    public event Action? IncrementRequested;
    public void Increment() => IncrementRequested?.Invoke();
    public void SetCount(int count) => Console.WriteLine($"Count: {count}");
}

sealed class ConsoleShell : IRShell
{
    public void HandleStateChanged(RApplicationState state, string? message = null)
        => Console.WriteLine($"RMVC: {state} {message}");

    public bool ShowMessageBox(string title, string message, bool isYesNo = false)
    {
        Console.WriteLine($"{title}: {message}");
        return !isYesNo; // This host acknowledges messages and declines confirmations.
    }
}
```

Run the console host.

```sh
dotnet run --project ../RMVC.CounterDemo/CounterDemo.csproj
```

You will see `Count: 0`. Press Enter to increment; enter `q` to shut down.
Initialisation runs in the background, and ordinary command submissions wait until
it succeeds. Presentation may be prepared before view attachment. In a GUI,
register/unregister the view at the appropriate points in the host's lifecycle.

### Compose workflows from reusable commands

Add this class to the end of `CounterApp.cs`.

<!-- quickstart:IncrementTwiceCmd.cs -->
```csharp
internal sealed class IncrementTwiceCmd : CommandBase<RVoid>
{
    protected override async Task<RVoid> Run()
    {
        await Execute(new IncrementCountCmd(), percentCap: 50);
        if (ErrorOrAbort)
            return await Complete();

        await Execute(new IncrementCountCmd(), percentCap: 50);
        return await Complete();
    }
}
```

Change the mediator's `OnIncrement` to submit `new IncrementTwiceCmd()` and the same
view action now runs the composed operation. Each child contributes up to half of
its parent's progress. Commands can also return a `TResult`, which a parent receives
from `await Execute(...)`.

</details>

## Implementation notes

<details>
<summary>Execution, cancellation and thread safety</summary>

Prefer **one root command per initiating event**. Within a command, awaited children
share its execution context. Separate `Execute(...)` calls from a mediator, model or
facade submit independent work and can overlap; they do not form an implicit queue.
Create command instances at the call site and use each instance once. Accept immutable
input through constructors; return typed results or publish model state. Do not expose
command fields/properties for other code to inspect after asynchronous submission.

Ordinary awaited children can enter `Run()` after cancellation, retaining the shared token and error history. This allows required cleanup to run before the child's own cancellation checkpoint. Child gate waits continue despite inherited cancellation; roots retain cancelled-entry checks and cancellable waits.

Do not mechanically return at the start of every command when abort is set. Identify its required work and place checkpoints deliberately. Awaiting a child does not universally rethrow recorded failures: check `ErrorOrAbort` before dependent work or reporting success.

> RMVC orchestrates application workflows, while developers own the thread safety
> of models and actors. Its portability comes from preserving that separation.

The counter uses atomic reads/increments for that reason. Real views own their UI
thread; proxies and models own the concurrency requirements of their resources.

</details>

### Optional coordination between commands

<details>
<summary>Register and declare a command lock</summary>

Suppose Import and Restore can both publish a catalogue. Put the lock on the
short publication operations so that validation and user review can proceed
independently. Each operation must check the current version before writing.

Give the shared resource a lock type.

```csharp
internal sealed class CataloguePublicationLock : IRCommandLock
{
}
```

Register a single instance on the application facade.

```csharp
protected override IRCommandLock[] RegisterCommandLocks()
    => [ new CataloguePublicationLock() ];
```

An application `CommandBase` can expose a named accessor.

```csharp
protected CataloguePublicationLock CataloguePublicationLock
    => base.Lock<CataloguePublicationLock>();
```

Each participating command declares its own requirements.

```csharp
protected override IRCommandLock[] GetLocks()
    => [ base.CataloguePublicationLock ];
```

These examples use C# collection expressions; older language versions can use equivalent array initialisers.

RMVC acquires the requested gates before `Run()`. Awaited descendants reuse ancestor reservations, while each command remains responsible for declaring everything it needs. Reservations release after command exit handling.

Registration is facade-local. Gates coordinate participating commands; they do not automatically protect every model or proxy method. Keep actor-local synchronization and validate inputs after waiting.

Await children sequentially. Do not hold gates across human decisions or unnecessarily long operations. Progress callback commands and their descendants cannot declare locks.

A detected circular wait produces an unhandled `RCommandLockCycleException`. There is no FIFO, starvation-prevention or maximum-wait guarantee.

See the [3.2.0 release notes](Release/3.2.0.md) for details.

</details>

<details>
<summary>Review screens, startup, attachment and shutdown</summary>

A command can load data, update models and populate a review screen, then finish.
The user may spend minutes reviewing it. Save or Cancel is a later event that submits
a new command with the relevant immutable input.

Immutable data is essential at these boundaries. The counter passes an `int`; richer
journeys should pass owned, immutable snapshots. A read-only collection interface does
not freeze a caller's mutable list or its elements. Models and views can own mutable
working state; the data they exchange must have a stable meaning after submission.

Ending the command at the review boundary keeps progress reporting about work
actually happening, and avoids retaining a command while a mediator waits for a
future user action. Awaiting IO or applying a
necessary UI update is different from awaiting an entire interactive session.

The default Shell `ShowMessageBox` is a deliberate narrow exception: a synchronous
decision holds its command until answered. Async-only hosts should supply an
application-specific async capability rather than blocking their event loop to
imitate a synchronous prompt.

### Lifecycles and boundaries are explicit

- **Create once.** `RFacade.Create<TFacade>(shell)` registers actors and starts
  initialisation. Ordinary roots wait for success. A second creation attempt throws,
  including after failed startup; restarting the runtime requires a new process.
- **Require what matters.** `Model<T>()` and `Mediator<T>()` return a unique matching
  registered instance, including subclasses, and throw on absence or ambiguity.
  Registration is checked at runtime; typed code does not prove every registration
  exists. Optional lookups and interface contracts express deliberate alternatives.
- **Keep construction light.** Acquire resources deliberately during application
  initialisation or operations. Models implement `Cleanup()`; `RModel` supplies a
  no-op default. Release only resources you own, including when initialisation acquired
  only some of them.
- **Shut down deliberately.** Hosts can await `RFacade.Shutdown(milliseconds)` or
  discard the task and observe Shell state. It closes admission, cancels and drains
  work, then cleans models within the budget. Timeout or cleanup failure faults the
  task and reports `Failed`; it cannot forcibly stop arbitrary code or certify release
  after failure. The host owns process exit.

A command that needs to await terminal shutdown uses inherited
`await Shutdown(milliseconds)`. RMVC preserves that root solely for Shell interaction
and local completion. After calling, **do not use models, proxies, mediators or cached
actor references—even to write a log**. Other actor lookups and child execution are
rejected from that root. Do not await the static facade method from inside a command.

A registered mediator can still have no attached view. Actor registration,
presentation readiness and external-resource readiness are different facts.

</details>

## Source and next steps

- Follow [command execution](RMVC/RCommandBase.cs), [facade registration](RMVC/RFacade.cs), [view attachment](RMVC/RMediator.cs) and [bridging](RMVC/RBridge.cs).
- Run `python Tests/RMVC.ReadmeChecks/verify.py` from the repository root with Python 3, a .NET 9 SDK and runtime to [check the two counter journeys](Tests/RMVC.ReadmeChecks/verify.py).
- See the [release history](Release/README.md) for API changes. Contributions and reports of real migrations are welcome.

[MIT licensed](LICENSE).
