# MobAutoClicker · Issue Tracker

[Report a bug](../../issues/new) · [Browse issues](../../issues) · [Suggest a feature](../../issues/new)

MobAutoClicker is a client-side Fabric mod that automatically attacks mobs under your crosshair. You can choose weapons and targets, adjust the attack cooldown, and stop automatic attacks before your weapon breaks.

## Before opening an issue

Search [existing reports](../../issues?q=is%3Aissue), including closed issues. If you find the same problem, add any new details there. Otherwise, open one issue per problem.

If auto attack seems to have stopped, check these settings first.

- Press **H** to toggle auto attack. It starts off when you join a world.
- Press **O** to open settings. Make sure both the weapon in your main hand and the target mob are selected.
- If durability protection is on, auto attack switches off at **5 durability or less**. Switch weapons and press **H** to turn it back on.

## Report a bug

[Open a new issue](../../issues/new) and copy the template below. Give it a specific title, such as **Indicator stays red after pressing H**.

```markdown
### What happened?

### What did you expect?

### Steps to reproduce
1.
2.
3.

### Setup
- MobAutoClicker version:
- Minecraft version:
- Fabric Loader and Fabric API versions:
- Singleplayer or multiplayer:
- Other mods that might be relevant:

### Attack settings
- Weapon and remaining durability:
- Target mob:
- Cooldown in ticks:
- Durability protection on or off:
```

For crashes, attach the relevant crash report or an excerpt from `logs/latest.log`. Remove private details such as server addresses, chat messages, and personal file paths before posting.

## Suggest a feature

[Open a feature request](../../issues/new) with a title starting with **[Suggestion]**. Describe what you want to do in the game and how the change would help.

## Supported setup for v0.2

Minecraft **1.21.11** · Fabric Loader **0.18.1+** · Fabric API for **1.21.11** · Java **21**

Install the mod on the client only. Check the server’s rules before using automatic attacks in multiplayer.
