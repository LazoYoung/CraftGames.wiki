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
- `PlayerModule.setKillTrigger(Player, Consumer<LivingEntity>)`
  - Consumer executes when the specified player kills an entity.

### Death Trigger
- `PlayerModule.setDeathTrigger(Player, Boolean, Runnable)`
  - Runnable executes when the specified player dies.
  - Boolean: Player is able to respawn if true. Otherwise, false is relevant.

### Example in Java
```java
// Execute setHealth() whenever the player kills a living entity.
Consumer<LivingEntity> consumer = { livingEntity -> player.setHealth(20) };
PlayerModule.setKillTrigger(player, consumer);

// Don't let the player respawn, and then send message to him/her.
Runnable runnable = { player.sendMessage("You died.") };
PlayerModule.setDeathTrigger(player, false, runnable);
```

## World module

### Area Trigger
Consumer executes when a player enters fixed range of area:
- `PlayerModule.setAreaTrigger(BlockCapture, Consumer<Player>)`
  - Add a trigger centering a spherical area.
- `PlayerModule.setAreaTrigger(CuboidCapture, Consumer<Player>)`
  - Add a trigger representing a cuboid area.