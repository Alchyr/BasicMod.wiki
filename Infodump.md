This page is for smaller chunks of information that are helpful but where an individual page would be excessive.

## Keywords

Keywords should always be capitalized. Base game keywords can be used directly as-is. Keywords from your mod must be prefixed with your mod's id, converted to lowercase. Keywords in card text are automatically detected. For relics, keywords must be prefixed with #y to be handled properly. For powers, there is no keyword detection. Power descriptions are only seen as tooltips when hovering over the player, and if tooltips could generate other tooltips that could cause a lot of problems.

Example of a mod with the id "Hello" using the keyword "world" and the keyword Strength. If your mod's ID is entirely lowercase, you can use `${modID}:World` instead of `hello:World`.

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

---

## Card Type

Any card that deals damage to an enemy and is affected by damage modifiers should be an attack. If a card is affected by damage modifiers and is not an attack, that results in strange interactions with relics like Pen Nib.

If a card gives the player a long-term benefit for the combat or run, it should likely be a power. Especially if it applies a power to the player. If it has to target an enemy, it's a Skill.

Permanent card with negative effects: Curse.

Temporary card with negative effects: Status.

Anything else: it's a Skill.

## Card Target

NONE - Cards that don't directly interact with the player or an enemy.
SELF - Cards that directly affect the player. Block cards, power cards. The base game is a bit inconsistent with these two. Warcry targets SELF, while Skim targets NONE.
ENEMY - Cards that directly target a single enemy.
SELF_AND_ENEMY - Cards that directly target a single enemy but also affect the player. The only base game example is Spot Weakness.
ALL_ENEMY - Cards that affect all enemies. This includes cards that damage a random enemy, such as Sword Boomerang.
ALL - Cards that affect everyone.

In terms of functionality, only ENEMY and SELF_AND_ENEMY are different from the rest, adding a targeting arrow and passing the targeted monster to the `use` method of the card. The rest of the targeting types are identical other than displaying a targeting reticle on their targets. All of them will just pass `null` for the monster target of the `use` method, and the player parameter of `use` is *always* the same as `AbstractDungeon.player`.

---

## @Override

You'll probably see the `@Override` annotation in front of quite a few methods in your code. What does `@Override` do? Nothing at all- your code will work exactly the same whether it's there or not. `@Override` isn't there for the code, it's there for you. When a method has the `@Override` annotation, that tells the compiler that you're trying to override a method. If a method has the annotation but doesn't override anything, the compiler will give you an error to let you know that there's something wrong.