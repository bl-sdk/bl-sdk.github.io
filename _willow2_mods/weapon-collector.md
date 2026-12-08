---
pyproject_url: https://raw.githubusercontent.com/assassovich/bl2-weapon-collector/weapon-collector-v0.8.9/weapon_collector/pyproject.toml
mod_categories: gear loot
---

Keep the parts, not the spare gear. Weapon Collector adds a workshop to the native Borderlands 2 item inspection screen. Dismantle spare gear to unlock parts, then preview and install compatible variants on gear you want to keep. The part collection is shared across your local characters.

## Install

1. Install the [Willow2 Python SDK](https://bl-sdk.github.io/willow2-mod-db/) for **Borderlands 2** on PC. Launch the game once and check that the **Mods** menu is present.
2. Close the game. Download [`weapon_collector.sdkmod`](https://github.com/assassovich/bl2-weapon-collector/releases/download/weapon-collector-v0.8.9/weapon_collector.sdkmod) from the release assets. Put the file in the game's `sdk_mods` folder, next to `Binaries` and `WillowGame`. **Do not unzip or rename it.** Replace an older copy rather than leaving both in the folder.
3. Relaunch and enable **Weapon Collector** in **Mods**. No other gameplay mod is required. Back up your character saves before dismantling gear.

## Preview and install a part

1. In your inventory, select a weapon and choose the game's **Inspect** action. Press **F8** while the inspection screen is open. You can also inspect compatible shields, grenade mods, relics, and class mods.
2. Pick a part slot and **click a variant once** to see it on the model and compare the native item card. Previewing a locked part does not change your gear.
3. Double-click an **Available** variant or select it and press **Enter** to install it. **Installed** is the current part; **Locked** means you do not have that compatible part yet. Leave a free backpack slot for equipped-item swaps. Press **Esc** to close the workshop and return to the normal inspection view.

![Weapon Collector open in the Borderlands 2 inspection screen, with the item card on the left, the preview in the middle, and the part slots and variants on the right.]({{ "/assets/mods/willow2/weapon-collector/workshop.jpg" | relative_url }})

*The tabs select the slot; the list below them selects the variant. A preview is not an installation.*

![Close-up of the parts panel showing the selected slot, variant rows, and the Install control.]({{ "/assets/mods/willow2/weapon-collector/parts-panel.png" | relative_url }})

## Unlock parts and track drops

- Mark spare **unequipped** items as **Trash** in your backpack. Close the inventory and press **F8 during gameplay** to dismantle eligible marked items. This is a different action from F8 in **Inspect**. In solo play it happens immediately; the HUD shows items dismantled and new parts unlocked. Equipped and favorite items are not dismantled by this shortcut.
- For a locked variant, dismantle a donor of the **same compatible model** that actually has the desired part. Unlocks are not shared across every weapon of the same brand. A fixed native part may not have a tab at all.
- Turn on **Safe F8 salvage** in the mod options if you want to keep marked donors that contribute no new parts. This setting does not control PickupAsTrash's separate auto-dismantle option.
- Select a locked variant in the workshop and press **F7** to track it. Press **F7** again to stop tracking it. When a matching item drops, the mod can notify you; **Wanted Loot Sound** controls the sound.

## Saves, co-op, and troubleshooting

- The catalog is in `sdk_mods/settings/weapon_collector_catalog.json`. **Restore Part Collection** can restore a catalog backup from the main menu; it does **not** restore dismantled inventory. Keep both your character saves and the catalog if you want a full backup.
- Solo play is the recommended mode. Some local-inventory workshop actions are available in co-op when the mod recognizes your session. Co-op is experimental; public matchmaking and all host/guest combinations are not verified. Try it on a backed-up character first.
- **F8 did nothing?** Make sure the mod is enabled and that you opened the game's actual **Inspect** screen. Check the workshop binding in the mod's settings and try a different item with interchangeable parts.
- **Found a problem?** Use [GitHub Issues](https://github.com/assassovich/bl2-weapon-collector/issues). **Crash diagnostics (local)** is off by default. If enabled, **View crash report** lets you review and save a short text report; it never uploads anything. Do not attach save files, full logs, or memory dumps to a public issue.

[PickupAsTrash: Shop & Loot]({{ "/willow2-mod-db/mods/pickup-as-trash-vendor/" | relative_url }}) is optional. It can feed parts into this collection as you pick up new loot.
