# 06. Modifier — 크기 · 여백 · 배경 · 모양

## 이번에 만들 화면

<img src="images/app/L06.png" width="240">

---

## 1. 개념: Modifier = 꾸미기 목록

```kotlin
Modifier
    .size(100.dp)                       // 1. 크기
    .clip(RoundedCornerShape(20.dp))    // 2. 모서리 둥글게 자르기
    .background(Color(0xFF90CAF9))      // 3. 배경 칠하기
    .border(3.dp, Color(0xFF1565C0), RoundedCornerShape(20.dp))   // 4. 테두리
```

점(`.`)으로 이어 붙이고, **위에서부터 순서대로** 적용됩니다.

### 순서가 결과를 바꾼다

![Modifier 순서](images/diagram/d04_modifier_order.svg)

| 실제 결과 (위 화면 ①, ②) | |
|---|---|
| ① `padding(16.dp).background(노랑)` | 여백을 먼저 → 노랑은 **글자 둘레만** |
| ② `background(노랑).padding(16.dp)` | 노랑을 먼저 → **여백까지 노랑** |

> 같은 원리로 `.clickable { }` 다음에 `.padding()`을 쓰면 **여백까지 눌리고**, 반대로 쓰면 여백은 안 눌립니다.

### 자주 쓰는 Modifier

| Modifier | 뜻 |
|---|---|
| `size(100.dp)` / `size(200.dp, 50.dp)` | 정사각형 / 가로·세로 |
| `width(…)` / `height(…)` | 한 방향만 |
| `fillMaxWidth()` / `fillMaxHeight()` / `fillMaxSize()` | 부모만큼 꽉 채우기 |
| `padding(16.dp)` / `padding(horizontal = 24.dp, vertical = 8.dp)` / `padding(top = 8.dp)` | 여백 |
| `background(Color.Yellow)` | 배경색 |
| `clip(RoundedCornerShape(20.dp))` / `clip(CircleShape)` | 모양대로 자르기 (둥근 사각형 / 원) |
| `border(3.dp, 색, 모양)` | 테두리 |
| `clickable { … }` | 누르면 실행 (09단원부터) |

### 단위: dp

`16.dp`의 **dp** = 화면이 크든 작든 **같은 크기로 보이는** 길이 단위. 여백·크기는 dp, 글자 크기는 sp.

---

## 2. 따라 치기 — `Lesson06.kt` (File)

### 2-0. import 먼저 넣기 — `package` 줄 바로 아래

파일을 만들고 `package com.example.basics` 바로 아래에 **아래 import를 먼저 전부 붙여 넣습니다.**
- 아직 안 쓴 줄은 회색으로 보입니다. 아래 단계에서 코드를 치면 정상 색으로 바뀝니다.
- 직접 치다가 자동 완성에 **같은 이름이 여러 개** 뜨면 → 이 목록과 **패키지(괄호 안)가 똑같은 것**을 고릅니다. 헷갈리는 후보 전체: [import 고르는 법](import_고르는_법.md)

```kotlin
import androidx.compose.foundation.background              // .background(색)
import androidx.compose.foundation.border                  // .border(두께, 색, 모양) 테두리
import androidx.compose.foundation.layout.Box              // Box { } (여기서는 도형용)
import androidx.compose.foundation.layout.Column           // Column { } 위→아래
import androidx.compose.foundation.layout.Spacer           // Spacer 빈칸
import androidx.compose.foundation.layout.height           // .height(…) 높이만 정하기
import androidx.compose.foundation.layout.padding          // .padding(…) 여백
import androidx.compose.foundation.layout.safeDrawingPadding // 상태바·아래 막대 피하기
import androidx.compose.foundation.layout.size             // .size(…) 크기
import androidx.compose.foundation.shape.CircleShape       // 원 모양
import androidx.compose.foundation.shape.RoundedCornerShape // 둥근 사각형 모양
import androidx.compose.material3.Text                     // Text(…) 글자
import androidx.compose.runtime.Composable                 // @Composable 표시
import androidx.compose.ui.Modifier                        // Modifier 사슬의 시작
import androidx.compose.ui.draw.clip                       // .clip(모양) 모양대로 자르기
import androidx.compose.ui.graphics.Color                  // 색
import androidx.compose.ui.unit.dp                         // 크기 단위 dp
import androidx.compose.ui.unit.sp                         // 글자 크기 단위 sp
```

### 2-1. 순서 비교 ①

```kotlin
package com.example.basics

import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

@Composable
fun Lesson06() {
    // 위 → 아래로 쌓기. 상태바를 피하고 사방 16dp 띄움 (05단원)
    Column(Modifier.safeDrawingPadding().padding(16.dp)) {
        Text("① padding → background")   // 설명 글자
        Text(
            "안녕",
            fontSize = 24.sp,
            // 왼쪽부터 차례로 적용:
            //   1) padding(16.dp) = 먼저 바깥에 16dp 여백을 만들고
            //   2) background(노랑) = 남은 안쪽(글자 둘레)만 노랗게 칠한다
            //   → 노랑은 글자 둘레에만 보인다
            modifier = Modifier.padding(16.dp).background(Color.Yellow)
        )
        // Spacer = 아무것도 안 그리는 빈칸. 높이 16dp만큼 다음 것과 띄운다.
        Spacer(Modifier.height(16.dp))
    }
}
```

`Spacer(Modifier.height(16.dp))` = 16dp짜리 **빈칸** (다음 것과 띄우기)

### 2-2. 순서 비교 ② (Spacer 아래에)

```diff
          Spacer(Modifier.height(16.dp))
+
+         Text("② background → padding")
+         Text(
+             "안녕",
+             fontSize = 24.sp,
+             // ①과 순서만 반대:
+             //   1) background(노랑) = 먼저 전체를 노랗게 칠하고
+             //   2) padding(16.dp) = 그 안쪽에 여백을 만든다
+             //   → 여백까지 노랗게 보인다
+             modifier = Modifier.background(Color.Yellow).padding(16.dp)
+         )
+         Spacer(Modifier.height(16.dp))   // 다음 것과 16dp 띄우기
      }
```

### 2-3. 모양 + 테두리 ③

```diff
          Spacer(Modifier.height(16.dp))
+
+         Text("③ size + clip + border")
+         // 안에 아무것도 없는 Box = 크기·모양·색만 있는 도형
+         Box(
+             Modifier
+                 .size(100.dp)                       // 1) 가로세로 100dp
+                 .clip(RoundedCornerShape(20.dp))    // 2) 모서리를 20dp만큼 둥글게 자름
+                 .background(Color(0xFF90CAF9))      // 3) 잘린 모양 안을 하늘색으로 칠함
+                 // 4) 두께 3dp, 진한 파랑 테두리. 모양을 clip과 똑같이 줘야 모서리가 맞는다
+                 .border(3.dp, Color(0xFF1565C0), RoundedCornerShape(20.dp))
+         )
+         Spacer(Modifier.height(16.dp))   // 다음 것과 16dp 띄우기
      }
```

빈 `Box`에 크기·모양·색만 준 것 = **색깔 도형**

### 2-4. 원 ④

```diff
          Spacer(Modifier.height(16.dp))
+
+         Text("④ CircleShape")
+         // 80dp 정사각형 → CircleShape(원)으로 자름 → 연두색 칠하기 = 연두색 동그라미
+         Box(Modifier.size(80.dp).clip(CircleShape).background(Color(0xFFA5D6A7)))
      }
```

**▶ 앱에서 확인하기**

1. 왼쪽 프로젝트 창에서 **`MainActivity.kt`** 를 엽니다.
2. `setContent { }` 안의 함수 이름을 이번 화면으로 바꿉니다. (파일을 만들기만 하면 앱에는 안 나옵니다. **여기서 불러야** 화면에 그려집니다)

```diff
          setContent {
-             Lesson05Box()
+             Lesson06()
          }
```

3. 위쪽 **▶ Run** (`Shift + F10`) → 에뮬레이터에 이 화면이 뜹니다.

---

## 3. 실행 결과

<img src="images/app/L06.png" width="240">

---

## 확인 문제

1. ③에서 `.clip(…)`과 `.background(…)`의 순서를 바꾸면? (힌트: 모서리)
2. ④ 원 안에 글자 `"OK"`를 가운데 넣어 보세요. (힌트: Box에 `contentAlignment = Alignment.Center`, 안에 `Text`)
3. 양 끝이 완전히 둥근 알약 모양 버튼 모양(가로 200dp, 세로 50dp)을 만들어 보세요. (힌트: `RoundedCornerShape(50)` = 50%)

<details><summary>정답</summary>

1. 배경이 **네모로** 보임 (테두리만 둥글게). `clip`은 자기보다 **뒤에 오는** 것만 자르는데, 배경을 먼저 칠했기 때문
2. `Box(Modifier.size(80.dp).clip(CircleShape).background(Color(0xFFA5D6A7)), contentAlignment = Alignment.Center) { Text("OK") }`
3. `Box(Modifier.size(200.dp, 50.dp).clip(RoundedCornerShape(50)).background(Color(0xFF7E57C2)))`
</details>

## 타로 앱에서는

- A03 `GlowButton`: `shadow → clip → background → clickable → padding` 순서 (이 단원 원리 그대로)
- A06 입력칸: `border(1.dp, 흰색, RoundedCornerShape(50))` 알약 모양 테두리
- A07 성별 버튼: `clip(CircleShape)` 원

👉 다음: [07. 정렬과 빈칸](07_정렬과_빈칸.md)
