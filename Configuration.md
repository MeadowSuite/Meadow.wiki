### Configuration

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="SolcVersion" value="0.4.24"/>
    <add key="SolcOptimizer" value="0" />
    <add key="ExternalNodeHost" value="localhost:7545"/>
    <add key="OnlyUseExternalNode" value="False"/>
    <add key="DefaultGasLimit" value="6000000" />
    <add key="AccountCount" value="120" />
    <add key="AccountBalance" value="2300"/>
  </appSettings>
</configuration>
```

### Specifying Solc Version

### Programmatic Configuration

```cs
[TestClass]
public static class GlobalSetup
{
    [AssemblyInitialize]
    public static void Init()
    {
        // Directories or exact contract files can be excluded.
        Global.HideSolidityFromReport(
            "Migrations.sol", 
            "lib_example/TestContracts", 
            "lib_example/ignore.sol"
        );

        Global.DefaultGasLimit = 6000000;
        Global.AccountCount = 120;
        Global.AccountBalance = 2300;
    }
}
```