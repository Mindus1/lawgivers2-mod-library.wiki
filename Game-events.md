`GameEvents` covers the moments mods usually need, so you don't have to write Harmony patches for them. All of them catch errors: if your handler throws, the error goes to the BepInEx log with your class name, and the other mods' handlers still run.

## The menus and the HUD

```csharp
GameEvents.WhenMainMenuReady(mainMenu => { ... });
GameEvents.WhenHudReady(hud => { ... });
```

Each runs once, as soon as the game has built its main menu or its HUD. If that already happened, it runs right away, so it doesn't matter when you call it. The HUD is built at startup, before a save is loaded.

`GameEvents.MainMenu` and `GameEvents.Hud` give you the same objects later, or null before they exist.

## Every frame

```csharp
GameEvents.HudUpdate += hud =>
{
    var player = GameEvents.Player;
    if (player == null) return; // no game loaded
    player.actions.points = 9;
};
```

`HudUpdate` fires every frame while the HUD exists, which is the whole time after startup, also on the title screen. That's why the handler checks for a player.

A handler that throws is removed after its first error, so a broken mod can't fill the log with the same error 60 times a second.

## The player

`GameEvents.Player` is the local player (`ClientData`), or null while there is none: before a save is loaded, and in a new world while the player is still picking a nation. The game's own `Lawgivers.Instance.Player` throws in both cases.

## Language

```csharp
GameEvents.LanguageChanged += () => myLabel.text = GameText.Translate(texts => texts.Back, "Back");
```

Fires when the game loads its translations at startup and whenever the player picks another language. `GameText.Translate` picks one of the game's own texts and falls back to your English text while the translations aren't loaded yet.

## After a window refreshes

```csharp
GameEvents.AfterRefresh<UIPartyRelations>(tab => { ... });
```

Every window and tab in the game is a `UIBase` (`UIPartyMain`, `UIPersonMain`, `UIPartyRelations` and many more), and the game calls their `RefreshAlways` whenever it redraws them. `AfterRefresh` runs your code right after that, every time. It's the place to add things to the game's own windows, see [[Adding to game windows]].

To find the class behind a window, look at it with the MCP Server's `ui_inspect` tool, which names the game's components on each object, or search the game's code with [Il2CppDumper](https://github.com/Perfare/Il2CppDumper).
