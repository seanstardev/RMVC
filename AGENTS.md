# Building applications with RMVC

Use this guide when implementing, changing or reviewing a C# application with
`seanstardev.RMVC`. It describes **3.2.0**. It also works as a standalone brief
in a consuming repository. Respect the host project’s requirements, naming,
layout, test conventions and supported targets. The example names are illustrative.

**Leave a workflow the next developer can change without you.** Someone who
has never seen this conversation should be able to locate the decision, change
one rule, replace one integration and verify the result.

## Before adding a file

Use these defaults for a split C# application. Follow established host conventions
where they differ. RMVC does not enforce filenames or folders at runtime.

| Responsibility | Where to start |
| --- | --- |
| Application entry points | Keep `Facade.cs` and `CommandBase.cs` at the core project root. Keep the shell and composition `MainView.cs` at their owning UI project roots. |
| Command | Place `InitialiseCmd`, startup and shutdown directly under `Rmvc/Command`. Group ordinary commands by journey, for example `Rmvc/Command/Import/ReadCatalogueCmd.cs`. |
| View and mediator | Pair `Shared/Contract/View/IImportView.cs` with `Rmvc/Mediator/ImportMediator.cs` and the host’s `View/Import/ImportView.cs`. Keep **View** on both the interface and implementation. Use `ImportEvt` for an application event. |
| Model or proxy | Keep `CatalogueModel` and `FileProxy` under `Rmvc/Model` and `Rmvc/Proxy`. Give each a matching interface in `Rmvc/Contract/Model` or `Rmvc/Contract/Proxy`. Keep it current even when commands use concrete lookup. |
| Data crossing a contract | End named payloads with **Dto**, including internal records and structs. Group them under `Rmvc/Dto/Import` or, for host-facing data, `Shared/Dto/Import`. Keep mutable working state private. |
| Supporting code | Put a static utility such as `PaletteUtil.cs` in the owner’s `Util` folder. Use `Rmvc/Model/Util` for a utility shared across models. Keep feature-specific helpers under that feature. |
| Application bridge | Keep the child’s bridge, parent contract and initialisation DTO together in `Rmvc/Bridge`. Pass data through the DTO. Keep delegates and closures out of initialisation payloads and command constructors. |

Match each filename to its type. Physical folders can group related work while
actors and commands share the application namespace. Keep the public surface
small. An encoder, transport or file destination can have a service contract
without becoming a mediated view.

## Start with a decision

Before editing, trace one real operation. For a new app, sketch the smallest
complete operation the user can observe.

1. **Find the trigger.** A view event, model transition, host entry point or
   request from another application. Find who submits the first command.
2. **Read the command and its awaited children.** Identify the rule, the owner of
   each side effect and where the operation may stop. Look for other callers of
   any child you plan to change.
3. **Check how the app is assembled.** Find the facade registrations, the
   application’s command base, the contracts and the concrete host. Verify the
   installed package or project reference. Older examples may use a different API.
4. **Name the behaviour to preserve.** For example, “Preview must report invalid
   records and must never write, even if validation succeeds.” Find or add a
   check that would catch a violation.
5. **Choose the smallest change that owns the decision.** Say when a contract,
   persisted format, concurrency policy or other host must change. Avoid
   unrelated rewrites. When a requirement is unclear, identify the actual
   consequence before asking for a decision.

For an existing app, follow a neighbouring working operation through the same
host. Preserve its supported workflows. A feature request rarely needs a change
to the framework itself.

### If the agent disappears tomorrow

A developer should be able to answer three questions from the change alone.
Where is the policy? What is safe to replace? Which test would catch a broken
promise? Put a non-obvious reason beside the decision or its test. Avoid comments
that depend on a prompt, a chat or a particular model.

When splitting a task, agree on the request, result, error cases and one shared
example first. One contributor can implement the view while another works on
the model. Assign one owner to integrate the command and verify the complete
journey. If the contract changes, check every caller and implementation.

## Decide where the work belongs

| Request | First place to look | Boundary to keep |
| --- | --- | --- |
| Move buttons, render a tree, interpret a drop | View or presentation view-model | Emit the user’s intent. Keep control types and UI dispatch here. |
| Connect a view event to an operation | Mediator | Subscribe and detach cleanly. Pass typed data to a command. |
| Change the order of validation, approval and persistence | Command | Make the decision and the stopping conditions visible together. |
| Change what counts as valid | Model or its domain helper | Keep the rule independent of the screen, storage and other actors. |
| Change how files are read or a service is called | Proxy | Translate external formats and failures into application concepts. |
| Add a capability or a host | Facade, registrations and shell | Declare ownership, startup, host decisions and cleanup. |

These are design recommendations. The runtime specifically gives **bound
commands** actor lookup. A model, mediator, bridge or facade does not gain
general lookup just because it can submit work. Avoid smuggling that ability
back in through a static service locator, a global facade instance or a callback
that captures an unrelated actor.

Views can be sophisticated. A grid, search box and drag overlay can coordinate
locally behind a single contract. A component that only affects presentation
doesn’t need its own command. A model can also initiate work when its own state
changes. Keep cross-actor decisions in commands.

## Build the first working path

For a new project, add the package to the project that owns the core with
`dotnet add package seanstardev.RMVC --version 3.2.0`. The library targets
.NET Standard 2.0. Choose a compatible host. In an existing app use its
dependency management and check the actual version before changing it.

1. **Define the boundary.** Put the host-facing contract and the data it uses
   where both the core and host can reference them. The core must be buildable
   without importing the UI toolkit if portability is a requirement.
2. **Register the state and integrations.** Derive a model or proxy from `RModel`
   when it needs to submit commands. An existing object can implement `IRModel`
   and supply `Task Cleanup()`. That interface alone gives no executor.
   A proxy is a model role. There is no `RProxy` base.
3. **Connect presentation when needed.** Define a public interface extending
   `IRContract`. Implement it in the host. Derive the mediator from
   `RMediator<TContract>`. In `ActorAttached` subscribe to events. In
   `ActorDetached` remove the same handlers. A registered object must implement
   exactly one actor contract. Check inherited interfaces too.
4. **Give commands a vocabulary.** An application base such as
   `CommandBase<TResult> : RCommand<TResult>` can expose typed properties
   such as `protected CatalogueModel Catalogue => Model<CatalogueModel>();`.
   Resolve actors through these properties while executing. Constructors should
   validate and retain input without actor lookup or I/O.
5. **Implement the operation.** Override `protected override Task<TResult> Run()`.
   Use `RVoid` and `return Complete();` for synchronous work without a result.
   In an async `Task<RVoid>` override use `return await Complete();`.
   A typed command can return a value to its awaiting parent.
6. **Assemble one facade first.** Derive from `RFacade` with a public
   parameterless constructor. Override `RegisterModels()` returning `IRModel[]`,
   `RegisterMediators()` returning `RMediator[]` and
   `CreateInitialiseCommand(IRInitialisation? initialisation)` returning a fresh
   `RCommandBase`. Return empty arrays for unused categories. Reserve the
   initialiser’s concrete type for startup.
7. **Start the host.** Supply an `IRShell` with `HandleStateChanged` and
   `ShowMessageBox`. Call `RFacade.Create<AppFacade>(shell)` once per process.
   This starts asynchronous initialisation. Ordinary roots wait for successful
   startup. Observe lifecycle state before enabling actions that require readiness.
8. **Attach and detach the view.** Call
   `RFacade.RegisterActor<AppFacade, IEditorView>(view)` when ready and
   `RFacade.UnregisterActor<AppFacade, IEditorView>(view)` when it leaves.
   A mediator can exist before its view. Use `WithActor(view => view.Show(result))`
   inside the mediator for presentation that may wait for attachment. Capture
   stable values. The view still owns UI-thread dispatch.
9. **Close deliberately.** The host can `await RFacade.Shutdown(5000);` with a
   suitable timeout in milliseconds. Observe failures. Release only resources
   the model owns, including partial startup acquisitions. A failed shutdown
   cannot certify cleanup. A fresh runtime requires a new process.
   If a command must initiate shutdown, use its inherited `await Shutdown(5000);`
   rather than awaiting the host method from inside that command. After shutdown
   begins on this path, never call actors or execute children, even via cached references.

For a headless operation, start it through a public method on the application
facade that submits a fresh command. Provide a non-interactive shell and an
explicit policy for decisions. Do not silently approve destructive choices or
depend on an unattached view to finish work.

## A worked change — add Preview to Import

Suppose Import already reads, validates and persists a catalogue. Trace the
existing write and every path to it. Preview needs the same validation and
must leave storage untouched.

An illustrative command body, assuming the app already supplies the named
children, input and mediator, follows.

```csharp
protected override async Task<RVoid> Run()
{
    var catalogue = await Execute(new ReadCatalogueCmd(source), percentCap: 40);
    if (ErrorOrAbort)
        return await Complete();

    var review = await Execute(new ValidateCatalogueCmd(catalogue), percentCap: 60);
    if (ErrorOrAbort)
        return await Complete();

    ReviewMediator.Show(review);
    return await Complete();
}
```

- Return validation findings as data so the user can inspect rejected rows.
  Distinguish those findings from failure to read the file.
- Check that reused children have no hidden write or publish side effect.
  A command name alone proves nothing. Test Preview with a recording storage
  adapter and assert zero writes on valid, invalid and cancelled input.
- End Preview once the result is presented. A later Save event starts a new
  operation with the reviewed revision and owned data. Revalidate before
  committing. If the source changed, request another review.
- If the task is only a layout change, leave this chain alone. If it changes a
  business rule, state which command or model now owns it and why.

## Rules that affect correctness

### Data and actor access

Treat DTOs as snapshots of what was known or approved at submission time.
Copy mutable collections and their mutable elements when necessary. A record
or `IReadOnlyList<T>` alone does not guarantee immutability. Keep live editor
state local. Pass identifiers and revisions when a later operation must fetch
current data. Validate external input and required retained dependencies.

Use `Model<T>()` and `Mediator<T>()` for required actors. They require a unique
assignable match in the current facade. Missing or ambiguous registration fails
at runtime. `ModelOrNull<T>()` and `MediatorOrNull<T>()` can return null for
either case. Use them only when absence is meaningful. `ModelByContract<T>()`
and `MediatorByContract<T>()` require an interface and a unique matching actor.
Do not hide a missing required registration with a null-conditional call.

### Ordering, cancellation and progress

- From a mediator, model or facade, two `Execute(...)` submissions are independent
  roots. They can overlap. To guarantee order, submit one root and await fresh
  child commands sequentially inside it. Never reuse a command instance or
  inspect its fields later for a result.
- Awaited children share error history, cancellation and progress with the root.
  A child failure can be recorded without throwing back to the parent. A typed
  result may then be the default value. Check `ErrorOrAbort` before consuming
  the result, performing dependent work or reporting success.
- Decide where cancellation is safe. An awaited child can enter `Run()` after
  cancellation. Protect required cleanup. Use `AbortRequested` or
  `ThrowIfAbortRequested()` at deliberate checkpoints. Cancellation cannot
  undo a completed write. Preserve any transaction or recovery protocol.
- Budget progress with `percentCap` on child calls. A standalone facade or the
  composition parent owns progress. Keep progress callback commands lightweight.
  Shell state changes are lifecycle notifications.
- End long user journeys at a stable state and resume through a later event.
  A short synchronous shell question is supported. Never block an async-only
  UI loop to imitate it. Supply an application-specific asynchronous capability.

### Concurrent edits

If two commands must exclude each other, register an `IRCommandLock` instance
in the owning facade’s `RegisterCommandLocks()`. Each participant overrides
`GetLocks()` to return the registered identities, for example
`new IRCommandLock[] { Lock<PublicationLock>() }`. Lookup alone acquires nothing.

RMVC reserves those gates before `Run()` and releases them after exit handling.
Awaited children can reuse ancestor reservations. Each command declares its own
needs. Keep declarations free of side effects. Progress callbacks and their
descendants cannot declare locks. Keep waits for user input outside the locked
operation. Recheck assumptions after waiting.

Locks are facade-local and coordinate participating operations only. A model,
proxy or shared service remains responsible for its own thread safety. A lock
cannot make a filesystem write atomic or coordinate another process.

### Composing applications

Start with one facade. Add bridging when an independently useful application
needs a capability from another. Keep each application’s actors private.

- The host declares direct children with `RFacade.Child<ModuleFacade>()` in
  `RFacade.Create<HostFacade>(shell, ...)`. The parent initialiser stages each
  direct child with `InitialiseFacadeChild<ModuleFacade>()`. Keep the child’s
  standalone startup valid.
- **Parent to child.** The module owns a gateway derived from
  `RBridge<ModuleFacade>`. Register it in the parent’s `RegisterBridges()`.
  A parent command calls `BridgeChild<ModuleBridge>()` and invokes a narrow
  method that submits a fresh root in the child.
- **Child to parent.** The child defines an interface extending `IRFacade`.
  The parent implements it. A child command uses
  `FacadeParentByContract<IModuleParent>()` to request that capability.
  Handle a missing parent or incompatible host explicitly.
- A destination root has its own execution context. Do not assume an awaited
  result, shared cancellation or a sibling lookup. Define what a response means
  when one is needed. Document who owns a shared service and who merely borrows it.

## Diagnose before adding a workaround

| Symptom | Inspect first |
| --- | --- |
| A click fires twice | Duplicate subscriptions or two separate root submissions. |
| A command finishes but nothing renders | Startup state, mediator registration, view attachment and UI dispatch. |
| A child returns a default value | The shared error history and cancellation state before using the result. |
| A valid approval saves the wrong revision | A live reference in the request or a missing revision check after waiting. |
| Startup fails in a second test | The single runtime per process, including after failed initialisation. |

## Test the promise and hand it back

Check names and locations against the [file checklist](#before-adding-a-file).
Follow each changed contract through its implementation, registration and
callers in every affected host. A build can pass with a misplaced class or
a mismatched responsibility name.

Choose checks that could falsify the specific behaviour. Build against the
actual dependency and target. Pure domain rules can be tested without a facade.
Use a real facade and a recording host for registration, command ordering and
attachment checks. Run independent startup scenarios in separate processes.
RMVC 3.2.0 has no general reset or built-in isolated command test host.

| Change | Useful counterexample |
| --- | --- |
| New view | Detach and reattach, then click once. Two submissions reveal a leaked subscription. |
| New rule | Give two inputs that look similar but must produce different decisions. |
| Composed workflow | Force a child to fail. Verify that dependent writes and success notifications never happen. |
| Save | Change the source after review, then try to commit the stale revision. |
| Shared service | Close one client and verify another can still use it. |
| Port | Run the same business case on both hosts and compare the resulting state. |

For work **in the framework repository**, the library project is `RMVC/RMVC.csproj`.
`python Tests/RMVC.ReadmeChecks/verify.py` builds and runs the README’s single
and composed counter examples with .NET 9. For a consuming app, use its own
build and tests. Do not assume the framework tests validate application rules.

Finish with a short handoff. Name the trigger and command path, what changed
in the actors or contracts, which behaviour stayed the same, what you actually
ran and what remains unverified. Give the next developer a concrete place to
change the rule without needing this conversation.
