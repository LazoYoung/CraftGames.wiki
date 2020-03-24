## What is Trigger?
이벤트를 보다 간편하게 모니터링할 수 있게 만든 형태이다.  
이벤트와 달리 등록 시점에서 대상을 명확히 지정할 수 있고, 트리거를 비활성화할 수도 있다.  


## Adding/removing triggers
You can add a trigger in your script by calling relevant function like: addDeathTrigger()  
These functions in common return an `Integer` value, which represents the __Trigger ID__.  
You may disable a trigger by calling `removeTrigger(Integer)` anytime you'd like to.


## Player Module

### Kill Trigger
- `PlayerModule.addKillTrigger(Player, BiConsumer<Player, Entity>)`
  - BiConsumer executes when the given player kills an entity.
- `PlayerModule.addKillTrigger(Team, BiConsumer<Player, Entity>)`
  - BiConsumer executes when one of the players in the given team kills an entity.
- `PlayerModule.addKillTrigger(BiConsumer<Player, Entity>)`
  - BiConsumer executes when any player kills an entity.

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