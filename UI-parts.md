Panels and windows are built from a few parts. Most of them are copies of the game's settings window, so they look like the game and change with it.

## Panels

`GameUi.CreatePanel(parent, title, width)` is the light panel with the grey title strip that `GameHud.AddPanel` and `GameUi.CreateWindow` use. It's `width` wide and as tall as its content. Position its `Root` yourself, and add content to `Body`, which stacks it top to bottom.

## Switch rows

```csharp
var row = GameUi.CreateSwitchRow(panel.Body, "Unlimited money", "Your money stays at 1T.", on,
    switched => SetCheat(switched));
```

A row with a name, a grey line of details under it and a switch on the right, like in the game's settings. Every second row in the same parent is slightly darker. An empty `details` leaves the line out.

`switched` runs when the player flips the switch. `row.Show(on)` moves the switch without running it, for when the state changed somewhere else. `row.SetLocked(true)` greys the switch out and ignores clicks; the Mods window does that for mods that others need.

For a row inside one of the game's own windows, use `GameUi.SwitchRowLike` instead, see [[Adding to game windows]].

## Scrolling lists

```csharp
var list = GameUi.CreateScrollList(window.Panel.Body, maxHeight: 900);
foreach (var mod in mods) GameUi.CreateSwitchRow(list.Content, mod.Name, mod.Description, mod.On, ...);
list.FitToContent();
```

The list grows with its rows up to `maxHeight` and scrolls after that. Call `FitToContent()` after adding rows, while the list is visible: hidden objects measure 0. To refill it, `Clear()` first. It removes the rows right away, so the new rows start their stripes from the top.

## Buttons

`GameUi.CreateButtonBar(parent)` makes a centered row for buttons, and `GameUi.CreateButton(bar, label, width, onClick)` puts one of the game's big grey buttons in it, the kind under the settings window.

`GameUi.CloneButton(template, parent, label, onClick)` copies any of the game's menu buttons and gives it a new label and click action. The game's buttons react to clicks through an `EventTrigger`, so a plain copy would still do what the original did; this mutes that and adds yours.

## Text

```csharp
GameUi.Text(parent, $"Version {GameUi.Colored("1.2.0", GameUi.AccentColor)}", size: 24, color: GameUi.DetailsColor);
```

Text in the game's font. Rich text tags such as `<color>`, `<b>` and `<size>` work, and `GameUi.Colored` builds a color tag for you.

## Colors and sprites

The panels use a handful of colors that you can use too: `PanelColor`, `StripeColor`, `TitleColor`, `NameColor`, `DetailsColor`, `AccentColor` (the game's orange) and `TagColor`.

`GameUi.FindSprite(name)` finds one of the game's sprites by name, like `Lock`, `Unlock`, `Hand`, `Button` or `Description`. `ui_inspect` from the MCP Server shows the sprite names of whatever is on screen.

## Layout helpers

- `NewChild(name, parent)` creates an empty UI object.
- `Stretch(rect)` makes it fill its parent.
- `LayOutVertically(target, spacing)` stacks children top to bottom, full width, each as tall as it needs.
- `LayOutHorizontally(target, spacing)` lines them up left to right, centered vertically.

These are thin wrappers around Unity's layout groups, set up the way the rest of the parts expect.
