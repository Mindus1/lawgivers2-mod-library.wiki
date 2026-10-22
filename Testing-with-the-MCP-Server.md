The [MCP Server](https://github.com/Mindus1/lawgivers2-mcp-server) mod lets AI tools such as Claude Code look at the running game and click through it, so they can test your mod instead of guessing whether it works. Your mod doesn't need to reference it.

## What works on its own

The server finds buttons, switches, sliders, text fields and dropdowns by their components: Unity's `Button`, `Toggle`, `Slider`, `TMP_InputField` and `TMP_Dropdown`, the game's `UIToggle` and `UISlider`, and anything with an `EventTrigger` that reacts to clicks. Everything the library builds is made of those, so HUD buttons, menu buttons, switch rows and window buttons all work without anything extra.

Each element's id is its path in the scene, like `UI/ModsWindow/Panel/Body/List/Rows/Cheat Menu/UIToggle(Clone)`. Give your objects clear names: `SwitchRowLike` and `CreateSwitchRow` name the row after its text, so an AI can say `ui_set "Edit relations" on`.

## Custom controls

For anything else, tell the library what the control does:

```csharp
Automation.Register(picker.gameObject, label: "Party color",
    read: () => ColorUtility.ToHtmlStringRGB(current),
    write: text => SetColor(text),
    click: null);
```

- `label` is what the tools call it. Leave it out and they take a text near it.
- `read` gives the value `ui_list` shows.
- `write` is what `ui_set` calls, with the text the AI passed.
- `click` replaces the normal pointer click for `ui_click`.

Leave out what doesn't apply. Registering the same object again replaces the old entry, and entries whose object was destroyed drop out by themselves.
