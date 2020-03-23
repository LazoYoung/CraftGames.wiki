## Adding/removing triggers
You should add some triggers in your script by calling the functions like: addDeathTrigger()  
These functions in common return an `Integer` value, which represents the __Trigger ID__.  
You may disable a trigger by calling `removeTrigger(Integer)` anytime you'd like to.

## Triggers in Player Module
### Death Trigger
- `PlayerModule.addDeathTrigger(Player, Consumer<Player>)`
  - Consumer executes when the given player dies.
- `PlayerModule.addDeathTrigger(Team, Consumer<Player>)`
  - Consumer executes when one of the players in the given team dies.
- `PlayerModule.addDeathTrigger(Consumer<Player>)`
  - Consumer executes when any player dies.

## Triggers in World module
### Area Trigger
Consumer executes when a player enters fixed range of area:
- `PlayerModule.addAreaTrigger(BlockCapture, Consumer<Player>)`
  - Add a trigger centering a spherical area.
- `PlayerModule.addAreaTrigger(CuboidCapture, Consumer<Player>)`
  - Add a trigger representing a cuboid area.