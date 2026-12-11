# 19. 에러 대처 · 단축키 · APK 만들기

에러는 두 종류입니다.

| | 빌드 에러 (빨간 줄) | 실행 중 에러 (앱이 꺼짐) |
|---|---|---|
| 언제 | 코드를 칠 때, ▶ 누를 때 | 앱을 쓰다가 |
| 보이는 것 | 빨간 글자·밑줄, Build 창에 `e:` | 에뮬레이터에 "**keeps stopping**" |
| 어디서 보나 | 편집기, Build 창 | **Logcat** |

---

## 1. 꼭 외울 단축키

| 단축키 | 하는 일 |
|---|---|
| **`Alt + Enter`** | 빨간 줄 고치기 제안 (import 추가 등). **제일 많이 씀** |
| **`Ctrl + F9`** | 빌드만 해서 에러 확인 (메뉴 이름: Build → **Assemble 'app' Run Configuration**, 옛 버전 Make Project) |
| **`Shift + F10`** | ▶ Run |
| `Ctrl + Space` | 자동 완성 목록 |
| `Ctrl + Alt + L` | 들여쓰기 정리 (괄호 짝 찾기 쉬워짐) |
| `Ctrl + /` | 한 줄 주석 켜기/끄기 |
| `Ctrl + D` / `Ctrl + Y` | 줄 복제 / 줄 삭제 |
| `Ctrl + Z` / `Ctrl + Shift + Z` | 되돌리기 / 다시 하기 |
| `Ctrl + 클릭` | 그 함수가 만들어진 곳으로 이동 |
| `Shift` 두 번 | 전체 검색 (파일·메뉴·설정) |

---

## 2. 빌드 에러 (빨간 줄)

### 2-1. Alt + Enter로 import 넣기 — 순서대로

예: `Text("안녕")`을 쳤더니 `Text`가 빨간색

1. 빨간 `Text` 위를 **클릭**해서 커서를 둠 (마우스를 올리면 `Unresolved reference 'Text'` 설명이 뜸)
2. **`Alt + Enter`** → 커서 아래 작은 목록이 뜸
3. **`Import class 'Text'`** (또는 `Import`) 선택 → Enter
4. 후보가 여러 개면 목록이 하나 더 뜸 → **`androidx.compose`로 시작하는 것**을 방향키로 골라 Enter

| 이름 | ✅ 고를 것 | ❌ 아닌 것 |
|---|---|---|
| `Color` | `androidx.compose.ui.graphics.Color` | `android.graphics.Color` |
| `Text`, `Button`, `Icon` | `androidx.compose.material3.…` | `androidx.compose.material.…` (옛 버전) |
| `items` (LazyColumn 안) | `androidx.compose.foundation.lazy.items` | |

> 이름별 전체 표(`Modifier`, `Alignment`, `Image`, `Canvas` 등): **[import 고르는 법](import_고르는_법.md)**

5. 빨간색이 사라지고 파일 맨 위 `import`에 한 줄 추가됨 (접혀 있으면 `import ...` 왼쪽 `>`로 펼침)

| Alt + Enter를 눌렀는데 | 이유 / 할 일 |
|---|---|
| `Import`가 없음 | **철자·대소문자 오타** (`text`, `Colour`) |
| `Create function 'Lesson09'` 같은 것만 나옴 | 그 이름의 함수가 아직 없음 / 이름이 다름 → **Create…는 누르지 않음**, 이름 확인 |
| `by`에 빨간 줄인데 Import가 안 나옴 | 파일 위에 직접: `import androidx.compose.runtime.getValue` / `import androidx.compose.runtime.setValue` |

### 2-2. 자동 완성으로 import까지 한 번에

1. `Modifier.fil` 까지 치면 목록이 뜸 (안 뜨면 `Ctrl + Space`)
2. ↑↓로 `fillMaxWidth` 고르고 **Enter** → 이름 완성 + **import 자동 추가**
3. 그래서 처음부터 자동 완성으로 고르는 습관을 들이면 Alt + Enter를 덜 씁니다.
4. 목록에 같은 이름이 여러 개면 → 오른쪽 회색 괄호(패키지)를 보고 고릅니다. 예) `Modifier (androidx.compose.ui)` ⭕, `Modifier (java.lang.reflect)` ❌

### 2-3. 자주 나오는 빌드 에러

| 에러 문구 | 뜻 | 고치는 법 | 나온 단원 |
|---|---|---|---|
| `Unresolved reference 'Xxx'` | Xxx가 뭔지 모름 | import (Alt+Enter) / 오타 / 리소스 이름 확인 | 전부 |
| `Type mismatch … Double but Float was expected` | 소수에 `f` 없음 | `0.5` → `0.5f` | 15 |
| `Type mismatch … Int but Dp was expected` | 단위 없음 | `16` → `16.dp` | 06 |
| `Val cannot be reassigned` | `val`을 바꾸려 함 | `var`로 | 03 |
| `Property delegate must have a 'getValue(…)' method` | `by` import 없음 | getValue/setValue import | 09 |
| `'when' expression must be exhaustive` | when에서 화면 하나 빠짐 | 빠진 화면 추가 | 13 |
| `@Composable invocations can only happen from the context of a @Composable function` | `onClick { }` 안에서 `Text()` 같은 화면 함수를 부름 | 상태만 바꾸고, 화면은 바깥에서 `if (상태)`로 그리기 | 17 |
| `Expecting ')'` / `Expecting '}'` | 괄호 짝 안 맞음 | `Ctrl + Alt + L`로 정리 후 확인 | 전부 |
| `'S' is not a valid file-based resource name character` | 리소스 이름에 대문자·공백 | 소문자·`_`로 | 08 |

### 2-4. Build 창 읽는 법

`Ctrl + F9` → 아래 **Build** 창

```
e: file:///C:/study/Basics/app/src/main/java/com/example/basics/Lesson09.kt:12:13 Unresolved reference 'mutableIntStateOf'.
```

- `Lesson09.kt` = 파일, `12` = 줄, `13` = 글자 위치 → 줄을 **더블클릭**하면 그곳으로 이동
- 에러가 여러 개면 **맨 위부터** 고칩니다. (하나 때문에 아래가 줄줄이 생기는 경우가 많음)

### 2-5. 노란 줄(경고)은?

![Problems 창](images/16_problems.png)

왼쪽 아래 **(!)** 아이콘 = Problems 창. `is never used`(만들고 아직 안 씀) 같은 **⚠ 경고**는 "문법은 맞지만 확인해 보라"는 뜻이라 빌드·실행은 됩니다. `is never used`는 다른 파일에서 쓰기 시작하면 사라집니다. 빨간 **❗ 에러**만 고칩니다.

---

## 3. 실행 중 에러 (앱이 꺼짐) — Logcat

[10단원](10_조건과_반복.md) 확인 문제 1처럼, 5개짜리 리스트에서 6번째를 꺼내면:

<img src="images/app/crash.png" width="220">

빌드는 됐는데 실행하자마자 **"기초 연습 keeps stopping"**. 이유는 Logcat에 있습니다.

![Logcat](images/07_logcat.png)

1. 왼쪽 아래 ① **Logcat** 아이콘 (고양이 모양)
2. 위쪽 기기 칸에 실행 중인 에뮬레이터가 골라져 있는지 확인
3. ② 검색칸에 **`FATAL`** 입력
4. 이런 빨간 글자가 보입니다 (실제 기록)

```
E AndroidRuntime: FATAL EXCEPTION: main
E AndroidRuntime: Process: com.example.basics, PID: 8190
E AndroidRuntime: java.lang.ArrayIndexOutOfBoundsException: length=5; index=5
E AndroidRuntime:     at java.util.Arrays$ArrayList.get(Arrays.java:5042)
E AndroidRuntime:     at com.example.basics.Lessons2Kt.CrashDemo(Lessons2.kt:206)
E AndroidRuntime:     at com.example.basics.MainActivity.onCreate$lambda$0(MainActivity.kt:44)
…
```

| 줄 | 읽는 법 |
|---|---|
| `java.lang.ArrayIndexOutOfBoundsException: length=5; index=5` | **무슨 에러인지** — 길이 5인데 5번(6번째)을 찾음 |
| `at com.example.basics.…(Lessons2.kt:206)` | **내 패키지(`com.example.basics`)가 처음 나오는 줄** = 내 코드에서 터진 곳. 파란 `Lessons2.kt:206`을 누르면 그 줄로 이동 |
| 그 아래 `androidx…`, `java…` 줄들 | **누가 누구를 불렀는지** 거꾸로 적은 기록. 내 코드(`MainActivity` → `setContent`)를 안드로이드·Compose 내부 코드가 불러 준 순서입니다. 고칠 곳은 내 코드 줄이므로, 여기서는 첫 `com.example.basics` 줄만 보면 됩니다 |

> 위 기록은 스크린샷용 연습 프로젝트에서 받은 것이라 파일 이름이 `Lessons2.kt`입니다. 직접 해 보면 `Lesson10.kt:줄번호`처럼 **내 파일 이름**이 나옵니다.

### 자주 나오는 실행 중 에러

| Logcat 에러 | 원인 | 나온 단원 |
|---|---|---|
| `ArrayIndexOutOfBoundsException` / `IndexOutOfBoundsException` | 리스트에 없는 번호 | 10 |
| `FileNotFoundException: fruits.json` | assets 위치·파일 이름 오타 | 16 |
| `JSONException: No value for …` | JSON 이름표 오타 | 16 |
| `NoSuchElementException` | `first { }`로 찾았는데 없음 | 03 |
| `NumberFormatException` | `"abc".toInt()` (숫자 아닌 글자) → `toIntOrNull()` 쓰기 | 11 |
| `NullPointerException` | null인데 `!!`로 꺼냄 | 03 |

---

## 4. 이상하게 안 될 때 해 볼 순서

![File 메뉴](images/22_file_menu_fix.png)

1. **`Ctrl + F9`** 다시 빌드
2. ☰ → File → ① **Sync Project with Gradle Files** — 파일을 탐색기로 넣었는데 `R.`이 안 잡힐 때
3. ☰ → Build → **Clean Project** → 다시 빌드
4. 에뮬레이터에서 **앱 삭제** 후 다시 ▶ (옛 저장값·옛 버전이 남았을 때)
5. ☰ → File → ② **Invalidate Caches…** → Invalidate and Restart (최후의 수단)

---

## 5. 제출용 APK 만들기

![Build 메뉴](images/05_build_menu.png)

1. ☰ → ① **Build** → ③ **Generate App Bundles or APKs** → ④ **Generate APKs**
   (옛 버전: Build → Build Bundle(s) / APK(s) → Build APK(s))
2. 오른쪽 아래 알림 **locate** 클릭 → `app/build/outputs/apk/debug/app-debug.apk`가 있는 폴더가 열림
3. 이 파일을 **프로젝트 맨 위 폴더(루트)** 에 복사하고 이름 바꾸기 (대회: `Module_A_선수번호.apk`)
4. **Project 보기**로 루트에 APK가 보이는지 확인

### APK로 직접 설치해서 확인 (채점은 APK로 함)

1. 에뮬레이터에서 앱 지우기: 앱 서랍에서 아이콘을 **꾹 누름**(약 1초) → **App info** → **Uninstall** → OK
2. 파일 탐색기의 APK를 **에뮬레이터 화면 위로 끌어다 놓기** → 설치됨
3. 앱 서랍에서 아이콘·이름 확인 → 실행

---

## 6. 대회 때 시간 아끼는 습관

- 함수 하나 다 치면 **`Ctrl + F9`** 한 번. 에러를 모아 두면 찾기 어렵습니다.
- 화면 하나 끝날 때마다 ▶로 직접 눌러 보기.
- 마지막 15분은 코딩 멈추고 **APK → 이름 → 루트 → 설치 확인**.

✏️ 단원을 끝냈으면 실습: [19 실습. 에러 대처 · APK](19실습_에러_대처_APK.md)

👉 다음: [20. 타로 앱과 연결](20_타로앱_연결.md)
