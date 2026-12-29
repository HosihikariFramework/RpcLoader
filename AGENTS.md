# AGENTS.md

Out-of-process loader for the Hosihikari Framework. Plugins run as child processes and speak
line-delimited JSON-RPC 2.0 over stdio.

## Repository map

- `src/` — process supervision, protocol, and loader registration.
- `host/` — full assertion host, including child processes for each protocol definition.
- `test/` — protocol regression tests and fixtures.
- `protocol/` — the RPC protocol definitions for Node, Python, Java, Kotlin, and QuickJS.
- `pack.ps1` — build the `hosihikari-rpc` release archive.

## Build and verify

```bash
dotnet run --project host/Hosihikari.PluginLoader.Rpc.Host.csproj -c Release --nologo
dotnet run --project test/Hosihikari.PluginLoader.Rpc.Regression.csproj -c Release --nologo
pwsh ./pack.ps1 -Version 1.0.0 -OutputRoot artifacts
```

The host needs sibling `PluginManager`, `Plugin.Abstractions`, and `DotNetCorePlugins` checkouts, plus Node 24,
`qjs`, Python, JDK 21, and `kotlinc` on `PATH`. Under Endstone, use an absolute runtime path because
the CLI replaces the child `PATH`.

## Invariants

- The package is a plugin package named `hosihikari-rpc`; it registers itself during `OnLoad`.
- Protocol definitions copied into `RpcPluginTemplate` (`protocol/node`, `protocol/python`,
  `protocol/java/hosihikari`) must match their template copies byte for byte.
- Queues are bounded; Node and QuickJS host requests time out after 30 seconds; notifications keep
  wire order.
- Child processes receive an argument list, never a shell string. Unload exits the child.
- Operator-facing messages come from `src/Resources/LoaderStrings.resx` (neutral English) and
  `LoaderStrings.zh.resx`; exception messages are English (FX-0050).
- Public default branches are protected. Work on a branch, open a pull request, and squash merge.

## Context

- Design decisions and terminology are kept by maintainers outside the public repositories; ask for
  the relevant decision when changing lifecycle or public API.
- [Out-of-process guide](https://hoshi.srcz.one/framework/develop/authoring-rpc/) and
  [RpcPluginTemplate](https://github.com/HosihikariFramework/RpcPluginTemplate).
