There are two ways of setting this project up.

1. Add this repository thought jitpack.io to your Maven or Gradle project.

2. Download the source code and import it directly into your project.

I recommend the first option, but the second is also good.

Next, you need to set up the Vars class. In the documentation [Here](https://coolninjagames.github.io/RPGBattleEngine/1.0/coolninja/rpg/Vars.html), we can see all the variables used by the engine. The variables required are "player", "loseMusic", "defaultBattleSoundLocation", and "winMusic" since the rest have a default value. This values can be edited in 3 ways:

1. Through the [SetVars](https://coolninjagames.github.io/RPGBattleEngine/1.0/coolninja/rpg/SetVars.html) class
2. Using Vars.variable = value
3. If you downloaded the source code you can just change the values in the Vars class directly.

You can, at any point, change the values during runtime and it will not cause a problem.