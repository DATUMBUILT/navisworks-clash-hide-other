# DATUMBUILT Clash Tools for Navisworks Manage 2027

This is a C# `.NET Framework 4.8` add-in for Autodesk Navisworks Manage 2027. It adds a custom **DATUMBUILT** ribbon tab containing a **Toggle Clash Hide Other** command and assigns **Ctrl+Shift+H** as its keyboard shortcut. The command toggles the real **Hide Other** isolation setting used by Clash Detective.

## Install without Visual Studio

Download the ZIP from the repository's **Releases** page, extract it, close Navisworks, and double-click `Install.cmd`. Restart Navisworks after installation.

## Prerequisites

- Autodesk Navisworks Manage 2027
- Visual Studio 2022 or later with **.NET desktop development** and the **.NET Framework 4.8 targeting pack**

The project references `Autodesk.Navisworks.Api.dll` from:

`C:\Program Files\Autodesk\Navisworks Manage 2027`

If Navisworks is installed elsewhere, pass its directory to the build script.

## Build

Open `Navisworks2027Plugin.sln` in Visual Studio and build **Release**, or run from PowerShell:

```powershell
.\build.ps1
```

For a custom installation path:

```powershell
.\build.ps1 -NavisworksInstallDir 'D:\Autodesk\Navisworks Manage 2027'
```

## Install for the current user

Close Navisworks, then run:

```powershell
.\install.ps1
```

The script builds and installs the bundle to:

`%APPDATA%\Autodesk\ApplicationPlugins\VC.Navisworks2027Starter.bundle`

Start Navisworks Manage 2027, open Clash Detective, and select a clash result. Press **Ctrl+Shift+H**, or choose **DATUMBUILT > Toggle Clash Hide Other**.

To remove it:

```powershell
.\uninstall.ps1
```

## Customize

- Change the command behavior in `src\HelloNavisworksPlugin.cs`.
- Keep the two-part plug-in ID in `[Plugin(...)]` unique. The complete ID here is `DatumBuiltTools2027.VC27`.
- Rename the assembly and bundle before distributing it broadly.
- Compile a separate assembly against each Navisworks major-version API you support.

## Troubleshooting

- **Reference not found:** confirm `Autodesk.Navisworks.Api.dll` exists in the configured Navisworks directory.
- **MSBuild not found:** install Visual Studio 2022 or Build Tools with .NET desktop development.
- **Command is missing:** close all Navisworks instances, reinstall, then restart Navisworks.
- **Load failure:** use the binary built specifically against the Navisworks 2027 API and confirm the target framework is .NET Framework 4.8.

## License

Released under the [MIT License](LICENSE). Autodesk and Navisworks are trademarks of Autodesk, Inc. This project is independently developed and is not affiliated with or endorsed by Autodesk.

