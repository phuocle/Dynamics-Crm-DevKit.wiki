**14. Dataverse Test Project** creates an MSTest project for DevKit Server code. The generated project runs in memory with DataverseFakes.Community 1.3.2 on Windows x64 with .NET Framework 4.6.2.

## Prerequisites

Open a saved `.sln` or `.slnx` containing a DevKit Server project, the production Shared project imported by that Server, and a ProxyTypes project with its `ProxyTypesAssembly` marker.

The generated project references Server and ProxyTypes and imports production `Shared.projitems`. Its `Framework/` folder contains the test helpers, builder, and context descriptor. An existing FakeXrmEasy `Test` project can remain in the same solution with its `SharedTest` dependency.

## Visual Studio

1. Open the solution and choose **Add → New Project → 14. Dataverse Test Project**.
2. Choose the location in Visual Studio, then select **Create** to open the DevKit dialog.
3. In the DevKit dialog, select **Connection ...** and connect to Dataverse. The project name fields become available after the connection succeeds.
4. The default is `<SolutionName>.DataverseTests`. Enter a qualifier in **Name** to get `<SolutionName>.<Name>.DataverseTests`, or use **Edit** to change the full name and press **Enter** to accept it. If the solution has several Server projects, select the one to test. Select **OK** to create the project.
5. Add a class using **17. C# Dataverse Test Class** in the generated project. [Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)

## CLI

Run from the solution directory. This example targets a project with the conventional `Contoso.Server` name.

```powershell
devkit new-project --type DataverseTest --name Contoso.Tests --solution Contoso.slnx
```

To select a different Server, pass `--server-project` with its absolute `.csproj` path or a path relative to the solution. Use `--out` to select the parent directory for the new project. The default is the solution directory. The CLI uses its Dataverse connection settings during scaffolding. The generated tests run in memory after packages are restored. [new-project reference](cli-new-project)

## Related pages

- [C# Dataverse Test Item Template](CSharp-Dataverse-Test-Item-Template)
- [Project Templates](Project-Templates)
