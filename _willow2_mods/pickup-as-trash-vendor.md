---
pyproject_url: https://raw.githubusercontent.com/assassovich/bl2-weapon-collector/pickup-as-trash-vendor-v1.4.4/pickup_as_trash_vendor/pyproject.toml
mod_categories: loot utility
---

A standalone mod for **Borderlands 2**. Tap **Secondary Use** to pick up the item you are aiming at as trash. In solo play, tap it in a shop to buy one item as trash, or hold it in the world to collect nearby loot. With Weapon Collector enabled, supported gear collected during that hold can be dismantled for parts.

## Install

1. Install the [Willow2 Python SDK](https://bl-sdk.github.io/willow2-mod-db/).
2. If the older [PickupAsTrash by Tominator](https://bl-sdk.github.io/willow2-mod-db/mods/pickupastrash/) is enabled, disable it in **Mods**; otherwise it handles the same key. You do not need to uninstall it or its libraries. Shop & Loot does not require them.
3. With the game closed, put [`pickup_as_trash_vendor.sdkmod`](https://github.com/assassovich/bl2-weapon-collector/releases/download/pickup-as-trash-vendor-v1.4.4/pickup_as_trash_vendor.sdkmod) in `sdk_mods`, replacing the older file of the same name. **Do not unzip or rename it.** Restart and enable **PickupAsTrash — Shop & Loot** in **Mods**. The display name, options, hints and notices follow the game's language.
4. For automatic dismantling only: also install and enable [Weapon Collector]({{ "/willow2-mod-db/mods/weapon-collector/" | relative_url }}). Pickup and purchases work without it.

## Tap: pick up one item as trash

Aim at gear or a sellable backpack item (such as a skin or head) within normal pickup range. Look for **Pick up as trash** below the normal pickup prompt. It shows the game's **Secondary Use** binding (**Q** by default) and is hidden when there is no room in the backpack. Tap the shown key; once the game delivers the item to your backpack, the mod marks it as trash. This does not dismantle the item. Ammo, currency and other immediate-use pickups keep their normal behavior.

## Tap: buy one item as trash

1. In solo play, open a vending machine and go to **Buy**.
2. Highlight a piece of gear. Look for **Buy as trash** in the footer.
3. Tap your keyboard **Secondary Use** key (**Q** by default in the English game). A successful purchase marks **only that item** as trash. Normal Buy still works, and the add-on does not mark ammo or health as trash. There is no bulk buying.

![A Borderlands 2 vending machine with a weapon selected and the Buy as trash prompt in the footer.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/vendor.jpg" | relative_url }})

![Close-up of the bottom shortcut strip with Q Buy as trash alongside the standard shop controls.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/vendor-hint.png" | relative_url }})

## Hold: collect a batch

1. In solo play, stand near some dropped gear, or open a chest and aim at the loot inside it. Hold **Secondary Use**. For a chest, the hold targets one open container; unrelated drops beside it are left alone.
2. With automatic dismantling **off**, new items stay in your backpack marked as trash. **Bulk pickup radius** changes how far the add-on looks.
3. To dismantle new gear as you collect it, enable **Auto-dismantle loot** in the add-on's options and enable **Weapon Collector**. Start with at least one free backpack slot. The add-on can reuse that slot while you keep holding. Gear collected during the hold can be destroyed even if it yields no new parts. Sellable cosmetics stay in the backpack as trash; existing trash and protected items are left alone.
4. **Release the key** to stop. The HUD reports items kept, items dismantled, and new parts.

![In-game HUD showing how many pickups were kept or dismantled and how many new parts were unlocked.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/bulk-hud.jpg" | relative_url }})

## Co-op and troubleshooting

- Single pickup was verified as a LAN guest with an unmodded host. It uses the game's standard pickup request; the mod marks the item only after it arrives in your backpack. Public matchmaking has not been validated. Bulk pickup and auto-dismantling are disabled for guests and in public play. The experimental open-chest bulk mode is limited to a recognized LAN host; buying as trash is solo only.
- If the key differs, check **Secondary Use** in the game's keyboard bindings. If the buying hint is missing, check that Shop & Loot is enabled, you are in solo play, and you have selected gear rather than ammo or health.
- If gear is being kept instead of dismantled, check the add-on's auto-dismantle option and that Weapon Collector is enabled. Dismantling is destructive; back up your saves before turning it on.
- For add-on bugs, use [GitHub Issues](https://github.com/assassovich/bl2-weapon-collector/issues). The original PickupAsTrash and its libraries are distributed separately by their authors.

## Startup crashes with Bank & Stash Anywhere (BASA)

In our test setup, BL2 sometimes crashed while legacy [BASA 1.0.3](https://bl-sdk.github.io/willow2-mod-db/mods/bankstashanywherebasa/) loaded `Glacial_P` during startup. The same crash was reproduced before Shop & Loot was imported, so **a direct conflict between the two mods was not confirmed**. If your game crashes before the main menu with BASA enabled, try starting with BASA disabled. [Field Storage]({{ "/willow2-mod-db/mods/field-storage/" | relative_url }}) is a separate alternative for the bank and stash shortcuts; it does not load `Glacial_P`.
