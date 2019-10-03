To start a battle, you must set the main [player](https://coolninjagames.github.io/RPGBattleEngine/1.0/coolninja/rpg/Required/Player.html) object (using one of the methods described in the "Setting Up" page). There is two methods for starting a battle:

1. BattleHandler.StartBattle(Enemy[], boolean)

2. (Enemy, boolean)

The first takes an enemy array and the second takes a single enemy object. The boolean taken in both methods determine whether the player can run. True means the player can and false will remove the option to try and run.

The third public method is dealEnemyDamage(int, int). This method takes an index that points to an enemy in the array passed (or zero if you used the seconded method) and an int for the amount of damage to deal.