# Install Prerequisites

* [.NET Core SDK](https://www.microsoft.com/net/download) (>2.1.4)
* [Visual Studio Code](https://code.visualstudio.com/) (>1.27)
* [C# Extension for VSCode](https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp)

---

### Setup a unit test project
First, follow the [quick guide to setting up a Solidity test project using Meadow](https://github.com/MeadowSuite/Meadow/wiki/Getting-Started-with-Unit-Tests).

### Install the Solidity Debugger Extension

https://marketplace.visualstudio.com/items?itemName=hosho.solidity-debugger

### Configure launch.json

1. Open your project in VSCode and select the debug panel (located on the left vertical menu bar).
2. At the top left debug dropdown (next to the green play button), select "Add Configuration..."
3. Inside the `.vscode/launch.json` file, add the following configuration:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "solidityMeadow",
            "request": "launch",
            "name": "Debug Solidity (via unit test run)"
        }
    ]
}
```

### Set breakpoints

Open a .sol source file from your `contracts` directory and set breakpoints in a function that gets executed by your C# unit tests.

### Launch the debugger

Select the debug panel again, ensure the correct configuration is selected, and click the green play button.

The unit tests will be executed and your breakpoint will be hit.


![Solidity Debugger Extension](https://raw.githubusercontent.com/MeadowSuite/meadow-docs/master/images/solidity_debugger.gif)