# M05 · DOM·이벤트 & 비동기

> **AWS DevOps 엔지니어 교육 7기 — "AWS로 배포하는 실전 웹 게시판 · 80시간 과정"**
> 원본: `M00-M12 이론 통합 장표.pdf` (423p) 중 **M5 구간(p.146–178, 강의 33장)** 을 정리·보완·최신화한 문서입니다.
> 표기 규칙 — 🟦 **[원본]** · 🟨 **[추가설명]** · 🟩 **[2026 최신화]**

---

## 이 모듈의 목표 🟦 *(p.147)*

지금까지 게시판은 '고정된 화면'이었습니다. 오늘부터는 데이터(배열)를 받아 화면을 자동으로 그리고, 글을 쓰면 목록에 즉시 추가되는 **'살아있는' 게시판**을 만듭니다.

- ✓ JS로 화면 요소를 선택·수정한다
- ✓ 배열을 목록으로 화면에 그린다
- ✓ 클릭·제출 이벤트에 반응한다
- ✓ fetch로 데이터를 불러온다(비동기)

> → M4에서 만든 `posts` 배열이 드디어 화면에 나타납니다.

---

## 1. DOM & 요소 선택 🟦 *(p.148–150)*

**DOM** = 브라우저가 HTML을 '나무(트리)' 구조로 만든 것. JS가 이 트리에서 요소를 '찾아' 내용을 바꾸거나 새 요소를 '추가'합니다.

```
<body>          →   body
  <h1>게시판</h1>       ├ h1 (게시판)
  <ul>                 └ ul
    <li>첫 글</li>          └ li (첫 글)
  </ul>
</body>
```

**요소 선택 — querySelector** (M3의 CSS 선택자를 그대로 사용)

```js
document.querySelector('h1')      // 조건에 맞는 첫 요소 하나
document.querySelector('.btn')    // 첫 .btn
document.querySelector('#list')   // id=list
document.querySelectorAll('li')   // 맞는 모든 요소(목록) → forEach로 순회
```

| 방법 | 용도 |
|------|------|
| `querySelector('.x')` | 클래스/아이디/태그 — 가장 유연 (권장) |
| `querySelectorAll('li')` | 여러 개 → forEach로 순회 |
| `getElementById('x')` | 아이디 전용 (# 없이 이름만) |
| `요소.querySelector()` | 특정 요소 '안'에서만 찾기 |

> 입문 단계에선 `querySelector` / `querySelectorAll` 두 개면 충분합니다.

---

## 2. 요소 조작 🟦 *(p.151–155)*

선택한 요소로 할 수 있는 것: `textContent`(글자), `value`(입력칸 값), `style`(스타일), `classList`(클래스).

**내용 바꾸기 — textContent vs innerHTML**

```js
const el = document.querySelector('#msg');
el.textContent = '안녕하세요';    // 글자 그대로 (안전)
el.innerHTML = '<b>굵게</b>';     // HTML 해석 (사용자 입력 넣으면 보안 위험)
```

> 🟨 입문 단계엔 `textContent`를 기본으로. `innerHTML`에 사용자 입력을 그대로 넣으면 **XSS 보안 위험**(M11에서 다룸).

**요소 만들기 — createElement** (3단계: 만들기 → 채우기 → 붙이기)

```js
const li = document.createElement('li');   // 1) 만든다
li.textContent = '새 글';                   // 2) 내용을 채운다
const list = document.querySelector('#list');
list.appendChild(li);                       // 3) 부모에 붙인다 → 화면에 추가!
```

**요소 삭제 — remove** / **클래스·스타일 — classList**

```js
document.querySelector('#post3').remove();  // 화면에서 제거 (게시글 삭제)

el.classList.add('active');     // 추가
el.classList.remove('active');  // 제거
el.classList.toggle('open');    // 있으면 빼고 없으면 넣기
el.style.color = 'red';         // 직접 스타일
```

> 🟨 스타일은 CSS(class)에 두고, JS에선 `classList`로 클래스만 붙였다 뗐다 하는 게 깔끔합니다.

**실전 — 배열을 목록으로 렌더링** *(p.156)*

```js
const posts = ['첫 글','둘째','셋째'];
const list = document.querySelector('#list');
posts.forEach(title => {
  const li = document.createElement('li');
  li.textContent = title;
  list.appendChild(li);
});
// → 배열이 화면 목록으로!
```

---

## 3. 이벤트 🟦 *(p.157–161)*

클릭·입력·제출 같은 사용자 행동이 '이벤트'입니다. **'무슨 행동이 일어나면 → 무슨 코드 실행'** 이 핵심. (click, submit, input, mouseover…)

**addEventListener**

```js
const btn = document.querySelector('#save');
btn.addEventListener('click', () => {
  console.log('버튼이 눌렸다!');
});
```

**이벤트 객체 — event.target**

```js
btn.addEventListener('click', (event) => {
  console.log(event.target);  // 실제로 클릭된 요소
  console.log(event.type);    // 'click'
  // event.preventDefault()   // 기본동작 막기
});
```

**여러 요소에 이벤트** — `querySelectorAll` + `forEach`로 각각 등록.

```js
document.querySelectorAll('li').forEach(li => {
  li.addEventListener('click', () => console.log(li.textContent + ' 클릭!'));
});
```

---

## 4. 폼 다루기 🟦 *(p.162–165)*

**submit 이벤트는 버튼이 아니라 `form`에** 답니다(등록 버튼·Enter 모두 동작).

```js
const form = document.querySelector('form');
form.addEventListener('submit', (e) => {
  e.preventDefault();   // ← 이거 없으면 화면이 새로고침됨!
  // ... 입력값 처리 ...
});
```

> ⚠️ **preventDefault** — 폼은 제출되면 기본적으로 페이지를 새로고침합니다. JS로 처리하기 전에 화면이 리셋되므로 반드시 막아야 합니다.

**입력값 읽기 — input.value** (항상 문자열!)

```js
const title = document.querySelector('#title').value;  // 입력한 값
document.querySelector('#title').value = '';           // 입력칸 비우기
```

**실전 — 폼 제출 → 새 글 추가** (실습의 하이라이트)

```js
form.addEventListener('submit', (e) => {
  e.preventDefault();
  const title = document.querySelector('#title').value;
  posts.push({ title });   // 배열에 추가
  renderList();            // 목록 다시 그리기
  e.target.reset();        // 폼 비우기
});
```

> 핵심 패턴: **입력값 읽기 → 배열에 추가 → 다시 렌더 → 폼 리셋**.

---

## 5. 비동기 (async) 🟦 *(p.166–170)*

| 동기(synchronous) | 비동기(asynchronous) |
|-------------------|----------------------|
| 한 줄 끝나야 다음 줄 | 오래 걸리는 일은 맡겨두고 |
| 줄 서서 차례로 | 다음 코드를 먼저 진행 |
| 중간에 오래 걸리면 멈춤 | 끝나면 그때 결과 처리 |

> 서버에서 데이터를 받는 데 1초가 걸린다면, 동기면 그동안 화면 전체가 얼어붙습니다. 비동기면 요청을 맡겨두고 화면은 계속 움직이다 데이터가 도착하면 그때 그립니다.

**콜백 → Promise → async/await** 순으로 발전. 우리는 가장 읽기 쉬운 **async/await**를 씁니다.

```js
async function load() {
  console.log('요청 시작');
  const res = await fetch('/data.json');
  const data = await res.json();
  console.log('도착!', data);
}
```

- `async`: 이 함수는 비동기다(선언)
- `await`: 결과가 올 때까지 '기다렸다가' 다음 줄로. (`await`는 `async` 함수 안에서만)

**에러 처리 — try / catch** (네트워크는 언제든 실패 가능)

```js
try {
  const res = await fetch('/data.json');
  const data = await res.json();
} catch (err) {
  console.log('불러오기 실패:', err);
}
```

---

## 6. fetch — 데이터 가져오기 🟦 *(p.171–175)*

`fetch`는 브라우저가 서버(또는 파일)에 데이터를 요청하는 명령입니다(M1의 '요청'). 실습에선 로컬 mock JSON을 fetch해 연습하고, **M8부터 진짜 서버**를 씁니다.

```js
async function loadPosts() {
  const res = await fetch('posts.json');   // 1) 응답을 기다림
  const posts = await res.json();          // 2) 응답을 JS 데이터로 변환
  console.log(posts);                      // 배열!
}
```

**받은 데이터 화면에 그리기** — fetch(데이터) + forEach·createElement(렌더링)의 결합

```js
async function loadPosts() {
  try {
    const res = await fetch('posts.json');
    const posts = await res.json();
    posts.forEach(post => {
      const li = document.createElement('li');
      li.textContent = post.title;
      list.appendChild(li);
    });
  } catch (err) {
    list.textContent = '불러오기 실패';   // 사용자 배려
  }
}
```

> 데이터가 안 올 수도 있으니, 빈 화면 대신 '불러오기 실패' 안내를 보여주면 훨씬 친절한 앱이 됩니다.

---

## 7. 전체 흐름 & 품질 🟦 *(p.176–177)*

**전체 흐름 한눈에**

1. `fetch`로 데이터 불러오기 (비동기 요청 → JSON)
2. `forEach`로 목록 렌더링 (`createElement`·`appendChild`)
3. 글쓰기 폼 `submit` (`preventDefault` + 배열 추가)
4. 이벤트로 상호작용 (클릭·추가·삭제 즉시 반영)

**자주 하는 실수**

- ✗ 요소가 null — script를 head에 둠 → `</body>` 직전으로
- ✗ 폼이 새로고침됨 — `e.preventDefault()` 누락
- ✗ await 오류 — `async` 함수 밖에서 `await` 사용
- ✗ 숫자 계산이 이상 — `input.value`는 문자열 → `Number()`
- ✗ 목록이 안 지워짐 — 다시 그릴 때 기존 내용 비우기(`innerHTML=''`)

---

## 요약 & 실습 🟦 *(p.178)*

- ✓ DOM: `querySelector`로 요소 선택
- ✓ 렌더링: `createElement` + `appendChild`
- ✓ 이벤트: `addEventListener`(click/submit)
- ✓ 폼: `preventDefault` + `input.value`
- ✓ 비동기: `async/await`, `try/catch`
- ✓ 데이터: `fetch` → `res.json()` → 렌더

**실습 — [실습 5] 동적 게시판 프론트**: 배열 → 목록 자동 렌더링 → 글쓰기 폼 → 목록에 즉시 추가 → 글 클릭 이벤트·fetch(mock) → '살아있는' 게시판 완성!

> 🟩 **[2026 최신화]** 목록을 다시 그릴 때 매번 `createElement`로 쌓기보다, 템플릿 문자열 + `innerHTML`(신뢰 데이터에 한함) 또는 최신 브라우저의 선언적 렌더링 패턴을 쓰기도 합니다. 규모가 커지면 React·Vue 같은 프레임워크가 이 "데이터→화면" 반복을 자동화합니다. `fetch`의 응답은 `res.ok`(상태코드 200~299 확인) 검사를 곁들이면 더 견고합니다.

---

## 다음 시간 예고 🟦 *(p.179, NEXT)*

**모듈 6 — Git & GitHub**: 지금까지 만든 코드를 안전하게 저장·관리하고 온라인에 올립니다. 키워드: 버전관리 · commit · branch · GitHub.

---

### 작성 노트

- 본 문서는 원본 PDF **M5 구간(p.146–178, 강의 33장)** 전체를 반영했습니다(사전 로딩으로 누락 없음).
- 모든 코드는 원본 슬라이드 스니펫을 그대로 옮겼고, 🟩 최신화(res.ok·프레임워크 등)는 원본과 구분해 표기했습니다.
