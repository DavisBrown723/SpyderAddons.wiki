<p align="center">
    <img src="https://github.com/SpyderBlack723/SpyderAddons/blob/develop/images/icon_sup_vehiclespawn.png" width="265">
</p>

<p align="center">
   Vehicle Spawner
</p>

***

The vehicle spawner module adds an action to synced objects that will allow players to access a menu in which they can spawn vehicles that the mission maker specifies. 

The vehicle spawner module allows the mission maker to easily select what vehicles will appear in the list and be available for players to spawn. These options include individual vehicle whitelisting and blacklisting, and also a field for entering faction names. Whitelisting a vehicle classname will automatically make that vehicle available in the list. Blacklisting a vehicle classname will do the opposite, and keep the vehicle from the list even if it belongs to a whitelisted faction. Whitelisting a faction name will cause all vehicles of that faction to be available the list. The faction field is perfect alongside mods like ALiVE where you are dealing with factions frequently.

When viewing vehicles in the list, players will be able to view a small icon of what that vehicle will look like. Certain specifications of the vehicle such as number of passengers (excluding FFV seats), top speed, armor rating will also appear on the right hand side of the menu.

To specify a spawn location, create a marker and give it a name. Put that name in the Spawn Position field inside the vehicle spawner module. Vehicles will spawn at the marker’s center position and also assume the direction of the marker. When spawning a vehicle at locations such as aircraft carriers, utilize the Spawn Height parameter in the module and set it to the height of the carrier’s deck.

Optional Parameters:
 - Enable: If no, disables the module from activating
 - Spawn Height: Height that the vehicle will spawn at
 - Spawn Position: Marker name of where the vehicle will spawn.

Usage:
 1. Place the module down in the editor
 2. Configure parameters to your liking
 3. Sync objects to the module to add the Vehicle spawner action to them

The action to access the vehicle spawn menu will be added to the scrollwheel action menu

Requirements: CBA

Placeable in Zeus: Not yet