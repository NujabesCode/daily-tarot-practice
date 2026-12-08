# enableEdgeToEdge()와 innerPadding

👉 **[컴포즈_enableEdgeToEdge와_innerPadding.pdf](컴포즈_enableEdgeToEdge와_innerPadding.pdf)**

| 장 | 내용 |
|---|---|
| 0. 한 장 요약 | 흔한 오해 바로잡기, 세 줄 요약, 유리창 스티커 비유 |
| 1~3. 화면 구조와 enableEdgeToEdge() | 상태바/앱 영역/내비게이션 바, 도화지를 넓히면 글씨가 시계와 겹치는 이유 |
| 4~5. innerPadding | `PaddingValues`의 정체, Scaffold는 알려만 주고 적용은 내가 한다, 템플릿 코드 한 줄씩 |
| 6. 4가지 경우 비교 | edge-to-edge 켜고/끄고 × padding 붙이고/빼고 |
| 7. Modifier 순서 | `.background().padding(innerPadding)` vs 반대 (체이닝 복습) |
| 8. topBar가 있으면 | innerPadding.top = 상태바 + 탑바 |
| 9. 확인 문제 | 6문제 + 정답 |

- 그림 속 dp 숫자는 이해를 돕기 위한 예시입니다. 실제 값은 기기마다 다릅니다.
- `원본.html`은 PDF를 만든 원본입니다. 브라우저로 열어도 같은 내용입니다.
