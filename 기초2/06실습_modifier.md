# 06 실습. Modifier

> 먼저 [06. Modifier](06_modifier.md)를 끝내고 오세요. 걸리는 시간: 약 15분

## 준비

1. **File**로 `Practice06` 파일을 만듭니다.
2. 파일 맨 위를 이렇게 채웁니다.

```kotlin
package com.example.basics

import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
```

3. 지금 하는 실습의 함수(`Practice06A`, `Practice06B`, `Practice06C`)를 `setContent { }`에서 부르세요.

---

## 실습 1. 신호등

**할 일**: 둥근 모서리의 진한 회색 판 위에 빨강·노랑·초록 동그라미(각 60dp)를 세로로 놓으세요. 동그라미 사이는 8dp 띄웁니다.

**색**: 빨강 `0xFFE53935`, 노랑 `0xFFFDD835`, 초록 `0xFF43A047`, 판 `Color.DarkGray`

**힌트**

- 동그라미 = `Box(Modifier.size(60.dp).clip(CircleShape).background(색))`
- 판 = `Column`의 Modifier에 `clip` → `background` → `padding` 순서로 이어 붙입니다.

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice06A() {
    Column(
        Modifier
            .safeDrawingPadding()
            .padding(16.dp)                      // 화면 가장자리와 16dp 띄우기
            .clip(RoundedCornerShape(16.dp))     // 판 모서리를 둥글게
            .background(Color.DarkGray)          // 판 색칠
            .padding(12.dp)                      // 판 안쪽 여백 (동그라미가 판 끝에 붙지 않게)
    ) {
        Box(Modifier.size(60.dp).clip(CircleShape).background(Color(0xFFE53935)))   // 빨강
        Spacer(Modifier.height(8.dp))
        Box(Modifier.size(60.dp).clip(CircleShape).background(Color(0xFFFDD835)))   // 노랑
        Spacer(Modifier.height(8.dp))
        Box(Modifier.size(60.dp).clip(CircleShape).background(Color(0xFF43A047)))   // 초록
    }
}
```

> 판 Modifier에서 `.background` 앞의 `padding(16.dp)`와 뒤의 `padding(12.dp)`가 하는 일이 다릅니다. 앞은 **판 바깥** 여백, 뒤는 **판 안쪽** 여백입니다. 순서가 결과를 바꾸는 좋은 예입니다.
</details>

---

## 실습 2. 해시태그 알약

**할 일**: `#코틀린`, `#컴포즈`, `#안드로이드` 세 글자를 알약 모양(양 끝이 완전히 둥근 모양) 배경으로 감싸서 가로로 나란히 놓으세요. 알약 사이는 8dp 띄웁니다.

**힌트**

- `Text`의 `modifier`에 `clip(RoundedCornerShape(50))` → `background(색)` → `padding(horizontal = 12.dp, vertical = 6.dp)`
- 가로 빈칸은 `Spacer(Modifier.width(8.dp))`

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice06B() {
    Row(Modifier.safeDrawingPadding().padding(16.dp)) {
        Text(
            "#코틀린",
            fontSize = 18.sp,
            modifier = Modifier
                .clip(RoundedCornerShape(50))                     // 50% = 양 끝 완전히 둥글게
                .background(Color(0xFFE1BEE7))                    // 연보라
                .padding(horizontal = 12.dp, vertical = 6.dp)     // 글자와 배경 테두리 사이 여백
        )
        Spacer(Modifier.width(8.dp))
        Text(
            "#컴포즈",
            fontSize = 18.sp,
            modifier = Modifier
                .clip(RoundedCornerShape(50))
                .background(Color(0xFFB3E5FC))                    // 하늘
                .padding(horizontal = 12.dp, vertical = 6.dp)
        )
        Spacer(Modifier.width(8.dp))
        Text(
            "#안드로이드",
            fontSize = 18.sp,
            modifier = Modifier
                .clip(RoundedCornerShape(50))
                .background(Color(0xFFC8E6C9))                    // 연두
                .padding(horizontal = 12.dp, vertical = 6.dp)
        )
    }
}
```

> **실험**: 하나만 `padding`을 `clip`보다 **앞으로** 옮겨 보세요. 배경이 글자에 딱 붙어서 알약이 아니라 좁은 띠가 됩니다.
</details>

---

## 실습 3. 액자 두 겹

**할 일**: `Modifier`만으로 아래 두 액자를 만드세요.

1. 갈색 바깥 테두리 12dp → 흰 안쪽 여백 24dp → 가운데 `나무 액자` 글자
2. 검정 선 → 8dp 띄우고 → 빨간 선 → 8dp 띄우고 → `두 줄 테두리` 글자

**힌트**: `background`, `border`, `padding`을 **여러 번** 이어 붙여도 됩니다. 왼쪽부터 바깥 → 안쪽 순서로 적용됩니다.

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice06C() {
    Column(Modifier.safeDrawingPadding().padding(16.dp)) {
        Text(
            "나무 액자",
            fontSize = 22.sp,
            modifier = Modifier
                .background(Color(0xFF8D6E63))   // 1) 전체를 갈색으로
                .padding(12.dp)                  // 2) 12dp 안쪽으로 들어가서
                .background(Color.White)         // 3) 거기부터 흰색으로 덮고
                .padding(24.dp)                  // 4) 다시 24dp 안쪽에 글자
        )
        Spacer(Modifier.height(24.dp))
        Text(
            "두 줄 테두리",
            fontSize = 22.sp,
            modifier = Modifier
                .border(2.dp, Color.Black)       // 1) 바깥 검정 선
                .padding(8.dp)                   // 2) 8dp 안쪽으로
                .border(2.dp, Color.Red)         // 3) 안쪽 빨간 선
                .padding(8.dp)                   // 4) 다시 8dp 안쪽에 글자
        )
    }
}
```
</details>

---

## 다 했으면 체크

- [ ] `size` + `clip` + `background`로 동그라미를 만들 수 있다
- [ ] `padding`을 `background` 앞에 두느냐 뒤에 두느냐에 따라 결과가 달라지는 걸 안다
- [ ] Modifier를 여러 번 이어 붙여 겹겹이 꾸밀 수 있다

👉 다음 단원: [07. 정렬과 빈칸](07_정렬과_빈칸.md)
