<p align="center">
    <img src="https://github.com/SpyderBlack723/SpyderAddons/blob/develop/images/icon_civ_interact.png" width="265">
</p>

<p align="center">
    Civilian Interaction
</p>

***

The civilian interaction module allows players to dig into the ALiVE civilian system using an an in-depth conversational system that allows players to interrogate civilians in order to extract information from them. When the module is placed, an action will be added to all civilians that allows players to open the interaction menu. 
Using this menu, players can
 - order civilians to stop, get down, and go away.
 - Search civilians and confiscate any unwanted gear from them. 
 - The meat of the menu is the conversational aspect. There is a list of questions of which the player is able to select in order to “ask” the civilian. Upon selecting a question, one of two things will happen. The list of questions will either be replaced with a list of follow up questions alongside a short response from the civilian, or the civilian’s response will be displayed in the response box.

Optional Parameters:
 - Enable: If no, disables the module from activating
 - Asymmetric Factions: Asymmetric factions that will be tracked by the civilian interaction module

Usage:
 1. Place the module down in the editor
 2. Configure parameters to suit your mission

The action to interact with civilians will automatically be added to each civilian. If the actions do not appear on modded civilian units, you may need to open the @CBA mod folder and find the Optionals folder. In the optionals folder, find cba_auto_enable_xeh.pbo and it’s respective bisgin file (directly below the .pbo). Take those files and move them to the CBA addons folder located at @CBA\addons.

Requirements: CBA, ALiVE
Placeable in Zeus: Not yet