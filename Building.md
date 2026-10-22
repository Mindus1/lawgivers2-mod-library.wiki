You need the .NET SDK (6 or newer) and the game with BepInEx installed and started once.

```bash
dotnet build -c Release
```

The project expects the game in Steam's default folder, `C:\Program Files (x86)\Steam\steamapps\common\Lawgivers II`. If yours is somewhere else, pass `-p:GameDir="..."`, or put a `Directory.Build.props` that sets `GameDir` in the folder above the project:

```xml
<Project>
  <PropertyGroup>
    <GameDir>D:\Games\Steam\steamapps\common\Lawgivers II</GameDir>
  </PropertyGroup>
</Project>
```

The build copies `ModLibrary.dll` into `BepInEx\plugins`, so close the game first. Windows won't let it replace a DLL the game has loaded.

Mods built on the library compile against the installed DLL, so build and install the library before them.

## Releases

Bump the version in `Plugin.cs`, commit, and run:

```bash
powershell -ExecutionPolicy Bypass -File release.ps1
```

It refuses to run with uncommitted changes or when the version's tag exists already. Otherwise it builds the DLL, tags the version, pushes the tag and creates a GitHub release with the DLL attached. There's no build on GitHub: it needs the game's assemblies, which only exist where the game is installed.
