Current things to be worked on:
### Bugs
* Reactor give out an infinity amount of energy
		(as much as the energy.storage in the config is)
* When the cloak shield is active it turns the screen white but it can be prevented by holding an item with a duravility bar
* ~~Tritanium chests delete their inventory when they are interacted with a wrench~~ - They now drop their inventory. PLANNED: Having them keep their inventory if wrenched, drop it if pickaxe broken.
* Sighte crosshair and default crosshair from wepons overlaping - Is this really a bug? It seems intentional.
* Portable Decomposer pick uped items that are assaigned to it wont get decomposed
* Transport pipes crashes the game and make the world unplayable
* When holding a weapon and have a shader active the water sources (rivers, seas) can be seen throu the map
* shaders will make the holos (from the Star Map, Weapon Station, Android Station)and 3D guies (Pattern Monitor, Contract Market, Fusion Reactor Controuler, Gravitational Stabiliezer) black
* The Transporter cant import the coordinate from the flash drive - I just tested on 0.1.7 and everything seems to be working correctly. You:
  1. Shift-click a block with the transport flash drive.
  2. Put the transport flash drive in the transporter.
  3. Create a new destination.
  4. Click "import".
  5. Profit.
* Mekanism support is broken till the last update
* some format errors in the descriptions from the android abilities
* plasma shield will only get activated automatically when you got hit already
* Fixing the wepons holding position when the androids hold them
* Incendiary Filter upgrade dont put the target on fire
* When the charching station is placed and then destroyed with the two blocks above it the game will crash
* the two hitboxes above the base block from the charging station will despawn when the player rejoin the world/server
* giving every fluid its own name - What does this mean? I checked both molten tritanium and matter plasma, and they both have a name.
* Fixing the pill as dungeon loot so it can be found
* picking the Mad Scientist spawn egg from jei will spawn the Mad Scientist but sometimes with a random job from the other villagers (see trade and name)
* Fixing the trading with the mad scientist so it is like in the 1.7.10 version
* Finding out the difference between the Mad Scientist and the Mad Scientist Junkie
* The power shot (holding left click to bundle energy to one powerful shot) doesnt work at the plasma shotgun
* zooming does not work (not shure if this is a real issue because only the phaser and ion sniper are able to zoom in)
* shot rebound module does not work (shots wont rebounce) (sorry if I understand the the function behind it or translated it wrong into my language)
* Making the androids compatible with Mo Bends so they dont shoot above the player
* Tritanium Crate and Inscriber are wong placed (North, East, South, West) inside the Mad scientist villager house
* enchanted items (nether crystal) doesnt show up righte in the Data Pay (example for this is the Hyper Speed Upgrade)
* Matter Analyzer task button doesnt have a name but inside the lang file the name path exist
* Optifine causes a crash when smart animations is active
* when the inscriber have more done isolinear Circuits in his inventory one will fly above the survace texture and a second will be placed 1 or 2 pixels below the model and look out at the left side.
* at the patter monitor guy there are two refresh buttons
* when the player send two different requests at the matter replicator and the first is done the second will show the same block/item from the request before. Rejoining or re looking the machine will fix that
* showing the progress arrow only in the home tab from the machine
* when two decomposer placed together that they are connected at one side and one decomposer decomose an item the other will take that matter. this also happends when also another machine is placed and connected at one side to the working decomoser (happends with and without matter storge upgrades)
* the decomposer wont stop decomposing items when its internal buffer is full. The matter bar will start flickering.
* matter analyzer energy bar flashes
* matter analyzer sometimes stay at a power level and wont take more to fill its whole internal power storage
* matter analyzer/decomposer will only take as much power as is needed to work.
* the decomposer delets the items/wont decmose when it is placed at the same high as the space accelerator
* the decomposer will have the active texture when there is an item that should be decomose and the internal energy buffer is emty
* the gravitational anomaly world spawn is broken. They spawn too much
* fusion reactor controler projection show up wrong
* ~~matter container cannot take matter plasma from decomposer and put it in other machines.~~ - Fixed in version 0.1.7
* Transporters are not effected by the redstone mode (low, highe, disabled)
* Transporters will the player always teleport in the top left corner (when you look at north) and not into the senter


### Not implemented
* Structures (Some quests wont work beause come strcutures/parts are not implmented)
* Matter Pipes/Heavy Matter Pipes
* CompterCraft/OpenComputers isnt supported for the fusion reactor
* Dimensional Reactor cant be activated (finding out how it work)
* The two additional holo scopes (whitch can be implemented with crafttweaker to see them in NEI) wont show up in the matter overdrive tabs and also dont have a texture (dont know the name for the texture) 
* star ships (starmap)



### Ideas
* You cant be charged with an wireless charger from EnderIO f.e.
* adding though as nails support so you dont get the effects when you are an android
* molecular inscriber should only have an animation when an item will be processed
* recycler will only have an animation when an item will be processed
* charching station will only have an animation when it it have power in its own power storage
* pattern storage should have this old strips at the side that will lighte when pattern drives in it
* allowing the rouge android spawner to be transparent so it wont be an xray tool
* When you are an android and you have an android part equiped the player skin wont change that part from the skin
* adding a visual scale at the phaser where you can see the mode like in the 1.7.10 version
* adding an animation to the tritanium crates like the vanilla chest
* adding an animation to the matter analyzer only when it work
* Making the plasma shield texture great again like in the 1.7.10 version
* Making the Mad Scientist less rare so it can be found more often
* Fixing the halth white android abilitys (cant be seen because of the edited textures) should be made like in the 1.7.10
* making the red, blue, yellow pill texture like in the 1.7.10 version
* Tritanium can be dyed with when a player righte klick on it with a dye (Can be undied by adding the crate into the crafting grid or/and righte click with a water bucket on it)
* adding an option for the omni toll and the phaser to switch the key function (righte/left mosue button)
* adding a gui to the gravitational stabilizer so they can be muffled with the muffle upgrade
* adding a warning system to the gravitational stabilizer so when the gravitational anomaly get feed very much by some crazy guys the lasers from it will be dark red to warn the player that the anomaly will eat (destroy) the reactor if it gets more feeded
* giving the microwave a function so it can cook food and flashes when it cook food
* adding that the matter analyzer wont scan an item when there is no storage left
* allowing the modular inscriber to have more than one Isolated circuit in its internal inventory that can be upgraded