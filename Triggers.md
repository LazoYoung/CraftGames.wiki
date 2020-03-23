## What is Trigger?
게임 페이즈(상태) 변화, 영역 접근감지 트리거 등 이벤트로 커버하기 힘든 게임에 특화된 이벤트를 다룬다. 트리거의 차별점은 트리거를 등록하는 시점에 대상을 명확히 지정할 수 있다는 것이다. (물론 이벤트를 모니터링하는 경우에도 알고리즘을 짜면 대상 지정은 가능하다)

## Adding/removing triggers
You should add some triggers in your script by calling the functions like: addDeathTrigger()  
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