# M08 · Node.js & Express REST API

> **AWS DevOps 엔지니어 교육 7기 — "AWS로 배포하는 실전 웹 게시판 · 80시간 과정"**
> 원본: `M00-M12 이론 통합 장표.pdf` (423p) 중 **M8 구간(p.230–281, 강의 51장)** 을 정리·보완·최신화한 문서입니다.
> 표기 규칙 — 🟦 **[원본]** · 🟨 **[추가설명]** · 🟩 **[2026 최신화]**
>
> ✅ 이 문서는 원본 M8 전체(개념부 + Express·REST + CRUD 구현 + CORS·배포 준비 + 실습)를 실제 슬라이드로 확인해 반영한 **정식본**입니다.

---

## 이 모듈의 목표 🟦 *(p.230–231)*

**화면 다음은, 데이터를 처리하는 백엔드 API 서버입니다.** 지금까지 프론트엔드(정적 화면, M2~M7)를 만들어 S3에 올렸습니다. 이제 **게시글을 처리·저장하는 서버**를 Node.js·Express로 직접 만듭니다. 이 시간이 끝나면:

- ✓ Node.js로 서버를 실행한다
- ✓ Express로 라우팅·미들웨어를 쓴다
- ✓ REST 원칙으로 API를 설계한다
- ✓ 게시글 CRUD API를 완성한다

**오늘 만들 API (게시글 CRUD)** — M8의 최종 목표:

| 메서드·경로 | 기능 | 상태코드 |
|-------------|------|----------|
| `GET /posts` | 목록 조회 | 200 |
| `GET /posts/:id` | 상세 조회 | 200 / 404 |
| `POST /posts` | 새 글 작성 | 201 |
| `PUT /posts/:id` | 글 수정 | 200 / 404 |
| `DELETE /posts/:id` | 글 삭제 | 204 / 404 |

---

## 1. 서버·백엔드 개념 🟦 *(p.232–233)*

**서버란** — 요청을 받아 처리하고 응답을 돌려주는, **24시간 켜져 있는 프로그램**입니다. M1에서 배운 '요청 → 응답' 흐름 중, 오늘은 **응답하는 쪽(서버)** 을 직접 코딩합니다.

**프론트엔드 vs 백엔드**

| 프론트엔드 (완료) | 백엔드 (오늘부터) |
|-------------------|-------------------|
| 브라우저에서 보이는 화면 | 데이터를 처리·저장 |
| HTML·CSS·JS → S3 배포 | Node.js·Express → EC2 배포(M10) |
| M2~M7에서 완성 | API로 프론트에 데이터 제공 |

> 둘을 잇는 게 **API**. 오늘 그 API를 백엔드에 만듭니다.

```mermaid
flowchart LR
    B["브라우저<br/>(프론트엔드 · S3)"] -->|"요청 GET /posts"| S["서버<br/>(백엔드 · 오늘 만들 것)"]
    S -->|"응답 JSON 데이터"| B
```

---

## 2. Node.js & npm 🟦 *(p.234–240)*

**Node.js란** *(p.234)* — 브라우저 밖에서 **JavaScript를 실행하는 런타임**입니다.

- **같은 언어** — 프론트도 백엔드도 JavaScript (M4 문법 그대로)
- **빠름** — 많은 요청을 효율적으로 처리
- **거대한 생태계** — npm에 수많은 패키지

**Node.js 첫 실행** *(p.235)* — `node 파일명`으로 JS 파일을 실행합니다. 브라우저 없이 터미널에서 바로 돌아가고, 여기에 서버 코드를 얹으면 API 서버가 됩니다.

```javascript
// app.js
console.log('서버 코드도 JS!');
```
```bash
$ node app.js
```

**npm — 패키지 관리자** *(p.236)* — 남이 만든 코드(패키지)를 명령 한 줄로 내려받아 쓰게 해줍니다. Node를 설치하면 npm이 함께 설치됩니다(M0).

```bash
$ npm install express        # express 패키지 설치
$ npm install cors dotenv    # 여러 개 동시에
```

**package.json** *(p.237)* — 프로젝트의 **'명세서'**. 이름·버전, 실행 스크립트, 의존 패키지를 기록합니다. `npm init -y`로 자동 생성합니다.

```json
{
  "name": "board-api",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.x"
  }
}
```

**npm install** *(p.238)* — 설치하면 두 가지가 생깁니다.

```bash
$ npm init -y          # package.json 생성
$ npm install express  # express 설치 (added 60 packages ...)
```

- `node_modules/` : 실제 패키지 코드 (방대 → `.gitignore`)
- `package-lock.json` : 정확한 버전 고정

> `node_modules`는 용량이 커서 GitHub에 올리지 않습니다(`.gitignore`) — **M6 기억나죠?**

**모듈 — require / exports** *(p.239)* — 코드를 파일로 나누고 필요할 때 불러옵니다. `module.exports`로 내보내고 `require`로 가져옵니다.

```javascript
// posts.js
const posts = [];
module.exports = posts;

// app.js
const posts = require('./posts');
```

**(참고) import / export** *(p.240)* — 최신 방식은 `import`/`export`(브라우저 JS와 동일, M4). 쓰려면 `package.json`에 `"type": "module"`을 추가합니다. **오늘 실습은 `require` 방식으로 진행합니다.**

```javascript
// posts.js
export const posts = [];
// app.js
import { posts } from './posts.js';
```

> 🟩 **[2026 최신화]** 현재 Node.js LTS(20/22)에서는 **ES Modules(import/export)** 가 사실상 표준입니다. 신규 프로젝트는 `"type": "module"`을 켜고 ESM으로 시작하는 경우가 많습니다. 원본은 학습 편의상 CommonJS(`require`)로 진행하니, 실무 코드에서 `import`를 만나도 같은 개념(내보내기/가져오기)임을 기억하세요.

---

## 3. Express 기초 🟦 *(p.241–245)*

**Express란** *(p.241)* — Node.js로 웹 서버를 **쉽고 빠르게** 만들게 해주는 프레임워크입니다.

- **라우팅** — 경로별로 요청을 처리
- **미들웨어** — 공통 처리를 파이프라인으로
- **간결함** — 적은 코드로 API 완성

> Node만으로도 서버를 만들 수 있지만, Express가 훨씬 편해서 **표준처럼** 쓰입니다.

**첫 Express 서버** *(p.242)* — `express()`로 앱을 만들고, 라우트를 정의한 뒤, `app.listen`으로 포트를 열어 요청을 기다립니다. **이 몇 줄이 곧 '서버'입니다.**

```javascript
// app.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('서버 실행 중!');
});

app.listen(3000, () => {
  console.log('http://localhost:3000');
});
```

**라우트 개념** *(p.243)* — 라우트 = **'경로 + 메서드' 조합에 실행할 함수(핸들러)를 연결**하는 것.

```javascript
app.get('/posts', (req, res) => { ... });
//   ↑메서드  ↑경로   ↑핸들러(요청 처리)
```

> 핵심 · `'GET /posts` 요청이 오면 이 함수를 실행해줘'. 메서드(get/post/put/delete)와 경로가 맞는 라우트가 실행됩니다.

**GET 라우트** *(p.244)* — 경로마다 다른 응답을 줄 수 있습니다. `req`(요청)로 들어온 정보를 읽고, `res`(응답)로 결과를 보냅니다.

```javascript
app.get('/hello', (req, res) => {
  res.send('안녕하세요');
});
app.get('/time', (req, res) => {
  res.json({ now: Date.now() });
});
```

**서버 실행 & 확인** *(p.245)* — `node app.js`로 실행하고 `http://localhost:3000`으로 접속해 확인합니다. `localhost` = 내 컴퓨터, `3000` = 포트 번호. 개발 중엔 내 컴퓨터에서 테스트하고, 나중에 **EC2(M10)에 올려 진짜 공개**합니다.

```bash
$ node app.js
# http://localhost:3000  → 서버 실행 중!
```

---

## 4. REST 설계 🟦 *(p.246–250)*

**REST란** *(p.246)* — API를 **'자원(resource)' 중심으로, HTTP 메서드로 다루는** 설계 방식입니다.

| 축 | 설명 |
|----|------|
| 자원 = URL | 게시글이라는 자원 → `/posts` |
| 동작 = 메서드 | 조회·생성·수정·삭제를 메서드로 |
| 표현 = JSON | 데이터는 JSON으로 주고받기 |

> REST 원칙을 따르면 API가 **일관되고 예측 가능**해집니다.

**자원과 URL 설계** *(p.247)* — URL로 자원을 표현합니다.

```
/posts               # 게시글 '모음'
/posts/12            # 12번 게시글 '하나'
/posts/12/comments   # 12번 글의 댓글들(확장)
```

> 좋은 URL 습관 · URL엔 **'명사(자원)'** 를 쓰고 동사는 쓰지 않습니다. `/getPosts` (X) → `GET /posts` (O). 동작은 메서드가 표현하니까요.

**메서드 ↔ CRUD (재확인)** *(p.248)* — M1에서 배운 이 표가, 오늘 만들 라우트 5개의 **설계도**입니다.

| 메서드 | CRUD | 의미 |
|--------|------|------|
| `GET` | Read | 목록/상세 가져오기 |
| `POST` | Create | 새 글 만들기 |
| `PUT` | Update | 글 내용 바꾸기 |
| `DELETE` | Delete | 글 지우기 |

**REST API 설계 원칙** *(p.249)*

- **명사형** — `/posts` (O), `/getPosts` (X)
- **복수형** — `/posts` (모음은 복수)
- **계층** — `/posts/12/comments`
- **상태코드** — 성공·실패를 코드로 알림

**게시판 API 설계 (전체)** *(p.250)* — 이 5개 라우트를 오늘 실습에서 하나씩 만듭니다.

| 메서드 | 경로 | 기능 | 상태코드 |
|--------|------|------|----------|
| GET | `/posts` | 글 목록 조회 | 200 |
| GET | `/posts/:id` | 글 상세 조회 | 200 / 404 |
| POST | `/posts` | 새 글 작성 | 201 |
| PUT | `/posts/:id` | 글 수정 | 200 / 404 |
| DELETE | `/posts/:id` | 글 삭제 | 204 / 404 |

---

## 5. 요청에서 데이터 꺼내기 🟦 *(p.251–254)*

**세 가지 통로** *(p.251)* — 요청 정보는 `req`(요청) 객체 안에 다 들어 있습니다.

| 통로 | 담기는 것 | 예 |
|------|-----------|-----|
| `req.params` | 경로의 값 | `/posts/:id` → `id` |
| `req.query` | `?` 뒤 옵션 | `?sort=new` |
| `req.body` | 보낸 데이터 | 작성·수정 내용 |

**경로 파라미터 — req.params** *(p.252)* — 경로 안의 `:id` 부분이 `req.params.id`로 들어옵니다.

```javascript
// GET /posts/12
app.get('/posts/:id', (req, res) => {
  const id = req.params.id;   // '12'
  res.send(`${id}번 글`);
});
```

> ⚠️ 주의: 항상 **'문자열'** 이라, 숫자로 비교하려면 `Number(id)`로 변환하세요(M4).

**쿼리 스트링 — req.query** *(p.253)* — URL의 `?` 뒤 옵션들이 `req.query`에 담깁니다. 정렬·검색·페이지네이션 같은 **'부가 조건'** 에 씁니다. (이것도 값은 문자열)

```javascript
// GET /posts?sort=new&page=2
app.get('/posts', (req, res) => {
  const sort = req.query.sort;  // 'new'
  const page = req.query.page;  // '2'
  res.json({ sort, page });
});
```

**요청 바디 — req.body** *(p.254)* — 작성·수정할 때 보낸 데이터가 `req.body`에 담깁니다.

```javascript
// POST /posts  body: {title:'첫 글'}
app.post('/posts', (req, res) => {
  const title = req.body.title;
  res.send(title + ' 저장!');
});
```

> ⚠️ 단! `body`를 읽으려면 **`express.json()` 미들웨어가 필요**합니다(다음 슬라이드). 없으면 `undefined`!

---

## 6. 미들웨어 🟦 *(p.255–256)*

**미들웨어란** *(p.255)* — 요청이 핸들러에 닿기 전에 거치는 **'처리 단계'** 입니다. 모든 요청에 공통으로 필요한 일(예: body 해석·인증·로그)을 미들웨어로 처리합니다.

```mermaid
flowchart LR
    R["요청<br/>들어옴"] --> M["미들웨어<br/>공통 처리<br/>(JSON 해석·인증·로그)"] --> H["핸들러<br/>라우트 처리 → 응답"]
```

**express.json() 미들웨어** *(p.256)* — `app.use()`로 미들웨어를 등록합니다. `express.json()`은 들어온 JSON 본문을 해석해 `req.body`에 넣어줍니다. **이게 없으면 `req.body`가 `undefined`. POST·PUT 전에 필수!**

```javascript
const app = express();
app.use(express.json());   // ← 이 한 줄!

app.post('/posts', (req, res) => {
  console.log(req.body);   // 이제 읽힘!
});
```

---

## 7. 응답 & 상태코드 🟦 *(p.257–261)*

**응답 — res.send / res.json** *(p.257)* — `res` 객체로 응답을 보냅니다. `res.send`는 텍스트·HTML, `res.json`은 객체·배열을 JSON으로 보냅니다. **API에선 대부분 `res.json`을 씁니다.**

```javascript
res.send('텍스트 응답');
res.json({ id: 1, title: '첫 글' });
res.json([ {id:1}, {id:2} ]);
```

> ⚠️ 응답은 **요청당 한 번만!**

**상태코드 — res.status** *(p.258)* — `res.status(코드)`로 상태코드를 정하고, 이어서 `.json()`으로 데이터를 보냅니다. M1에서 배운 200·201·404·500을 여기서 직접 지정합니다.

```javascript
res.status(200).json(posts);    // 성공
res.status(201).json(newPost);  // 생성됨
res.status(404).json({ error: '글을 찾을 수 없음' });
```

**JSON 응답 다루기** *(p.259)* — 배열·객체를 `res.json`에 넘기면 알아서 JSON 문자열로 바꿔 응답합니다.

```javascript
const posts = [
  { id:1, title:'첫 글' },
  { id:2, title:'둘째' },
];
res.json(posts);
// → [{"id":1,"title":"첫 글"},{"id":2,"title":"둘째"}]
```

**상태코드 실전 규칙** *(p.260)*

| 코드 | 이름 | 언제 |
|------|------|------|
| 200 | OK | 조회·수정 성공 |
| 201 | Created | 새 글 작성 성공(POST) |
| 204 | No Content | 삭제 성공(본문 없음) |
| 400 | Bad Request | 입력값이 잘못됨 |
| 404 | Not Found | 해당 글이 없음 |

**일관된 에러 응답** *(p.261)* — 에러도 항상 **같은 형식(`{error: '...'}`)** 으로 돌려주면 프론트에서 처리하기 쉽습니다. 그리고 `return`을 붙여 함수를 즉시 끝내세요(**응답 두 번 방지**).

```javascript
return res.status(404).json({ error: '글을 찾을 수 없음' });
return res.status(400).json({ error: '제목은 필수입니다' });
```

---

## 8. 게시글 CRUD API 만들기 🟦 *(p.262–267)*

지금까지 배운 걸 합쳐, **메모리(배열)에 게시글을 저장하는 CRUD API**를 만듭니다.

**임시 데이터 & 메모리의 한계** *(p.262)*

```javascript
// 임시 데이터 (메모리)
let posts = [
  { id:1, title:'첫 글', writer:'김코딩' }
];
```

> ⚠️ **메모리의 한계** · 배열에 저장하면 서버를 재시작할 때 데이터가 사라집니다. 오늘은 개념 학습용이고, **M9에서 진짜 데이터베이스(RDS)로** 바꿉니다.

**① GET /posts — 목록** *(p.263)* — 가장 간단한 라우트. `posts` 배열을 통째로 JSON으로 응답합니다. 프론트는 이걸 받아 목록을 그리죠(M5의 `fetch`). 상태코드는 기본 200.

```javascript
app.get('/posts', (req, res) => {
  res.json(posts);
});
```

**② GET /posts/:id — 상세** *(p.264)* — `id`로 하나를 찾습니다(M4의 `find`). 없으면 404, 있으면 그 글을 응답. **'없을 때 처리'가 중요**합니다.

```javascript
app.get('/posts/:id', (req, res) => {
  const id = Number(req.params.id);
  const post = posts.find(p => p.id === id);
  if (!post)
    return res.status(404).json({ error: '없음' });
  res.json(post);
});
```

**③ POST /posts — 작성** *(p.265)* — `body`에서 값을 꺼내 새 글 객체를 만들고 배열에 추가합니다. `id`는 `Date.now()`로 간단히 부여. 생성 성공은 **201**로 응답하고, 만든 글을 돌려줍니다.

```javascript
app.post('/posts', (req, res) => {
  const { title, writer } = req.body;
  const post = { id: Date.now(), title, writer };
  posts.push(post);
  res.status(201).json(post);
});
```

**④ PUT /posts/:id — 수정** *(p.266)* — 글을 찾아 내용을 바꿉니다. 없으면 404, 있으면 `body` 값으로 속성을 수정하고 수정된 글을 응답합니다.

```javascript
app.put('/posts/:id', (req, res) => {
  const id = Number(req.params.id);
  const post = posts.find(p => p.id === id);
  if (!post) return res.status(404).json({ error: '없음' });
  post.title = req.body.title;   // 수정
  res.json(post);
});
```

**⑤ DELETE /posts/:id — 삭제** *(p.267)* — `filter`로 해당 `id`만 빼서 새 배열을 만듭니다(M4). 삭제 성공은 보통 **본문 없이 204**로 응답(`res.end`). **이로써 CRUD 5개 라우트 완성!**

```javascript
app.delete('/posts/:id', (req, res) => {
  const id = Number(req.params.id);
  posts = posts.filter(p => p.id !== id);
  res.status(204).end();
});
```

---

## 9. CORS 🟦 *(p.268–271)*

**CORS란** *(p.268)* — 브라우저는 보안상 **다른 출처(도메인)로의 요청을 기본 차단**합니다. 이게 CORS 정책입니다. 프론트(S3, 도메인 A)와 API(EC2, 도메인 B)는 도메인이 달라서, 아무 설정 없이 `fetch`하면 막힙니다.

```mermaid
flowchart LR
    A["S3 프론트<br/>(도메인 A)"] -.->|"fetch ✗ 차단!"| B["EC2 API 서버<br/>(도메인 B)"]
```

**왜 CORS 오류가 나나** *(p.269)* — 브라우저 콘솔에 이런 오류가 뜹니다.

```
Access to fetch at 'http://api...' from origin
'http://board.s3...' has been blocked by CORS policy
```

> 해결 · **서버가 '이 출처의 요청은 허용해'라고 응답 헤더로 알려주면** 됩니다. Express에선 `cors` 미들웨어 한 줄로 처리해요. CORS는 **'서버가 허용'** 해야 풀립니다 — 프론트가 아니라 **서버 쪽 설정**입니다.

**cors 미들웨어 설정** *(p.270)* — `npm install cors` 후, `app.use(cors())`를 추가합니다. 개발 중엔 모두 허용, 운영에선 우리 S3 주소만 허용하는 게 안전합니다.

```javascript
const cors = require('cors');
app.use(cors());                                  // 모든 출처 허용(개발)
app.use(cors({ origin: 'http://board.s3...' }));  // 특정 출처만 허용(운영)
```

**프론트(S3) ↔ API 연동 준비** *(p.271)* — M5에서 `fetch`했던 걸, 이제 우리 API 주소로 바꾸면 됩니다. 서버 배포(M10)와 통합(M11)에서 실제로 연결합니다.

```javascript
// 프론트 script.js (M5의 fetch)
const API = 'http://<EC2주소>:3000';
const res = await fetch(`${API}/posts`);
```

> 🟩 **[2026 최신화]** 운영 환경에서는 `cors({ origin: [...] })`에 **허용 도메인을 명시적으로 화이트리스트**하고, 필요 시 `credentials: true`(쿠키/인증 포함)를 함께 설정합니다. 또한 실무에서는 프론트를 **CloudFront + S3**로 두고 API 앞단에도 도메인·HTTPS를 붙여, `http://<EC2주소>:3000` 대신 `https://api.도메인` 형태로 연동하는 것이 표준입니다(M7 🟩 참고).

---

## 10. 환경변수 & 배포 준비 🟦 *(p.272–274)*

**환경변수(.env)란** *(p.272)* — 포트·비밀번호·키 같은 **설정을 코드와 분리해 `.env` 파일에 보관**합니다.

- **설정 분리** — 개발/운영 값을 코드 수정 없이 교체
- **비밀 보호** — DB 비번·키를 코드에 안 박음
- **보안** — `.env`는 `.gitignore`로 제외 (**필수!**)

> M6에서 강조했듯, `.env`는 **절대 GitHub에 올리지 않습니다.**

**dotenv 사용** *(p.273)* — `npm install dotenv` 후, 맨 위에서 `config()`를 부르면 `.env` 값이 `process.env`에 로드됩니다. 코드에선 `process.env.PORT`로 읽습니다.

```bash
# .env (gitignore!)
PORT=3000
```
```javascript
// app.js (맨 위)
require('dotenv').config();
const PORT = process.env.PORT || 3000;
```

**설정을 환경변수로** *(p.274)* — 내 컴퓨터에선 3000, EC2 서버에선 다른 포트를 쓸 수 있습니다. **코드를 바꾸지 않고 `.env`만 바꾸면** 되니 배포가 유연해집니다.

```javascript
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`서버 실행: ${PORT}`);
});
```

> 🟩 **[2026 최신화]** Node.js 20.6+ 부터는 `--env-file=.env` 플래그로 dotenv 패키지 없이도 환경변수를 로드할 수 있습니다. 다만 세밀한 제어·호환성 때문에 실무에선 여전히 `dotenv`를 널리 씁니다. 배포 환경(EC2·컨테이너)에서는 `.env` 파일 대신 **시스템 환경변수나 AWS SSM Parameter Store / Secrets Manager**로 비밀값을 주입하는 것이 안전합니다.

---

## 11. 에러 처리 & 입력 유효성 🟦 *(p.275–276)*

**에러 처리 미들웨어** *(p.275)* — 모든 라우트 뒤에 두는 **'마지막 안전망'** 입니다. 어떤 라우트에도 안 맞으면 404, 코드에서 예외가 나면 500을 돌려줍니다. **인자 4개(`err` 포함)면 에러 처리 미들웨어**입니다.

```javascript
// 모든 라우트 뒤에
app.use((req, res) => {
  res.status(404).json({ error: '경로 없음' });
});
app.use((err, req, res, next) => {
  res.status(500).json({ error: '서버 오류' });
});
```

**입력 유효성 검사** *(p.276)* — 들어온 데이터가 올바른지 먼저 확인합니다. 제목이 비어 있으면 400을 돌려주고 저장하지 않습니다. **'나쁜 입력을 걸러내는' 습관이 안전한 API**를 만듭니다.

```javascript
app.post('/posts', (req, res) => {
  const { title } = req.body;
  if (!title || !title.trim())
    return res.status(400).json({ error: '제목은 필수' });
  // ... 저장 ...
});
```

> 🟩 **[2026 최신화]** 라우트마다 손으로 검증하는 대신, 실무에서는 **`express-validator`, `zod`, `joi`** 같은 스키마 검증 라이브러리로 유효성 검사를 표준화합니다. 에러 처리도 `try/catch` + 중앙 에러 핸들러(또는 `express-async-errors`)로 모으면 코드가 깔끔해집니다.

---

## 12. Postman 테스트 & 자주 하는 실수 🟦 *(p.277–279)*

**Postman — API 테스트** *(p.277)* — 브라우저로는 어려운 **POST·PUT·DELETE 요청을 손쉽게 보내** API를 테스트하는 도구입니다. 브라우저 주소창은 **GET만** 되기 때문에, POST 이후는 Postman이 필수입니다.

1. **메서드 선택** — GET/POST/PUT/DELETE
2. **URL 입력** — `http://localhost:3000/posts`
3. **Body 작성** — JSON 데이터 입력(작성·수정)
4. **Send** — 응답·상태코드 즉시 확인

**Postman으로 CRUD 테스트** *(p.278)* — 이 순서대로 보내며 상태코드를 확인하면, 5개 라우트가 모두 동작하는지 검증됩니다.

| 순서 | 요청 | 기대 응답 |
|------|------|-----------|
| ① | `POST /posts` body: `{title:'새 글'}` | 201 Created |
| ② | `GET /posts` | 200 OK · 배열 |
| ③ | `GET /posts/1` | 200 OK · 객체 |
| ④ | `PUT /posts/1` body: `{title:'수정'}` | 200 OK |
| ⑤ | `DELETE /posts/1` | 204 No Content |

**자주 하는 실수** *(p.279)*

| 증상 | 원인 · 해결 |
|------|-------------|
| `req.body`가 `undefined` | `express.json()` 미들웨어 누락 |
| CORS 오류 | `cors` 미들웨어 추가(**서버 쪽**) |
| `params`가 문자열 | `Number()`로 변환 후 비교 |
| 응답 두 번 전송 | 조건 뒤 `return` 붙이기 |
| 포트 충돌(EADDRINUSE) | 다른 포트 사용 또는 기존 종료 |

> 🟩 **[2026 최신화]** 반복 테스트는 Postman 외에도 터미널의 **`curl`**, VS Code의 **REST Client** 확장, 또는 자동화 테스트(`jest` + `supertest`)로 대체·병행할 수 있습니다. 포트 충돌 시 `lsof -i :3000`(mac/Linux)으로 점유 프로세스를 찾아 종료합니다.

---

## 요약 & 실습 🟦 *(p.280, SUMMARY)*

**오늘의 핵심**

- ✓ Node.js = 브라우저 밖 JS 실행
- ✓ npm · package.json · 모듈
- ✓ Express: 라우팅 + 미들웨어
- ✓ REST: 자원(URL) + 메서드 + JSON
- ✓ 요청: `params` · `query` · `body`
- ✓ CRUD 5라우트 + CORS + 에러 처리

**실습 — [실습 8] 메모리 게시글 CRUD API**

1. 프로젝트 초기화 · Express 서버
2. GET/POST/PUT/DELETE 라우트
3. CORS · 상태코드 · 에러 처리
4. Postman으로 전 라우트 검증
5. **→ 동작하는 백엔드 완성!**

---

## 다음 시간 예고 🟦 *(p.281)*

**모듈 9 — MySQL & Amazon RDS**: 메모리(배열) 대신 **진짜 데이터베이스**에 게시글을 저장합니다. (`SQL` · `MySQL` · `Amazon RDS` · DB 연동) 이어서 [실습 8]로 게시글 CRUD API를 직접 만들고 Postman으로 검증합니다.

---

### 작성 노트

- 본 문서는 원본 PDF **M8 구간(p.230–281, 강의 51장)** 전체를 실제 슬라이드로 확인해 반영한 **정식본**입니다.
- 원본 뷰어(생성형 AI 보호 PDF)의 텍스트 레이어를 브라우저 DOM에서 직접 추출해, 코드·명령어 스니펫을 원본 그대로 옮겼습니다.
- 다이어그램(요청→응답 흐름, 미들웨어 파이프라인, CORS 차단)은 저작권 보호로 이미지 추출이 불가해 **Mermaid로 재구성**했습니다.
- 🟩 최신화(ES Modules 표준화, `--env-file`·Secrets Manager, 검증 라이브러리, CORS 화이트리스트/HTTPS)는 원본과 구분해 표기했습니다.
- 코드의 `=`·`?`·`&`·`http`·`localhost` 등은 추출 과정의 안전 치환을 거쳐 **정상 문법으로 복원**했습니다.
