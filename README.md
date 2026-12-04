# Searulic for .NET

Open source C# libraries from [Searulic](https://github.com/Searulic), published to NuGet under the [BSD 3-Clause License](LICENSE).

Each library lives in this one repository but ships as its own NuGet package, with its own version number. Libraries that depend on each other reference each other's projects here, so a change that spans several packages can be made, built and tested in one pull request.

## Packages

| Package       | Description                                  |
| :------------ | :------------------------------------------- |
| *Coming soon* | The first Searulic packages are on their way. |

## Repository layout

```text
src/                       One folder per package, named after its package ID
tests/                     One test project per package, named <package>.Tests
Searulic.slnx              The solution, holding every project in the repository
Directory.Build.props      Shared compiler, analyser and package settings
Directory.Build.targets    Packs the licence and each package's README
Directory.Packages.props   The version of every NuGet package any project uses
BannedSymbols.txt          APIs the banned API analyser refuses
nuget.config               Where packages restore from, and the signatures they need
global.json                The .NET SDK and test runner to use
```

## Building

You need the .NET 10 SDK, version 10.0.404 or later. Any newer SDK works too, and CI builds with .NET 10 to make sure it still does.

Packages target .NET Standard 2.0 unless a project says otherwise, so they work on .NET Framework and modern .NET alike. Tests run twice: on .NET 10, and on .NET Framework 4.7.2.

```powershell
dotnet build Searulic.slnx
```

```powershell
dotnet test --solution Searulic.slnx
```

```powershell
dotnet pack Searulic.slnx --configuration Release --output artifacts/packages
```

The .NET Framework tests need Windows. On Linux or macOS, add `--framework net10.0` to run only the .NET 10 tests.

Every warning is an error, and code style is checked as part of the build. Run `dotnet format Searulic.slnx` to fix formatting before you push. CI runs the same checks on every pull request, as `.github/workflows/build.yml` shows.

## Adding a package

1. Create the project at `src/Searulic.<Name>/Searulic.<Name>.csproj`. Its folder and file must share the package's name, as its nuget.org project link points to that folder.
2. Add a `README.md` beside the project file. It becomes the package's page on nuget.org, and packing fails without one.
3. Create its tests at `tests/Searulic.<Name>.Tests/Searulic.<Name>.Tests.csproj`, with a project reference to the package. `tests/Directory.Build.props` sets up xUnit v3 on Microsoft.Testing.Platform for you, on both .NET 10 and .NET Framework 4.7.2.
4. Add both projects to the solution, under the `src` and `tests` folders.
5. Restore, and commit the `packages.lock.json` that appears beside each project.

A package's project file needs little more than a description:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <Description>What the package does, in a sentence or two.</Description>
    <PackageTags>searulic</PackageTags>
  </PropertyGroup>
</Project>
```

Only projects under `src` are packed. To build for more than one framework, set `TargetFrameworks` and clear `TargetFramework`, which `Directory.Build.props` sets to `netstandard2.0`:

```xml
<TargetFrameworks>netstandard2.0;net10.0</TargetFrameworks>
<TargetFramework />
```

## Versioning and releasing

Each package has its own version, which [MinVer](https://github.com/adamralph/minver) reads from git tags named after the package:

- A commit tagged `Searulic.Foo-v1.2.3` builds Searulic.Foo as version 1.2.3.
- Between tags, a package builds as a prerelease of its next patch, such as `1.2.4-alpha.0.5`. A package with no tags yet builds as `0.0.0-alpha.0.N`.
- The assembly version changes only with the major version, so .NET Framework apps need no new binding redirects for minor and patch updates.

To release a package:

1. Make sure the commit is on `main`, and that every sibling package it depends on is already released. Packing a stable release that depends on an unreleased sibling fails with NU5104.
2. Tag the commit with the package's name and new version, then push the tag:

   ```powershell
   git tag Searulic.Foo-v1.2.3
   ```

   ```powershell
   git push origin Searulic.Foo-v1.2.3
   ```

3. `.github/workflows/publish.yml` then builds and tests the repository, packs that one package, and pushes it and its symbols to nuget.org. It also creates a GitHub release for the tag, with the package attached.

For a prerelease, add a label to the version, such as `Searulic.Foo-v1.3.0-rc.1`.

## Dependencies

- **Versions live in `Directory.Packages.props`.** A project's `PackageReference` names a package without a version, and transitive dependencies are pinned there too.
- **Lock files are committed.** Restore writes a `packages.lock.json` beside each project. CI restores in locked mode and fails with NU1004 if a lock file is out of date, so commit updated lock files along with whatever changed them.
- **Packages come only from nuget.org.** `nuget.config` ignores any other feed on the machine, and refuses packages that aren't signed by nuget.org.
- **Dependabot** proposes updates to NuGet packages, the .NET SDK and GitHub Actions.

## Code analysis

Every project runs these analysers, with their rules set as errors in `.editorconfig`:

- The .NET SDK's own analysers, at `latest-all`
- [Meziantou.Analyzer](https://github.com/meziantou/Meziantou.Analyzer)
- [Roslynator](https://github.com/dotnet/roslynator)
- [Microsoft.CodeAnalysis.BannedApiAnalyzers](https://github.com/dotnet/roslyn/blob/main/src/RoslynAnalyzers/Microsoft.CodeAnalysis.BannedApiAnalyzers/BannedApiAnalyzers.Help.md), reading `BannedSymbols.txt`
- [Microsoft.Extensions.StaticAnalysis](https://www.nuget.org/packages/Microsoft.Extensions.StaticAnalysis)

When a rule truly doesn't fit, suppress it where it fires with `[SuppressMessage]` and a `Justification`, rather than turning it off for the whole repository.

## Contributing

Bug reports, ideas and pull requests are welcome. Open an issue to start the conversation, and for a larger change, talk it through there before you start.

## License

Every package in this repository is released under the [BSD 3-Clause License](LICENSE).
