## What is Trigger?
이벤트를 보다 간편하게 모니터링할 수 있게 만든 형태이다.  
이벤트와 달리 등록 시점에서 대상을 명확히 지정할 수 있고, 트리거를 비활성화할 수도 있다.  

트리거 함수의 자세한 정보는 [Javadoc](https://lazoyoung.github.io/CraftGames/)을 참조할 것.

## Setting a trigger
Add a trigger in your script by calling relevant function.  
Note that you can override an existing trigger by calling the same function once again.  
Find the list of available functions below.  

## Player Module

### Kill Trigger
- `PlayerModule.setKillTrigger(Player, BiConsumer<Player, Entity>)`
  - BiConsumer executes when the given player kills an entity.
- `PlayerModule.setKillTrigger(BiConsumer<Player, Entity>)`
  - BiConsumer executes when any player kills an entity.

### Death Trigger
- `PlayerModule.setDeathTrigger(Player, Predicate<Player>)`
  - Predicate executes when the given player dies.
- `PlayerModule.setDeathTrigger(Predicate<Player>)`
  - Predicate executes when any player dies.

### Example in Java
```java
/*
 * The BiConsumer receives 2 objects - the `player` who killed the `entity`.
 * addScoreTo(Player) is an imaginary function for explanation purpose.
 */
BiConsumer<Player, Entity> bc = { player, entity -> addScoreTo(player) };
PlayerModule.setKillTrigger(bc);

/* 
 * The Predicate receives Player who died, then returns
 * Boolean which determines if he/she can respawn or not.
 * canRespawn(Player) is an imaginary function for explanation purpose.
 */
Predicate<Player> pr = { player -> canRespawn(player) };
PlayerModule.setDeathTrigger(pr);
```


## World module

### Area Trigger
Consumer executes when a player enters fixed range of area:
- `PlayerModule.setAreaTrigger(BlockCapture, Consumer<Player>)`
  - Add a trigger centering a spherical area.
- `PlayerModule.setAreaTrigger(CuboidCapture, Consumer<Player>)`
  - Add a trigger representing a cuboid area.