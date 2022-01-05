* [Read this page in English (영어로 보기)](https://github.com/Soreepeong/XivAlexander/wiki/EXDF-Transformation-Rules)

이 기능을 사용하면 한번에 두 언어로 게임을 즐길 수 있습니다.

## 설정하기
* `모딩 > 사용`이 켜져 있는지 확인합니다. 자세한 내용은 [모딩 (영어)](https://github.com/Soreepeong/XivAlexander/wiki/Modding) 항목을 참조하세요.
* `ExcelTransformConfig` 폴더 내에서 사용할 파일을 골라 XivAlexander 메인 창으로 드래그해 넣습니다.
  * 위 방법이 작동하지 않을 경우, `모딩 > EXDF 변환 규칙 > 불러오기` 메뉴에서 파일을 선택합니다.
  * 게임 재시작 시 선택한 대로 문자열 파일을 변환합니다.
* 현재 사용 중인 클라이언트가 선택한 파일에 들어있는 언어를 지원하지 않을 경우, 해당 언어를 포함하는 다른 지역의 게임 클라이언트의 게임 설치 폴더를 `추가 게임 루트 폴더`에 추가해야 합니다. 이렇게 하면 더빙 및 지역 이름 금색 텍스트 등 웬만한 것을 전부 원하는 언어로 볼 수 있습니다. (`모딩 > 표시 언어 고정`에서 원하는 언어를 고르세요.)

## 예시
* `EnglishWithJapanese_SayQuestJapanese.json`를 이용하면 웬만한 물체 이름은 `English Name (日本語名)` 꼴로, 대사나 메시지 등은 `English text(엔터)日本語テキスト` 꼴로 볼 수 있습니다. `/말하기`(`/say`)를 통해 퀘스트를 진행해야 하는 경우에는, 일본어로 입력해야 퀘스트가 진행되게 됩니다. 예를 들어, 픽시 야만족 퀘스트 **찾아라! 일 메그의 침입자**([Lodestone](https://na.finalfantasyxiv.com/lodestone/playguide/db/quest/27acaa33245/), [공식 가이드](http://guide.ff14.co.kr/lodestone/db/quest/9f4cf3a4340), [GamerEscape](https://ffxiv.gamerescape.com/wiki/Pride-and-Seek)) 퀘스트에서는 `Beaver` 대신 `ビーバー`를 입력해야 합니다.
* `KoreanWithEnglish_SayQuestEnglish.json`를 이용하면 웬만한 물체 이름은 `한국어 이름 (English Name)` 꼴로, 대사나 메시지 등은 `한국어 텍스트(엔터)English Text` 꼴로 볼 수 있습니다. `/말하기`(`/say`)를 통해 퀘스트를 진행해야 하는 경우에는, 영어로 입력해야 퀘스트가 진행되게 됩니다. 예를 들어, 이크살 야만족 퀘스트 **하늘 높이**([Lodestone](https://na.finalfantasyxiv.com/lodestone/playguide/db/quest/177e964848c/), [공식 가이드](http://guide.ff14.co.kr/lodestone/db/quest/5544352ffa5), [GamerEscape](https://ffxiv.gamerescape.com/wiki/One_Ixal%27s_Buzzard), [인벤](https://ff14.inven.co.kr/dataninfo/quest/detail.php?code=67043)) 퀘스트에서는 `하늘 높이!` 대신 `High as Honor`를 입력해야 합니다.

## 유의사항
* 이 기능을 사용하면 [Advanced Combat Tracker용 FFXIV 플러그인 (파판 딜미터기)](https://github.com/ravahn/FFXIV_ACT_Plugin)가 카벙클/에기/요정 등의 이름이 일반적인 `요정 에오스 (사용자이름)` 대신 `요정 에오스 (Eos) (사용자이름)` 꼴로 다르게 표시되기 때문에 딜량 및 힐량을 사용자 캐릭터에 통합하지 않습니다.
    * `Advanced Combat Tracker > Option > Data Correction > Combatant Rename` 기능을 사용해 이름을 되돌리면 다시 통합되어 표시됩니다.
* 위와 같은 이유로 [FFLogs](https://www.fflogs.com/)에서 전투 로그 파일을 제대로 해석하지 못할 수 있습니다. 로그 파일을 텍스트 편집기로 열어 찾아 바꾸기 기능을 이용해 이름들을 원래대로 복구하면 됩니다. 예를 들어, `요정 에오스 (Eos)` 를 `Eos`로, `요정 셀레네 (フェアリー・セレネ)`를 `セレネ`로 찾아 바꿀 수 있습니다.
* 다른 버전의 클라이언트 간 언어를 합칠 경우에는, `CrossRegionMapping.json`을 추가해야 합니다.
* 글로벌 클라이언트는 한글을 기본으로 표시할 수 없기에, 한국어를 이용하려면 폰트 설정이 필요할 것입니다. [폰트 교체 설정](https://github.com/Soreepeong/XivAlexander/wiki/폰트-교체-설정) 페이지를 참고하세요.