# 개요
**모듈**은 스크립트 작성자에게 제공되는 라이브러리이다.  
게임에 필요하지만 스크립트로 처리하기 난해한 기능들을 모듈화하여 플러그인 내부에 구현하였다.
예를 들면 게임 리소스를 불러오거나, 구조물을 생성하거나, 인벤토리를 복구하는 모듈도 있다.
일부 모듈은 함수가 공개되어 있으므로 스크립트에서 이를 조작하여 각 게임 특성에 맞출 수 있다.

# 모듈 목록

## 게임 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/GameModule.html)

* 진행시간 설정
* 인원제한 설정
* 중도참여 여부
* [게임모드](https://minecraft.gamepedia.com/Commands/gamemode)
* 승리 조건
* PVP 설정
* 리스폰 여부
* 리스폰 시간 설정
* 공지 채팅 메시지 출력
* 게임 종료

## 대기실 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/LobbyModule.html)

* [[대기실 좌표|Coordinate Tags]]
* 대기시간 설정
* 맵 투표
* 출구 모드
  - 월드 (로컬 서버)
  - 서버 (번지코드 필요)

## 팀 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/TeamModule.html)

* 팀별 [[스폰 좌표|Coordinate Tags]]
* 팀 조회 및 [설정](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/scoreboard/Team.html)
* 플레이어를 특정 팀에 할당/변경
* 팀 점수 조작
* 팀원 조회
* 팀 채팅기능

## 플레이어 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/PlayerModule.html)

* 개별 채팅 메시지 출력
* 개별 리스폰 시간 설정
* 플레이어 조회 (전체 생존자, 팀, 사망자)
* 탈락시키기 (관전 모드로 전환)
* [[개인 스폰 좌표|Coordinate Tags]]
* [[에디터 스폰 좌표|Coordinate Tags]]
* [[관전자 스폰 좌표|Coordinate Tags]]
* [[킬 트리거|Triggers#kill-trigger]]
* [[사망 트리거|Triggers#death-trigger]]

## 몹 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/MobModule.html)

* 버킷 몹 스폰
* MythicMob 스폰
> 몹 전리품을 [Loot table](https://minecraft.gamepedia.com/Loot_table)로 지정 가능함.
* 몹 사망 트리거
* 몹 타입 판별

## 월드 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/WorldModule.html)

* 현재 맵 ID 확인하기
* [월드 장벽](https://minecraft.gamepedia.com/World_border) 조작
* [[영역 트리거|Triggers#area-trigger]] 등록
* 날씨 조작
* [월드 게임규칙](https://minecraft.gamepedia.com/Commands/gamerule) 설정
* 전리품 상자 채우기 - [Loot table](https://minecraft.gamepedia.com/Loot_table)
* 구조물 설치 - [WorldEdit Schem](https://worldedit.enginehub.org/en/latest/usage/clipboard/#loading-and-saving)
* 스폰으로 텔레포트

## 아이템 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/ItemModule.html)

* 아이템 스폰하기 (위치 지정은 좌표태그)
* [Loot table](https://minecraft.gamepedia.com/Loot_table) 불러오기
* 종료 후 인벤토리 복구
* 프리셋
  * 상점 모드: 대기실 또는 게임 중 아이템을 구매/해금한다.
  * [[키트 모드|Kits]]: 대기실 또는 리스폰 시간에 키트를 선택한다.
  * 던전 모드: 플레이어가 소장 아이템을 가져오는 것을 허용한다.
  * 선택 안 함(기본 값)

## 스크립트 모듈
[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/ScriptModule.html)

### 버킷/게임 이벤트 모니터링
#### 스크립트 예시
```Groovy
// 게임 참가 이벤트 모니터링 시작
scriptModule.attachEventMonitor("PlayerJoinGameEvent", { event ->
    event.getPlayer().sendMessage("Welcome to this game lobby!")
})

scriptModule.attachEventMonitor("GameStartEvent", { event ->
    gameModule.broadcast("Let the game begin!")
    
    // 게임 참가 이벤트 모니터링 종료
    scriptModule.detachEventMonitor("PlayerJoinGameEvent")
})
```

### 스케줄러
#### 스크립트 예시
```Groovy

// Closure 내부 코드를 5초에 한 번씩, 총 10회 반복한다.
scriptModule.repeat(10, new Timer(TimeUnit.SECOND, 5), {
    
    // spawner 태그에 속하는 모든 좌표에 Zombie를 스폰한다.
    mobModule.spawnMob("Zombie", "spawner")
})
```

## 보상 모듈
_WIP_

~~[→ 모듈 함수](https://lazoyoung.github.io/CraftGames/com/github/lazoyoung/craftgames/api/module/RewardModule.html)~~  
게임종료 후 플레이어에게 보상을 분배할 때 사용된다.
* 아이템 보상 - [Loot table](https://minecraft.gamepedia.com/Loot_table)
* 돈 보상 - Vault

## 접근성 모듈
* 파티 단체참여를 허용한다. 정원을 초과하면 남은 인원은 관전시킨다.
* (선택 사항) 다른 서버에서 접속한 유저를 바로 미니게임으로 이동시킨다.
> 미니게임 자동매칭 시스템의 초석이다. 번지코드 메시지 채널로 통신하여 해결하자