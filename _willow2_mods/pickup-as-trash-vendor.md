---
pyproject_url: https://raw.githubusercontent.com/assassovich/bl2-weapon-collector/main/pickup_as_trash_vendor/pyproject.toml
mod_categories: loot utility
---

An add-on to Tominator's original PickupAsTrash for **Borderlands 2**. Tap **Secondary Use** to buy the selected gear as trash, or hold it in the world to collect gear in batches. With Weapon Collector enabled, the add-on can dismantle only the gear collected during that hold and put its parts in your collection.

## Install

1. Install the [Willow2 Python SDK](https://bl-sdk.github.io/willow2-mod-db/).
2. Install [Tominator's original PickupAsTrash]({{ "/willow2-mod-db/mods/pickupastrash/" | relative_url }}) and its [Enums]({{ "/willow2-mod-db/mods/enums/" | relative_url }}) and [Structs]({{ "/willow2-mod-db/mods/structs/" | relative_url }}) libraries. Follow their ZIP installation instructions. The original must remain installed and enabled; this add-on does not replace it.
3. With the game closed, put [`pickup_as_trash_vendor.sdkmod`](https://github.com/assassovich/bl2-weapon-collector/releases/download/pickup-as-trash-vendor-v1.4.0/pickup_as_trash_vendor.sdkmod) in `sdk_mods`. **Do not unzip or rename this file.** Restart and enable **PickupAsTrash — Shop & Loot** in **Mods**. Its name can be translated to match your game language.
4. For automatic dismantling only: also install and enable [Weapon Collector]({{ "/willow2-mod-db/mods/weapon-collector/" | relative_url }}). Buying and batch pickup work without it.

## Tap: buy one item as trash

1. In solo play, open a vending machine and go to **Buy**.
2. Highlight a piece of gear. Look for **Buy as trash** in the footer.
3. Tap your keyboard **Secondary Use** key (**Q** by default in the English game). A successful purchase marks **only that item** as trash. Normal Buy still works, and the add-on does not mark ammo or health as trash. There is no bulk buying.

![A Borderlands 2 vending machine with a weapon selected and the Buy as trash prompt in the footer.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/vendor.jpg" | relative_url }})

![Close-up of the bottom shortcut strip with Q Buy as trash alongside the standard shop controls.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/vendor-hint.png" | relative_url }})

## Hold: collect a batch

1. In solo play, stand near some dropped gear, or open a chest and aim at the loot inside it. Hold **Secondary Use**. For a chest, the hold targets one open container; unrelated drops beside it are left alone.
2. With automatic dismantling **off**, new items stay in your backpack marked as trash. **Bulk pickup radius** changes how far the add-on looks.
3. To dismantle new pickups as you collect them, enable **Auto-dismantle newly picked-up gear** in the add-on's options and enable **Weapon Collector**. Start with at least one free backpack slot. The add-on can reuse that slot while you keep holding. Gear collected during the hold can be destroyed even if it yields no new parts; existing trash in your backpack is left alone.
4. **Release the key** to stop. The HUD reports items kept, items dismantled, and new parts. A tap on a single drop still uses the original PickupAsTrash action.

![In-game HUD showing how many pickups were kept or dismantled and how many new parts were unlocked.]({{ "/assets/mods/willow2/pickup-as-trash-vendor/bulk-hud.jpg" | relative_url }})

## Co-op and troubleshooting

- LAN support is experimental. If the game recognizes a LAN session, the add-on enables bulk pickup **from an open chest on the host only**. It does not add floor batches or the shop shortcut in LAN. Guests do not get this add-on's batch actions. Public online play is outside this add-on's scope.
- If the key differs, check **Secondary Use** in the game's keyboard bindings. If the buying hint is missing, check that both mods are enabled, you are in solo play, and you have selected gear rather than ammo or health.
- If gear is being kept instead of dismantled, check the add-on's auto-dismantle option and that Weapon Collector is enabled. Dismantling is destructive; back up your saves before turning it on.
- For add-on bugs, use [GitHub Issues](https://github.com/assassovich/bl2-weapon-collector/issues). The original PickupAsTrash and its libraries are distributed separately by their authors.
