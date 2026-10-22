The Mod Manager's MODS button is a menu button: it sits below Settings in the main menu and in the pause menu, and opens a window over everything else.

```csharp
GameUi.Window window = null;

GameMenus.AddButton("MyMod", () => "My Mod", () =>
{
    window ??= GameUi.CreateWindow("MyModWindow", "My Mod", width: 900);
    window.Open();
});
```

## Menu buttons

`GameMenus.AddButton(name, label, onClick)` can be called from `Load()`. The buttons appear once the menus exist, in both menus, below Settings and below the buttons other mods added before yours. The menus have a fixed height, so the library makes room for each new button.

`name` is the object's name and has to be unique. `label` is asked again whenever the language changes, so you can return a translated text.

## Windows

`GameUi.CreateWindow(name, title, width)` makes a window in the middle of the screen, above the game's own windows, with a dark backdrop. Clicking the backdrop closes it, and so do Escape and the game's Close key: they close the window on top, and the game doesn't see that press, so the pause menu underneath stays as it is. It starts closed: call `Open()` and `Close()`, or check `IsOpen`.

The window is a [[panel|UI parts]] (`window.Panel`), so you fill `window.Panel.Body` like any other panel. It's the same in the main menu and in a running game.

Create the window the first time it's opened, as above, not at startup. The parts are copied from the game's settings window, which has to exist, and a window that's open while you fill it can measure its content. Hidden objects measure 0, which matters for scrolling lists.

A window usually ends with a row of buttons:

```csharp
var buttons = GameUi.CreateButtonBar(window.Panel.Body);
GameUi.CreateButton(buttons, "Back", 300, window.Close);
```
