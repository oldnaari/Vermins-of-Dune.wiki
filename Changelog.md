## 1.0.1

**New Content**
- [x] Added a new building - **Monument** the first one in the **Cultural Building** category. This building is not buildable and currently can be found only during campaign missions. The Monument is an Atreides building that unlocks building grenadiers. In the campaign, they attract Atreides pilgrims, that will support the Atreides on the battlefield.

**Balance**
- [x] Fremen can now slowly regenerate health

**Other Fixes**
- [x] Fix Smuggler Faction skirmish description containing wrong information

## 1.0.0

**Balance**
- [x] Nerfed scavenger hit-points
- [x] Add a target region preview for Operation Vulture 
- [x] The shuttles should now drop units when destroyed. (Will be fully working with next version of OpenRA engine)

**Visual and Audio fixes**
- [x] Radar Animation for Outpost
- [x] Palace Sprite
- [x] Loading Screen
- [x] Fixed ATK_SCAVENGER.WAV being stereo. That caused the sound to not fade down with distance.
- [x] Compressed SI_* sound, so the gain doesn't fluctuate much between the quotes.

**Other Fixes**
- [x] Fix an issue that prevented building for Linux. (huge thanks to [@penev](https://github.com/penev92), [@pchote](https://github.com/pchote) [@Mailaender](https://github.com/Mailaender))
- [x] Enhance Encyclopedia Entries.
- [x] Fix the misspelling in the word "scavenger".
- [x] Custom map folder is now relocated to `d2k_smugglers/1.0.0` instead of `d2k/{DEV_VERSION}`
- [x] The list of mirror files is now moved to GitHub. 
- [x] Added another mirror for quick installation data.

### 1.beta

**Smuggler Faction**
- [x] Resprited structures, and cameos:
  - [x]  Construction Yard
  - [x]  Windtrap
  - [x]  Refinery
  - [x]  Barracks
  - [x]   Outpost
  - [x]  Light Factory
  - [x]  Heavy Factory
  - [x]  High-Tech Factory
  - [x]  Starport
  - [x]  Palace
- [x] Add Combat Tank
  * Smuggler combat tank is cheaper, than the tanks for other factions. 
  * This comes from the low health of Ordos Tank, and the low speed of Harkonnen Tank. 
- [x] Add Shuttle (High-Tech Factory Unit)
  * A unit that can deliver infantry quickly on long distances
  * When the shuttle is destroyed it drops the infantry units it contains
  * It can run over infantry units, despite being produced from the light factory
- [x] Add Scavenger (IX Research Center Unit)
  * Has a custom ability to convert damage to resources
  * The amount of resources is proportional to the damage dealt, and the target cost.
  * If Scavenger is damaged, the resources gathered will be automatically used to repair it. 
- [x] Add Operation Vulture (Superpower)
  * Three vultures will fly in circles around the beacon. They will automatically capture any enemy vehicle that moves below them.
  * Vultures will be only able to capture units that are visible to the player (not under the fog of war).
- [x] Add Smuggler Insignia.
- [x] Add Announcer Voice Lines.
- [x] Add Unit Voice Lines:
  * Vehicle voice lines
  * Infantry voice lines
- [x] Add Encyclopedia entries for units

**Other Changes**
- [x] Change Loading Screen 
- [x] Double Engineer unit weight, so only one can be carried by a shuttle.

**Installer**
- [x] Using ppmsite to host game resources.
