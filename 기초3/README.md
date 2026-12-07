# 기초3 — MainActivity를 한 줄씩 붙여 가며 화면 보기

새 프로젝트를 만들면 들어 있는 `MainActivity.kt`를 **빈 상태에서 한 줄씩 붙여 가며**, 줄을 하나 더할 때마다 화면이 어떻게 바뀌는지 실제 실행 화면으로 봅니다.

> 사진은 모두 이 문서의 코드를 그대로 실행해서 찍었습니다. (Pixel 5 에뮬레이터, 대회 환경 API 33과 같은 화면이 나오도록 설정)

## 오늘 볼 코드 (완성본)

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            BasicsTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    Greeting(
                        name = "Android",
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(
        text = "Hello $name!",
        modifier = modifier
    )
}
```

## 전체 그림 — `{ }`가 겹친 만큼 화면도 겹친다

![겹침](images/layers.svg)

| 단계 | 붙이는 코드 | 화면 |
|---|---|---|
| [1](#1단계--oncreate만-있을-때) | `super.onCreate(…)`만 | 빈 화면 |
| [2](#2단계--setcontent--greeting-) | `setContent { Greeting(…) }` | 상태바 아래에 글자 |
| [3](#3단계--enableedgetoedge) | `enableEdgeToEdge()` | 글자가 상태바와 **겹침** |
| [4](#4단계--scaffold--innerpadding) | `Scaffold { innerPadding -> }` | 다시 상태바 아래로 |
| [5](#5단계--basicstheme) | `BasicsTheme { }` | 글자 크기·색, 다크 모드 |
| [6](#6단계--name-바꾸기) | `name = "홍길동"` | `Hello 홍길동!` |

---

## 1단계 — onCreate만 있을 때

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
    }
}
```

<img src="images/step1_full.png" width="240">

- 앱 아이콘을 누르면 안드로이드가 `MainActivity` 객체를 만들고 `onCreate`를 부릅니다.
- 창(빈 화면)은 `onCreate`가 불리기 **전에** 안드로이드가 이미 만들어 둡니다. `super.onCreate(…)`는 이전 상태 복원, 창 상태 기록 같은 **부모의 기본 작업**만 하고, 그 창에 **아무것도 그리라고 하지 않았기 때문에** 빈 화면입니다.
- 위쪽 회색 띠 = **상태바**(시계·배터리). 안드로이드가 그리는 영역이고 앱 화면이 아닙니다.

### 만약 `super.onCreate(…)`도 빼면?

```kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        // super.onCreate(savedInstanceState)   ← 빼 봄
    }
```

<img src="images/nosuper.png" width="240">

앱이 켜지자마자 **꺼집니다** ("keeps stopping"). Logcat에 이렇게 나옵니다.

```
android.util.SuperNotCalledException: Activity {…MainActivity} did not call through to super.onCreate()
```

`override`로 `onCreate`를 내 것으로 바꿔 썼기 때문에, 부모(`ComponentActivity`)의 원래 준비 작업은 **내가 `super.onCreate`로 직접 불러 줘야** 실행됩니다. 안 부르면 안드로이드가 "준비가 안 됐다"며 앱을 멈춥니다.

---

## 2단계 — `setContent { Greeting(…) }`

```diff
      override fun onCreate(savedInstanceState: Bundle?) {
          super.onCreate(savedInstanceState)
+         setContent {
+             Greeting(name = "Android")
+         }
      }
```

| 전체 | 위쪽 확대 |
|---|---|
| <img src="images/step2_full.png" width="200"> | <img src="images/s2_top.png" width="400"> |

- `setContent { }` = "이 창에 `{ }` 안의 것을 그려라". 이제 창에 내용이 생겼습니다.
- `{ }` 안에서 `Greeting(name = "Android")`을 불렀고 → `Greeting` 안의 `Text`가 `Hello Android!`를 그렸습니다.
- 글자는 **상태바 바로 아래**부터 그려집니다. 안드로이드가 원래 상태바를 피해서 앱을 그리기 때문입니다.
- `modifier`는 안 넘겼으니 기본값(`Modifier`, 꾸밈 없음)이 쓰였습니다.

---

## 3단계 — `enableEdgeToEdge()`

```diff
          super.onCreate(savedInstanceState)
+         enableEdgeToEdge()
          setContent {
              Greeting(name = "Android")
          }
```

| 전체 | 위쪽 확대 |
|---|---|
| <img src="images/step3_full.png" width="200"> | <img src="images/s3_top.png" width="400"> |

- `enableEdgeToEdge()` = 앱을 **화면 맨 위(상태바 뒤)부터 맨 아래까지** 꽉 채워 그리기.
- 2단계와 비교: 상태바의 **회색 띠가 사라지고** 앱 배경이 맨 위까지 이어졌습니다.
- 그런데 글자도 **맨 위 (0, 0)부터** 그려져서 **시계와 겹쳤습니다.**
- 그래서 "상태바만큼 띄워라"가 필요합니다 → 4단계

> 📌 Android 15(API 35) 이상 휴대폰에서는 이 줄이 없어도 **항상** 3단계처럼 꽉 채워 그립니다. 대회 환경(API 33)에서는 2단계 → 3단계 차이가 그대로 보입니다.

---

## 4단계 — `Scaffold` + `innerPadding`

```diff
          setContent {
-             Greeting(name = "Android")
+             Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
+                 Greeting(
+                     name = "Android",
+                     modifier = Modifier.padding(innerPadding)
+                 )
+             }
          }
```

| 전체 | 위쪽 확대 |
|---|---|
| <img src="images/step4_full.png" width="200"> | <img src="images/s4_top.png" width="400"> |

- `Scaffold` = 화면 틀. `Modifier.fillMaxSize()`로 화면 전체를 차지합니다.
- `Scaffold`는 `{ }` 람다를 실행하면서 **값 하나를 넘겨줍니다** → 그 이름이 `innerPadding`.
  - 내용 = "상태바·아래 막대에 안 가리려면 **위로 몇, 아래로 몇** 띄워야 하는지" (파란 칸만큼)
- `Greeting(…, modifier = Modifier.padding(innerPadding))` → 글자를 그 여백만큼 **띄워서** 그림
- 결과: 배경은 맨 위까지 꽉 차 있고(3단계 효과), 글자는 **시계 아래로** 내려왔습니다.

자바로 쓰면 이런 구조입니다.

```java
Scaffold(Modifier.fillMaxSize(), (PaddingValues innerPadding) -> {
    Greeting("Android", Modifier.padding(innerPadding));
});
```

> `Modifier.padding(innerPadding)`을 빼면? → `innerPadding`을 받기만 하고 안 써서 **3단계처럼 다시 겹칩니다.** (Android Studio가 `innerPadding`에 "Scaffold의 padding을 안 썼다"고 밑줄로 알려 줍니다)

---

## 5단계 — `BasicsTheme`

```diff
          setContent {
+             BasicsTheme {
                  Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                      Greeting(
                          name = "Android",
                          modifier = Modifier.padding(innerPadding)
                      )
                  }
+             }
          }
```

| 4단계 (테마 없음) | 5단계 (테마 있음) |
|---|---|
| <img src="images/s4_top.png" width="380"> | <img src="images/s5_top.png" width="380"> |

- `BasicsTheme` = 앱의 **색·글꼴 기준**(`ui/theme/Theme.kt`). 안에 있는 `Text`, `Scaffold`가 이 기준을 따릅니다.
- **글자가 조금 커졌습니다.** 테마의 기본 글자 크기(본문 16sp)가 적용됐기 때문입니다. 테마가 없을 땐 기본값(14sp)
- 배경도 테마 색으로 아주 살짝 바뀌었습니다.

### 차이가 크게 보이는 곳: 다크 모드

휴대폰을 **다크 모드**로 바꾸고 4단계와 5단계를 비교하면:

| 4단계 (테마 없음) + 다크 모드 | 5단계 (테마 있음) + 다크 모드 |
|---|---|
| <img src="images/step4_dark.png" width="200"> | <img src="images/step5_dark.png" width="200"> |

- **테마 없음:** 휴대폰이 다크 모드인데 앱은 **하얀 배경 그대로**. 위쪽 시계·배터리 아이콘도 흰색이라 **안 보입니다.**
- **테마 있음:** `BasicsTheme`이 다크 모드를 알아채서 **어두운 배경 + 밝은 글자**로 바꿨습니다.

이것이 테마가 하는 일입니다. (`Theme.kt`의 `darkTheme: Boolean = isSystemInDarkTheme()`)

---

## 6단계 — `name` 바꾸기

```diff
                      Greeting(
-                         name = "Android",
+                         name = "홍길동",
                          modifier = Modifier.padding(innerPadding)
                      )
```

<img src="images/s6_top.png" width="400">

`Greeting` 함수 안의 `Text(text = "Hello $name!")`에서 `$name` 자리에 넘긴 값이 들어갑니다.
→ 화면에 그리는 내용은 **결국 맨 안쪽 함수에 넘긴 값**으로 정해진다는 것을 볼 수 있습니다.

---

## 정리

| 줄 | 없으면 | 있으면 |
|---|---|---|
| `super.onCreate(savedInstanceState)` | 앱이 꺼짐 | 부모의 기본 작업 실행 (빈 화면) |
| `setContent { … }` | 빈 화면 | `{ }` 안의 것이 그려짐 |
| `enableEdgeToEdge()` | 상태바를 피해서 그림 (상태바 회색 띠) | 화면 끝까지 꽉 채움 (대신 글자가 겹칠 수 있음) |
| `Scaffold { innerPadding -> }` + `Modifier.padding(innerPadding)` | 꽉 채울 때 글자가 상태바와 겹침 | 상태바만큼 띄워서 안 겹침 |
| `BasicsTheme { }` | 기본 색·글자 크기, 다크 모드 무시 | 앱 테마 색·글자 크기, 다크 모드 대응 |
| `Greeting(name = …)` | — | 실제 글자 `Hello ○○!` |

## 기초2·타로 앱에서는

- **기초2:** 이 겹들(테마, Scaffold)을 지우고 `setContent { Lesson02() }`만 씁니다. 상태바 띄우기는 `Modifier.safeDrawingPadding()`이 4단계의 `innerPadding` 역할을 합니다.
- **타로 앱 A04:** `enableEdgeToEdge(…)` + `setContent { DailyTarotApp() }`. 배경 그라데이션을 상태바 뒤까지 꽉 채우고(3단계), 내용은 `systemBarsPadding()`으로 띄웁니다(4단계와 같은 역할).

👉 [기초2 02. 첫 실행](../기초2/02_첫_실행.md)으로 돌아가기
