---
sidebar_position: 1
---

# The Retreat

## [World Link](https://vrchat.com/home/world/wrld_038479fd-f131-473b-a13c-5158f607b44e)

# Changelog
*Last Updated: 28 Dec 2026*

## 1.17.1
### Dec 28, 2026
- Changed player pickup action to `Use` instead of `Grab` (index finger triggers will be a lot easier for Index users).
- Changed avatar scaler to not need a full grip to activate.
- Adjusted placement of Chessboards.
  - Hid setup UI (was redundant).
- Adjusted placement of billiards table.
- Cleaned out deprecated Avatar room.
  - Looking for suggestions of what to put in its place! So far, another hangout area seems to be the move, maybe moving the TV over to it and making a lounge with couches? Might theme it to be rainforesty. <3>
- Fixed a Poiyomi 10 regression where materials on Quest appeared invisible. **This is untested!**
  - Thank you **ThePuffIsIn** and their Questie team for catching this!

## 1.17.0
### Dec 26, 2026
- **Dynamic Scaling System**!
  - Pull and push two hands apart to scale! You can toggle this in the world menu.
- **Player Pickup** (for real this time)!
  - Also disablable in the world menu.
- Increased audio falloff from 25 to 50 meters.
- A couple more optimizations (why was the megaphone 140k polys)
  - Thank you **ZeraPhredGaming** for spearheading this!

## 1.16.0
### Dec 25, 2026
- Added** Rubik's Cubes**!
  - Fully functional with auto-scramble and auto-solve functionality. 2 different color scheme variations. Works best in VR.
- Added **Chess**!
  - 2 fully-functional chessboards. Complete with a CPU opponent, PGN import/export, and premoves! Should be VR and Desktop ready.
- Added **UdonChips** framework.
  - This will be for a couple slot machines in the works, un-AI'ing them. Gotta let them bake in the oven a lil more! There's no function to these yet, and wont be functional until I'm done. <3
- Optimizations!

## 1.15.0
### Dec 22, 2026
- **I FIXED THE DAMN WORLD MENU AFTER A YEAR**
  - I wish it was fixed sooner, but I don't personally know any world devs, I do apologize ;;
- New Retreat avatar - the **Meowvabeast**!
- Fixed lighting errors on some static objects.

## 1.14.0
### Jul 21, 2026
- New creature! Its name is **Tee**!
  - credit to Tameflowers on Bsky for their little creature sculptures, stumbled upon it on their page and i wanted one really badly
  - SFX work and name by @zeraphredgaming 
  - Model by me!

## 1.13.0
### May 27, 2026
- New creature! 
  - ...i dont know what this is. i saw it in a gif from a friend so i modeled it. im gonna see if i can come up with a name for it soon enough lmao
- Updated group photos at spawn.
- Fixed in-world menu raycast (hopefully).

## 1.12.0
### Mar 15, 2026
- New eepy creature! The **A**!
  - I dunno, calling it just... *a*
-#   - idk its funny
- FIxed a bug where the world panel was only accessible with the controller behind the canvas.
- Performance improvements.

## 1.11.0
### Jan 23, 2026
- Upgraded Marker Pro to v4.0
  - Reduced pen count from 30 to 5
  - Added live pen customization **in-game**!
    - You can customize color, width, and smoothing.
- *Actually* removed player pickup this time. 
-#   - Cuddling is now more reliable than ever without sending your friends to the moon.

## 1.10.0
### Jan 14, 2026
- Added a new Yem to the world (Design by @zestyvrc)
- Added headphones to all creatures that did not previously have them.

## 1.9.0
### Jan 13, 2026
- New Retreat avatar!
  - **Nardoragon 3.1** (by @._.starglitch.3.).
- Added **Crabdge** to assorted pickups. :CRAB_IS_DANCE: 
- Deprecated player pickup.

## 1.8.0
### Nov 23, 2025
- New Retreat avatars!
  - **Rosune** (by @._.starglitch.3.), **Vulper**, **Pupper**.
- Added 'sticky grab' pickup style to pens.

### Known Bugs
- Player pickup. I might deprecate this feature entirely if I can't figure this out by Dec 1

## 1.7.0
### Oct 26, 2025
- Updated Worlds SDK to `3.9.1-beta.1`.
- Migrated all pickups to use PhysBones (finally!)
- Made pickup sounds synced between local and remote players.
- Updated textures (minor).
- General performance improvements.

### Known Bugs
- AudioLink is still deprecated to `1.4.0` due to Unity compilation errors.
- Player Pickup toggle is **still** broken.

## 1.6.0
### Sep 28, 2025
- Added new Retreat avatar: **Rosune**.

Known bugs are still present and will be addressed when possible.

## 1.5.0
### Sep 9, 2025
- Added new Retreat avatars: **Dragonet, Winterpaw Fem/Masc**.
- Alphabetized avatar list. 
- Added placeholder entries with upcoming avatars being made. 

HUGE thanks to the @Beta Tester team for working so hard on these! Love you guys mwah

### Known Bugs:
- Pickup audio is local only.

## 1.4.0
### Sep 5, 2025
- **Avatar Menu Overhaul**
  - New UI buttons for the avatars! (they're quite clicky)
  - Added new Retreat avatars: **Lumex, Tigerbee, Beaky Bird**
  - Yes, this means the avatar cave area will be deprecated eventually. No new avatars will be added to that area.
    - If you have any ideas of what to put in that space instead, let me know!
- Changed spawn image to reflect more friends!
- Upgraded SDK to 3.8.0
  - CyanTrigger is deprecated, so I fully migrated to native U# scripts.

### Known Bugs
- Player Pickup toggle is still deprecated. If anyone could help, that would be wonderful! I'm at a loss with this one. :ralseiDead:
- Up and down arrows in Avatar panel are swapped.

### Hotfix
- Up and down arrows are properly functioning.
- Added **Maelstrorca** to Retreat avatar list.
- Deprecated avatar room poster.
  - Prepping to vacate the room, made a disclaimer.

## 1.3.0
### Aug 3, 2025
- Altered sounds for Wa and Spudge.
- Added disclaimer at spawn for spawning the menu.
  - Was needed, most people didn't know there was a menu lol
- **BETA**: Integration of avatar pedestals in menu.
  - This removes the deprecated Menu Mirror tab.
- Added **Retreat Gryphonet** to avatar pedestal listing.
  - Thank you @._.starglitch.3. for the artistic contribution!

### Known Bugs
- Description panel still displays deprecated camera information.
- When joining, players get redirected to the default home world.
- Avatar pedestals appear reversed.

## 1.2.0
### Jul 19, 2025
- Added 2 new creatures - **Wa** and **Spudge**! 
  - If you have arachnophobia, Budge and Spudge can both be deactivated with the existing Budge toggle.
- Added **Retreat Thingy** to public avatar pedestals.
- Optimized image textures.

## 1.1.0
### Feb 23, 2025
- Added a beta build of **LowPingy** to the FT avatar pedestals.
  - This avatar will change over time! Use at your own discretion.
- Updated OpenFlight prefab to v1.7.9.

## 1.0.0
### Dec 30, 2024
The world has officially been renamed to **The Retreat**! This is a home for all, not just myself. Thank you all for your continuous support! It means the world to me.

- Renamed world to **The Retreat**
- Added outside world ambience.
- Revamped world building .
  - New balcony, materials, sofa, ornature.
- Updated Yem mural.
- Stairways have a new material.
- Fixed UI toggles to be more user friendly.
  - Attempted to fix player pickup toggle. Let me know if this is still broken!
- Hobbit hole introduced, is partially made.
- Added aurora borealis.

### Known Issues
- Z-Fighting present in western cave.
- Audio zones may vary in volume (too loud/quiet).

## 0.12.0
### Oct 26, 2024
- Added **Star Wands**!
  - Cast out star particles, move them around, and launch gentle bursts of stellar energy!
- Removed extra GameObjects that were not supposed to exist
- Nudged floating fairy lights outside

## 0.11.0
### Oct 9, 2024
- Added Spire with crystal ball in spawn
  - Added initial sculpt of roots from the spire, going down stairs
- Re-added ability to toggle player pickup
  - May still be broken. Do not rely on this!
- Changed icons for Frog and Budge toggles, thank you Shrimpy!
- Added fairy lights to upper ceiling at spawn
- Updated on Android/Quest, iOS added on 10 Oct.

## 0.10.0
### Oct 1, 2024
- Fixed Skeeball volume (still heard from spawn, but *much* quieter)
- Integrated teleports with tablet system (thank you for your votes!)
- Added **player pickup**!
  - This is currently **unable to be disabled**. This will be fixed in a later update.
- Integrated music and pens toggle with tablet system

## 0.9.0
### Sep 25, 2024
- Fixed avatar pedestals (again)
- Added two names to the paw pedestal
- +2 Yem adopts!
	- Welcome Shirley and Leidy!
- **New Tablet Menu System**
	- This introduces pickup toggles, a mobile mirror, darkness slider, and more! May integrate this with OpenFlight down the line
- Added megaphone for easy world announcements
- New procedural skybox! Should ease up the download size.
- Added Skeeball! \o/
- Made the Yems louder (confidence boost!)
- Fixed iOS build (it looks great!)

## 0.8.0
### Sep 11, 2024
- Reshaped tree to be easier to climb
- Fixed stairs! (mostly)
- Introduced small bugs, called **Budge**!
	- Will introduce a global toggle in the future for those sensitive to bugs. These ones are friendly!
- Added iOS build
	- This is very buggy. May not be as maintained as PC/Android, apologies!

## 0.7.1
### Aug 31, 2024
- Fixed avatar pedestals
- Renamed a Yem pickup (requested by @aurelianborealis)
- Attempted better spatialization of Yem honks (let me know if you can hear them better!)

## 0.7.0
### Aug 22, 2024
- Added Tree
- Removed Pedestal
- Removed pedestal bench

## 0.6.0
### Apr 19, 2024
- Added **Granola the Frog**!
- Varied height of outside ground
- Added water material to troughs of water

<hr></hr>

# Older Versions

## 0.5.0
### Dec 4, 2023 - Apr 18, 2024
- Added FT avatars
	- Chimera HUE, BZ Protogen, Novabeast, Kirin, Wickerbeast, Bapperbeast
- Promo poster
- Coral at spawn
- Mural painting
- Retexture outside ground
- Mountain lighting rebake
- Outside pond deepening
- Fairy lights with wooden stakes
- Interactables/Pickups
	- Yem, Shimp
- Inner rock formation resculpt
- Bubble sound radius extension
- OpenFlight upgrade
	- Demand led to installing full variant, ended up breaking shaders
- Toggle logic rewrite
- Pedestal logic rewrite
	- Is local only for time being

## 0.4.0
### Nov 6 - 21, 2023
- Quest lighting rebake
- Heart crystal continuous rotation
- Pedestal reset button logic
- Mirrors
	- Left, Right
- Billiards table
- Comfy hideout room in Games room
- Public avatar pedestals
	- Public avatar pedestal logic
	- FT avatar pedestal logic
- Global ambient particles
- Cave crystals
- Oasis fish variety
	- Color, size
- Video player
- Oasis pond texture
- OpenFlight integration
	- Lite build, will upgrade if there's demand

## 0.3.0
### Nov 3, 2023
- Tunnel network
- Cave locations
	- Avatars, Games, Oasis
- PC lighting rebake
- Music toggle localization
- Improved paw logic
- Oasis introduction
	- Added swimming Yems

## 0.2.0
### Nov 2, 2023
- Added mirror toggle
- Paw scripting on pedestal
- Quest compatibility
- Music + SFX

## 0.1.0
### Nov 1, 2023
- Added pedestal
- Introduced lighting
- Improved shaderwork
- Added bench for pedestal (basic)

## 0.0.1
### Oct 2 - 30, 2023
- Initial Sculpt
- Added buiding mesh
- Added outdoor ground mesh
- Added heart crystal
- Sculpted mountain
- Added basic shader textures