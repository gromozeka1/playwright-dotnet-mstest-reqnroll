---
name: dotnet-framework
description: Build, test, format, pack, and validate the HardPoint.Testing NuGet package.
---

# .NET Framework Workflow

- Build: `dotnet build TestAutomation.slnx`
- Unit tests: `dotnet test HardPoint.Testing.Tests/HardPoint.Testing.Tests.csproj`
- Format: `dotnet format TestAutomation.slnx --verify-no-changes`
- Pack: `dotnet pack HardPoint.Testing/HardPoint.Testing.csproj -c Release -o artifacts`

Keep package changes in `HardPoint.Testing/` and consumer-specific sources out of this repository.
Do not add package versions to individual `.csproj` files. Update `Directory.Packages.props` for CPM changes.
