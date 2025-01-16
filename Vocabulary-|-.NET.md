### **.NET Commands**

| **Command**        | **Example and Explanation**                                                                                     |
|---------------------|-----------------------------------------------------------------------------------------------------------------|
| `dotnet build`     | Builds a .NET project and generates the compiled output (DLL or EXE).                                           |
| `dotnet clean`     | Cleans the output of the previous build by removing generated files.                                            |
| `dotnet new`       | `dotnet new console -n MyApp` creates a new console application project.                                        |
| `dotnet run`       | Runs the application from the source code without requiring an explicit build.                                  |
| `dotnet restore`   | Restores project dependencies defined in the project file (e.g., `.csproj`).                                    |
| `dotnet publish`   | Publishes the application for deployment, including all necessary dependencies.                                 |
| `dotnet test`      | Runs unit tests in a .NET test project and outputs the results.                                                 |
| `dotnet pack`      | Creates a NuGet package from a project, typically for distribution.                                             |
| `dotnet sln`       | `dotnet sln add MyProject.csproj` adds a project to a solution file.                                            |
| `dotnet add`       | `dotnet add package Newtonsoft.Json` adds a dependency from NuGet.                                              |
| `dotnet remove`    | `dotnet remove package Newtonsoft.Json` removes a dependency from the project.                                  |
| `dotnet list`      | `dotnet list package` lists installed NuGet packages in the project.                                            |
| `dotnet migrate`   | Migrates an older .NET project (e.g., project.json) to the newer SDK-style format.                              |
| `dotnet tool`      | Manages global and local .NET tools, such as installing or updating CLI tools (`dotnet tool search`).           |
| `dotnet format`    | Formats code according to the project's `.editorconfig` rules.                                                  |
| `dotnet watch`     | Watches for changes in the source files and automatically rebuilds and runs the application.                    |

---

### **.NET Concepts**

| **Keyword**      | **Example and Explanation**                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------------------------|
| Runtime           | The environment that runs .NET applications, such as the **.NET Runtime** or **.NET Core Runtime**.              |
| Framework         | The collection of APIs and libraries provided by .NET for building applications, such as **ASP.NET Core**.       |
| IL               | Intermediate Language. The low-level language that .NET code is compiled into before runtime.                     |
| JIT              | Just-In-Time Compilation. Converts IL to machine code at runtime for execution.                                   |
| AoT              | Ahead-of-Time Compilation. Compiles IL into native machine code before runtime for faster startup and performance.|
| NuGet            | The package manager for .NET, used to install and manage libraries and tools.                                     |
| Solution          | A container for multiple projects in .NET, defined by a `.sln` file.                                             |
| Project           | A single buildable application or library in .NET, defined by a `.csproj` file.                                  |
| Dependency        | External libraries or packages required by a project, managed by NuGet.                                          |
| Target Framework  | Specifies the framework version that a .NET project targets (e.g., `net6.0`).                                   |
| CLI               | Command-Line Interface. The `dotnet` CLI allows developers to manage .NET projects and workflows via commands.   |
| GC | Garbage Collection automatically reclaims unused memory during runtime.                                    |
