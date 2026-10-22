## What you need

- Lawgivers II with [BepInEx 6 for IL2CPP](https://builds.bepinex.dev/projects/bepinex_be) (x64, build 790 or newer). Start the game once after installing BepInEx, so it can generate the interop assemblies in `BepInEx\interop`.
- `ModLibrary.dll` in `BepInEx\plugins`, from the [releases](https://github.com/Mindus1/lawgivers2-mod-library/releases) or built yourself.
- The .NET SDK, 6 or newer. BepInEx runs plugins on .NET 6, so target `net6.0`.

## The project

Reference BepInEx, the game's interop assemblies you use, and the library. Set `Private` to false on all of them: they are already in the game, and your mod shouldn't ship its own copy of the library.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <GameDir>C:\Program Files (x86)\Steam\steamapps\common\Lawgivers II</GameDir>
  </PropertyGroup>
  <ItemDefinitionGroup>
    <Reference><Private>false</Private></Reference>
  </ItemDefinitionGroup>
  <ItemGroup>
    <Reference Include="$(GameDir)\BepInEx\core\BepInEx.Core.dll" />
    <Reference Include="$(GameDir)\BepInEx\core\BepInEx.Unity.IL2CPP.dll" />
    <Reference Include="$(GameDir)\BepInEx\core\Il2CppInterop.Runtime.dll" />
    <Reference Include="$(GameDir)\BepInEx\interop\Il2Cppmscorlib.dll" />
    <Reference Include="$(GameDir)\BepInEx\interop\Lawgivers.UI.dll" />
    <Reference Include="$(GameDir)\BepInEx\interop\UnityEngine.CoreModule.dll" />
    <Reference Include="$(GameDir)\BepInEx\interop\UnityEngine.UI.dll" />
    <Reference Include="$(GameDir)\BepInEx\interop\Unity.TextMeshPro.dll" />
    <Reference Include="$(GameDir)\BepInEx\plugins\ModLibrary.dll" />
  </ItemGroup>
</Project>
```

The compiler tells you when it needs another interop assembly. The game's own code is spread over `Lawgivers.dll`, `Lawgivers.UI.dll`, `Lawgivers.UI.Elements.dll` and `Somnium.dll`.

## The plugin

```csharp
[BepInPlugin("you.lawgivers2.mymod", "My Mod", "1.0.0")]
[BepInDependency(ModLibrary.Plugin.Guid)]
[ModDescription("One sentence about what My Mod does.")]
public class Plugin : BasePlugin
{
    public override void Load()
    {
        GameEvents.WhenHudReady(hud =>
        {
            // Add HUD buttons and panels here.
        });
    }
}
```

The dependency makes BepInEx load the library before your mod. The [Mod Manager](https://github.com/Mindus1/lawgivers2-mod-manager) reads it too: switching your mod on switches the library on, and the library can't be switched off while your mod needs it. The description is the line under your mod's name in the Mods window.

## When to build UI

Most of the UI helpers copy parts of the game's menus, like the switch from the settings window, so they only work once those menus exist. `Load()` runs before that. Build your UI in `GameEvents.WhenHudReady` or `GameEvents.WhenMainMenuReady`, which run as soon as the HUD or the main menu exists, or right away if it already does. `GameMenus.AddButton` and `GameEvents.AfterRefresh` are the exceptions: they can be called from `Load()`.

The HUD is built once at startup, before a save is loaded. So a HUD button exists on the title screen already, just not visible. Anything that needs the player, like their party or money, has to wait until `GameEvents.Player` is not null.

## Writing a library

If your mod only exists for other mods to use, mark it with `[ModLibrary]`. The Mods window then tags it as a library, lists it at the bottom and keeps it switched on while anything needs it.

```csharp
[BepInPlugin("you.lawgivers2.mylib", "My Library", "1.0.0")]
[ModLibrary]
[ModDescription("Shared code for my mods.")]
public class Plugin : BasePlugin { ... }
```
