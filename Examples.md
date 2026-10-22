The repository's [`Examples`](https://github.com/Mindus1/lawgivers2-mod-library/tree/main/Examples) folder has two small mods:

- Example Library is a library with almost nothing in it. It shows how `[ModLibrary]` makes the Mods window tag a mod as a library and lock it while something needs it.
- Example Mod needs the Example Library and the Mod Manager. It adds a hand button to the HUD with a panel that has one switch, and dummy switches to four tabs of the party and person windows that only write to the log. Each of those tabs lays out its rows differently, which makes it a good test for `GameUi.SwitchRowLike`. It registers with the Mod Manager, so switching it off hides the button and the switches without a restart.

They aren't installed by the build. To try them:

```bash
dotnet build Examples/ExampleMod -c Release
```

Then copy `Examples/ExampleMod/bin/Release/net6.0/ExampleMod.dll` and `Examples/ExampleLibrary/bin/Release/net6.0/ExampleLibrary.dll` into `BepInEx\plugins`. Remove them again when you're done.
