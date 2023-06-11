Welcome to the documentation page dedicated to the architecture of the script project of the Chernarus mission. This page aims to present the hierarchical structure of folders and files that make up the project. The project architecture has been designed to organize and facilitate the management of over 500 SQF files.

# Hierarchical Diagram

The hierarchical diagram below illustrates the organization of folders and files in the project. 

![](https://cdn.discordapp.com/attachments/1117093090642100295/1117483001538945095/chernarus_map_files_project.png)

The PDF document provided at the link below can be useful to navigate into the diagram :

[Chernarus mission project architecture](https://cdn.discordapp.com/attachments/1117093090642100295/1117435014376849418/55warfarev2_073v48cw.chernarus_-_map_files.pdf)

# Folder Structure

Here is a brief description of the main folders in the project:

## Client
The "Client" folder contains various subfolders and files that are essential for the functioning of the client in the game that are supposed to be run by the computer of the player. Overall, the "Client" folder organizes the necessary components for the client's functionality, ranging from actions and user interface management to initialization and specialized modules. Here is an explanation of each subfolder and the associated files:

The main folder is called "Client." Inside this folder, we find several subfolders and files. Here is an explanation of each subfolder and the associated files:

1. Subfolder "**Action**":
   This subfolder contains several files with the extension ".sqf" that are used to manage various actions in the game. For example, "Action_Build.sqf" is used to construct structures, "Action_EjectCargo.sqf" is used to eject vehicle cargo, and so on.

2. Subfolder "**FSM**":
   This subfolder contains files with the extensions ".sqf" and ".fsm" that are used to update and manage the client's states in the game. For instance, "updateclient.sqf" is responsible for updating client information, while "updateactions.fsm" is used to update available actions.

3. Subfolder "**Functions**":
   This subfolder contains multiple files with the extension ".sqf" that contain specific functions utilized by the client in the game. For instance, "Client_GetPlayerFunds.sqf" retrieves player funds, and "Client_SupportRepair.sqf" provides support repairs.

4. Subfolder "**GUI**":
   This subfolder contains files with the extension ".sqf" that handle the client's user interface. For example, "GUI_Menu_BuyUnits.sqf" displays the unit purchase menu, and "GUI_RespawnMenu.sqf" shows the respawn menu.

5. Subfolder "**Images**":
   This subfolder contains files with the extension ".paa" that consist of images used in the client's user interface or other graphical elements.

6. Subfolder "**Init**":
   This subfolder contains files with the extension ".sqf" responsible for client initialization. For example, "Init_Client.sqf" handles general client initialization, and "Init_ProfileGear.sqf" initializes equipment profiles.

7. Subfolder "**Module**":
   This subfolder contains various subfolders and files defining different modules used by the client in the game. For instance, the "CM" subfolder contains files related to countermeasures, and the "EASA" subfolder contains files related to EASA equipment.

8. Subfolder "**PVFunctions**":
   This subfolder contains files with the extension ".sqf" that include specific functions used by the client for specific gameplay features. For example, "Func_Client_LowGear.sqf" manages low gear shifting.

9. Subfolder "**Functions**":
        This subfolder contains files with the ".sqf" extension, which are script files containing various functions used by the client. These functions handle specific tasks or operations within the mod, such as handling player actions, managing AI behavior, etc.

10. Subfolder "**GUI**":
        This subfolder contains files related to graphical user interface (GUI) elements used by the client. These files define the layout, appearance, and functionality of in-game menus, HUD elements, and other graphical components.

11. Subfolder "**Images**":
        This subfolder contains image files used by the client, such as icons, textures, and other graphical assets. These images are referenced and displayed within the mod's GUI or other visual elements.

12. Subfolder "**Sounds**":
        This subfolder contains audio files used by the client. These files can include sound effects, ambient sounds, music, and other audio assets that enhance the immersive experience of the mod.

13. Subfolder "**UI**":
        This subfolder contains files related to user interface (UI) customization and configuration. These files define the layout, behavior, and appearance of the mod's UI elements, allowing players to customize their interface preferences.

14. Subfolder "**Modules**":
        This subfolder contains files that define specific gameplay modules or features offered by the mod. These modules can include additional game mechanics, missions, or other enhancements that players can utilize in their gameplay.

15. Subfolder "**PVFunctions**":
        This subfolder contains files with the ".sqf" extension that contain specific functions used by the client for particular gameplay features. For example, "Func_Client_LowGear.sqf" is used to handle low gear shifting, "Func_Client_Radio.sqf" is used for radio functionality, etc.

16. Subfolder "**Sound**":
        This subfolder contains files with the ".ogg" extension, which are audio files used by the client in the game. For example, "Explosion1.ogg" is used for explosion sound, "RadioStatic.ogg" is used for radio static noise, etc.

17. File "**Client_Dialog.hpp**":
        This file is a definition file for the client's dialogues used in the game. It contains information about the layout, style, and content of dialogue boxes.

18. File "**Client.hpp**":
        This is a main file that defines constants, variables, and main functions used by the client in the game.

19. File "**Client_Init.sqf**":
        This file is executed during the initialization of the client in the game. It can contain instructions to load different files, initialize variables, etc.

Overall, the "Client" folder organizes the necessary components for the client's functionality, ranging from actions and user interface management to initialization and specialized modules.
## Common
## Headless
## Rsc
## Server
## Sounds
## Textures
## Wasp
