# 상수팩 (SangsuPack)

와우 포에버(WoW: Forever)용 애드온 묶음입니다. **WowUp**에 이 저장소 주소 **하나만** 넣으면 상수팩 애드온 8개가 한 번에 설치되고, 업데이트도 버튼 한 번으로 끝납니다.

## 처음 설치하기 (한 번에 받기)

1. [wowup.io](https://wowup.io)에서 WowUp을 받아 설치합니다.
2. WowUp을 실행하고 위쪽 목록에서 **포에버**를 선택합니다.
   목록에 없으면 설정에서 `World of Warcraft\_forever_` 폴더의 실행 파일을 직접 지정해 주세요.
3. **Get Addons** → **Install from URL**을 누릅니다.
4. 아래 주소를 붙여 넣고 **Import** → **Install**을 누릅니다.

   ```
   https://github.com/mina709093-alt/SangsuPack
   ```

5. 게임을 켭니다. 이미 켜져 있다면 **완전히 껐다 켜 주세요**. (`/reload`로는 새로 들어온 파일을 읽지 못합니다)

## 이미 하나씩 따로 설치했다면

같은 애드온이 두 번 설치되지 않도록 먼저 정리해 주세요.

1. WowUp **My Addons**에서 따로 설치한 상수팩 애드온(아래 표의 애드온)을 하나씩 **Remove**로 지웁니다.
   설정은 WTF 폴더에 따로 저장돼 있어서 지워도 **그대로 남습니다**.
2. 위의 "처음 설치하기" 3~5번을 합니다.

**순서가 중요합니다.** SangsuPack을 먼저 설치하고 나서 개별 애드온을 지우면, 같은 이름의 폴더를 쓰기 때문에 묶음이 넣은 폴더까지 같이 지워집니다.
이렇게 돼서 게임에 애드온이 안 보이면 WowUp **My Addons**에서 SangsuPack을 오른쪽 클릭 → **Reinstall**을 누르세요. (메뉴에 없으면 SangsuPack을 지우고 다시 설치)

구글 드라이브에서 받아 직접 넣은 상수팩 애드온 폴더가 있으면 그대로 두고 설치해도 됩니다. 같은 이름의 폴더를 덮어씁니다.

## 업데이트하기

WowUp에서 **My Addons** → 새로고침(↻) → **SangsuPack**의 **Update**를 누르면 8개가 함께 최신 버전으로 바뀝니다. 업데이트한 뒤에는 게임을 완전히 껐다 켜 주세요.
묶음은 애드온 중 하나라도 새 버전이 나오면 몇 시간 안에 자동으로 새로 만들어집니다.

게임 안에서 "최신 버전이 업데이트 되었습니다"라는 알림이 보이면, 같이 접속한 친구가 더 새 버전을 쓰고 있다는 뜻입니다. WowUp에서 업데이트해 주세요.
`/상수팩`을 입력하면 설치된 애드온과 버전을 볼 수 있습니다.

## 필요 없는 애드온 끄기

묶음으로 받아도 각 애드온은 따로 켜고 끌 수 있습니다. 캐릭터 선택 화면 왼쪽 아래 **애드온** 버튼을 눌러 쓰지 않을 애드온의 체크를 끄세요.

## 들어 있는 애드온

| 애드온 | 하는 일 |
|---|---|
| ReagentSource (재료 획득처) | 제작 재료 툴팁에 판매 NPC / 드랍 몬스터 위치 표시 |
| KQuestGuide (퀘스트 길잡이) | 받을 퀘스트와 제출할 퀘스트를 가까운 순서로 안내 |
| DisenchantHelper (마력 추출 도우미) | 마력 추출 가능 아이템 표시, 경매장 필터, 일괄 추출 보조 |
| RotaKey (매크로 메이커) | 스킬 순서를 그룹별로 만들고 퀵슬롯 아이콘 하나로 연타 실행 |
| BuffAlert (버프 알림) | 등록한 버프가 사라지면 아이콘과 알림음으로 알림 |
| LootAssist (전리품 도우미) — 테스트 중 | 주사위 창에서 입찰 / 양보 / 차비 판단을 도움 (개발 중, 기능이 계속 추가됨) |
| DungeonAssist (던전 도우미) — 테스트 중 | Forever Dungeon Routes 지도 보완: 희귀 자동 체크, 확인 못 한 우두머리 "?", 파티원과 체크 맞추기, 지도 손그림 공유 (**Forever Dungeon Routes가 있어야 동작**) |
| AzerothCompanion (아제로스 비서) — 개발 중 | `/비서` 통합 메인 창. 제작·지금 할 일·성장·숲 시야·파티 찾기(`/파찾`) 모듈 폴더 5개가 함께 설치되고, 다른 상수팩 애드온의 화면도 이 창에 모입니다. 매크로메이커의 그룹 편집은 비서가 있어야 열립니다 |

## 하나만 따로 받고 싶다면

원하는 애드온만 쓰려면 묶음 대신 아래 주소를 **Install from URL**에 하나씩 넣어도 됩니다. 묶음과 같이 설치하지는 마세요.

| 애드온 | WowUp 설치 주소 |
|---|---|
| ReagentSource | https://github.com/mina709093-alt/ReagentSource |
| KQuestGuide | https://github.com/mina709093-alt/KQuestGuide |
| DisenchantHelper | https://github.com/mina709093-alt/DisenchantHelper |
| RotaKey | https://github.com/mina709093-alt/RotaKey |
| BuffAlert | https://github.com/mina709093-alt/BuffAlert |
| LootAssist | https://github.com/mina709093-alt/LootAssist |
| DungeonAssist | https://github.com/mina709093-alt/DungeonAssist |
| AzerothCompanion | https://github.com/mina709093-alt/AzerothCompanion |
