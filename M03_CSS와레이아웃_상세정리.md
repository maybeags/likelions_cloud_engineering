# M03 · CSS로 꾸미기 & 레이아웃

> **AWS DevOps 엔지니어 교육 7기 — "AWS로 배포하는 실전 웹 게시판 · 80시간 과정"**
> 원본: `M00-M12 이론 통합 장표.pdf` (423p) 중 **M3 구간(p.68–101, 강의 33장)** 을 정리·보완·최신화한 문서입니다.
> 표기 규칙 — 🟦 **[원본]** · 🟨 **[추가설명]** · 🟩 **[2026 최신화]**

---

## 이 모듈의 목표 🟦 *(p.69)*

밋밋한 뼈대(HTML)를 진짜 게시판처럼 바꿉니다. 이 시간이 끝나면 —

- ✓ CSS로 색·글자·간격을 다룬다
- ✓ 박스모델과 Flexbox로 배치한다
- ✓ 버튼·카드·표·폼을 스타일링한다
- ✓ 반응형의 기초를 이해한다

> **CSS가 하는 일** · HTML이 '뼈대(구조)'라면, CSS는 '옷(색·크기·배치)'입니다. 같은 HTML도 CSS에 따라 완전히 다른 화면이 됩니다. → 실습 [실습 3]에서 `style.css` 하나로 게시판을 꾸밉니다.

---

## 1. CSS란 & 적용 방법 🟦 *(p.70–71)*

**CSS (Cascading Style Sheets)** = 웹 페이지의 '표현(디자인)'을 담당하는 언어. 구조(HTML)·표현(CSS)·동작(JS)을 나눠 두는 **관심사 분리**로 유지보수가 쉬워집니다.

**적용하는 3가지 방법**

```html
<!-- 1) 인라인 (지양) -->
<p style="color:red;">글</p>
<!-- 2) 내부 -->
<style> p { color:red; } </style>
<!-- 3) 외부 (권장) -->
<link rel="stylesheet" href="style.css">
```

> **권장** · 별도 `style.css` 파일을 만들고 `<link>`로 연결합니다. 모든 페이지가 같은 스타일을 공유해 관리가 쉽습니다.

---

## 2. CSS 문법 구조 & 선택자 🟦 *(p.72–73)*

CSS 규칙은 **`선택자 { 속성: 값; }`** 형태입니다.

```css
h1 {
  color: #4B52FF;   /* 속성: 값 */
  font-size: 28px;
}
```

**선택자 종류**

```css
p { }        /* 태그 선택자 */
.btn { }     /* 클래스 (.) — 가장 많이 씀, 재사용 */
#top { }     /* 아이디 (#, 페이지에 하나뿐) */
nav a { }    /* 자손 (nav 안의 a) */
```

> **우선순위: 아이디(#) > 클래스(.) > 태그.** 헷갈리면 **클래스를 기본**으로 쓰세요.

---

## 3. 박스 모델 🟦 *(p.74–76)*

화면의 **모든 요소는 사각형 상자**입니다. 안에서 밖으로 `content → padding → border → margin`.

| 겹 | 의미 |
|----|------|
| `content` | 실제 내용(글자·이미지) |
| `padding` | 내용과 테두리 사이 **안쪽** 여백 |
| `border` | 요소의 테두리 선 |
| `margin` | 다른 요소와의 **바깥** 간격 |

```css
.card {
  padding: 16px;          /* 안쪽 사방 */
  margin: 20px auto;      /* 위아래 20, 좌우 auto(가운데 정렬) */
  border: 1px solid #ddd;
}
```

- `margin: 0 auto` = 가로 가운데 정렬. 값은 위·오른쪽·아래·왼쪽(시계방향) 순으로도 줍니다.

**box-sizing** — `width`/`height`에 `padding`·`border`가 더해져 커지는 문제를 막습니다.

```css
* { box-sizing: border-box; }   /* 프로젝트 맨 위에 한 번 */
.box { width: 300px; padding: 20px; }  /* 실제 폭 = 300px 유지 */
```

> 🟨 기본값(`content-box`)에선 width 300 + padding 20 = 실제 340px. `border-box`를 켜면 padding·border를 포함해 300px로 유지돼 레이아웃 계산이 쉬워집니다. **프로젝트 시작 시 습관적으로 넣으세요.**

---

## 4. 꾸미기 — 배경·색·텍스트·단위 🟦 *(p.77–80)*

**배경·테두리·그림자**

```css
.card {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 10px;                       /* 모서리 둥글게 */
  box-shadow: 0 2px 8px rgba(0,0,0,.1);      /* 떠 있는 느낌 */
}
```

**색 지정** — 이름 · HEX(#) · rgb(). 실무에선 HEX를 가장 많이 씁니다.

```css
color: red;                 /* 이름 */
color: #4B52FF;             /* HEX */
background: rgb(75,82,255); /* rgb */
```

> 게시판 팔레트 예: `#4B52FF`(포인트) · `#17181C`(글자) · `#5B6472`(보조) · `#F5F6F8`(배경)

**텍스트 스타일**

```css
body {
  font-size: 16px;
  line-height: 1.6;    /* 줄 간격 — 읽기 편하게 1.5~1.7 */
  font-weight: 400;    /* 400 보통, 700 굵게 */
  text-align: left;
}
```

**단위**

| 단위 | 의미 |
|------|------|
| `px` | 고정 크기. 정확하지만 확대에 안 늘어남 |
| `rem` | 기본 글자 크기의 배수. 접근성에 유리 |
| `%` | 부모 크기의 비율. 유연한 폭에 |
| `vw`/`vh` | 화면 너비/높이의 비율 |

> 입문 권장: 글자·여백은 `px`로 시작하고, 익숙해지면 `rem`·`%`로 유연하게.

**실전 — 게시판 기본 스타일** *(p.81)*

```css
body {
  font-family: sans-serif;
  color: #17181C;
  background: #F5F6F8;
  line-height: 1.6;
}
h1 { color: #4B52FF; font-size: 26px; }
```

---

## 5. 배치 — display & Flexbox 🟦 *(p.82–87)*

**display 값**

| 값 | 의미 |
|----|------|
| `block` | 한 줄 차지 (div, p) |
| `inline` | 글자만큼 (span, a) |
| `inline-block` | 인라인이지만 크기 지정 가능 |
| **`flex`** | 자식을 유연하게 배치 (핵심!) |
| `none` | 화면에서 숨김 |

> 예전엔 요소를 가로로 나란히 두거나 세로 가운데 정렬하기가 까다로웠습니다(float·position 조합). **Flexbox가 이를 한 번에 해결**합니다.

**Flexbox 기본** — 부모에 `display: flex`를 주면 자식(아이템)들이 한 줄로 나란히 놓입니다. 두 개의 축으로 정렬합니다.

- **주축(main, 기본 가로)** → `justify-content`
- **교차축(cross, 세로)** → `align-items`

```css
.container {
  display: flex;
  justify-content: space-between;  /* 주축 정렬 */
  align-items: center;             /* 교차축(세로) 가운데 */
  gap: 12px;                       /* 아이템 간격 (margin 없이 깔끔) */
}
```

`justify-content` 값: `flex-start` / `center` / `flex-end` / `space-between` / `space-around`

**실전 — 헤더를 Flexbox로** *(p.87)*

```css
header {
  display: flex;
  justify-content: space-between;  /* 제목 왼쪽, 버튼 오른쪽 */
  align-items: center;
}
```

> 🟨 이 패턴(로고 왼쪽 · 메뉴 오른쪽)은 거의 모든 웹사이트 헤더에 쓰입니다.

---

## 6. 컴포넌트 스타일링 🟦 *(p.88–92)*

**버튼**

```css
.btn {
  background: #4B52FF; color: #fff;
  padding: 10px 18px; border: none;
  border-radius: 8px; cursor: pointer;
}
.btn:hover { background: #2E34C7; }   /* 마우스 올릴 때 색 변화 */
```

**카드 (상세 게시글)**

```css
.post {
  background:#fff; padding:24px;
  border-radius:12px; margin:20px auto;
  max-width:700px;
  box-shadow:0 2px 10px rgba(0,0,0,.08);
}
```

**목록 표 꾸미기**

```css
table { width:100%; border-collapse:collapse; }  /* 이중 선 제거 */
th { background:#4B52FF; color:#fff; }
th, td { padding:12px; border-bottom:1px solid #eee; }
tr:hover { background:#f2f3ff; }                  /* 올린 줄 강조 */
```

**폼 꾸미기**

```css
label { display:block; margin-top:14px; font-weight:700; }
input, textarea {
  width:100%; padding:10px;
  border:1px solid #ccc; border-radius:6px;
}
```

> `label`을 block으로, `input`을 `width:100%`로 두면 폼이 세로로 가지런해집니다.

**상태와 상호작용** *(p.92)*

```css
.btn { transition: background 0.2s; }  /* 색이 부드럽게 바뀜 */
```

- `:hover` 마우스 올렸을 때 · `:focus` 입력칸을 클릭(포커스)했을 때 · `transition` 변화를 부드럽게.

---

## 7. 반응형 🟦 *(p.93–96)*

화면 크기(PC·태블릿·모바일)에 따라 레이아웃이 알맞게 바뀌는 것이 **반응형**입니다. `head`의 **viewport 메타**가 모바일 대응의 시작입니다.

**미디어쿼리 `@media`** — '특정 화면 크기일 때만' 적용할 스타일을 정합니다.

```css
/* 화면 폭이 600px 이하일 때만 적용 */
@media (max-width: 600px) {
  header { flex-direction: column; }  /* 가로 → 세로로 쌓기 */
  .container { width: 100%; }
}
```

> 보통 데스크톱 스타일을 먼저 쓰고, 좁은 화면용 예외를 `@media`로 추가합니다. Flex 아이템을 모바일에선 `flex-direction: column`으로 세로로 바꿉니다.

**반응형 실전 팁**

- 고정 폭보다 **최대 폭**: `width:700px` 대신 `max-width:700px; width:100%`
- 상대 단위 활용: `%`, `rem`
- 이미지 반응형: `img { max-width:100%; }` 로 넘침 방지
- 개발자도구 기기 모드: F12 → 기기 툴바로 모바일 미리보기

> 🟩 **[2026 최신화]** Flexbox는 1차원(행 또는 열) 배치에 강하고, 2차원(행+열 격자) 레이아웃에는 **CSS Grid**(`display:grid`)가 더 적합합니다. 게시판 카드 갤러리·대시보드 같은 격자 배치는 Grid를 함께 쓰면 편합니다. 또한 미디어쿼리 없이도 `clamp()`, `min()`, `max()`로 유동 크기를 주는 기법이 요즘 널리 쓰입니다.

---

## 8. 품질 — 실수 & 디버깅 🟦 *(p.97–98)*

**자주 하는 CSS 실수**

- ✗ 세미콜론 누락 — 속성 끝 `;` 빼먹으면 다음 줄이 무시됨
- ✗ 선택자 오타 — `.btn`을 `btn`(점 없이)으로 씀
- ✗ 우선순위 혼동 — 안 먹으면 더 구체적인 선택자·순서 확인
- ✗ `box-sizing` 미설정 — width가 padding 때문에 커짐

**CSS 디버깅 (개발자도구)** — 스타일이 안 먹을 땐 F12 → **Elements → Styles 패널**에서 실제 적용된 규칙을 확인합니다. 덮어써져 무시된 속성은 **취소선**으로 표시되고, 값을 바꿔 즉시 실험할 수 있습니다.

---

## 요약 & 실습 🟦 *(p.100)*

- ✓ CSS: `선택자 { 속성:값; }`, 외부 `style.css` 권장
- ✓ 박스모델: content·padding·border·margin (+ `box-sizing: border-box`)
- ✓ 색·글자·단위(px/rem/%)
- ✓ **Flexbox**: `display:flex` + `justify-content`/`align-items`
- ✓ 컴포넌트: 버튼·카드·표·폼
- ✓ 반응형: `@media`로 화면별 스타일

**실습 — [실습 3] 게시판 UI 스타일링**: 공통 `style.css` 작성·연결 → 헤더/네비 Flexbox 배치 → 목록 표·버튼·폼·상세 카드 꾸미기 → 밋밋한 뼈대를 완성 화면으로!

---

## 다음 시간 예고 🟦 *(p.101)*

**모듈 4 — JavaScript 핵심 문법**: 이제 화면에 '동작'을 넣습니다. 변수·함수·조건·반복·배열·객체로 프로그래밍 기초를 다집니다.

---

### 작성 노트

- 본 문서는 원본 PDF **M3 구간(p.68–101, 강의 33장)** 전체를 반영했습니다(사전 로딩으로 누락 없음).
- 모든 CSS 코드는 원본 슬라이드 스니펫을 그대로 옮겼고, 🟩 최신화(Grid·clamp 등)는 원본과 구분해 표기했습니다.
