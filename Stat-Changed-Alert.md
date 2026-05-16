## Stat Changed Alert

Stat Changed is an alert type that can act as a trigger for your alerts. You can choose from any of the 23 OSRS skills, and any time that stat / skill is changed by the specified amount, it will fire. 

![image](https://github.com/adamk33n3r/runelite-watchdog/assets/166973821/16c27cca-537a-4459-9a6e-4bf33eb84c5a)

You can choose from several comparators:
* == (Equal to)
* != (Does not equal)
* < (Less than)
* &#62; (Greater than)
* <= (Less than or equal to)
* &#62;= (Greater than or equal to)

## Mode

The **Mode** dropdown controls how the changed amount is interpreted.

> 📷 **Screenshot needed:** _The Stat Changed alert panel showing the Mode dropdown with Relative and Absolute options_

### Relative (default)
The amount is compared against the **change** in the stat from one tick to the next. Positive values detect boosts; negative values detect drains.

Examples:
- Changed amount = `-5`, comparator = `<=` → fires when a skill drains by 5 or more in a single tick
- Changed amount = `1`, comparator = `>=` → fires on any boost to the skill

### Absolute
The amount is compared against the **actual current level** of the skill (after boosts and drains are applied).

Examples:
- Changed amount = `1`, comparator = `==` → fires when your Hitpoints drops to exactly 1
- Changed amount = `50`, comparator = `<=` → fires when your Prayer falls to 50 or below

Use **Absolute** mode when you care about the current value of the stat, not how much it changed.