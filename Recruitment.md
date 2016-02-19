<p align="center">
    <img src="https://github.com/SpyderBlack723/SpyderAddons/blob/develop/images/icon_sup_recruit.png" width="265">
</p>

<p align="center">
    Recruitment
</p>

***

The recruitment module adds an action to synced objects that will allow players to access a menu in which they can recruit infantry units that the mission maker specifies. 

The recruitment module allows the mission maker to easily select what units will appear in the list and be available for players to recruit. These options include individual unit whitelisting and blacklisting, and also a field for entering faction names. Whitelisting a unit classname will automatically make that unit available in the list. Blacklisting a unit classname will do the opposite, and keep the unit from the list even if it is a part of a whitelisted faction. Whitelisting a faction name will cause all infantry units of that faction to be available the list. The faction field is perfect alongside mods like ALiVE where you are dealing with factions frequently.

When viewing units in the list, the gear that unit uses will appear on the right hand side of the menu. This allows players to easily pick units that have the best gear for completing the mission at hand.

Mission makers are also able to set a limit on how many units a player is able to have in his squad at one time. If the limit is set to 10, and a player has 9 units in his squad, the player will be able to recruit one additional unit. If there are 10 or 11 units in the player’s group, the player will be unable to recruit any additional units until enough units are killed or disbanded from the group.

Optional Parameters:
 - Enable: If no, disables the module from activating
 - Max squad size: If the player has equal to or more than this amount of units in their group, they will be unable to recruit additional units

Usage:
 1. Place the module down in the editor
 2. Configure parameters to your liking
 3. Sync objects to the module to add the Recruitment action to them

The action to access the recruitment menu will be added to the scrollwheel action menu

Requirements: CBA

Placeable in Zeus: Not yet