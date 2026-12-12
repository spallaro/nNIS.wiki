## Building and testing

```
dotnet build
dotnet test
```

The .NET 10 SDK is needed. The tests run on all five targets, .NET Framework included, so they need Windows; elsewhere, choose one target: `dotnet test nNIS.Tests -f net10.0`.

`nNIS.Tests` uses a simulated card (`FakeCard.cs`) and checks the commands sent, the fallbacks, `61 XX` and `6C XX`, and the validation of the content. `PcscTransport` and `PcscReaders` need a real reader, so the tests don't reach them: they are tried by hand with the [command-line tool](Command-line-tool).

Tests are run locally, before every release: there is no CI workflow in the repository.

## Building the package

A Release build also produces the NuGet package, `nNIS/bin/Release/nNIS.<version>.nupkg`. Its release notes are `CHANGELOG.md`, and its README is `README-NUGET.md`.

Published packages are strong-name signed (public key token `eaa99419899edc80`): the release build passes `SignAssembly=true` and the key, which is not in the repository. `InternalsVisibleTo` for the tests applies only to unsigned builds, so the tests always run against an unsigned build.

## Static analysis

The repository can be analyzed with SonarQube (project key `nNIS`), including test coverage. From PowerShell, with the server address in `$url` and an analysis token in `$token`:

```powershell
dotnet-sonarscanner begin /k:"nNIS" /n:"nNIS" /v:"<version>" /d:sonar.host.url="$url" /d:sonar.token="$token" /d:sonar.cs.opencover.reportsPaths="nNIS.Tests/TestResults/**/coverage.opencover.xml" /d:sonar.coverage.exclusions="nNIS.Cli/**"
dotnet build nNIS.sln --no-incremental
dotnet test nNIS.sln --no-build --collect:"XPlat Code Coverage" --results-directory nNIS.Tests/TestResults
dotnet-sonarscanner end /d:sonar.token="$token"
```

`nNIS.Cli` is left out of the coverage: it is a demo program, run by hand. `PcscTransport` and `PcscReaders` need a real reader, so the tests don't reach them. Delete `nNIS.Tests/TestResults` before each analysis, so that only the last coverage is read. From Git Bash, set `MSYS_NO_PATHCONV=1` first: otherwise arguments like `/k:` are turned into paths.
