The top-right corner of the HUD has a row of small buttons: Settings, Help and Filters. Mods can add their own buttons to that row, each with a panel that hangs below it. The Cheat Menu's padlock is one of them.

```csharp
GameEvents.WhenHudReady(hud =>
{
    var panel = GameHud.AddPanel("My Mod", width: 700);
    GameUi.CreateSwitchRow(panel.Body, "Fast mode", "Everything happens twice as fast.", false,
        on => SetFastMode(on));

    button = GameHud.AddButton("MyMod", GameUi.FindSprite("Hand"), () => "My Mod",
        () => panel.Root.gameObject.SetActive(!panel.Root.gameObject.activeSelf));
});
```

## Buttons

`GameHud.AddButton(name, icon, tooltip, onClick)` copies the Help button. The first mod button goes left of Filters, every further one a slot further left.

- `icon` is a sprite. `GameUi.FindSprite` finds one of the game's own, such as `Lock`, `Unlock` or `Hand`. Null keeps the question mark.
- `tooltip` is asked each time the player hovers the button, so it can change, or be translated.
- The returned `GameHud.Button` has the button's `Root` and its `Icon`. Swap `Icon.sprite` to show a state, like the Cheat Menu's open and closed padlock.
- `SetVisible(false)` hides the button and moves the other mod buttons over, so there's no gap. That's what a mod should do when it's switched off in the Mods window.

## Panels

`GameHud.AddPanel(title, width, scale)` makes a light panel with a grey title strip, the same as the settings window's header. It hangs just below the button row, lined up with its right edge, and starts hidden. Show and hide it with `panel.Root.gameObject.SetActive`.

The panel uses the settings window's font sizes, which are too big next to the HUD, so it's scaled down to 0.7 by default. `width` is before scaling.

Put your content into `panel.Body`. It stacks its children top to bottom, and the panel grows with them. See [[UI parts]] for what to put in.
