# Block Tags
## 개요
다수의 블록 좌표를 한 그룹으로 묶어 저장할 수 있다.  
월드에딧을 사용하면 Cuboid 속 블록을 전부 선택할 수 있다.

## 사용 예시
### 스크립트 연동
* 리스폰 장소 지정: 태그에 속하는 좌표 중 무작위로 한 개 선택됨
* 몹스폰 위치 지정: 태그에 속하는 모든 좌표

### 전리품 상자를 지정
맵에 설치된 상자들에 총 3개의 그룹으로 분류된 태그를 하나씩 지정했다고 가정하자.  
그러면 상자 위치에 따라 3가지 종류의 [Loot table](https://minecraft.gamepedia.com/Loot_table) 중 하나를 적용할 수 있다.  
[JSON 간편 생성기](https://amaury.carrade.eu/minecraft/loot_tables)