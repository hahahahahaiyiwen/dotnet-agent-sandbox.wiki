# Observability

[Back to Home](Home)

AgentSandbox observability is opt-in and built around `SandboxOptions.Telemetry` plus observer subscriptions.

## Enable telemetry at sandbox construction

```csharp
var sandbox = new Sandbox(options: new SandboxOptions
{
    Telemetry = new SandboxTelemetryOptions
    {
        Enabled = true,
        HostCorrelationMetadata = new Dictionary<string, string>
        {
            ["tenantId"] = "tenant-123",
            ["sessionId"] = "session-456",
            ["requestId"] = "req-789"
        }
    }
});
```

## Event subscription model

```csharp
using var subscription = sandbox.Subscribe(myObserver);
```

You can implement `ISandboxObserver` directly, or use built-in extension observers.

## Application Insights

```csharp
using AgentSandbox.Extensions.Observability;

using var aiSubscription = sandbox.AddApplicationInsights(telemetryClient, opts =>
{
    opts.TrackCommands = true;
    opts.TrackLifecycle = true;
    opts.TrackAsDependency = true;
    opts.IncludeOutput = false;
});
```

## Logging

```csharp
using AgentSandbox.Extensions.Observability;

using var logSubscription = sandbox.AddLogging(logger, opts =>
{
    opts.LogCommands = true;
    opts.LogLifecycle = true;
    opts.LogFileChanges = false; // can be noisy
});
```

## OpenTelemetry

```csharp
using AgentSandbox.Extensions.Observability;

services.AddOpenTelemetry()
    .WithTracing(b => b.AddSandboxInstrumentation())
    .WithMetrics(b => b.AddSandboxInstrumentation());
```

`AddSandboxInstrumentation()` registers the sandbox telemetry source/meter so traces and metrics flow to your configured exporters.

## Current core event scope

- Lifecycle: `Created`, `Executed`, `SnapshotCreated`, `SnapshotRestored`, `Disposed`
- Command execution events
- Error events
- Capability operation events

`FileChangedEvent` and `SkillInvokedEvent` contracts exist, but core emission is currently focused on the event set above.
