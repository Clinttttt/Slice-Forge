# SliceForge

<!-- shortcut: downloads badge is a static floor (shields cannot sum packages); raise it when the NuGet profile total passes the next step. -->
[![NuGet version](https://img.shields.io/nuget/vpre/SliceForge.Core?label=nuget&color=512BD4)](https://www.nuget.org/packages/SliceForge.Core)
[![NuGet downloads across 7 packages: 1.7k+](https://img.shields.io/badge/downloads-1.7k%2B-512BD4)](https://www.nuget.org/profiles/Clint)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-512BD4)](https://github.com/Clinttttt/Slice-Forge/blob/main/LICENSE)

SliceForge helps .NET developers build ASP.NET Core APIs one feature at a time. Each feature keeps its endpoint, command or query, and handler together. Teams can start with a working API template or adopt individual packages in an existing application.

SliceForge targets .NET 10 and is in preview. The current release is `0.1.0-preview.4`, and public APIs may change before 1.0. It does not depend on MediatR or any other mediator library.

## Quickstart

With the .NET 10 SDK installed, create an API from the published preview template and run its HTTP tests:

```shell
dotnet new install SliceForge.Templates@0.1.0-preview.4
dotnet new sliceforge-api -n DispatchFlow -o DispatchFlow
cd DispatchFlow
dotnet test DispatchFlow.slnx
dotnet run --project src/DispatchFlow.Api
```

Open `/examples` at the address printed by the API. The generated project includes a GET query and a greeting command. Follow either endpoint into its handler to see a complete slice.

Validation and observability are enabled by default. To choose them independently, pass `--UseValidation false` or `--UseObservability false` to `dotnet new sliceforge-api`.

## Packages

| Package | Use it to | Downloads |
| --- | --- | --- |
| [SliceForge.Core](https://www.nuget.org/packages/SliceForge.Core) | Model commands, queries, results, and errors independently of ASP.NET Core. | ![SliceForge.Core downloads](https://img.shields.io/nuget/dt/SliceForge.Core) |
| [SliceForge.Runtime](https://www.nuget.org/packages/SliceForge.Runtime) | Dispatch messages to handlers registered explicitly or discovered at startup. | ![SliceForge.Runtime downloads](https://img.shields.io/nuget/dt/SliceForge.Runtime) |
| [SliceForge.AspNetCore](https://www.nuget.org/packages/SliceForge.AspNetCore) | Map result failures to HTTP responses and supply your own success response. | ![SliceForge.AspNetCore downloads](https://img.shields.io/nuget/dt/SliceForge.AspNetCore) |
| [SliceForge.Validation](https://www.nuget.org/packages/SliceForge.Validation) | Run FluentValidation rules before a message reaches its handler. | ![SliceForge.Validation downloads](https://img.shields.io/nuget/dt/SliceForge.Validation) |
| [SliceForge.Observability](https://www.nuget.org/packages/SliceForge.Observability) | Record logs, activities, and metrics for message execution. | ![SliceForge.Observability downloads](https://img.shields.io/nuget/dt/SliceForge.Observability) |
| [SliceForge.Templates](https://www.nuget.org/packages/SliceForge.Templates) | Generate a Minimal API and its tests with `dotnet new`. | ![SliceForge.Templates downloads](https://img.shields.io/nuget/dt/SliceForge.Templates) |
| [SliceForge.Tool](https://www.nuget.org/packages/SliceForge.Tool) | Select template options interactively and check the local SDK and template installation. | ![SliceForge.Tool downloads](https://img.shields.io/nuget/dt/SliceForge.Tool) |

To add SliceForge to an existing ASP.NET Core project, install dispatch and HTTP mapping. Runtime brings in the Core contracts. Add Validation or Observability only when you need them.

```shell
dotnet add package SliceForge.Runtime --version 0.1.0-preview.4
dotnet add package SliceForge.AspNetCore --version 0.1.0-preview.4
```

## Learn more

- [Todos sample API](https://github.com/Clinttttt/Slice-Forge/tree/main/samples/SliceForge.Sample.Api): create, fetch, and complete todos with explicitly registered handlers and a validator. From a clone, run `dotnet run --project samples/SliceForge.Sample.Api`.
- [Architecture guide](https://github.com/Clinttttt/Slice-Forge/blob/main/docs/architecture.md): package boundaries, handler registration, and execution order.
- [Design decisions](https://github.com/Clinttttt/Slice-Forge/tree/main/docs/decisions): the recorded reasoning behind each design choice.
- [Roadmap](https://github.com/Clinttttt/Slice-Forge/blob/main/docs/roadmap.md): planned and in-progress work.

## Build from source

From the repository root:

```shell
dotnet restore
dotnet format --verify-no-changes
dotnet build SliceForge.slnx -c Release
dotnet test SliceForge.slnx -c Release
```

## License

SliceForge is licensed under the [Apache License 2.0](https://github.com/Clinttttt/Slice-Forge/blob/main/LICENSE).
