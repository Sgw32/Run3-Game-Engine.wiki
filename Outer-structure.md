# Outer structure of Run3 
In the root folder there is a main executable - run3_r.exe with necessary DLLs, such as Ogre, OpenAL, Newton, AIR3, etc. 
There may be some extra software for setup near it. 
Also, there is a file for a startup video. 
Then, look at folders. The folder "media" is related to all OgreSDK media. Sometimes it is useful for testing.  
The main game folder is **"run3"**. Inside you see many folders. 
Folder **"core"** contains all settings, bootstrap files, base materials and some necessary files used by engine. 
Folder **"game"** is used to customize some game experience, with a special focus for ingame GUI. Loading screens, game GUI, HUD, computers. Also, there you can make new weapons, setup the startup menu, and this is the folder where the savefile is stored.  
Folder **"gui"** is everything about the theme used by CEGUI in engine.  

Folder **"lua"** is a place where you can store all scripts for your maps. There is no strict structure for it, but it is considered to be good to follow the rules. Inside the folder there are some legacy scripts with debug scripts. Folder func has some game mechanics, i.e. inventory. Folder chapters **"map name"** is related to specific map, so, there you can store files for a selected map. 

Then, in the **"run3"** folder, there is a shaders folder and folder run3shadow. There is an important part of engine. It makes the graphics look as it is. You can change everything in it, and maybe it even will look better. 

And the most important folders are **maps, mats, models and sounds**.  

They define your game. In the maps there are three levels of detail. **High, medium and low.** In the each one there are folders for the maps, one folder per map with a name of the map. All new maps must be referenced in resources.cfg. Mats is a folder which should contain 3 folders for textures - for high, low and medium resolution. In the models there are all models used by maps with corresponding material scripts. In sounds there is a music, sound data and speech.  

You can make your game by *editing the structure of run3 folder* .  