There are four higher level screens in the game, the main menu, the world map, the base, and the fight screen. 

## Main Menu
The main screen is used to set a variety of options and start new / load saved characters. Each character may have a set of creatures and bases. 
![home](http://img27.imageshack.us/img27/7171/homeqn.png)

### New Game
New game allows the user to select which starting creature they want and enter the game world. The character's name may also be chosen, and will be saved/loaded with the given filename in XML format.

### Options
To change options, from the main menu, hit the "Options" button. You will be presented with a number of on/off type options. These options are saved immediately and will be reloaded each session. 
![options](http://img844.imageshack.us/img844/9537/homeoptions.png)

1. Accelerometer - when on, accelerometer reads the current x axis (roll) rotation of the android device and moves forward the according amount. If the device is tilted top part pushed back, like a throttle, then the player character would move forward in the world map. If it were tilted back, the character would move back. The speed of movement depends on how extreme the tilt is, thus to run forward, one would tilt the device nearly horizontal so the screen is facing skyward.

2. Debug - temporary, to show current camera location with respect to where the player started the session. This is for information only, possibly to aid in finding the users bases. Enabling this adds a small window to the world map.

3. Gesture actions - This toggles whether or not an android user wishes to use complex gestures for combat OR selecting actions via buttons in the fight menu. When performing actions, the user clicks "fight" as normal, and then when the ability select screen comes up (e.g. "Tackle", "Cancel") the user then mayb input the gesture corresponding to the action he/she wishes to take. Tackle, for example, uses an upside down V type gesture, so the user would then input that, and the game will match the gesture and perform the action based on how well it was performed. If the gesture was performed accurately, the game will scale the damage up to a factor of 1.25, for a max bonus of 25% damage. A poor reproduction of the gesture yields ~-10% damage, so make it count!

4. Get Heightmap - uses the device's GPS to figure out location, which in turn sends (currently 256) queries to usgs servers to build a heightmap. This yields realistic terrain according to where the user is geographically. For example, if the session is started on a mountain, with this option enabled, the user should be able to look around and see a coarse representation of that mountain in game.

5. Gps - an important part of the game to aid in features such as terrain, creatures available, environment, and base locations. This should be on all the time, and provides movement and directs would creatures spawn as well as what environment is surrounding the player.

6. Movement invert - in case your brain is conditioned to think this is the holy and correct way of movement and turning, there is a movement inversion option.

7. Touch movement - sometimes having GPS off and leisurely moving around with your finger on the screen is the way to go. With this enabled, touching the upper half of the screen moves the player forward, while touching the lower half of the screen moves the player backward. The speed is according to the degree of how far the touch is from the center, so near the middle of the screen is slow movement, whereas the finger at the very top of the screen will yield the fastest forward travel.

### Load
The character is saved upon performing a variety of actions and may be loaded from the main screen. After selecting the desired character, hitting "load" will immediately insert the character in game.

## World Map
The world map shows the where the user is in relation to creatures nearby. It has a (optional) realistic terrain downloaded from gis data and displays an in-game menu at all times. Movement is (optionally) based on GPS changes and (optionally) touch screen data.
![world map](http://img152.imageshack.us/img152/6834/worldq.png)

### Creatures
Creatures roam the world map and spawn at intervals. Their spawning depends on where the user is geographically and depends on the type of area the user is in based on GPS. They will roam randomly until the player gets close, at which point the game will transition to the fight screen to engage the creature. 

### In-game Menu
The menu allows the user to transition to various functional and informative areas in the game. If the player wants a quick glance at the current status of his creatures, he may hit the creatures button. It shows health, experience, and status effects of currently held creatures. The base menu can build a base if the player is far from a base and has enough money, or can make the player take refuge in the base, transitioning to the base screen. One may also exit back to the main menu.
![creatures](http://img94.imageshack.us/img94/3844/worldcreatures.png)

## Base
A base is the players refuge from the war torn world. It has a variety of utility functions.![base](http://img3.imageshack.us/img3/502/basejn.png)

### Creatures
Shows the current status of the creatures, health, other owned creatures, and allows for creature manipulation. If one wishes to swap out creatures, then on the first "Active Creatures" page, one would click on the creature then click "Deactivate." Clicking next to see the creature inventory (outside of currently active creatures), one may chose a replacement, then click "Activate" then choose where the creature will be placed. If the creature is placed in the upper left slot, it is considered your prime creature, and will lead the way in your battles with future creatures. While in the base, the player may also sell the creature on the market and take an in depth look at his stats.
![creatures](http://img232.imageshack.us/img232/8129/basecreatures.png)
![creature](http://img836.imageshack.us/img836/7011/basecreature.png)

### Heal All
An important feature of the base is rest. The player may Heal All creatures to max out their health and remove any status effects.

### Upgrades
Each base has two features which are worth managing.
![upgrades](http://img801.imageshack.us/img801/2227/baseupgrades.png)

1. Monster Retardant - will scale the power of creatures found in the wild according to how close the player is to the base. It retards their growth, effectively lowering their level to a manageable difficulty. This allows the player to scout out nearby the base in the beginning, then travel out further as they get more powerful. If the player has more than one base, they may disable the retardant, as long as one is still active somewhere. This allows for manipulation of enemy encounters, as one may build a base very far away, enable that retardant, and disable their commonly traversed retardant to always encounter creatures of a higher difficulty.

2. Virtual Reality Simulator - every time a creature is fought, the data is saved for later perusal. Using the VR simulator, the player may battle again those fought in the wild in the past. Spending money to upgrade the simulator allows for tougher versions of the creatures to be fought, increasing their level.

## Fight Screen
The fight screen allows the user to view the current state of the battle between his creature(s) and the opponent(s). It contains two small windows, one near the opponent, and one near the player's creature, which displays the creature name, current level, current health (out of their maximum health), and the creature's status effects. The menu in the bottom allows the user to select a few actions during battle.
![fight](http://img853.imageshack.us/img853/9282/fightc.png)

### Fight
Fighting allows the user to engage in battle with the opposing creature. One may choose a variety of attacks which may bring status ailment(s) and/or damage to the opposing creature. The creature's speed is compared and whoever is faster attacks first. After choosing fight, if complex gestures have been activated, the user may perform a gesture representing the ability the creature should use in his battle with the opponent. Otherwise, clicking on the button corresponding to the action the user wishes to take will perform the action and a few informational screens pop up briefly displaying amount of health lost by both creatures and any status changes incurred. After this, the actions menu is brought back.
![abilities](http://img526.imageshack.us/img526/7975/fightabilities.png)

### Capture
If the creature's health has been brought low enough, the player may wish to try to capture the creature. Capturing the creature brings the creature into the active creatures list of the player, or if full, into the player's creature inventory back at the base. Stocking up on creatures is important to having a well rounded creature lineup, and provides boasting rights claiming to have captured that many more creatures. If the creature is weak enough and the player's simulated roll is high enough, the creature is caught. If not, an informational window shows the likelihood of capture along with that iteration's roll. It often takes more than three tries even after injured to capture a critter, so don't give up! 
![catch](http://img842.imageshack.us/img842/8513/fightcatch.png)

### Creatures
If the player wishes to swap out creatures during battle, go right ahead. Sometimes a different creature will fare better, or the creatures health may have been whittled to low, or for a thrill a new creature may just be fun. Either way, a new creature may be swapped out at any time, however, the opponent will be able to attack as swapping creatures uses up your turn for that round. 

### Run
Run away to world map. 