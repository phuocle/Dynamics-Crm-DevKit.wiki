**14. Dataverse Test Project** creates an MSTest project for DevKit Server code. The generated project runs in memory with DataverseFakes.Community 1.3.2 on Windows x64 with .NET Framework 4.6.2.

## Prerequisites

Open a saved `.sln` or `.slnx` containing a DevKit Server project, the production Shared project imported by that Server, and a ProxyTypes project with its `ProxyTypesAssembly` marker.

The generated project references Server and ProxyTypes and imports production `Shared.projitems`. It includes a README and a `Framework/` folder with the test helpers, builder, and context descriptor. `SharedTest` is a dependency of the legacy FakeXrmEasy `Test` workflow. Both types of test project can coexist in the same solution.

## Visual Studio

1. Open the solution and choose **Add → New Project → 14. Dataverse Test Project**.
2. Choose the location in Visual Studio, then select **Create** to open the DevKit dialog.
3. In the DevKit dialog, select **Connection ...** and connect to Dataverse. The project name fields become available after the connection succeeds.
4. The default is `<SolutionName>.DataverseTests`. Enter a qualifier in **Name** to get `<SolutionName>.<Name>.DataverseTests`, or use **Edit** to change the full name and press **Enter** to accept it. If the solution has several Server projects, select the one to test. Select **OK** to create the project.
5. Add a class using **17. C# Dataverse Test Class** in the generated project. [Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)

## CLI

Run these commands from the solution directory with a configured project `.env` or supply the Dataverse connection options on both scaffold commands. The example assumes `Contoso.Server.OnUpdate` is a discoverable class in the referenced Server project.

```powershell
devkit new-project --type DataverseTest --name Contoso.DataverseTests --solution Contoso.slnx --plain
devkit new-item --type DataverseTest --project Contoso.DataverseTests --test-target Contoso.Server.OnUpdate --plain
dotnet test .\Contoso.DataverseTests\Contoso.DataverseTests.csproj
```

The interactive CLI suggests `<SolutionName>.DataverseTests`. When selecting the Server project, it prefers `<SolutionName>.Server` and otherwise uses the sole eligible Server project. Pass `--server-project` to select a particular Server by its absolute `.csproj` path or by path relative to the solution.

Project `--out` sets the parent directory for the new project and defaults to the solution directory. Once packages are restored, `dotnet test` runs the generated tests in memory. Replace the generated `_01` inconclusive assertion with a test of your application behavior. [new-project reference](cli-new-project) · [new-item reference](cli-new-item)

## Related pages

- [C# Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)
- [Project Templates](Project-Templates)
