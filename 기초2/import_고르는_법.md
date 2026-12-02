# import 고르는 법 — 자동 완성에 같은 이름이 여러 개 뜰 때

`Modifier`를 치면 이런 목록이 뜹니다.

```
Modifier            (androidx.compose.ui)            ← ⭕ 이것
Modifier            (java.lang.reflect)              ← ❌ 자바 클래스 정보 읽는 도구
Modifier            (java.nio.file.WatchEvent)       ← ❌ 자바 파일 감시 도구
ModifierNodeElement (androidx.compose.ui.node)       ← ❌ 이름이 다름 (Modifier를 직접 만들 때 쓰는 것)
ModifierInfo        (androidx.compose.ui.layout)     ← ❌ 이름이 다름 (Modifier 정보 조회용)
```

- 괄호 안 = 그 이름이 들어 있는 **패키지(폴더)**. 이름이 같아도 패키지가 다르면 **전혀 다른 것**입니다.
- 고르면 파일 맨 위에 `import 패키지.이름` 한 줄이 자동으로 들어갑니다.
- `Modifier (androidx.compose.ui)` 옆 아이콘이 **인터페이스(I)** 인 것이 맞습니다. Compose의 `Modifier`는 "꾸미기 목록"의 틀(인터페이스)이고, 코드에서 그냥 `Modifier`라고 쓰면 그 안에 들어 있는 **빈 꾸미기 목록**(사슬의 시작)이 됩니다.

---

## 고르는 규칙 4개

1. **화면(Compose) 코드는 `androidx.compose`로 시작하는 것.**
2. `material3`와 `material`이 둘 다 뜨면 → **`material3`**.
3. `android.graphics`, `android.widget`, `java.…` 는 옛 안드로이드(XML 화면) 또는 자바용이라 **대부분 틀림.**
   예외 (이것들은 맞음): `android.content.Context`, `android.content.Intent`, `android.net.Uri`, `android.widget.Toast`, `java.time.LocalDate`, `org.json.JSONArray`
4. 그래도 모르겠으면 → 아래 표, 또는 각 단원 **"import 먼저 넣기"** 목록과 똑같은 경로를 고른다.

---

## 헷갈리는 이름 표 (기초2에 나오는 것 전부)

| 이름 | ⭕ 고를 것 | ❌ 같이 뜨는 틀린 후보 |
|---|---|---|
| `Modifier` | `androidx.compose.ui` | `java.lang.reflect`, `java.nio.file.WatchEvent` |
| `Color` | `androidx.compose.ui.graphics` | `android.graphics` (옛 방식, `Color.Yellow` 없음) |
| `Text` | `androidx.compose.material3` | `androidx.compose.material` |
| `Button` | `androidx.compose.material3` | `android.widget` (옛 XML 버튼) |
| `Image` | `androidx.compose.foundation` | `android.media` (카메라 사진 데이터) |
| `Canvas` | `androidx.compose.foundation` | `android.graphics` (옛 그리기 판) |
| `Alignment` | `androidx.compose.ui` | `android.text.Layout` |
| `Arrangement` | `androidx.compose.foundation.layout` | |
| `Column` `Row` `Box` `Spacer` | `androidx.compose.foundation.layout` | |
| `padding` `size` `height` `fillMaxSize` `fillMaxWidth` `safeDrawingPadding` | `androidx.compose.foundation.layout` | |
| `background` `border` `clickable` | `androidx.compose.foundation` | |
| `clip` | `androidx.compose.ui.draw` | |
| `dp` `sp` | `androidx.compose.ui.unit` | |
| `RoundedCornerShape` `CircleShape` | `androidx.compose.foundation.shape` | |
| `FontWeight` `FontFamily` `Font` | `androidx.compose.ui.text.font` | `android.graphics.fonts.Font` |
| `TextAlign` | `androidx.compose.ui.text.style` | |
| `painterResource` `stringResource` | `androidx.compose.ui.res` | |
| `remember` `mutableStateOf` `mutableIntStateOf` `mutableStateListOf` `LaunchedEffect` `rememberCoroutineScope` | `androidx.compose.runtime` | |
| `getValue` `setValue` (`by` 쓸 때) | `androidx.compose.runtime` | |
| `OutlinedTextField` `TextButton` `ButtonDefaults` `HorizontalDivider` | `androidx.compose.material3` | `androidx.compose.material` |
| `KeyboardOptions` `KeyboardActions` | `androidx.compose.foundation.text` | |
| `ImeAction` | `androidx.compose.ui.text.input` | |
| `LazyColumn` `items` | `androidx.compose.foundation.lazy` | `items`가 여러 개 뜨면 `foundation.lazy` 것 |
| `LocalContext` | `androidx.compose.ui.platform` | |
| `Context` | `android.content` | |
| `Toast` | `android.widget` ⭕ (예외) | |
| `Dialog` | `androidx.compose.ui.window` | `android.app` (옛 팝업) |
| `Offset` | `androidx.compose.ui.geometry` | |
| `Stroke` | `androidx.compose.ui.graphics.drawscope` | |
| `graphicsLayer` | `androidx.compose.ui.graphics` | |
| `pointerInput` | `androidx.compose.ui.input.pointer` | |
| `detectTapGestures` | `androidx.compose.foundation.gestures` | |
| `AnimatedContent` `slideInHorizontally` `slideOutHorizontally` `togetherWith` | `androidx.compose.animation` | |
| `Animatable` `animateFloatAsState` `tween` | `androidx.compose.animation.core` | `android.graphics.drawable.Animatable` |
| `BackHandler` | `androidx.activity.compose` | |
| `launch` | `kotlinx.coroutines` | |
| `LocalDate` | `java.time` ⭕ | |
| `JSONArray` | `org.json` ⭕ | |

---

## 잘못 골랐을 때

**증상:** import는 들어갔는데 그 다음 코드에 빨간 줄이 계속 있음.
예) `java.lang.reflect.Modifier`를 고르면 → `Modifier.padding(16.dp)`의 `padding`에 빨간 줄 (자바 Modifier에는 padding이 없음)

**고치는 법:**
1. 파일 맨 위 import 줄들을 펼친다 (`import ...` 옆 `+` 클릭)
2. 틀린 줄(예: `import java.lang.reflect.Modifier`)을 지운다
3. 다시 빨간 이름 위에 커서 → `Alt + Enter` → 이번엔 맞는 패키지 선택

---

👉 [기초2 목록으로](README.md)
