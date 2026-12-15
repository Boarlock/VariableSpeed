# Variable Speed

A RimWorld mod that automatically speeds the game up while your colony sleeps, so nights pass quickly without you having to babysit the time controls.

## How it works

- When every free colonist on the map is asleep, the mod sets the game speed to superfast.
- If you change the speed yourself, the mod treats that as a player override and backs off for a configurable duration (6, 12, 24, or 48 in-game hours; 12 by default) before resuming automatic control.
- An optional setting unpauses variable speed when you manually set the game to superfast.
- Optional developer logging is available in the mod settings for debugging.

Settings are under **Options → Mod settings → Variable Speed**.

## Building from source

This is the C# source for the mod. Building it requires references to RimWorld's managed assemblies (`Assembly-CSharp.dll`, UnityEngine modules) and Harmony; the project file's reference paths point at a local RimWorld install and will need adjusting for your machine.

## License

Licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE) for the full text. Third-party components (such as Harmony) remain under their own licenses.
