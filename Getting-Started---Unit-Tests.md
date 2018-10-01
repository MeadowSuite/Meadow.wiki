
# Install Prerequisites

* [.NET Core SDK](https://www.microsoft.com/net/download) (>2.1.4)
* [Visual Studio Code](https://code.visualstudio.com/) (>1.27)

### Create Project

Open command line / terminal and navigate create a new C# unit test project with the command `dotnet new console --name YOUR_PROJECT_NAME`

Example :

```sh
dotnet new mstest --name MyProject
cd MyProject
```

### Add the Meadow unit testing framework package

```sh
dotnet add package Meadow.UnitTestTemplate
```