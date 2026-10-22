Sometimes a feature belongs right in one of the game's windows instead of a panel of its own. The Cheat Menu's "Edit relations" switch sits under the relation bars in the party window, and turning it on lets you drag them.

![Switches added to four different tabs of the party and person windows](images/switch-rows.png)

## Switch rows

```csharp
GameEvents.AfterRefresh<UIPersonMain>(tab =>
{
    var row = GameUi.SwitchRowLike(tab.transform, tab.transform.Find("Notes"), "Show notes", showNotes,
        on => showNotes = on);
});
```

`GameUi.SwitchRowLike(list, rowToMatch, name, on, switched)` adds a row with a name and a switch to one of the game's lists. It copies what makes `rowToMatch` look the way it does: its card, the font and color of its text, how far the text sits from the edge, and its height. So it looks like one more row of that list, whether the list sizes its rows or not, and whether the text sits in a layout or is placed by hand.

The game rebuilds and reorders its lists as it likes, so call it on every refresh, from `GameEvents.AfterRefresh`. The first call adds the row. Later calls find it by its name, put it back in place and make the switch show `on`, without running `switched`. So pass the real state each time: if something else changed it, like the Mod Manager switching your mod off, the switch follows.

The row goes at the end of `list`, or right below another row with `below:`. Two rows below each other:

```csharp
var first = GameUi.SwitchRowLike(list, notes, "First", a, on => a = on);
GameUi.SwitchRowLike(list, notes, "Second", b, on => b = on, below: first.Root);
```

By default the row copies the first text in `rowToMatch`. If that's the wrong one, a value instead of a name, say which with `textToMatch:`.

To hide the row while your mod is switched off, use `row.Root.gameObject.SetActive(false)`. `SwitchRow` also has `Show(on)` and `SetLocked(locked)`.

## Draggable bars

Many of the game's bars only show a value. `GameUi.SetDraggable` lets the player drag one:

```csharp
GameUi.SetDraggable(element.Lever.Slider, editing,
    current: () => (relation.value + 50) / 100,
    changed: position => relation.Set(position * 100 - 50));
```

`changed` gets the bar's new position, 0 to 1. `current` says where your data puts the bar. The game redraws bars from its own data all the time, and that moves the slider too; `current` is how the library tells such a redraw from the player dragging, so nothing gets written back then. Call it again with `false` to lock the bar again.

Call it on every refresh as well, since the game creates new bars when it needs them. Calling it again for the same bar only updates it.

## Finding your way around

To add something to a window, you need to know its class, where its list is and what its rows look like. The [MCP Server](https://github.com/Mindus1/lawgivers2-mcp-server)'s `ui_inspect` tool shows all of that for any window, hidden tabs included. Part of what it says about the person window:

```
Main | 480x1064 at 0,0 | UIPersonMain | vertical layout padding 10,0,10,150 spacing 5 UpperCenter, sizes children: width yes height yes, stretches children: width yes height no | Canvas | GraphicRaycaster | fits content: width Unconstrained height PreferredSize
  Notes | 470x60 at 480,-754 | horizontal layout padding 10,10,5,5 spacing 0 MiddleLeft, sizes children: width yes height yes, stretches children: width yes height no | image ActionBox Sliced #FFFFFF50 | layout element min -1x60 preferred -1x60 flexible -1x-1
    Name | 218.74x27.44 at 10,-30 | text "Notes" font Normal 24 #FFFFFFFF Left
```

The tab's class is `UIPersonMain`, the list is the tab itself, and `Notes` is a good row to match. The [[Examples]] add switches to four tabs like this.
