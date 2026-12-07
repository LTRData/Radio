# Build and validation

Use a .NET SDK supporting the declared targets (for example the .NET 10 SDK). From the repository root:

```sh
dotnet build RigCtlConnection/RigCtlConnection.csproj -c Debug -f net9.0
```

The project targets net48, netstandard2.0, netstandard2.1, net8.0 and net9.0, overriding the broader shared-property list. Build the relevant targets directly; full multi-target builds require .NET Framework reference assemblies. Dependencies include LTRData.Extensions and Microsoft.Extensions.Configuration.Abstractions; net48 and netstandard2.0 also reference LTRData.DiscUtils.Streams.

Debug avoids Release package generation. Outputs are under Debug/<framework>/ or Release/<framework>/; LocalNuGetPath controls package output. Package metadata declares MIT and includes the root README.

Validate protocol framing, response parsing, units, errors, cancellation and reconnection/lifetime using a controlled local fake rigctld endpoint where practical. Actual daemon/device testing is separate; record Hamlib version, backend, radio and platform. Prefer read-only hardware queries and do not request transmission or alter real equipment without explicit authorization. Report actual tests and unavailable configurations.
