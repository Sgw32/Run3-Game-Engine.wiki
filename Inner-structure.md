# Inner structure of Run3
You can see the inside structure on the picture: 
Inside Run3, there are several important modules.  
The **Run3Application**, which initializes all base classes. The **DotSceneLoader**, which loades maps in **DotScene** format.  And the **Sequence**, which loads advanced game objects for maps, arranges game environment.  
The DotSceneLoader and Sequence are working as a slave for **LoadMap** class.  
Both **Sequence** and **DSL** support a lot of entities.  
Among that, there is an another one very important class, a **Player**. It may be called character controller or player controller, but in Run3 it is used to set you in a game environment with a first-person look, move in a world, interact with objects.  
Aside main classes, there is a global class which has all pointers for all main classes objects inside. 
Many classes are working on Singleton template.  
There are also some modules for support of weapons, AI, NPCs.  
DotScene supports these types of objects: 
 - Static Entities(batched and non-batched, with and without collision) 
 - Physics Entities(with collision) 
 - Static sounds 
 - Environment settings 
 - Initial setup 
 - Zone objects 
 - Lights 
 - Particles 
 - Ragdolls 
 - Procedural trees 
 - Fire
 - Water 

Sequence support list is: 

 - Triggers(once and multiple) 
 - Cutscenes 
 - Event processors 
 - Doors 
 - Rotate objects 
 - Trains 
 - NPCs 
 - Buttons 
 - Weapons 
 - Computers 
 - Timers 
 - Pendulums 
 - Ladders 

The all functionality between blocks is delivered by lua scripts, running by blocks, with custom functions, defined in Sequence.  
There are many of them. Please look for API for information.  
The game loading process 
Please look at scheme. 

After the Ogre bootstrap, all resources are loading into memory. After the correct loading, Run3Application initializes all the classes of the engine. Also it loads the game menu and arranges the main frame listener for the game. 
After all initialization, the background map is loaded with menu UI. Then you are at start menu of the game. The game will start after you will load the new map. You can do it in console, or by selection of a chapter and pressing new game button. After map request, LoadMap unloaded the current map, and calls LoadM procedure. It involves DotScene and Sequence classes. While loading, Player is teleported to the start position. After the loading ends, you can play the game. The game story and logic is a task for lua scripts. They interact with entities and change the world around you.  
When you came to the second map, current map is unloaded, and LoadMap loades the new  map.  
*This is almost everything Run3 is.* 

 
