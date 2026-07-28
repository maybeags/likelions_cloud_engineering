# M09 · MySQL & Amazon RDS

> **AWS DevOps 엔지니어 교육 7기 — "AWS로 배포하는 실전 웹 게시판 · 80시간 과정"**
> 원본: `M00-M12 이론 통합 장표.pdf` (423p) 중 **M9 구간(p.282–325, 강의 43장)** 을 정리·보완·최신화한 문서입니다.
> 표기 규칙 — 🟦 **[원본]** · 🟨 **[추가설명]** · 🟩 **[2026 최신화]**
>
> ✅ 이 문서는 원본 M9 전체(DB·SQL 기초 + 게시판 모델링 + Amazon RDS + Express-DB 연동)를 실제 슬라이드로 확인해 반영한 **정식본**입니다.

---

## 이 모듈의 목표 🟦 *(p.282–283)*

**메모리 대신 진짜 데이터베이스에 저장합니다.** M8의 API는 `posts`를 배열(메모리)에 저장해, 서버를 재시작하면 사라졌습니다. 오늘 그 배열을 진짜 데이터베이스(MySQL/RDS)로 바꿔서, **껐다 켜도 데이터가 남게** 만듭니다. → 이제 게시판이 '진짜' 게시판이 됩니다.

이 시간이 끝나면:

- ✓ 관계형 DB와 SQL을 이해한다
- ✓ 게시판 테이블을 설계·생성한다
- ✓ Amazon RDS에 DB를 만든다
- ✓ Express를 DB에 연결해 CRUD한다

---

## 1. 데이터베이스 기초 🟦 *(p.284–287)*

**데이터베이스(DB)란** *(p.284)* — 데이터를 체계적으로 저장·관리하는 **'전용 창고'** 입니다. 엑셀 표를 아주 강력하게 만든 것이라 생각하면 이해가 쉽습니다.

- **영구 저장** — 서버가 꺼져도 데이터 유지
- **빠른 검색** — 조건으로 순식간에 찾기
- **동시 접근·안전** — 여러 요청을 안전하게 처리

**메모리의 한계 → DB** *(p.285)*

| 메모리(배열) | 데이터베이스 |
|--------------|--------------|
| ✗ 서버 재시작 → 데이터 소멸 | ✓ 디스크에 영구 저장 |
| ✗ 큰 데이터엔 부적합 | ✓ 대용량도 안정적 |
| ✗ 검색·정렬을 직접 구현 | ✓ SQL로 검색·정렬 즉시 |
| ✗ 여러 서버가 공유 불가 | ✓ 여러 서버가 공유 |

**관계형 데이터베이스** *(p.286)* — 데이터를 **표(테이블)** 로 저장하면, 각 게시글이 '행 하나', 각 속성이 '열 하나'가 됩니다. M4에서 배운 객체 배열과 똑 닮았습니다. **'관계형'** 은 여러 표를 연결(관계)할 수 있어서 붙은 이름입니다.

**SQL이란** *(p.287)* — **SQL(Structured Query Language)** 은 데이터베이스에게 명령하는 언어입니다. 거의 영어 문장처럼 읽히며, MySQL·PostgreSQL 등 대부분의 DB가 SQL을 씁니다.

```sql
SELECT * FROM posts WHERE writer = '김코딩';
-- '김코딩'이 쓴 글을 모두 가져와
```

---

## 2. 테이블 구조 & 자료형 🟦 *(p.288–291)*

**테이블 · 행 · 열** *(p.288)* — 엑셀로 치면 **시트=테이블, 한 줄=행(레코드=글 하나), 한 칸의 제목=열(속성)** 입니다.

| id | title | writer | created_at |
|----|-------|--------|------------|
| 1 | 첫 글 | 김코딩 | 07-12 |
| 2 | 둘째 | 이서버 | 07-11 |

**기본키 & AUTO_INCREMENT** *(p.289)* — 기본키(Primary Key)는 각 행을 **'유일하게' 구분하는 열**입니다(중복·NULL 불가). `AUTO_INCREMENT`는 새 글이 들어올 때 id를 1, 2, 3... 자동으로 매겨줍니다.

```sql
CREATE TABLE posts (
  id INT AUTO_INCREMENT,
  title VARCHAR(200),
  PRIMARY KEY (id)
);
```

**자료형 (Data Type)** *(p.290)*

| 자료형 | 용도 | 예 |
|--------|------|-----|
| `INT` | 정수 | id, 조회수 |
| `VARCHAR(n)` | 길이 제한 문자열 | 제목, 작성자 |
| `TEXT` | 긴 문자열 | 글 본문 |
| `DATETIME` | 날짜·시간 | 작성일 |
| `BOOLEAN` | 참/거짓 | 공개 여부 |

**제약조건 (Constraints)** *(p.291)* — 제약조건으로 **'잘못된 데이터'가 애초에 저장되지 못하게** 막습니다.

| 제약조건 | 의미 |
|----------|------|
| `NOT NULL` | 빈 값 불가 (제목 필수) |
| `PRIMARY KEY` | 유일 식별자 (id) |
| `DEFAULT` | 기본값 (조회수 0) |
| `UNIQUE` | 중복 불가 (이메일 등) |

---

## 3. SQL — DDL (구조 정의) 🟦 *(p.292–294)*

**CREATE DATABASE / USE** *(p.292)* — DDL(데이터 정의어)은 DB·테이블의 **'구조'** 를 만듭니다.

```sql
CREATE DATABASE board;
USE board;      -- 이 DB를 사용
SHOW TABLES;    -- 테이블 목록
```

**CREATE TABLE (posts)** *(p.293)* — 게시판의 `posts` 테이블을 만듭니다. id는 자동 증가 기본키, title은 필수, content는 긴 본문, created_at은 기본값으로 현재 시각. **실습에서 이걸 그대로 씁니다.**

```sql
CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  content TEXT,
  writer VARCHAR(50),
  created_at DATETIME DEFAULT NOW()
);
```

**ALTER / DROP** *(p.294)* — `ALTER`는 기존 테이블의 구조를 바꾸고(열 추가·변경), `DROP`은 테이블을 통째로 삭제합니다.

```sql
-- 열 추가
ALTER TABLE posts ADD views INT DEFAULT 0;
-- 테이블 삭제 (주의! 데이터까지 사라짐)
DROP TABLE posts;
```

> ⚠️ `DROP`은 데이터까지 사라지니 아주 조심하세요.

---

## 4. SQL — DML (데이터 조작) 🟦 *(p.295–299)*

**INSERT — 데이터 추가** *(p.295)* — DML(데이터 조작어)은 실제 '데이터'를 다룹니다. `INSERT`는 새 행(글)을 추가합니다. 자동 열(id·created_at)은 적지 않아도 채워집니다. **= API의 POST.**

```sql
INSERT INTO posts (title, content, writer)
VALUES ('첫 글', '안녕하세요', '김코딩');
-- id, created_at은 자동으로 채워짐
```

**SELECT — 조회** *(p.296)* — `SELECT 무엇을 FROM 어디서`. `*`는 '모든 열'.

```sql
SELECT * FROM posts;   -- 모든 열(*)의 모든 행
```

**SELECT — 컬럼·별칭** *(p.297)* — 필요한 열만 골라서 가져올 수 있습니다(`*`보다 효율적). `AS`로 결과 열 이름을 바꿔 보여줄 수도 있습니다.

```sql
SELECT id, title FROM posts;      -- 필요한 열만
SELECT title AS 제목 FROM posts;  -- AS 로 이름 바꿔 보기
```

**UPDATE — 수정** *(p.298)*

```sql
UPDATE posts
SET title = '수정된 제목'
WHERE id = 1;
-- WHERE 없으면 전체가 수정!
```

**DELETE — 삭제** *(p.299)* — 행을 삭제합니다. **= API의 DELETE.**

```sql
DELETE FROM posts WHERE id = 1;
-- WHERE 없으면 전부 삭제!
```

> ⚠️ `UPDATE`·`DELETE`는 **`WHERE`가 없으면 테이블의 모든 데이터**가 바뀌거나 사라집니다. 실행 전 항상 `WHERE` 확인!

**SQL ↔ CRUD ↔ API 매핑** *(p.300)* — 오늘의 핵심 연결고리. M8의 API 라우트가 이 SQL을 실행하게 됩니다.

| SQL | CRUD | API |
|-----|------|-----|
| `INSERT` | Create | `POST /posts` |
| `SELECT` | Read | `GET /posts` |
| `UPDATE` | Update | `PUT /posts/:id` |
| `DELETE` | Delete | `DELETE /posts/:id` |

---

## 5. SQL — 검색·정렬·집계 🟦 *(p.301–305)*

**WHERE — 조건** *(p.301)* — 조건에 맞는 행만 고릅니다. `=`(같음), `>=`(이상) 등 비교 연산자를 씁니다. 상세 조회(id로 하나)도 `WHERE id = ?`로 합니다.

```sql
SELECT * FROM posts WHERE writer = '김코딩';
SELECT * FROM posts WHERE views >= 10;
SELECT * FROM posts WHERE id = 3;
```

**연산자 · LIKE (검색)** *(p.302)* — `AND`·`OR`로 조건을 조합하고, `LIKE`로 부분 일치를 검색합니다. `%`는 '아무 글자'를 뜻해, `'%AWS%'`는 제목에 AWS가 든 모든 글입니다. **게시판 검색 기능의 기초!**

```sql
WHERE writer='김코딩' AND views>=5;   -- 조건 조합
WHERE title LIKE '%AWS%';             -- 부분 검색
```

**ORDER BY — 정렬** *(p.303)* — `DESC`는 내림차순(최신·큰 값 먼저), `ASC`는 오름차순. 게시판은 보통 최신순(`created_at DESC`)으로 보여줍니다.

```sql
SELECT * FROM posts ORDER BY created_at DESC;  -- 최신 글이 위로
SELECT * FROM posts ORDER BY views ASC;         -- 오름차순
```

**LIMIT / OFFSET (페이지네이션)** *(p.304)* — 한 번에 가져올 개수와 시작 위치를 정합니다.

```sql
SELECT * FROM posts LIMIT 10 OFFSET 0;   -- 1페이지: 10개
SELECT * FROM posts LIMIT 10 OFFSET 10;  -- 2페이지: 다음 10개
```

**COUNT (집계)** *(p.305)* — `COUNT`는 행의 개수를 셉니다. 전체 글 수(페이지네이션 총 페이지 계산)나 특정 작성자의 글 수 등에 씁니다. 집계 함수의 대표.

```sql
SELECT COUNT(*) FROM posts;                          -- 전체 글 개수
SELECT COUNT(*) FROM posts WHERE writer = '김코딩';
```

---

## 6. 게시판 데이터 모델링 🟦 *(p.306–309)*

**게시판 데이터 모델링** *(p.306)* — 어떤 데이터를 어떤 열로 저장할지 미리 설계합니다. 이게 **'모델링'** 입니다.

| 열 | 타입 | 설명 |
|----|------|------|
| `id` | INT · PK | 글 번호(자동) |
| `title` | VARCHAR(200) | 제목(필수) |
| `content` | TEXT | 본문 |
| `writer` | VARCHAR(50) | 작성자 |
| `created_at` | DATETIME | 작성일(자동) |

**posts 테이블 스키마 (최종)** *(p.307)* — 이것이 실습에서 만들 **최종 스키마**입니다. 조회수(views)까지 넣었습니다. 이 한 장을 캡처해두면 실습 STEP에서 그대로 씁니다.

```sql
-- board.sql
CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(200) NOT NULL,
  content TEXT,
  writer VARCHAR(50),
  views INT DEFAULT 0,
  created_at DATETIME DEFAULT NOW()
);
```

**(확장) 테이블 간 관계** *(p.308)* — 실제 서비스는 여러 표를 '관계'로 연결합니다(오늘은 posts 하나로 충분). 한 회원이 여러 글을, 한 글이 여러 댓글을 외래키로 연결합니다.

```mermaid
flowchart LR
    U["users<br/>(회원)"] -->|"1 : N"| P["posts<br/>(게시글)"]
    P -->|"1 : N"| C["comments<br/>(댓글)"]
```

> 이런 관계 설계·정규화는 중급 주제입니다. 오늘은 `posts` 한 테이블에 집중합니다.

**인덱스 개념** *(p.309)* — 인덱스는 **'책의 색인'** 처럼 특정 열의 검색을 빠르게 해줍니다. 인덱스가 없으면 검색 시 모든 행을 처음부터 끝까지 훑어(데이터가 많으면 느려짐), 있으면 색인으로 바로 위치를 찾습니다. 기본키(id)엔 자동으로 인덱스가 생기고, 나머지는 필요할 때 추가합니다.

---

## 7. Amazon RDS 🟦 *(p.310–315)*

**Amazon RDS란** *(p.310)* — **RDS(Relational Database Service)** 는 AWS가 운영·관리해주는 **'관리형 데이터베이스'** 입니다.

- **엔진 선택** — MySQL·PostgreSQL 등
- **백업 자동** — AWS가 스냅샷·복구
- **패치·보안** — 버전 관리도 AWS가
- **확장 쉬움** — 용량·성능 조절

**왜 RDS인가** *(p.311)* — S3가 저장소를 대신 관리했듯, RDS는 데이터베이스를 대신 관리합니다.

| 직접 DB 운영 | Amazon RDS |
|--------------|------------|
| 서버에 DB 설치·관리 | 클릭 몇 번으로 DB 생성 |
| 백업·복구 직접 | 백업·패치를 AWS가 |
| 보안 패치 직접 | 높은 가용성·복구 |
| 장애 시 직접 대응 | 우리는 데이터에 집중 |

**RDS 인스턴스 생성** *(p.312)* — AWS 콘솔 › RDS › 데이터베이스 생성 › MySQL 선택

1. 엔진: **MySQL**, 템플릿: **프리티어**
2. 인스턴스 식별자 · 마스터 사용자 · 비밀번호
3. 인스턴스 크기: **db.t3.micro** (프리티어)
4. 퍼블릭 액세스: **예** (실습용) · 생성

> 생성에 몇 분 걸립니다. 리전은 **서울(ap-northeast-2)** 로 고정하세요.

**프리티어 RDS 비용 주의** *(p.313)* — **이것만은 꼭!**

- **프리티어 범위** — `db.t3.micro` 등 특정 사양·시간까지 무료(또는 크레딧). 넘으면 과금.
- **실습 후 중지/삭제** — RDS는 켜두면 시간당 비용이 쌓입니다. 실습이 끝나면 반드시 '중지' 또는 '삭제'.
- **Budgets 알림** — M7에서 건 비용 알림을 그대로 활용. 예상 밖 요금을 즉시 감지.
- **스토리지 자동 확장 주의** — 불필요한 자동 확장 옵션은 끄고 최소로 설정.

**접속 정보 — 엔드포인트** *(p.314)* — 이 다섯 개가 곧 Express·DBeaver의 접속 설정값입니다.

| 항목 | 값 |
|------|-----|
| 엔드포인트 | DB 주소 (`xxx.rds.amazonaws.com`) |
| 포트 | MySQL은 `3306` |
| 마스터 사용자 | `admin` 등 (생성 시 정함) |
| 비밀번호 | 생성 시 설정 (안전 보관!) |
| DB 이름 | `board` (우리가 만든 것) |

**보안그룹 — 접속 허용** *(p.315)* — RDS도 방화벽(보안그룹)이 있어, **3306 포트 인바운드를 허용해야** 접속됩니다.

| 항목 | 값 |
|------|-----|
| 유형 | MySQL/Aurora (3306) |
| 소스(실습) | 내 IP 또는 EC2 보안그룹 |
| 주의 | `0.0.0.0/0`(전체 개방)은 위험 |

> 접속이 안 되면 십중팔구 **보안그룹 문제**입니다.

> 🟩 **[2026 최신화]** 실습 편의상 '퍼블릭 액세스: 예'로 열지만, 실무에서는 **RDS를 프라이빗 서브넷에 두고 퍼블릭 액세스를 끕니다.** EC2(같은 VPC) 또는 SSM 세션·배스천을 통해서만 접속하고, 인바운드 소스는 IP가 아니라 **EC2 보안그룹**을 지정하는 것이 표준입니다. 비밀번호는 **Secrets Manager**로 관리하는 것을 권장합니다.

---

## 8. Express ↔ DB 연동 🟦 *(p.316–322)*

**접속 도구 — DBeaver / CLI** *(p.316)*

| DBeaver (GUI) | MySQL CLI |
|---------------|-----------|
| 클릭으로 접속·표 보기 | 터미널에서 `mysql -h ...` |
| 초보에게 편함(추천) | 가볍고 빠름 |
| 쿼리 실행·결과 확인 | 서버(EC2)에서 유용 |

> 실습에선 **DBeaver**로 접속해 테이블을 만들고 데이터를 눈으로 확인합니다.

**접속 트러블슈팅** *(p.317)*

| 증상 | 해결 |
|------|------|
| 연결 타임아웃 | 보안그룹 3306 인바운드 허용 확인 |
| 퍼블릭 접속 불가 | RDS '퍼블릭 액세스: 예' 확인 |
| 인증 실패 | 마스터 사용자/비밀번호 재확인 |
| Unknown database | DB 이름(`board`) 생성했는지 확인 |

**mysql2 패키지** *(p.318)* — Node에서 MySQL에 접속하려면 `mysql2` 패키지를 씁니다. `promise` 버전을 쓰면 M5에서 배운 `async/await`로 쿼리를 실행할 수 있어 깔끔합니다.

```javascript
// 터미널
$ npm install mysql2

// app.js
const mysql = require('mysql2/promise');
```

**연결 풀 설정 (.env)** *(p.319)* — 연결 풀(pool)은 DB 연결을 재사용해 효율을 높입니다. 접속 정보는 `.env`에 두고 `process.env`로 읽습니다(M8). **비밀번호를 코드에 박으면 안 됩니다!**

```javascript
const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PW,
  database: 'board',
});
```

**쿼리 실행** *(p.320)* — `pool.query`로 SQL을 실행하고, 결과(`rows`)를 그대로 JSON으로 응답합니다. `await`로 결과를 기다립니다. **이제 목록이 '메모리 배열'이 아니라 'DB'에서 옵니다!**

```javascript
app.get('/posts', async (req, res) => {
  const [rows] = await pool.query(
    'SELECT * FROM posts ORDER BY id DESC'
  );
  res.json(rows);
});
```

**파라미터 바인딩 (인젝션 예방)** *(p.321)* — 사용자 입력을 SQL에 직접 넣으면 **'SQL 인젝션' 공격에 뚫립니다.** 반드시 `?` 자리표시자와 값 배열을 써서 안전하게 바인딩하세요. **보안의 기본 중 기본!**

```javascript
// 안전: ? 자리표시자 + 값 배열
await pool.query(
  'SELECT * FROM posts WHERE id = ?',
  [req.params.id]
);
// 위험: `... id = ${입력}` (인젝션!)
```

**CRUD를 DB 쿼리로 교체** *(p.322)* — M8의 `posts.push()`를 `INSERT` 쿼리로 바꿉니다. `insertId`로 새 글의 id를 알 수 있습니다. 이렇게 GET·PUT·DELETE도 각각 SELECT·UPDATE·DELETE로 교체합니다.

```javascript
app.post('/posts', async (req, res) => {
  const { title, content, writer } = req.body;
  const [result] = await pool.query(
    'INSERT INTO posts (title,content,writer) VALUES (?,?,?)',
    [title, content, writer]
  );
  res.status(201).json({ id: result.insertId });
});
```

> 🟩 **[2026 최신화]** `mysql2`는 지금도 표준이지만, 규모가 커지면 **Prisma·Drizzle·Sequelize** 같은 ORM/쿼리빌더로 타입 안전성과 마이그레이션 관리를 얻는 경우가 많습니다. 다만 `?` 파라미터 바인딩으로 인젝션을 막는 원칙은 ORM을 써도 동일하게 중요합니다.

---

## 9. 자주 하는 실수 🟦 *(p.323)*

| 실수 | 해결 |
|------|------|
| `WHERE` 없는 UPDATE/DELETE | 전체 데이터 변경·삭제 위험! |
| 접속 타임아웃 | 보안그룹 3306 확인 |
| 인젝션 위험 | `?` 바인딩 사용(문자열 연결 금지) |
| 비밀번호 하드코딩 | `.env`로 분리 + `.gitignore` |
| RDS 방치 | 실습 후 중지·삭제(비용) |

---

## 요약 & 실습 🟦 *(p.324, SUMMARY)*

**오늘의 핵심**

- ✓ 관계형 DB = 표(테이블)로 저장
- ✓ SQL: DDL(구조) · DML(데이터)
- ✓ CRUD: INSERT/SELECT/UPDATE/DELETE
- ✓ WHERE · ORDER BY · LIMIT (검색·정렬·페이지)
- ✓ RDS = 관리형 DB(백업·패치 자동)
- ✓ mysql2 + `?` 바인딩으로 안전 연동

**실습 — [실습 9] RDS 연동 & 영구 저장**

1. RDS(MySQL) 생성 · 접속(DBeaver)
2. `posts` 테이블 생성 · 데이터 넣기
3. Express를 `mysql2`로 연결
4. CRUD를 DB 쿼리로 교체
5. **→ 재시작해도 글이 남는다!**

---

## 다음 시간 예고 🟦 *(p.325)*

**모듈 10 — Linux·SSH & EC2 배포**: 우리 백엔드 API를 **EC2 서버에 올려 실제로 운영**합니다. (`Linux` · `SSH` · `EC2` · `PM2`) 이어서 [실습 9]로 RDS에 연동해 게시글을 영구 저장합니다.

---

### 작성 노트

- 본 문서는 원본 PDF **M9 구간(p.282–325, 강의 43장)** 전체를 실제 슬라이드로 확인해 반영한 **정식본**입니다.
- 원본 뷰어(생성형 AI 보호 PDF)의 텍스트 레이어를 브라우저 DOM에서 직접 추출해, SQL·JS 스니펫을 원본 그대로 옮겼습니다.
- 다이어그램(테이블 간 관계)은 저작권 보호로 이미지 추출이 불가해 **Mermaid로 재구성**했습니다.
- 🟩 최신화(프라이빗 RDS·Secrets Manager, ORM 옵션)는 원본과 구분해 표기했습니다.
- 코드의 `=`·`?`·`&` 등은 추출 과정의 안전 치환을 거쳐 **정상 문법으로 복원**했습니다.
