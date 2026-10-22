Lawgivers II is an IL2CPP build: the game's C# was compiled to native code, and BepInEx gives your mod generated wrapper classes (the interop assemblies) to talk to it. Most things work like in any Unity project. These don't.

## Casting

A C# cast on a game object throws, even when the type is right. Use `Cast<T>()` when you know the type, `TryCast<T>()` when you don't (it returns null):

```csharp
var rect = transform.Cast<RectTransform>();
var toggle = component.TryCast<UIToggle>();
```

## Delegates

The game's delegates and Unity's events are IL2CPP types, and C# lambdas don't convert to them on their own. The library's `Il2Cpp` class does it:

```csharp
button.onClick.AddListener(Il2Cpp.UnityAction(() => Open()));
toggle.Activate = Il2Cpp.Action(() => SetOn(true));
tooltip.Text(Il2Cpp.StringFunc(() => "My Mod"));
slider.onValueChanged.AddListener(Il2Cpp.Convert<UnityAction<float>>(new Action<float>(value => Moved(value))));
```

## Finding components

`GetComponentInChildren<T>(true)` fails with a constraint error in this version of Il2CppInterop. Use `GetComponentsInChildren<T>(true)[0]` instead.

## Copies of the game's UI

- `UIToggle`'s callbacks `Activate`, `Deactivate` and `All` aren't saved with the object, so a copy has none. Set them yourself, then call `Initialize(on)` to set its look.
- The game's buttons react to clicks through an `EventTrigger`. A copy still does what the original did. `GameUi.CloneButton` mutes that for you.

## Layout

- A new `RectTransform` is 100×100. When you stretch it over its parent, also set `sizeDelta` to zero, or use `GameUi.Stretch`.
- Hidden objects measure 0. Measure a layout (`LayoutRebuilder.ForceRebuildLayoutImmediate`) only while it's shown, and give rows in hidden windows a size of their own.
- `Canvas.rootCanvas` on a hidden canvas returns that canvas, not the root. Use `transform.root` to get to the top of the scene.
- `Destroy` waits until the end of the frame. When you clear a list to fill it again in the same frame, use `DestroyImmediate`, or the old rows still count.

## Patching

Many of the game's methods are `internal` in the game's code but public in the interop assemblies, so you can call them. Harmony patches on the game's methods work, but check whether `GameEvents` already covers what you need: an error in one of its handlers is logged instead of breaking the game's window.
