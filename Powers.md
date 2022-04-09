`Power` is the game's general term for all buffs and debuffs that go on the player or enemies, not to be confused with Power cards, which are cards that usually apply `Power`s to the player.

All powers extend from the `AbstractPower` class. The `BasePower` class extends from `AbstractPower` and provides some additional utility to make it easier to set up.

Example of a power that increases damage of attacks.

```java
public class NotStrengthPower extends BasePower implements CloneablePowerInterface {
    public static final String POWER_ID = makeID("NotStrength");
    private static final AbstractPower.PowerType TYPE = AbstractPower.PowerType.BUFF;
    private static final boolean TURN_BASED = false;
    //The only thing this controls is the color of the number on the power icon.
    //Turn based powers are white, non-turn based powers are red or green depending on if they're a buff or debuff.
    //For a power to actually decrease/go away on its own they do it themselves.
    //Look at powers that do this like VulnerablePower and DoubleTapPower.

    public NotStrengthPower(AbstractCreature owner, int amount) {
        super(POWER_ID, TYPE, TURN_BASED, owner, amount);
    }

    public float atDamageGive(float damage, DamageInfo.DamageType type) {
        //If NORMAL (attack) damage, modify damage by this power's amount
        return type == DamageInfo.DamageType.NORMAL ? damage + this.amount : damage;
    }

    public void updateDescription() {
        this.description = DESCRIPTIONS[0] + amount + DESCRIPTIONS[1];
    }

    //Optional, for CloneablePowerInterface.
    @Override
    public AbstractPower makeCopy() {
        return new NotStrengthPower(owner, amount);
    }
}
```

In `PowerStrings.json`:
```json
  "${ModID}:NotStrength": {
    "NAME": "Not Strength",
    "DESCRIPTIONS": [
      "Attacks deal #b",
      " additional damage."
    ]
  }
```
Numbers in power descriptions are always blue, which is what the `#b` is for.

`BasePower` loads its images from the `modid/powers` folder in resources. For this power, you would need a 32x32 image at `modid/powers/NotStrength.png`, and an optional 84x84 higher resolution version at `modid/powers/large/NotStrength.png`. The large version is used for an image flash vfx that occurs when a power is applied. If it is not provided, it will just scale up the lower resolution version, which can look quite pixelated.
