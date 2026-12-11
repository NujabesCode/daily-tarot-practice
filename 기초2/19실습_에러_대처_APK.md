# 19 실습. 에러 대처 · APK

> 먼저 [19. 에러 대처·APK](19_에러_대처_APK.md)를 끝내고 오세요. 걸리는 시간: 약 30분
>
> 이번 실습은 **일부러 틀린 코드**를 치고, 에러를 읽고 고치는 연습입니다. 대회에서 제일 시간을 많이 잡아먹는 게 에러이므로, 침착하게 읽는 습관을 들입니다.

## 준비

1. **File**로 `Practice19` 파일을 만듭니다.
2. 파일 맨 위를 이렇게 채웁니다.

```kotlin
package com.example.basics

import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.foundation.layout.size
import androidx.compose.material3.Button
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
```

---

## 실습 1. 빌드 에러 4개 고치기

**할 일**: 아래 코드를 **그대로** 칩니다. 빨간 줄이 4군데 생깁니다. `Ctrl + F9`로 빌드한 뒤 Build 창의 에러를 **맨 위부터** 하나씩 읽고 고치세요.

```kotlin
@Composable
fun Practice19A() {
    val count = 0
    count = 1

    Column(Modifier.safeDrawingPadding().padding(16)) {
        text("count = $count", fontSize = 24.sp)
        Box(Modifier.graphicsLayer { alpha = 0.5 }.size(80.dp).background(Color.Red))
    }
}
```

**힌트**: 19단원 **2-3. 자주 나오는 빌드 에러** 표에서 에러 문구를 찾아보세요.

<details><summary>정답</summary>

| 줄 | Build 창 에러 문구 | 이유 | 고치기 |
|---|---|---|---|
| `count = 1` | `'val' cannot be reassigned` | `val`은 못 바꿈 | `val count`를 `var count`로 |
| `.padding(16)` | `None of the following candidates is applicable` | `padding`에 맞는 모양이 없음 = 숫자에 단위가 없음 | `16.dp` |
| `text("count = $count")` | `Unresolved reference 'text'` | 대소문자 오타 | `Text` |
| `alpha = 0.5` | `Assignment type mismatch: actual type is 'kotlin.Double', but 'kotlin.Float' was expected` | 소수 뒤에 `f`가 없음 | `0.5f` |

> Android Studio 버전에 따라 문구가 조금 다를 수 있습니다. (예: `Val cannot be reassigned`, `Type mismatch`) 핵심 단어만 보고 판단하면 됩니다.

고친 코드:

```kotlin
@Composable
fun Practice19A() {
    var count = 0
    count = 1

    Column(Modifier.safeDrawingPadding().padding(16.dp)) {
        Text("count = $count", fontSize = 24.sp)
        Box(Modifier.graphicsLayer { alpha = 0.5f }.size(80.dp).background(Color.Red))
    }
}
```

화면에 `count = 1`과 반투명 빨간 네모가 보이면 성공입니다.

> `var count = 0`에 노란 줄(경고)이 뜰 수 있습니다. "상태가 아닌 보통 변수"라는 경고라서 실행은 됩니다. 이 실습에서는 무시해도 됩니다.
</details>

---

## 실습 2. 앱이 꺼지는 에러 2개 고치기

**할 일**: 아래 코드를 그대로 치고 `setContent { }`에서 `Practice19B()`를 부른 뒤 ▶ 합니다. 빌드는 되지만 **앱이 꺼집니다**. Logcat에서 이유를 찾아 고치세요. 다 고치면 또 다른 곳에서 꺼집니다. 두 번째도 찾아서 고칩니다.

```kotlin
@Composable
fun Practice19B() {
    val colors = listOf("빨강", "초록", "파랑")
    var index by remember { mutableIntStateOf(0) }
    var input by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
        Text("지금 색: ${colors[index]}", fontSize = 24.sp)
        Button(onClick = { index++ }) { Text("다음 색") }

        OutlinedTextField(
            value = input,
            onValueChange = { input = it },
            label = { Text("숫자") },
            modifier = Modifier.fillMaxWidth()
        )
        Text("두 배: ${input.toInt() * 2}", fontSize = 24.sp)
    }
}
```

**순서**

1. ▶ → "keeps stopping" → **Logcat** 열기 → 검색칸에 `FATAL`
2. 빨간 글자에서 **무슨 에러인지**(첫 줄)와 **`com.example.basics`가 처음 나오는 줄**(내 코드 위치)을 찾기
3. 고치고 다시 ▶
4. 이번엔 `다음 색` 버튼을 여러 번 눌러 보기 → 또 꺼지면 1~3 반복

<details><summary>정답</summary>

**첫 번째: 켜자마자 꺼짐**

```
java.lang.NumberFormatException: For input string: ""
    at com.example.basics.Practice19Kt.Practice19B(Practice19.kt:줄번호)
```

- 처음엔 입력칸이 비어 있어서 `"".toInt()`를 하다가 꺼짐
- 고치기: `toIntOrNull()`을 쓰고, `null`이면 0으로

```kotlin
Text("두 배: ${(input.toIntOrNull() ?: 0) * 2}", fontSize = 24.sp)
```

**두 번째: `다음 색`을 세 번 누르면 꺼짐**

```
java.lang.ArrayIndexOutOfBoundsException: length=3; index=3
    at com.example.basics.Practice19Kt.Practice19B(Practice19.kt:줄번호)
```

- 색은 0, 1, 2번 세 개뿐인데 3번을 찾음
- 고치기: 끝까지 가면 처음(0)으로 돌아가게. `%` = 나눈 나머지 (0, 1, 2, 0, 1, 2 반복)

```kotlin
Button(onClick = { index = (index + 1) % colors.size }) { Text("다음 색") }
```

고친 코드 전체:

```kotlin
@Composable
fun Practice19B() {
    val colors = listOf("빨강", "초록", "파랑")
    var index by remember { mutableIntStateOf(0) }
    var input by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(16.dp)) {
        Text("지금 색: ${colors[index]}", fontSize = 24.sp)
        // 2 다음엔 0으로 돌아간다
        Button(onClick = { index = (index + 1) % colors.size }) { Text("다음 색") }

        OutlinedTextField(
            value = input,
            onValueChange = { input = it },
            label = { Text("숫자") },
            modifier = Modifier.fillMaxWidth()
        )
        // 숫자로 못 바꾸면 0으로 계산
        Text("두 배: ${(input.toIntOrNull() ?: 0) * 2}", fontSize = 24.sp)
    }
}
```

> 버전에 따라 두 번째 에러 이름이 `IndexOutOfBoundsException`으로 나올 수도 있습니다. 둘 다 "없는 번호를 찾았다"는 같은 뜻입니다.
</details>

---

## 실습 3. APK 만들어서 직접 설치하기

**할 일**: 대회 제출 연습입니다. 아래를 **순서대로** 하고, 다 했으면 체크하세요. 시간을 재 보세요. (목표: 5분 안에)

- [ ] `setContent { }`에서 지금까지 만든 화면 중 하나(예: `Practice13()`)를 부르게 하기
- [ ] ☰ → **Build** → **Generate App Bundles or APKs** → **Generate APKs**
- [ ] 오른쪽 아래 알림의 **locate**로 `app-debug.apk` 폴더 열기
- [ ] 그 파일을 **프로젝트 맨 위 폴더(루트)** 에 복사하고 이름을 `Basics_연습.apk`로 바꾸기
- [ ] Android Studio를 **Project 보기**로 바꿔서 루트에 `Basics_연습.apk`가 보이는지 확인
- [ ] 에뮬레이터에서 앱 아이콘 꾹 → **App info** → **Uninstall**
- [ ] 탐색기의 `Basics_연습.apk`를 에뮬레이터 화면에 **끌어다 놓기**
- [ ] 앱 서랍에서 `기초 연습` 아이콘을 눌러 켜지는지 확인

<details><summary>막힐 때</summary>

| 증상 | 할 일 |
|---|---|
| Generate APKs 메뉴가 안 보임 | 옛 버전: Build → **Build Bundle(s) / APK(s)** → **Build APK(s)** |
| locate 알림을 놓침 | Project 보기에서 `app/build/outputs/apk/debug/` 폴더로 직접 가기 |
| 끌어다 놓았는데 설치가 안 됨 | 같은 앱이 아직 설치돼 있는지 확인하고 먼저 Uninstall |
| 앱 이름이 `Basics`로 보임 | 08단원 `strings.xml`의 `app_name`을 바꾸지 않은 것 (괜찮음) |
</details>

---

## 다 했으면 체크

- [ ] Build 창의 에러를 읽고 줄을 찾아갈 수 있다
- [ ] `Val cannot be reassigned`, `Unresolved reference`, 단위·소수 `Type mismatch`를 바로 고칠 수 있다
- [ ] Logcat에서 `FATAL`로 검색해 에러 이름과 내 코드 줄을 찾을 수 있다
- [ ] APK를 만들어 루트에 넣고, 직접 설치해서 확인할 수 있다

👉 다음 단원: [20. 타로 앱과 연결](20_타로앱_연결.md)
