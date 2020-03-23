## What is Trigger?
트리거는 이벤트의 진화형이다. 이벤트 대상을 명확히 지정할 수 있고, 이미 등록된 트리거를 삭제할 수도 있다.

## Adding/removing triggers
You can add a trigger in your script by calling relevant function like: addDeathTrigger()  
These functions in common return an `Integer` value, which represents the __Trigger ID__.  
You may disable a trigger by calling `removeTrigger(Integer)` anytime you'd like to.

## Player Module
### Death Trigger
- `PlayerModule.addDeathTrigger(Player, Consumer<Player>)`
  - Consumer executes when the given player dies.
- `PlayerModule.addDeathTrigger(Team, Consumer<Player>)`
  - Consumer executes when one of the players in the given team dies.
- `PlayerModule.addDeathTrigger(Consumer<Player>)`
  - Consumer executes when any player dies.

## World module
### Area Trigger
Consumer executes when a player enters fixed range of area:
- `PlayerModule.addAreaTrigger(BlockCapture, Consumer<Player>)`
  - Add a trigger centering a spherical area.
- `PlayerModule.addAreaTrigger(CuboidCapture, Consumer<Player>)`
  - Add a trigger representing a cuboid area.