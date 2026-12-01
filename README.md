# Wonderland Moonlight

Current update: **0.80.2** (client version **0.80.2**).

[Download the installer](https://github.com/ItzBrandy/Moonlight-Public/releases/latest/download/Moonlight-Installer.exe) | [Read the update log](https://github.com/ItzBrandy/Moonlight-Public/releases/tag/moonlight-client-v0.80.2) | [All release downloads](https://github.com/ItzBrandy/Moonlight-Public/releases/latest)

## Install, update, and play

1. **New players:** download and run **Moonlight-Installer.exe**. It downloads and installs the complete current game.
2. **Existing players:** close your game windows and run **Moonlight Patcher.exe** in your existing game folder.
3. After updating, open **Moonlight Play.exe** or **aLogin-English.exe** to play. The server connection is already configured.

The update patch from 0.80.1 is approximately **63.3 MB**. The installed game folder grows by approximately **64.6 MB**. The complete download is approximately **1.07 GB**; existing players do not need to download it again when their patcher can use the incremental update.

The `.pak` and JSON files are installer/updater assets, **not ZIP files to extract manually**. Use the installer or patcher. Checksums are published in [SHA256SUMS.txt](https://github.com/ItzBrandy/Moonlight-Public/releases/latest/download/SHA256SUMS.txt).

If an older patcher reports **Not a managed player file: MoonlightSakuraSkills.dll**, close the game and patcher, extract the [updater repair ZIP](https://github.com/ItzBrandy/Moonlight-Public/releases/download/moonlight-client-v0.80.1/Moonlight-Updater-Repair.zip) into your existing game folder, replace its three EXE files, then run **Moonlight Patcher.exe** again. New installations already include the corrected updater.

During maintenance you can download and install the update, but ordinary player logins remain closed until I reopen the server.

## Create an account

Choose an unused account username and password on the login screen, then create your character. Keep your login password and character deletion code private.

## Moonlight Update 0.80.2

I’m adding companions, instance backends, English content and more tools for live debugging, alongside battle, quest, crafting and alchemy fixes.

- Poison feedback and settlement.
- Party queued-walking protection.
- Stat preview refresh and heartbeat fixes.
- Immediate companion reclaim hiding.
- NPC interaction protection during map loading.
- Quest branch preflight to prevent partial effects.
- Completed quest marker removal.
- Three secondary Prop Clerk storage routes.
- Actor-scoped conversation wandering.
- Enemy combos: same target and inclusive 100-SPD rule.
- Solo/party monster gold and balance updates.
- Rocco companion.
- Betty companion.
- Shared Daniel/Rocco/Betty skill progression.
- Rounds dialogue, fight-start and healing-delay repairs.
- Sakura Petal Seal: attackable targets, disappearing-mob repair, petal icon, sealed idle and expiry recovery.
- Backend for the five selected instances.
- Instance timers, objective counters and completion/cleanup messages.
- Repeat instance runs, with completion rewards once per character daily; normal battle gains remain enabled.
- English instance names and descriptions.
- English dialogue and map-name files included in the update.
- Quests enabled by default; explicit broken-event blocks remain and unsupported commands are refused.
- Detailed quest reward logging.
- Pet Editor Capturable display follows the game data.
- Stale manufacturing material selections reconciled against exact recipe costs.
- Placed Turf accepted as a crafting ingredient.
- Full inventory refresh after crafting.
- All 795 manufacturing recipes verified through engine routes. This does not claim every furniture function has completed native gameplay testing.
- Alchemy output blocklist and broader data-driven results.
- Critical gear cannot be crafted; critical-stone/spar insertion remains available.
- Manufacturing pause/resume, progress and request-logging repairs.
- Give Items to Player: select a player, item and quantity in the admin tool.
- Team-chat messages echo back to the sender.
- Goddess Skill entrance: location interactions no longer incorrectly stop as blocked arrival events.
- Party reinforcement: the next ally can attack the replacement after the previous mob is defeated.
- Battle hover icons respect their enabled setting when the game folder is moved.

I’ll announce maintenance windows and reopening times separately. Run Moonlight Patcher before logging in so your client matches the server.
