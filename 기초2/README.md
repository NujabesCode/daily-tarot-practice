# 기초 — 쉬운 연습 앱으로 먼저 배우기

타로 앱(Module A·B·C)을 만들기 전에, **타로와 상관없는 작은 연습 앱 "기초 연습"** 을 만들면서 필요한 개념을 하나씩 익힙니다.
단원마다 **① 만들 화면 → ② 개념 그림 → ③ 따라 치기 → ④ 실행 결과 → ⑤ 확인 문제 → ⑥ 타로 앱에서는** 순서로 되어 있습니다.

| | 단원 | 만드는 것 | 결과 |
|---|---|---|---|
| **준비** | [01. Android Studio 준비](01_안드로이드_스튜디오_준비.md) | 새 프로젝트, 화면 구성, Android/Project 보기 | |
| | [02. 첫 실행](02_첫_실행.md) | 에뮬레이터, "안녕하세요!" 띄우기 | <img src="images/app/L02.png" width="70"> |
| | [03. Kotlin 기초](03_코틀린_기초.md) | 변수·함수·리스트 결과를 화면에 출력 | <img src="images/app/L03.png" width="70"> |
| **화면 그리기** | [04. 글자](04_글자.md) | 크기·색·굵기·정렬 | <img src="images/app/L04.png" width="70"> |
| | [05. 배치 (Column·Row·Box)](05_배치.md) | 세로·가로·겹쳐 놓기 | <img src="images/app/L05c.png" width="70"> |
| | [06. Modifier](06_modifier.md) | 여백·배경·모양·테두리 | <img src="images/app/L06.png" width="70"> |
| | [07. 정렬과 빈칸](07_정렬과_빈칸.md) | 명함 카드 | <img src="images/app/L07.png" width="70"> |
| | [08. 이미지·폰트·리소스](08_이미지_폰트_리소스.md) | 그림, 내 폰트, strings.xml | <img src="images/app/L08.png" width="70"> |
| **움직이는 화면** | [09. 상태와 버튼](09_상태와_버튼.md) | 카운터 | <img src="images/app/L09b.png" width="70"> |
| | [10. 조건과 반복](10_조건과_반복.md) | 과일 하나씩 보여 주기 | <img src="images/app/L10b.png" width="70"> |
| | [11. 입력칸](11_입력칸.md) | 이름 입력 + 오류 메시지 | <img src="images/app/L11b.png" width="70"> |
| | [12. 함수로 나누기·콜백](12_함수_나누기_콜백.md) | 색 고르기 버튼 | <img src="images/app/L12b.png" width="70"> |
| | [13. 화면 이동](13_화면_이동.md) | 홈 ↔ 상세 화면 | <img src="images/app/L13b.png" width="70"> |
| **안드로이드 기능** | [14. Context·토스트·저장](14_context_저장.md) | 껐다 켜도 남는 좋아요 | <img src="images/app/L14b.png" width="70"> |
| | [15. 애니메이션](15_애니메이션.md) | 나타나기, 공 굴리기 | <img src="images/app/L15b.png" width="70"> |
| | [16. 목록과 JSON](16_목록과_JSON.md) | JSON 과일 가게 | <img src="images/app/L16.png" width="70"> |
| | [17. 날짜와 팝업](17_날짜와_팝업.md) | 날짜 고르기 다이얼로그 | <img src="images/app/L17b.png" width="70"> |
| | [18. 그림 그리기와 터치](18_그림과_터치.md) | 누른 곳에 점 찍기 | <img src="images/app/L18.png" width="70"> |
| **마무리** | [19. 에러 대처·APK](19_에러_대처_APK.md) | 빨간 줄, 앱 꺼짐, 제출용 APK | |
| | [20. 타로 앱과 연결](20_타로앱_연결.md) | 어느 단원이 타로 앱 어디에 쓰이나 | |

## 공부하는 법

1. **순서대로** 합니다. 뒤 단원이 앞 단원 내용을 씁니다.
2. 코드는 **복사하지 말고 직접 칩니다.** 대회장에는 이 문서가 없습니다.
3. 단원 끝 **확인 문제**를 꼭 풀어 봅니다. 코드를 조금 바꿔 보는 게 제일 빨리 느는 방법입니다.
4. 막히면 [19. 에러 대처](19_에러_대처_APK.md)를 봅니다.
5. 자동 완성에 같은 이름이 여러 개 뜨면 → [import 고르는 법](import_고르는_법.md)

## 준비물

- Android Studio (이 문서는 **2026.2** 버전 화면 기준)
- 연습 파일: [`연습파일/sun.png`](연습파일/sun.png) (08단원), [`연습파일/fruits.json`](연습파일/fruits.json) (16단원)
- 폰트: 대회 제공 파일 `공통제공파일/fonts/Noto_Sans_KR.zip` (08단원)

> 스크린샷의 휴대폰 화면은 이 문서의 코드를 그대로 실행해서 찍은 것입니다.

👉 시작: [01. Android Studio 준비](01_안드로이드_스튜디오_준비.md)
