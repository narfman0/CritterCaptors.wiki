There are three higher level screens in the game, the main screen, the base screen, and the fight screen. 

## Main Menu
The main screen is used to set a variety of options and start new / load saved characters. Each character may have a set of creatures and bases. 

### New Game
New game allows the user to select which starting creature they want and enter the game world. The character's name may also be chosen, and will be saved/loaded with the given filename in XML format.
### Options
To change options, from the main menu, hit the "Options" button. You will be presented with a number of on/off type options. These options are saved immediately and will be reloaded each session.

1. Accelerometer - when on, accelerometer reads the current x axis (roll) rotation of the android device and moves forward the according amount. If the device is tilted top part pushed back, like a throttle, then the player character would move forward in the world map. If it were tilted back, the character would move back. The speed of movement depends on how extreme the tilt is, thus to run forward, one would tilt the device nearly horizontal so the screen is facing skyward.

2. Debug - temporary, to show current camera location with respect to where the player started the session. This is for information only, possibly to aid in finding the users bases. Enabling this adds a small window to the world map.

3. Gesture actions - This toggles whether or not an android user wishes to use complex gestures for combat OR selecting actions via buttons in the fight menu. When performing actions, the user clicks "fight" as normal, and then when the ability select screen comes up (e.g. "Tackle", "Cancel") the user then mayb input the gesture corresponding to the action he/she wishes to take. Tackle, for example, uses an upside down V type gesture, so the user would then input that, and the game will match the gesture and perform the action based on how well it was performed. If the gesture was performed accurately, the game will scale the damage up to a factor of 1.25, for a max bonus of 25% damage. A poor reproduction of the gesture yields ~-10% damage, so make it count!

4. Get Heightmap - uses the device's GPS to figure out location, which in turn sends (currently 256) queries to usgs servers to build a heightmap. This yields realistic terrain according to where the user is geographically. For example, if the session is started on a mountain, with this option enabled, the user should be able to look around and see a coarse representation of that mountain in game.

5. Gps - an important part of the game to aid in features such as terrain, creatures available, environment, and base locations. This should be on all the time, and provides movement and directs would creatures spawn as well as what environment is surrounding the player.

6. Movement invert - in case your brain is conditioned to think this is the holy and correct way of movement and turning, there is a movement inversion option.

7. Touch movement - sometimes having GPS off and leisurely moving around with your finger on the screen is the way to go. With this enabled, touching the upper half of the screen moves the player forward, while touching the lower half of the screen moves the player backward. The speed is according to the degree of how far the touch is from the center, so near the middle of the screen is slow movement, whereas the finger at the very top of the screen will yield the fastest forward travel.

### Load
The character is saved upon performing a variety of actions and may be loaded from the main screen. After selecting the desired character, hitting "load" will immediately insert the character in game.