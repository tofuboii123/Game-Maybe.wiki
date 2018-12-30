* Purpose

The purpose of this software is to serve as a demo and proof of concept for a yet untitled puzzle platformer video game.

* Project Scope

The software remains unnamed. This will be decided before development begins. We need only produce a small demo with a basic main menu, pause menu, and inventory menu. 4 or 5 puzzles, and a simple hub area. This makes it a relatively short experience, making it easily presentable at Hackathon and as an online demo. Windows initially, followed by Linux and Mac, with Mobile being optional.

Once actual development begins, we would aim to make a game that's between 4-6 hours long and contains a fair amount of variety and quality in terms of gameplay and story progression.

* Product Perspective

Control Interface: ZXC and arrow keys. 

User Interface: Menu navigation using arrow keys. Arrow keys during gameplay used for basic movement. (Changeable) Z for Jumping, X for Interaction, C for Time Switching (defined later). Alt used for inventory menu.  Esc for pause menu. Player sees generated graphics and menus. Should never have access to the code itself.

Hardware Interface: This product should be able to run well on most modern systems (Windows 7+). Hardware Requirements will be specified once the project reaches finalization. The user currently only needs a QWERTY keyboard in order to play. Controller Support may happen in the future.

Memory Constraints: Considering the look of the game and it's relative length, it should not take more than 1GB of memory to install. Sound files should be compressed as much as possible and images should use the jpeg format, unless that would severely hinder the quality of a texture or sprite, in which case a png may be used.

* Software Attributes

Reliability: The game should be able to run at a constant 60 fps if the user system is within the hardware requirements range. Crashes should be rare to non-existent.

Availability: The code should be available to only the developers themselves. If a user wishes to reverse engineer or attempt to read our code however, there is no reason to prevent them from doing so.

Security: As this is only a video game, security is of little to no concern. The code itself will be compressed but not encrypted.

Maintainability: The code itself should follow a consistent guideline and design pattern. Smells are to be avoided as much as possible. For more information on code smells to avoid, please consult the following documents (French): [ClassSmells](https://github.com/ErgoProxy1/LOG1000/blob/master/LOG1000_C10B_ClassSmells.pdf) [MethodSmells](https://github.com/ErgoProxy1/LOG1000/blob/master/LOG1000_C10D_MethodSmells.pdf) [VariableSmells](https://github.com/ErgoProxy1/LOG1000/blob/master/LOG1000_C10E_VariableSmells.pdf)

Portability: One of the advantages of LOVE2D is the fact that develloping software more multiple operating systems is relatively easy. Platforms have been previously specified. Using platform specific operations (IE. system("pause") on Windows or -gcc on Linux) should be avoided.



