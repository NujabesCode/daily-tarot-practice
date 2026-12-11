# 16 실습. 목록과 JSON

> 먼저 [16. 목록과 JSON](16_목록과_JSON.md)을 끝내고 오세요. 걸리는 시간: 약 30분
>
> 16단원에서 만든 `assets/fruits.json`, `data class Fruit`, `fun loadFruits(context)`를 그대로 씁니다.

## 준비

1. **File**로 `Practice16` 파일을 만듭니다.
2. 파일 맨 위를 이렇게 채웁니다.

```kotlin
package com.example.basics

import android.content.Context
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.Button
import androidx.compose.material3.HorizontalDivider
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import org.json.JSONArray
```

3. 지금 하는 실습의 함수(`Practice16A`, `Practice16B`, `Practice16C`)를 `setContent { }`에서 부르세요.

---

## 실습 1. 100줄짜리 스크롤 목록

**할 일**: `LazyColumn`으로 `1번째 줄`부터 `100번째 줄`까지 100줄을 만드세요. **10의 배수 줄**(10, 20, 30 등)은 굵고 파랗게, 줄 사이에는 구분선을 넣습니다.

**힌트**

- 리스트 없이 개수만으로 반복: `items(100) { i -> }` (`i` = 0부터 99)
- 화면 번호는 `i + 1`

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice16A() {
    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
        Text("100줄 목록", fontSize = 26.sp)
        Spacer(Modifier.height(8.dp))
        LazyColumn {
            // 0부터 99까지 100번. 화면에 보이는 줄만 그린다
            items(100) { i ->
                val n = i + 1                        // 화면 번호 1~100
                val ten = n % 10 == 0                // 10의 배수인가?
                Text(
                    "${n}번째 줄",
                    fontSize = 20.sp,
                    fontWeight = if (ten) FontWeight.Bold else FontWeight.Normal,
                    color = if (ten) Color(0xFF1565C0) else Color.Black,
                    modifier = Modifier.padding(vertical = 10.dp)
                )
                HorizontalDivider()
            }
        }
    }
}
```

> **실험**: `LazyColumn`을 그냥 `Column`으로, `items(100) { i ->`를 `for (i in 0 until 100) {`로 바꿔 보세요. 화면 아래쪽이 잘리고 **스크롤이 안 됩니다**. 이게 `LazyColumn`을 쓰는 이유입니다.
</details>

---

## 실습 2. 과일 가게 통계와 정렬 버튼

**할 일**: `fruits.json`을 읽어서 아래를 보여 주세요.

```
과일 5개 · 합계 17,800원
제일 비싼 과일: 수박 (12,000원)
1,000원 미만: 2개
[ 싼 순서로 ]
(과일 목록)
```

- 버튼을 누르면 목록이 **가격이 싼 순서**로 바뀌고, 버튼 글자는 `원래 순서로`가 됩니다. 한 번 더 누르면 원래대로.

**힌트**

| 코드 | 뜻 |
|---|---|
| `fruits.sumOf { it.price }` | 가격 모두 더하기 |
| `fruits.maxBy { it.price }` | 가격이 제일 큰 과일 하나 |
| `fruits.count { it.price < 1000 }` | 1000원 미만인 과일 개수 |
| `fruits.sortedBy { it.price }` | 가격 순으로 정렬한 새 리스트 |
| `"%,d원".format(숫자)` | 세 자리마다 쉼표 |

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice16B() {
    val context = LocalContext.current
    // 16단원의 loadFruits로 한 번만 읽기
    val fruits = remember { loadFruits(context) }
    // 싼 순서로 보고 있나?
    var cheapFirst by remember { mutableStateOf(false) }

    // 계산 결과들 (fruits는 안 바뀌니까 그냥 val)
    val total = fruits.sumOf { it.price }
    val top = fruits.maxBy { it.price }
    val cheapCount = fruits.count { it.price < 1000 }
    // 화면에 보여 줄 순서. 상태에 따라 고른다
    val shown = if (cheapFirst) fruits.sortedBy { it.price } else fruits

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
        Text("과일 ${fruits.size}개 · 합계 ${"%,d원".format(total)}", fontSize = 20.sp)
        Text("제일 비싼 과일: ${top.name} (${"%,d원".format(top.price)})", fontSize = 18.sp)
        Text("1,000원 미만: ${cheapCount}개", fontSize = 18.sp)
        Spacer(Modifier.height(8.dp))
        Button(onClick = { cheapFirst = !cheapFirst }) {
            Text(if (cheapFirst) "원래 순서로" else "싼 순서로")
        }
        Spacer(Modifier.height(8.dp))
        LazyColumn {
            items(shown) { f ->
                Row(Modifier.fillMaxWidth().padding(vertical = 12.dp)) {
                    Text(f.name, fontSize = 20.sp, modifier = Modifier.weight(1f))
                    Text("%,d원".format(f.price), fontSize = 20.sp)
                }
                HorizontalDivider()
            }
        }
    }
}
```

> `sortedBy`는 `fruits`를 바꾸지 않고 **정렬된 새 리스트**를 돌려줍니다. 그래서 원래 순서로 돌아갈 수 있습니다.
</details>

---

## 실습 3. 내 JSON 파일 만들어 읽기

**할 일**: 새 JSON 파일 `colors.json`을 직접 만들고, 읽어서 **색 동그라미 + 이름** 목록으로 보여 주세요.

1. **Project 보기**로 바꿔서 `app/src/main/assets` 폴더를 오른쪽 클릭 → **New → File** → 이름 `colors.json`
2. 아래 내용을 칩니다.

```json
[
  { "name": "빨강", "hex": "#E53935" },
  { "name": "주황", "hex": "#FB8C00" },
  { "name": "노랑", "hex": "#FDD835" },
  { "name": "초록", "hex": "#43A047" },
  { "name": "파랑", "hex": "#1E88E5" },
  { "name": "보라", "hex": "#8E24AA" }
]
```

3. `Practice16.kt`에 `data class ColorItem`과 `fun loadColors(context)`를 만들고, 화면에 목록을 그립니다.

**힌트**

- 16단원의 `Fruit` / `loadFruits`와 모양이 똑같습니다. 이름표만 `name`, `hex`로 바뀝니다.
- 글자 `"#E53935"`를 색으로: `Color(android.graphics.Color.parseColor(c.hex))`
  - `android.graphics.Color`를 **이름 전체로** 쓰는 이유: 위에 import한 Compose의 `Color`와 이름이 같아서 헷갈리지 않게.

<details><summary>정답</summary>

```kotlin
// 색 하나의 정보. JSON의 { } 하나 = ColorItem 하나
data class ColorItem(val name: String, val hex: String)

// assets/colors.json을 읽어서 ColorItem 리스트로 돌려준다
fun loadColors(context: Context): List<ColorItem> {
    val text = context.assets.open("colors.json").bufferedReader().use { it.readText() }
    val array = JSONArray(text)
    return List(array.length()) { i ->
        val o = array.getJSONObject(i)
        ColorItem(o.getString("name"), o.getString("hex"))
    }
}

@Composable
fun Practice16C() {
    val context = LocalContext.current
    val colors = remember { loadColors(context) }

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
        Text("색 목록 (${colors.size}개)", fontSize = 26.sp)
        Spacer(Modifier.height(8.dp))
        LazyColumn {
            items(colors) { c ->
                Row(
                    Modifier.fillMaxWidth().padding(vertical = 8.dp),
                    verticalAlignment = Alignment.CenterVertically
                ) {
                    // "#E53935" 글자 → 안드로이드 색 숫자 → Compose 색
                    Box(
                        Modifier
                            .size(40.dp)
                            .clip(CircleShape)
                            .background(Color(android.graphics.Color.parseColor(c.hex)))
                    )
                    Spacer(Modifier.width(16.dp))
                    Text(c.name, fontSize = 20.sp, modifier = Modifier.weight(1f))
                    Text(c.hex, color = Color.Gray)
                }
            }
        }
    }
}
```

> 앱이 꺼지면 Logcat을 확인하세요. `FileNotFoundException: colors.json`이면 파일 위치(`app/src/main/assets`)나 이름 오타, `JSONException: No value for`면 JSON 이름표 철자가 코드와 다른 것입니다.
</details>

---

## 다 했으면 체크

- [ ] `LazyColumn`과 `items`로 긴 목록을 스크롤되게 만들 수 있다
- [ ] 리스트에 `sumOf`, `maxBy`, `count`, `sortedBy`를 쓸 수 있다
- [ ] JSON 파일을 직접 만들고, data class와 읽는 함수를 만들 수 있다

👉 다음 단원: [17. 날짜와 팝업](17_날짜와_팝업.md)
