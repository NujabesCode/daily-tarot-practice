# 16. 목록과 JSON — 과일 가게

## 이번에 만들 화면

| 목록 | "포도" 누름 |
|---|---|
| <img src="images/app/L16.png" width="200"> | <img src="images/app/L16b.png" width="200"> |

과일 정보를 **코드에 직접 쓰지 않고** `fruits.json` 파일에서 읽어 와 목록으로 보여 줍니다.

---

## 1. 개념

### JSON이란

```json
[
  { "id": 1, "name": "사과", "price": 1500, "desc": "아삭아삭한 빨간 사과" },
  { "id": 2, "name": "바나나", "price": 800, "desc": "달콤하고 부드러운 바나나" }
]
```

| 모양 | 뜻 | Kotlin에서 |
|---|---|---|
| `[ … ]` | 목록 | `JSONArray` |
| `{ … }` | 이름표 붙은 값 묶음 | `JSONObject` |
| `"name": "사과"` | 이름표 `name`의 값 `"사과"` | `o.getString("name")` |
| `"price": 1500` | 숫자 값 | `o.getInt("price")` |

### 파일 → 화면까지

![JSON](images/diagram/d13_json.svg)

1. `assets/fruits.json`을 **글자로** 읽음
2. `JSONArray(글자)` → 목록
3. 하나씩 꺼내 `data class Fruit`로 바꿈 → `List<Fruit>`
4. `LazyColumn`으로 화면에 목록

### 왜 `assets`?

`res`는 파일 이름 규칙이 엄격하고 `R.`로만 부를 수 있습니다. `assets`는 **이름 규칙 없이** 원래 파일 그대로 넣고, **파일 이름(글자)으로** 엽니다. JSON·숫자로 시작하는 그림 파일에 씁니다. ([08단원 그림](08_이미지_폰트_리소스.md#그림-넣는-곳-res-vs-assets))

### `LazyColumn` vs `Column`

| | `Column` + `for` | `LazyColumn` + `items` |
|---|---|---|
| 그리는 것 | **전부** | **화면에 보이는 것만** |
| 스크롤 | 따로 `verticalScroll` 필요 | 저절로 됨 |
| 언제 | 몇 개 안 될 때 | 많을 때, 스크롤 위치가 필요할 때 |

---

## 2. 파일 넣기 — `assets` 폴더

1. **Project 보기**로 바꿈
2. `app` 폴더 선택 → ☰ → File → New → **Folder → Assets Folder** → Finish

   ![Assets Folder 메뉴](images/20_folder_menu.png)

   → `app/src/main/assets`가 생김 (Android 보기에서는 `app` 바로 아래 `assets`)
3. 이 저장소의 [`기초/연습파일/fruits.json`](연습파일/fruits.json)을 받아서 `assets`에 붙여넣기

```
app/src/main/
  assets/
    fruits.json
  java/…
  res/…
```

> ⚠️ `assets`가 `app/src/main` **아래가 아니면**(예: `res` 안, `app` 바로 아래 실제 폴더) 실행하자마자 앱이 꺼집니다. (`FileNotFoundException`)

---

## 3. 따라 치기 — `Lesson16.kt` (File)

### 3-0. import 먼저 넣기 — `package` 줄 바로 아래

파일을 만들고 `package com.example.basics` 바로 아래에 **아래 import를 먼저 전부 붙여 넣습니다.**
- 아직 안 쓴 줄은 회색으로 보입니다. 아래 단계에서 코드를 치면 정상 색으로 바뀝니다.
- 직접 치다가 자동 완성에 **같은 이름이 여러 개** 뜨면 → 이 목록과 **패키지(괄호 안)가 똑같은 것**을 고릅니다. 헷갈리는 후보 전체: [import 고르는 법](import_고르는_법.md)

```kotlin
import android.content.Context                             // Context
import androidx.compose.foundation.clickable               // .clickable { } 누를 수 있게
import androidx.compose.foundation.layout.Column           // Column { } 위→아래
import androidx.compose.foundation.layout.Row              // Row { } 왼쪽→오른쪽
import androidx.compose.foundation.layout.Spacer           // Spacer 빈칸
import androidx.compose.foundation.layout.fillMaxSize      // 화면 전체
import androidx.compose.foundation.layout.fillMaxWidth     // 가로 꽉
import androidx.compose.foundation.layout.height           // 높이
import androidx.compose.foundation.layout.padding          // 여백
import androidx.compose.foundation.layout.safeDrawingPadding // 상태바·아래 막대 피하기
import androidx.compose.foundation.lazy.LazyColumn         // 스크롤되는 목록
import androidx.compose.foundation.lazy.items              // items(리스트) { } (lazy.items를 골라야 함)
import androidx.compose.material3.HorizontalDivider        // 가로 구분선
import androidx.compose.material3.Text                     // 글자
import androidx.compose.runtime.Composable                 // @Composable 표시
import androidx.compose.runtime.remember                   // 값 기억 (파일 한 번만 읽기)
import androidx.compose.ui.Modifier                        // Modifier 사슬의 시작
import androidx.compose.ui.graphics.Color                  // 색
import androidx.compose.ui.platform.LocalContext           // 화면에서 Context 꺼내기
import androidx.compose.ui.unit.dp                         // 크기 단위 dp
import androidx.compose.ui.unit.sp                         // 글자 크기 단위 sp
import org.json.JSONArray                                  // JSON 목록 [ … ] 읽기
```

> ⚠️ `items(fruits)`가 빨간색이면 `import androidx.compose.foundation.lazy.items`가 빠진 것입니다. (Alt + Enter 후보에서 `lazy.items` 고르기)

### 3-1. 과일 한 개를 담는 상자

```kotlin
package com.example.basics

import android.content.Context
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import org.json.JSONArray

// 과일 한 개의 정보를 담는 상자. JSON의 { } 하나 = Fruit 하나
//   data class = 값을 담는 용도의 클래스. println 하면 안의 값이 보기 좋게 나온다
//   id·name·price·desc = JSON 이름표와 같은 이름으로 맞춰 두면 헷갈리지 않는다
data class Fruit(val id: Int, val name: String, val price: Int, val desc: String)
```

### 3-2. JSON 읽는 함수

```diff
+
+ // fruits.json을 읽어서 과일 리스트로 돌려주는 함수. 파일을 열려면 Context가 필요해서 받는다
+ fun loadFruits(context: Context): List<Fruit> {
+     // ① assets의 fruits.json을 열고 → 처음부터 끝까지 글자로 읽는다 → use가 다 읽으면 파일을 닫아 줌
+     val text = context.assets.open("fruits.json").bufferedReader().use { it.readText() }
+     // ② 글자를 [ … ] 목록으로 바꾼다
+     val array = JSONArray(text)
+     // ③ 목록 길이만큼 i = 0, 1, 2 … 를 돌면서 Fruit를 하나씩 만들어 리스트로 돌려준다
+     return List(array.length()) { i ->
+         val o = array.getJSONObject(i)   // i번째 { … }
+         // 이름표로 값을 꺼내 Fruit 상자에 담는다. 이름표 철자가 JSON과 똑같아야 한다
+         Fruit(o.getInt("id"), o.getString("name"), o.getInt("price"), o.getString("desc"))
+     }
+ }
```

| 코드 | 뜻 |
|---|---|
| `context.assets.open("fruits.json")` | assets의 파일 열기 (Context 필요 → 14단원) |
| `.bufferedReader().use { it.readText() }` | 전부 글자로 읽고 **자동으로 닫기** |
| `JSONArray(text)` | 글자 → 목록 |
| `List(개수) { i -> … }` | 0번부터 개수만큼 만들어 리스트로 |
| `array.getJSONObject(i)` | i번째 `{ }` |
| `o.getInt("id")`, `o.getString("name")` | 이름표로 값 꺼내기 — **철자가 JSON과 똑같아야** 함 |

### 3-3. 화면

```diff
+
+ @Composable
+ fun Lesson16() {
+     val context = LocalContext.current               // 파일 열기·토스트에 쓸 Context (14단원)
+     // 파일은 한 번만 읽는다. remember 없이 쓰면 다시 그릴 때마다 파일을 새로 읽는다
+     val fruits = remember { loadFruits(context) }
+
+     Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
+         Text("과일 가게 (${fruits.size}개)", fontSize = 26.sp)   // 제목 + 과일 개수
+         Spacer(Modifier.height(8.dp))
+         // 스크롤되는 목록. 화면에 보이는 줄만 그린다
+         LazyColumn {
+             // 리스트의 과일 하나하나(f)마다 { } 안을 한 줄로 그린다
+             items(fruits) { f ->
+                 // 과일 한 줄 = 위: 이름·가격 / 아래: 설명
+                 Column(
+                     Modifier
+                         .fillMaxWidth()                                       // 줄 전체 폭
+                         .clickable { context.toast("${f.name} 골랐어요") }   // 줄을 누르면 토스트
+                         .padding(vertical = 12.dp)                            // 위아래 12dp 여백 (누르는 영역 안쪽)
+                 ) {
+                     Row(Modifier.fillMaxWidth()) {
+                         // 이름이 남는 폭을 다 차지 → 가격은 오른쪽 끝으로 밀린다
+                         Text(f.name, fontSize = 20.sp, modifier = Modifier.weight(1f))
+                         // "%,d원".format(1500) → "1,500원" (세 자리마다 쉼표)
+                         Text("%,d원".format(f.price), fontSize = 20.sp)
+                     }
+                     Text(f.desc, color = Color.Gray)   // 설명은 회색
+                 }
+                 HorizontalDivider()   // 줄과 줄 사이 가로 구분선
+             }
+         }
+     }
+ }
```

| 코드 | 뜻 |
|---|---|
| `remember { loadFruits(context) }` | 파일은 **한 번만** 읽음 (다시 그릴 때마다 읽지 않게) |
| `items(fruits) { f -> … }` | 리스트의 과일 하나하나(`f`)마다 `{ }` 안을 그림 |
| `.clickable { … }` | 줄 전체를 누를 수 있게 (토스트는 14단원의 `context.toast`) |
| `"%,d원".format(1500)` | `1,500원` (세 자리마다 쉼표) |
| `HorizontalDivider()` | 가로 구분선 |

**▶ 앱에서 확인하기**

1. 왼쪽 프로젝트 창에서 **`MainActivity.kt`** 를 엽니다.
2. `setContent { }` 안의 함수 이름을 이번 화면으로 바꿉니다. (파일을 만들기만 하면 앱에는 안 나옵니다. **여기서 불러야** 화면에 그려집니다)

```diff
          setContent {
-             Lesson15()
+             Lesson16()
          }
```

3. 위쪽 **▶ Run** (`Shift + F10`) → 에뮬레이터에 이 화면이 뜹니다.

---

## 4. 실행 결과

| 목록 | 포도 클릭 |
|---|---|
| <img src="images/app/L16.png" width="200"> | <img src="images/app/L16b.png" width="200"> |

| 앱이 바로 꺼지면 | 원인 (19단원 Logcat에서 확인) |
|---|---|
| `FileNotFoundException: fruits.json` | assets 폴더 위치·파일 이름 오타 |
| `JSONException: No value for nmae` | 이름표 오타 (`"nmae"`) |

---

## 확인 문제

1. `fruits.json`에 과일 하나를 추가하고 다시 실행해 보세요. 코드는 안 고쳐도 되나요?
2. 가격이 1,000원 이상인 과일만 보여 주세요. (힌트: `items(fruits.filter { it.price >= 1000 })`)
3. 가격 순으로 정렬해 보세요. (힌트: `sortedBy { it.price }`)
4. `fruits.shuffled()`로 바꾸면? (화면을 다시 열 때마다)

<details><summary>정답</summary>

1. 안 고쳐도 됨 (개수는 `array.length()`로 셈)
2. 사과·포도·수박만
3. `items(fruits.sortedBy { it.price })`
4. 순서가 무작위로 바뀜
</details>

## 타로 앱에서는

- B01: `soul_cards_data.json`을 `JSONArray`로 읽어 `List<TarotCard>` — 이 단원과 같은 함수 모양
- B01: 카드 그림 `1_magician.png`는 숫자로 시작해서 **assets**에 넣고 `context.assets.open("tarot_cards/…")`로 엶
- B06: `cards.first { it.number == 소울넘버 }`로 카드 찾기
- C02·C04: `shuffled()`로 카드 9장 **랜덤 배치** (채점 항목)
- C04: `LazyRow` + 스크롤 상태로 부채꼴 카드

👉 다음: [17. 날짜와 팝업](17_날짜와_팝업.md)
