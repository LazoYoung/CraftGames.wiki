## 게임파일 구조
* 맵 폴더
* [[좌표태그|Coordinate Tags]] 파일
* 플레이어 데이터 파일 - 종료 후 인벤토리 및 좌표 복구에 사용됨
* 스크립트 파일
* [[레이아웃|Layout]] 파일 - lobby 맵은 반드시 한 개 설정하여야 합니다!

## 명령어
### /game
|명령어|인자|설명|
|------|---|---|
|`/game start (title) (map)`|title: 게임 타이틀<br>map: 맵 ID|게임 맵을 선택하고 바로 시작합니다.|
|`/game stop (id)`|id: 실행중인 게임의 인스턴트ID|실행중인 게임을 강제로 끝냅니다.|
|`/game edit (title) (map)`|title: 게임 타이틀<br>map: 맵 ID|게임 맵을 수정하기 위해 에디터 모드에 진입합니다.|
|`/game save`||게임 맵과 [[Coordinate Tags]]를 저장하고, 에디터 모드를 종료합니다.|
|`/game script (script) execute`|script: 스크립트 이름|스크립트를 선택하여 실행합니다. 에디터 모드에서만 작동합니다.|
  
### 에디터 모드
`/game edit (title) (map)`로 에디터 모드에 진입하여 [[좌표 태그|Coordinate Tags]]와 맵 월드를 관리할 수 있습니다.  
변경사항을 저장하고 에디터 모드를 종료하려면 `/game save`를 입력하세요.