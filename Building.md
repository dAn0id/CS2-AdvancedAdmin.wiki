## Build from the repository root

Use the .NET 10 SDK. On Linux, run these checks with Python 3.9 or later.

```sh
dotnet build CS2-SimpleAdmin.sln -c Release
dotnet build Modules/CS2-SimpleAdmin_ServerBotManager/CS2-SimpleAdmin_ServerBotManager.sln -c Release
sh -n setup.sh
python3 test_setup.py
dotnet run --project tests/Panorama -c Release
dotnet run --project tests/IpHistory -c Release
```

The installer tests check known direct engine bindings, package integrity and configuration changes. The .NET tests cover menu navigation and IPv4 history. They cannot validate third-party signatures or client rendering.

The [Panorama source](https://github.com/dAn0id/CS2-AdvancedAdmin/tree/main/hud/panorama) ships separately through the Workshop. Building the managed plugin does not publish UI assets. After changes, run the [server and client checks](https://github.com/dAn0id/CS2-AdvancedAdmin/wiki/Doctor).

[Module documentation](https://github.com/dAn0id/CS2-AdvancedAdmin/blob/main/Modules/CS2-SimpleAdmin_ServerBotManager/README.md) · [Build workflow](https://github.com/dAn0id/CS2-AdvancedAdmin/actions/workflows/build.yml)
