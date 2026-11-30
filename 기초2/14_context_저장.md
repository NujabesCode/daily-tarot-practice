# 14. Context · 토스트 · 브라우저 · 저장

## 이번에 만들 화면

| 처음 | 좋아요 3번 (토스트) | 앱을 껐다 다시 켬 |
|---|---|---|
| <img src="images/app/L14a.png" width="190"> | <img src="images/app/L14b.png" width="190"> | <img src="images/app/L14c.png" width="190"> |

09단원 카운터는 앱을 껐다 켜면 0으로 돌아갔습니다. 이번엔 **껐다 켜도 남는** 좋아요 수를 만듭니다.

---

## 1. 개념: Context

![Context](images/diagram/d10_context.svg)

**Context = "이 앱"이 안드로이드 시스템에 무언가를 부탁할 때 내미는 신분증.**

내 코드는 혼자서 휴대폰 기능을 못 씁니다. 토스트 띄우기, 파일 읽기, 저장, 다른 앱 열기는 **안드로이드 시스템이 해 주는 일**이고, 시스템은 "어느 앱이 부탁하는지" 알아야 합니다.

```
내 코드: "토스트 띄워 줘"            → 시스템: "누구세요?"           ✗
내 코드: "토스트 띄워 줘 + context"  → 시스템: "기초 연습 앱이구나"  ✓
```

| Context가 필요한 것 | 필요 없는 것 |
|---|---|
| 토스트, 파일(assets) 읽기, 저장(SharedPreferences), 브라우저 열기 | 색, 글자, 계산, 화면 그리기 |

### Compose 화면에서 Context 얻기

```kotlin
val context = LocalContext.current
```

---

## 2. 세 가지 기능

### 2-1. 토스트 — 잠깐 뜨는 안내

```kotlin
Toast.makeText(context, "좋아요 3개!", Toast.LENGTH_SHORT).show()
```

| 부분 | 뜻 |
|---|---|
| `context` | 어느 앱의 토스트인지 |
| `"…"` | 문구 |
| `LENGTH_SHORT` / `LENGTH_LONG` | 약 2초 / 약 3.5초 |
| `.show()` | 띄우기 — **빼먹으면 안 보임** |

매번 길게 쓰기 귀찮으니 **확장 함수**(03단원)로 줄입니다.

```kotlin
fun Context.toast(message: String) =
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()

context.toast("좋아요 3개!")   // 이제 이렇게
```

### 2-2. SharedPreferences — 껐다 켜도 남는 작은 저장소

```kotlin
val prefs = context.getSharedPreferences("practice", Context.MODE_PRIVATE)  // "practice" 저장소 열기
prefs.edit().putInt("likes", 3).apply()     // "likes" 칸에 3 저장
prefs.getInt("likes", 0)                    // "likes" 칸 읽기 (없으면 0)
```

- **이름 → 값** 짝으로 저장 (사전처럼). `putInt` / `putString` / `putBoolean` …
- 앱을 **종료**해도 남음. 앱을 **삭제**하면 사라짐
- `.apply()` = 저장 실행 (**빼먹으면 저장 안 됨**)

### 2-3. Intent — 다른 앱에 부탁하기 (브라우저 열기)

```kotlin
context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://ko.wikipedia.org")))
```

`Intent` = "이런 일 해 줘" 쪽지. `ACTION_VIEW` + 주소 = "이 주소 보여 줘" → 시스템이 Chrome을 엶. (인터넷 권한 필요 없음 — 우리 앱이 아니라 브라우저가 인터넷을 씀)

---

## 3. 따라 치기 — `Lesson14.kt` (File)

### 3-1. 토스트 확장 함수

```kotlin
package com.example.basics

fun Context.toast(message: String) =
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
```

### 3-2. context, 저장소, 저장된 값으로 시작하는 상태

```diff
+
+ @Composable
+ fun Lesson14() {
+     val context = LocalContext.current
+     val prefs = remember { context.getSharedPreferences("practice", Context.MODE_PRIVATE) }
+     var likes by remember { mutableIntStateOf(prefs.getInt("likes", 0)) }
+
+     Column(
+         Modifier.fillMaxSize().safeDrawingPadding().padding(24.dp),
+         horizontalAlignment = Alignment.CenterHorizontally
+     ) {
+         Text("♥ $likes", fontSize = 56.sp, color = Color(0xFFE91E63))
+         Text("(앱을 껐다 켜도 남아 있어요)", color = Color.Gray)
+         Spacer(Modifier.height(24.dp))
+     }
+ }
```

- 상태의 **처음 값**을 `0`이 아니라 `prefs.getInt("likes", 0)` → 저장된 값으로 시작

### 3-3. 좋아요 버튼: 늘리고 → 저장하고 → 토스트

```diff
          Spacer(Modifier.height(24.dp))
+         Button(onClick = {
+             likes++
+             prefs.edit().putInt("likes", likes).apply()
+             context.toast("좋아요 ${likes}개!")
+         }, modifier = Modifier.fillMaxWidth()) { Text("좋아요 누르기") }
      }
```

### 3-4. 브라우저 버튼

```diff
          }, modifier = Modifier.fillMaxWidth()) { Text("좋아요 누르기") }
+         Button(onClick = {
+             context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://ko.wikipedia.org")))
+         }, modifier = Modifier.fillMaxWidth()) { Text("위키백과 열기") }
      }
```

### import

```kotlin
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.widget.Toast
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
```

`setContent { Lesson14() }` → ▶

---

## 4. 실행 결과와 확인 방법

| 처음 | 좋아요 3번 | 껐다 켬 |
|---|---|---|
| <img src="images/app/L14a.png" width="190"> | <img src="images/app/L14b.png" width="190"> | <img src="images/app/L14c.png" width="190"> |

**"껐다 켜도 남는지" 확인하는 법**
1. 좋아요 몇 번 누르기
2. 에뮬레이터 도구 줄 **□ (최근 앱)** → 앱 카드를 **위로 밀어** 완전히 종료
3. 앱 서랍에서 **기초 연습** 아이콘으로 다시 실행 → 숫자가 그대로면 성공

> ⚠️ Android Studio의 ▶로 다시 실행해도 저장값은 남습니다. 하지만 **앱을 삭제**하면 사라집니다.

---

## 확인 문제

1. `.apply()`를 빼고 실행 → 껐다 켜기. 결과는?
2. "초기화" 버튼을 만들어 0으로 되돌리고 저장까지 하세요.
3. 이름(글자)을 저장하려면? (힌트: `putString`, `getString("name", "") ?: ""`)

<details><summary>정답</summary>

1. 저장이 안 돼서 다시 0 (또는 이전 값)
2. `Button(onClick = { likes = 0; prefs.edit().putInt("likes", 0).apply() }) { Text("초기화") }`
3. `prefs.edit().putString("name", text).apply()` / `prefs.getString("name", "") ?: ""`
</details>

## 타로 앱에서는

- A03 `fun Context.toast(…)` — 3-1과 똑같음
- B02 `MoonStore`: 달 개수를 SharedPreferences에 저장 → **"앱 종료 후 다시 켜도 유지"** 채점 항목
- B03 Daily Master: `Intent.ACTION_VIEW` + 위키백과 "타로" 주소
- B03~B05: "준비 중", "구매 완료", "달이 부족해요" 토스트

👉 다음: [15. 애니메이션](15_애니메이션.md)
