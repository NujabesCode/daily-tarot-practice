# 14 실습. Context · 토스트 · 저장

> 먼저 [14. Context·토스트·저장](14_context_저장.md)을 끝내고 오세요. 걸리는 시간: 약 25분
>
> 14단원 `Lesson14.kt`에 만든 `fun Context.toast(message: String)`을 그대로 씁니다.

## 준비

1. **File**로 `Practice14` 파일을 만듭니다.
2. 파일 맨 위를 이렇게 채웁니다.

```kotlin
package com.example.basics

import android.content.Context
import android.content.Intent
import android.net.Uri
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.safeDrawingPadding
import androidx.compose.material3.Button
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
```

3. 지금 하는 실습의 함수(`Practice14A`, `Practice14B`, `Practice14C`)를 `setContent { }`에서 부르세요.

---

## 실습 1. 버튼마다 다른 토스트

**할 일**: 버튼 세 개를 만들고, 누를 때마다 다른 토스트를 띄우세요.

| 버튼 | 토스트 |
|---|---|
| `아침 인사` | `좋은 아침이에요!` |
| `점심 인사` | `점심 맛있게 드세요!` |
| `저녁 인사` | `오늘도 수고했어요!` |

**힌트**: 함수 맨 위에서 `val context = LocalContext.current`로 한 번 꺼내 두고, 버튼에서 `context.toast("글자")`

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice14A() {
    // 이 화면이 속한 앱의 Context. 토스트를 띄우려면 필요하다
    val context = LocalContext.current

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(24.dp)) {
        Button(onClick = { context.toast("좋은 아침이에요!") }, modifier = Modifier.fillMaxWidth()) {
            Text("아침 인사")
        }
        Button(onClick = { context.toast("점심 맛있게 드세요!") }, modifier = Modifier.fillMaxWidth()) {
            Text("점심 인사")
        }
        Button(onClick = { context.toast("오늘도 수고했어요!") }, modifier = Modifier.fillMaxWidth()) {
            Text("저녁 인사")
        }
    }
}
```

> `toast`에 빨간 줄이 나면: 14단원 `Lesson14.kt`에 `fun Context.toast(message: String)`이 있는지 확인하세요. 같은 패키지(`com.example.basics`)라서 다른 파일에 있어도 그냥 쓸 수 있습니다.
</details>

---

## 실습 2. 이름 저장하기

**할 일**: 이름을 입력해서 저장하면, **앱을 완전히 껐다 켜도** 저장된 이름이 보이게 하세요.

```
저장된 이름: 홍길동        ← 저장된 게 없으면 "저장된 이름이 없어요"
[ 이름 입력칸 ]
[ 저장 ]
[ 지우기 ]
```

- `저장`: 입력칸 글자를 저장소의 `"name"` 칸에 저장 → 위 글자 바뀜 → 토스트 `저장했어요`
- `지우기`: 저장소에서 `"name"` 칸을 지움 → 위 글자 바뀜 → 토스트 `지웠어요`

**힌트**

- 글자 저장: `prefs.edit().putString("name", text).apply()`
- 글자 읽기: `prefs.getString("name", "") ?: ""`
- 칸 지우기: `prefs.edit().remove("name").apply()`

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice14B() {
    val context = LocalContext.current
    // "practice" 저장소 열기 (14단원과 같은 저장소를 써도 칸 이름이 달라서 괜찮다)
    val prefs = remember { context.getSharedPreferences("practice", Context.MODE_PRIVATE) }
    // 저장된 이름. 처음 값을 저장소에서 읽어 온다 (없으면 "")
    var saved by remember { mutableStateOf(prefs.getString("name", "") ?: "") }
    // 입력칸 글자
    var text by remember { mutableStateOf("") }

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(24.dp)) {
        Text(
            if (saved == "") "저장된 이름이 없어요" else "저장된 이름: $saved",
            fontSize = 22.sp
        )
        Spacer(Modifier.height(16.dp))
        OutlinedTextField(
            value = text,
            onValueChange = { text = it },
            label = { Text("이름") },
            singleLine = true,
            modifier = Modifier.fillMaxWidth()
        )
        Spacer(Modifier.height(12.dp))
        Button(onClick = {
            prefs.edit().putString("name", text).apply()   // ① 저장소에 저장
            saved = text                                   // ② 화면 상태도 바꾸기
            context.toast("저장했어요")                     // ③ 알려 주기
        }, modifier = Modifier.fillMaxWidth()) { Text("저장") }
        Button(onClick = {
            prefs.edit().remove("name").apply()            // ① 저장소에서 지우기
            saved = ""                                     // ② 화면 상태도 비우기
            context.toast("지웠어요")
        }, modifier = Modifier.fillMaxWidth()) { Text("지우기") }
    }
}
```

**확인 방법**: 이름 저장 → 에뮬레이터 □(최근 앱)에서 앱 카드를 위로 밀어 완전히 끄기 → ▶ 또는 앱 서랍에서 다시 켜기 → `저장된 이름:`이 그대로 있으면 성공.

> ② `saved = text`를 빼면? 저장은 되지만 **화면은 안 바뀝니다**. 저장소는 Compose가 지켜보는 값이 아니기 때문입니다. 껐다 켜야 보입니다.
</details>

---

## 실습 3. 다른 앱에 부탁하기 (전화 · 공유)

**할 일**: 버튼 두 개를 만드세요.

1. `전화 걸기 화면 열기`: 전화 앱의 번호 누르는 화면을 `01012345678`이 입력된 상태로 엽니다. (진짜로 걸리지는 않습니다)
2. `글 공유하기`: 공유할 앱을 고르는 창을 띄우고, `기초 연습 앱에서 보낸 글이에요!`를 넘깁니다.

**힌트**

- 전화 화면: `Intent(Intent.ACTION_DIAL, Uri.parse("tel:01012345678"))`
- 공유: `Intent(Intent.ACTION_SEND)`에 종류(`type = "text/plain"`)와 글(`putExtra(Intent.EXTRA_TEXT, 글)`)을 넣고, `Intent.createChooser(쪽지, "창 제목")`으로 감싸서 보냅니다.

<details><summary>정답</summary>

```kotlin
@Composable
fun Practice14C() {
    val context = LocalContext.current

    Column(Modifier.fillMaxSize().safeDrawingPadding().padding(24.dp)) {
        Button(onClick = {
            // "이 번호로 전화 거는 화면을 열어 줘" 쪽지
            val dial = Intent(Intent.ACTION_DIAL, Uri.parse("tel:01012345678"))
            context.startActivity(dial)
        }, modifier = Modifier.fillMaxWidth()) { Text("전화 걸기 화면 열기") }

        Spacer(Modifier.height(12.dp))

        Button(onClick = {
            // "이 글을 보내 줘" 쪽지
            val send = Intent(Intent.ACTION_SEND)
            send.type = "text/plain"                                            // 보낼 것의 종류 = 글자
            send.putExtra(Intent.EXTRA_TEXT, "기초 연습 앱에서 보낸 글이에요!")   // 보낼 글
            // createChooser = "어느 앱으로 보낼까요?" 고르는 창으로 감싸기
            context.startActivity(Intent.createChooser(send, "공유하기"))
        }, modifier = Modifier.fillMaxWidth()) { Text("글 공유하기") }

        Spacer(Modifier.height(16.dp))
        Text("◀ 뒤로가기를 누르면 이 앱으로 돌아와요", color = Color.Gray)
    }
}
```

> 에뮬레이터에 따라 공유 창에 고를 앱이 몇 개 없을 수 있습니다. 창이 뜨기만 하면 성공입니다.
</details>

---

## 다 했으면 체크

- [ ] `LocalContext.current`로 Context를 꺼내 토스트를 띄울 수 있다
- [ ] `SharedPreferences`에 글자를 저장하고, 읽고, 지울 수 있다
- [ ] 저장할 때 **상태도 같이** 바꿔야 화면이 바로 바뀌는 이유를 안다
- [ ] `Intent`로 다른 앱(전화, 공유)을 열 수 있다

👉 다음 단원: [15. 애니메이션](15_애니메이션.md)
