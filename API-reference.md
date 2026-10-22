## GameEvents

| Member | Description |
|---|---|
| `WhenMainMenuReady(action)` | Runs once the main menu exists, or right away if it already does. |
| `WhenHudReady(action)` | Runs once the HUD exists. That happens at startup, before a save is loaded. |
| `AfterRefresh<T>(action)` | Runs every time the game refreshes a window or tab of type `T`, like `UIPartyRelations`. |
| `HudUpdate` | Event that fires every frame while the HUD exists. A handler that throws is removed. |
| `LanguageChanged` | Event that fires when translations load or the player switches language. |
| `MainMenu`, `Hud` | The game's main menu and HUD, or null before they exist. |
| `Player` | The local player, or null while there is none (no game loaded, or a new world still picking its nation). |

## GameMenus and GameHud

| Member | Description |
|---|---|
| `GameMenus.AddButton(name, label, onClick)` | A button below Settings in the main menu and the pause menu. `label` is called again when the language changes. |
| `GameHud.AddButton(name, icon, tooltip, onClick)` | A button in the top-right row, left of Filters. Returns the button and its icon. |
| `GameHud.Button.SetVisible(visible)` | Shows or hides a HUD button. The other buttons move over to close the gap. |
| `GameHud.AddPanel(title, width, scale = 0.7)` | A panel hanging below the top-right row. It starts hidden. |

## GameUi

| Member | Description |
|---|---|
| `CreateWindow(name, title, width)` | A centered window above everything else, with a dark backdrop. Clicking the backdrop, Escape or the game's Close key closes it. Starts closed. |
| `CreatePanel(parent, title, width)` | A light panel with a grey title bar. Put your content into `Body`. |
| `CreateSwitchRow(parent, name, details, on, switched)` | A row with a name, a grey details line and a switch. Every second row is slightly darker. |
| `SwitchRowLike(list, rowToMatch, name, on, switched, below, textToMatch)` | A switch row that looks like one more row of a list in the game's own windows. Call it on every refresh. |
| `SwitchRow.Show(on)`, `SwitchRow.SetLocked(locked)` | Moves the switch without running its callback; greys it out and ignores clicks. |
| `SetDraggable(slider, draggable, current, changed)` | Lets the player drag one of the game's display-only bars. `changed` gets the new position, 0 to 1. |
| `CreateScrollList(parent, maxHeight)` | A list that grows up to `maxHeight` and then scrolls. Call `FitToContent` after adding rows. |
| `CreateButtonBar(parent)`, `CreateButton(parent, label, width, onClick)` | A row of the game's big grey buttons. |
| `CloneButton(template, parent, label, onClick)` | Copies any of the game's menu buttons and gives it a new click action. |
| `Text(parent, text, size, color)` | Text in the game's font. Rich text tags work. |
| `Colored(text, color)` | Wraps a text in a color tag. |
| `FindSprite(name)` | Finds one of the game's sprites, such as `Lock`, `Unlock`, `Hand` or `Button`. |
| `NewChild`, `Stretch`, `LayOutVertically`, `LayOutHorizontally` | Small layout helpers. |
| `PanelColor`, `StripeColor`, `TitleColor`, `NameColor`, `DetailsColor`, `AccentColor`, `TagColor` | The colors the panels use. |

## Everything else

| Member | Description |
|---|---|
| `GameText.Translate(texts => texts.Back, "Back")` | A text from the game's translations, with a fallback while they aren't loaded. |
| `Il2Cpp.Action`, `UnityAction`, `StringFunc`, `Convert<T>` | Turn C# lambdas into the IL2CPP delegates the game expects. |
| `Automation.Register(element, label, read, write, click)` | Makes a custom control usable by test tools like the MCP Server. |
| `[ModDescription("...")]` | The line under your mod's name in the Mods window. |
| `[ModLibrary]` | Marks your mod as a library. |
| `Plugin.Guid` | The library's plugin id, for `[BepInDependency]`. |
