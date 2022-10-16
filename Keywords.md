Keywords should always be capitalized. Base game keywords can be used as-is. 

Keywords from your mod must be prefixed with your mod's id, in lowercase. Keywords in card text are automatically detected. For relics, keywords must be prefixed with #y to work properly. For powers, there is no keyword detection. Power descriptions are only seen as tooltips when hovering over the player, and if tooltips could generate other tooltips that could cause a lot of problems.

---

Example of a mod with the id "Hello" using the keyword "World" and the keyword Strength. If your mod's ID is entirely lowercase, you can use `${modID}:World` instead of `hello:World`.

In `Keywords.json`:

```json
  {
    "PROPER_NAME": "World",
    "NAMES": [
      "world"
    ],
    "DESCRIPTION": "This is a description of what the keyword does."
  },
```

In card text: `"Gain 1 Strength. NL Next turn, gain 1 hello:World."`

In a relic: `"At the start of each combat, gain #b1 #yStrength and #b1 #yhello:World."` (Numbers are also colored blue in relics and powers.)

In a power: `"At the start of each turn, gain #b1 #yStrength and #b1 #yWorld."`

Since the keywords in a power description aren't detected, you just write what you want the player to see.