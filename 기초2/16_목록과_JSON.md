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

### 3-1. 과일 한 개를 담는 상자

```kotlin
package com.example.basics

data class Fruit(val id: Int, val name: String, val price: Int, val desc: String)
```

### 3-2. JSON 읽는 함수

```diff
+
+ fun loadFruits(context: Context): List<Fruit> {
+     val text = context.assets.open("fruits.json").bufferedReader().use { it.readText() }
+     val array = JSONArray(text)
+     return List(array.length()) { i ->
+         val o = array.getJSONObject(i)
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
+     val context = LocalContext.current
+     val fruits = remember { loadFruits(context) }
+
+     Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
+         Text("과일 가게 (${fruits.size}개)", fontSize = 26.sp)
+         Spacer(Modifier.height(8.dp))
+         LazyColumn {
+             items(fruits) { f ->
+                 Column(
+                     Modifier
+                         .fillMaxWidth()
+                         .clickable { context.toast("${f.name} 골랐어요") }
+                         .padding(vertical = 12.dp)
+                 ) {
+                     Row(Modifier.fillMaxWidth()) {
+                         Text(f.name, fontSize = 20.sp, modifier = Modifier.weight(1f))
+                         Text("%,d원".format(f.price), fontSize = 20.sp)
+                     }
+                     Text(f.desc, color = Color.Gray)
+                 }
+                 HorizontalDivider()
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

### import

```kotlin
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
```

> ⚠️ `items(fruits)`가 빨간색이면 `import androidx.compose.foundation.lazy.items`가 빠진 것입니다. (Alt + Enter 후보에서 `lazy.items` 고르기)

`setContent { Lesson16() }` → ▶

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
