
# Install Prerequisites

* [.NET Core SDK](https://www.microsoft.com/net/download) (>2.1.4)
* [Visual Studio Code](https://code.visualstudio.com/) (>1.27)

### Setup Project

Open command line / terminal and create a new C# unit test project with the command `dotnet new console --name YOUR_PROJECT_NAME`

Example:
```sh
dotnet new mstest --name MyProject
```

Add the Meadow unit testing framework package with the command `dotnet add package Meadow.UnitTestTemplate`

```sh
cd MyProject
dotnet add package Meadow.UnitTestTemplate
```

