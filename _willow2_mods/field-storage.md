---
pyproject_url: https://raw.githubusercontent.com/assassovich/bl2-weapon-collector/field-storage-v0.4.0/field_storage/pyproject.toml
mod_categories: utility
title: "Field Storage - Bank & Stash"
---

**Preview release (0.4.0): public matchmaking has not been verified.**

Open Borderlands 2's native **character bank (F10)** and **shared stash (F11)** during gameplay. Field Storage is a standalone alternative to Bank & Stash Anywhere for **Borderlands 2 on PC**. It uses your existing storage; there is no migration, extra capacity, or automatic item transfer.

## Install and use

1. Install the [Willow2 Python SDK](https://bl-sdk.github.io/willow2-mod-db/) and close the game.
2. Download [`field_storage.sdkmod`](https://github.com/assassovich/bl2-weapon-collector/releases/download/field-storage-v0.4.0/field_storage.sdkmod) from the release assets. Put it in `sdk_mods` without extracting or renaming it.
3. Enable **Field Storage — Bank & Stash** in **Mods**. If you have the original [Bank & Stash Anywhere](https://bl-sdk.github.io/willow2-mod-db/mods/bankstashanywherebasa/), leave it disabled so that only one mod handles the shortcuts. Weapon Collector and Shop & Loot are not required.
4. Press **F10** for the bank or **F11** for the shared stash while controlling your character. Both keys are rebindable in the mod's **Key Bindings** menu. Transfers follow the normal game rules. Select an empty destination slot when you want to move an item without swapping it with another one.

![The game's native bank after opening it with Field Storage.]({{ "/assets/mods/willow2/field-storage/bank.jpg" | relative_url }})

![The game's native shared stash after opening it with Field Storage.]({{ "/assets/mods/willow2/field-storage/shared-stash.jpg" | relative_url }})

## Localization and startup

The mod follows the game's language for its title, description, shortcuts and notices: English, French, German, Italian, Spanish, Russian, Japanese, Korean and Traditional Chinese. The game's own storage panels keep their original language. Field Storage does not load storage resources at game startup or on enable, and it does not load `Glacial_P`.

## Co-op preview

Solo play and a guest on an unmodded System Link (LAN) host were exercised in game. This preview permits shortcuts for both hosts and guests in recognized LAN and public sessions, but LAN hosting with a guest and genuine public matchmaking have not completed acceptance. Testing the public-mode logic on an offline copy is not a public matchmaking test. Use a disposable item or a backed-up save for your first co-op trial.

Disable the mod in **Mods**, or close the game and remove its `.sdkmod` to uninstall. Items stay wherever the native game saved them. [Report an issue](https://github.com/assassovich/bl2-weapon-collector/issues) without attaching your saves or full logs.
