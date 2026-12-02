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
// LocalContext.current = 지금 이 화면이 속한 앱의 Context를 꺼내 온다.
//   @Composable 함수 안에서만 쓸 수 있다. 함수 맨 위에서 한 번 꺼내 두고 쓴다
val context = LocalContext.current
```

---

## 2. 세 가지 기능

### 2-1. 토스트 — 잠깐 뜨는 안내

```kotlin
// makeText(누가, 문구, 시간) = 토스트를 만들고 → .show() = 화면에 띄운다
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
// fun Context.toast(…) = Context에 toast라는 함수를 내가 붙인다 (확장 함수)
//   this = 점 앞의 Context. 그래서 makeText에 context 대신 this를 넣는다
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
// Intent(ACTION_VIEW, 주소) = "이 주소를 보여 줘" 쪽지
//   Uri.parse("…") = 글자로 된 주소를 안드로이드가 알아듣는 주소 객체로 바꾼다
// context.startActivity(쪽지) = 시스템에 쪽지를 건넨다 → 시스템이 브라우저를 연다
context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://ko.wikipedia.org")))
```

`Intent` = "이런 일 해 줘" 쪽지. `ACTION_VIEW` + 주소 = "이 주소 보여 줘" → 시스템이 Chrome을 엶. (인터넷 권한 필요 없음 — 우리 앱이 아니라 브라우저가 인터넷을 씀)

---

## 3. 따라 치기 — `Lesson14.kt` (File)

### 3-0. import 먼저 넣기 — `package` 줄 바로 아래

파일을 만들고 `package com.example.basics` 바로 아래에 **아래 import를 먼저 전부 붙여 넣습니다.**
- 아직 안 쓴 줄은 회색으로 보입니다. 아래 단계에서 코드를 치면 정상 색으로 바뀝니다.
- 직접 치다가 자동 완성에 **같은 이름이 여러 개** 뜨면 → 이 목록과 **패키지(괄호 안)가 똑같은 것**을 고릅니다. 헷갈리는 후보 전체: [import 고르는 법](import_고르는_법.md)

```kotlin
import android.content.Context                             // Context 신분증
import android.content.Intent                              // Intent "이런 일 해 줘" 쪽지
import android.net.Uri                                     // 주소 객체
import android.widget.Toast                                // 토스트
import androidx.compose.foundation.layout.Column           // Column { } 위→아래
import androidx.compose.foundation.layout.Spacer           // Spacer 빈칸
import androidx.compose.foundation.layout.fillMaxSize      // 화면 전체
import androidx.compose.foundation.layout.fillMaxWidth     // 가로 꽉
import androidx.compose.foundation.layout.height           // 높이
import androidx.compose.foundation.layout.padding          // 여백
import androidx.compose.foundation.layout.safeDrawingPadding // 상태바·아래 막대 피하기
import androidx.compose.material3.Button                   // 버튼
import androidx.compose.material3.Text                     // 글자
import androidx.compose.runtime.Composable                 // @Composable 표시
import androidx.compose.runtime.getValue                   // by로 상태 읽기
import androidx.compose.runtime.mutableIntStateOf          // 지켜보는 정수
import androidx.compose.runtime.remember                   // 값 기억
import androidx.compose.runtime.setValue                   // by로 상태 바꾸기
import androidx.compose.ui.Alignment                       // Alignment.CenterHorizontally
import androidx.compose.ui.Modifier                        // Modifier 사슬의 시작
import androidx.compose.ui.graphics.Color                  // 색
import androidx.compose.ui.platform.LocalContext           // 화면에서 Context 꺼내기
import androidx.compose.ui.unit.dp                         // 크기 단위 dp
import androidx.compose.ui.unit.sp                         // 글자 크기 단위 sp
```

### 3-1. 토스트 확장 함수

```kotlin
package com.example.basics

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

// Context에 toast 함수를 붙인다 (확장 함수). 함수 밖에 만들어서 어느 화면에서든 쓸 수 있다
//   message = 띄울 문구 / this = 점 앞의 Context
//   LENGTH_SHORT = 약 2초 / .show() = 띄우기 (빼먹으면 안 보임)
fun Context.toast(message: String) =
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
```

### 3-2. context, 저장소, 저장된 값으로 시작하는 상태

```diff
+
+ @Composable
+ fun Lesson14() {
+     // 이 앱의 신분증(Context). 토스트·저장·브라우저에 쓴다
+     val context = LocalContext.current
+     // "practice"라는 이름의 저장소를 연다. MODE_PRIVATE = 우리 앱만 읽고 쓸 수 있게
+     //   remember { } = 다시 그릴 때마다 새로 열지 않고 한 번 연 걸 계속 쓴다
+     val prefs = remember { context.getSharedPreferences("practice", Context.MODE_PRIVATE) }
+     // 좋아요 수 상태. 처음 값을 0이 아니라 "저장소의 likes 칸"에서 읽어 온다 (없으면 0)
+     //   → 앱을 껐다 켜도 저장해 둔 숫자로 시작
+     var likes by remember { mutableIntStateOf(prefs.getInt("likes", 0)) }
+
+     Column(
+         Modifier.fillMaxSize().safeDrawingPadding().padding(24.dp),   // 화면 전체 + 여백
+         horizontalAlignment = Alignment.CenterHorizontally            // 가로 가운데
+     ) {
+         Text("♥ $likes", fontSize = 56.sp, color = Color(0xFFE91E63)) // 하트 + 좋아요 수, 크게 분홍
+         Text("(앱을 껐다 켜도 남아 있어요)", color = Color.Gray)        // 안내 문구
+         Spacer(Modifier.height(24.dp))
+     }
+ }
```

- 상태의 **처음 값**을 `0`이 아니라 `prefs.getInt("likes", 0)` → 저장된 값으로 시작

### 3-3. 좋아요 버튼: 늘리고 → 저장하고 → 토스트

```diff
          Spacer(Modifier.height(24.dp))
+         Button(onClick = {
+             likes++                                          // ① 상태 늘리기 → 화면 숫자가 바뀜
+             prefs.edit().putInt("likes", likes).apply()      // ② 저장소 "likes" 칸에 저장 (apply = 저장 실행)
+             context.toast("좋아요 ${likes}개!")              // ③ 토스트로 알려 주기 (3-1의 확장 함수)
+         }, modifier = Modifier.fillMaxWidth()) { Text("좋아요 누르기") }
      }
```

### 3-4. 브라우저 버튼

```diff
          }, modifier = Modifier.fillMaxWidth()) { Text("좋아요 누르기") }
+         Button(onClick = {
+             // "이 주소를 보여 줘" 쪽지를 시스템에 건넨다 → 브라우저가 열린다
+             context.startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://ko.wikipedia.org")))
+         }, modifier = Modifier.fillMaxWidth()) { Text("위키백과 열기") }
      }
```

**▶ 앱에서 확인하기**

1. 왼쪽 프로젝트 창에서 **`MainActivity.kt`** 를 엽니다.
2. `setContent { }` 안의 함수 이름을 이번 화면으로 바꿉니다. (파일을 만들기만 하면 앱에는 안 나옵니다. **여기서 불러야** 화면에 그려집니다)

```diff
          setContent {
-             Lesson13()
+             Lesson14()
          }
```

3. 위쪽 **▶ Run** (`Shift + F10`) → 에뮬레이터에 이 화면이 뜹니다.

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
