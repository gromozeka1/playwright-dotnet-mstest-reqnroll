---
name: smoke-validation
description: Validate the packed NuGet package in its browser smoke-test project.
---

# Smoke Package Validation

```sh
dotnet pack HardPoint.Testing/HardPoint.Testing.csproj -c Release -p:Version=0.0.0-smoke -o artifacts-smoke
dotnet test HardPoint.Testing.SmokeTests/HardPoint.Testing.SmokeTests.csproj -c Release
```

Use this for package-surface validation. Full behavior belongs in `hardpoint-tests`.
