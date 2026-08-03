# CI 기초와 GitLab CI 파이프라인

> **AWS - DevOps 엔지니어 교육 7기 양성과정** · 09. Github, ArgoCD, Helm, AIOps
> 원본: `#강의 수업 자료/#09.Github, ArgoCD, Helm, AIOps` — `AWS - DevOps 엔지니어 교육 7기 양성과정 강의 양식-CI 기초와 Gitlab CI 파이프라인.pdf` (40p)
> 마크다운 추출일: 2026-08-03 · 슬라이드 이미지 40장 전량 포함

**📌 이 문서의 표기 규칙**

| 표기 | 의미 |
|---|---|
| 본문 | 원본 슬라이드 내용 그대로 |
| 🔄 **최신화** | 2026년 8월 기준으로 검증·보완한 내용 |
| 💡 **보충** | 실습 중 자주 막히는 지점에 대한 추가 설명 |

---

## 목차

| # | 슬라이드 | 주제 |
|---|---|---|
| 1 | 표지 | CI 기초와 GitLab CI 파이프라인 |
| 2–4 | 01–03 | 과정 소개 · 10일 로드맵 · 오늘의 목표 |
| 5 | 04 | 실습 0 — 환경 점검 |
| 6–10 | 05–09 | CI가 필요한 이유 · DORA 지표 · 파이프라인이 답하는 질문 |
| 11–15 | 10–14 | 실습 앱(notes-app) 구조 · 로컬 빌드 · 실습 1 |
| 16–21 | 15–20 | GitLab CI 구조 · executor · Runner 등록 · 실습 2 |
| 22–31 | 21–30 | .gitlab-ci.yml 문법 (stages/image/artifacts/cache/rules/needs) · 실습 3 |
| 32–36 | 31–35 | 브랜치 분기 · 실패 실험 · 품질 게이트 · 실습 4 |
| 37–40 | 36–38, Q&A | 검수 · 정리 · 내일의 예고 |

---

## 1. 표지

![슬라이드 1](slides/p01.jpg)

**CI 기초와 GitLab CI 파이프라인**
DevOps 엔지니어 교육 7기 양성과정

---

## 2. 01 · 이 과정이 답하려는 질문 — Five Questions

![슬라이드 2](slides/p02.jpg)

- 배포할 때마다 사람이 터미널을 여는 게 맞나요?
- 지금 운영 클러스터에 정확히 뭐가 떠 있죠?
- 배포하는 5분 동안 서비스가 끊기는 게 당연한가요?
- DB 비밀번호는 어디에 두고 계세요?
- 장애를 우리가 먼저 아나요, 사용자가 먼저 아나요?

> **2주 뒤에는 이 다섯 개 질문에 모두 답하실 수 있습니다**

---

## 3. 02 · 10일 로드맵 — 10-Day Roadmap

![슬라이드 3](slides/p03.jpg)

**하나의 애플리케이션을 10일 동안 계속 키웁니다**

| 구간 | 주제 |
|---|---|
| Day 1–2 | CI 파이프라인 |
| Day 3–4 | 컨테이너 · EKS |
| Day 5–6 | AWS 관리형 서비스 |
| Day 7–9 | GitOps · ArgoCD |
| Day 10 | 관측 · AIOps |

> 손으로 밀던 배포 → 파이프라인 → Git이 상태를 정의 → 사용자보다 먼저 안다

```mermaid
flowchart LR
    A["Day 1-2<br/>CI 파이프라인"] --> B["Day 3-4<br/>컨테이너 · EKS"]
    B --> C["Day 5-6<br/>AWS 관리형 서비스"]
    C --> D["Day 7-9<br/>GitOps · ArgoCD"]
    D --> E["Day 10<br/>관측 · AIOps"]
```

---

## 4. 03 · 오늘의 목표 — Today's Goals

![슬라이드 4](slides/p04.jpg)

- GitLab Runner를 직접 등록하고 어디서 도는지 설명한다
- `build → test → package` 파이프라인을 만든다
- `artifacts`와 `cache`의 차이를 근거를 대며 설명한다
- 브랜치별로 다른 파이프라인이 돌게 한다
- 테스트를 깨뜨리면 파이프라인이 멈추는 것을 확인한다

> **오늘의 산출물 — 동작하는 CI 파이프라인 + 실패 실험 결과**

---

## 5. 04 · 실습 0 — 환경 점검 (Hands-on 0 · 20 min)

![슬라이드 5](slides/p05.jpg)

```bash
# 1. 도구 버전
git --version
java -version          # 17 이상
docker --version

# 2. AWS 자격증명
aws sts get-caller-identity

# 3. GitLab 접속 — 브라우저에서 로그인

# 4. 본인 공인 IP (보안그룹에 사용)
curl -s https://checkip.amazonaws.com
```

> ⚠️ **안 되는 항목은 채팅에 그대로 올려 주세요 — 혼자 해결하려 하지 마세요**

🔄 **최신화** — `docker --version` 대신 `docker compose version`(v2 플러그인)까지 함께 확인하는 편이 안전합니다. 이 실습의 Runner 등록 단계에서 `docker compose exec`를 쓰기 때문에, v1 `docker-compose`만 설치된 환경이면 뒤에서 명령이 통째로 실패합니다.

---

## 6. 05 · 이런 경험 있으신가요? — Pain Points

![슬라이드 6](slides/p06.jpg)

- "제 로컬에선 됐는데요?"
- "금요일 밤에 배포하겠습니다… 다들 대기 부탁드립니다"
- "누가 마지막으로 배포했죠? 뭐가 바뀐 거예요?"
- "일단 롤백부터 하고 원인은 나중에 찾죠"

---

## 7. 06 · 통합을 미루면 — Merge Hell

![슬라이드 7](slides/p07.jpg)

| 통합 주기 | 결과 |
|---|---|
| 매일 통합 | 충돌 **小** — 작은 충돌이 자주 |
| 2주에 한 번 | 충돌 **大** — 한 번에 터짐 |

**실패했을 때 '어느 변경 때문인지' 좁힐 수 있는가**

> CI의 본질은 자동화가 아니라 **피드백 주기 단축**입니다

---

## 8. 07 · CI / CD / CD — Three Terms

![슬라이드 8](slides/p08.jpg)

| 약어 | 풀이 | 끝나는 지점 |
|---|---|---|
| **CI** | Continuous Integration | 통합 · 빌드 · 테스트가 자동으로 |
| **CD** | Continuous Delivery | 배포 가능한 아티팩트까지 자동, 배포는 사람이 승인 |
| **CD** | Continuous Deployment | 승인 없이 운영까지 자동 |

> **이 과정은 Delivery를 기본으로 합니다 — `apply`와 `deploy`는 수동 승인**

---

## 9. 08 · DORA 지표 — DORA Metrics

![슬라이드 9](slides/p09.jpg)

**DORA 지표 — 지금은 4개가 아니라 5개다**

| 분류 | 지표 | 의미 |
|---|---|---|
| **Throughput** (처리량) | Deployment frequency | 얼마나 자주 배포하는가 |
| | Change lead time | 커밋이 운영에 닿기까지 |
| | Failed deployment recovery time | 실패한 배포에서 회복까지 |
| **Instability** (불안정성) | Change fail rate | 배포 중 실패하는 비율 |
| | ★ Deployment rework rate | 배포 후 긴급 수습이 필요했던 비율 (2024년 5번째 지표로 추가) |

**이름을 정확히 써야 하는 이유**

- 2021년에 'Reliability'를 5번째 지표라 불렀지만, DORA 스스로 부정확한 표현이었다고 정정했다
- 실제 5번째 지표는 2024년에 추가된 **Deployment rework rate**다
- GitLab 대시보드는 아직 전통적인 4개 지표 체계로 표시한다 — 도구와 원전이 다르다
- Elite / High / Medium / Low 구간 수치는 연차 보고서마다 바뀐다. 숫자를 외우지 말 것

🔄 **최신화 (2026-08 기준)** — 슬라이드 내용이 정확합니다. 여기에 두 가지를 덧붙일 수 있습니다.

1. **2025년 DORA 보고서에서 5개 지표 체계가 완성**되었습니다. rework rate를 포함한 5개 지표 전부에 대한 벤치마크가 처음으로 실렸습니다.
2. **Elite/High/Medium/Low라는 팀 단위 등급 자체가 폐기**되었습니다. 2025년 보고서부터는 등급 대신 **지표별로 더 세분화된 구간**을 제시합니다. 즉 "우리 팀은 Elite다" 같은 표현은 이제 원전에 없는 말이 되었습니다. 슬라이드의 "숫자를 외우지 말 것"이라는 경고가 한 단계 더 강해진 셈입니다.

---

## 10. 09 · 파이프라인이 답하는 질문 — Four Questions

![슬라이드 10](slides/p10.jpg)

- 이 코드는 빌드되나?
- 이 코드는 동작하나? (테스트)
- 이 코드는 안전한가? (취약점 · 시크릿)
- 이 코드는 배포 가능한 형태인가? (아티팩트)

> ⚠️ **네 개 중 하나라도 '아니오'면 멈춰야 합니다**

---

## 11. 10 · 오늘 만들 파이프라인 — Target Pipeline

![슬라이드 11](slides/p11.jpg)

```mermaid
flowchart LR
    C["commit<br/>push"] --> B[build]
    B --> T[test]
    T --> P[package]
    style C fill:#9e9e9e,color:#fff
    style B fill:#4b4bff,color:#fff
    style T fill:#4b4bff,color:#fff
    style P fill:#4b4bff,color:#fff
```

> **test가 실패하면 package는 실행되지 않습니다**
> 이것이 파이프라인이 '막아 주는' 지점입니다

---

## 12. 11 · notes-app — 메모 API (Spring Boot + MySQL)

![슬라이드 12](slides/p12.jpg)

| 엔드포인트 | 용도 |
|---|---|
| `GET /version` | 버전 · 환경 · 호스트 (배포 확인용) |
| `GET /api/notes` | 메모 목록 |
| `POST /api/notes` | 메모 생성 |
| **`GET /actuator/health/readiness`** | **DB 연결까지 확인하는 헬스체크** |

> 앱을 공부하는 게 목적이 아닙니다 — 인프라에 올릴 **'상태를 가진 실제 앱'**이 필요한 것

---

## 13. 12 · 앱 구조 — Project Layout

![슬라이드 13](slides/p13.jpg)

```text
notes-app/
├── build.gradle              # Gradle 빌드 정의
├── gradlew, gradle/          # Gradle Wrapper  ★
├── src/main/java/            # 애플리케이션 코드
├── src/main/resources/
│   ├── application.yml       # 설정 — 전부 환경변수로 주입
│   └── db/migration/         # Flyway 마이그레이션
└── src/test/java/            # 테스트
```

> **모든 설정이 환경변수 — 코드 어디에도 접속 정보가 없습니다 (5일차 복선)**

💡 **보충** — `gradlew`(Wrapper)에 ★가 붙은 이유는, CI 컨테이너에 Gradle이 설치돼 있지 않아도 되기 때문입니다. Wrapper가 지정된 Gradle 버전을 스스로 내려받으므로 **로컬과 CI의 빌드 도구 버전이 강제로 일치**합니다. "제 로컬에선 됐는데요"를 없애는 첫 번째 장치입니다.

---

## 14. 13 · 시연 — 로컬에서 돌려 보기 (Live Demo)

![슬라이드 14](slides/p14.jpg)

```bash
# MySQL을 도커로 띄우고
docker run -d --name notes-mysql -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=notes \
  -e MYSQL_USER=notes -e MYSQL_PASSWORD=notes1234 mysql:8

# 빌드 (최초 1회 wrapper 생성)
gradle wrapper
./gradlew clean build

# 실행
DB_PASSWORD=notes1234 java -jar build/libs/notes-app-0.0.1.jar
curl localhost:8080/version
```

---

## 15. 14 · 실습 1 — 로컬 빌드·실행 (Hands-on 1 · 45 min)

![슬라이드 15](slides/p15.jpg)

- 저장소 clone
- `gradle wrapper` → `./gradlew clean build`
- MySQL 컨테이너 실행
- 앱 실행 후 `curl localhost:8080/version`
- 메모 생성 / 조회 해 보기

> ⚠️ **막히면 에러 메시지를 '그대로' 채팅에 붙여 주세요**

---

## 16. 15 · GitLab CI 구성 요소 — Server & Runner

![슬라이드 16](slides/p16.jpg)

**GitLab 서버는 job을 실행하지 않습니다**

| GitLab 서버 | Runner |
|---|---|
| 저장소 | job을 가져와 실행 |
| `.gitlab-ci.yml` 해석 | 결과를 서버로 보고 |
| job을 큐에 등록 | 여러 대 가능 |
| 결과 표시 | executor 선택 |

```mermaid
flowchart LR
    S["GitLab 서버<br/>저장소 · yml 해석<br/>job 큐 등록 · 결과 표시"]
    R["Runner<br/>job 실행 · 결과 보고<br/>여러 대 가능 · executor 선택"]
    R -- "polling: 할 일 있나요?" --> S
    S -- "job 전달" --> R
```

**job이 pending에서 안 움직이면?**
→ Runner가 없거나 · 태그가 안 맞거나 · Runner가 죽은 것입니다

---

## 17. 16 · executor 선택 — Execution Environment

![슬라이드 17](slides/p17.jpg)

| executor | 실행 환경 | 격리 | 실습 적합성 |
|---|---|---|---|
| `shell` | Runner 머신에서 그대로 | 없음 | 위험 (환경 오염) |
| **`docker`** | **job마다 새 컨테이너** | **좋음** | **권장** |
| `docker-machine` | 필요 시 VM 생성 | 좋음 | 비용 증가 |
| `kubernetes` | 파드로 실행 | 좋음 | K8s 환경에서 |
| `ssh` | 원격 서버 | 없음 | 특수 목적 |

🔄 **최신화** — `docker-machine` executor는 원본 Docker Machine 프로젝트가 아카이브된 뒤 GitLab이 포크를 유지해 왔고, 신규 구성에는 권장되지 않습니다. 오토스케일이 필요하면 GitLab이 후속으로 내놓은 **GitLab Runner Autoscaler(`docker-autoscaler` / `instance` executor)** 쪽을 보는 것이 맞습니다. 실습에서는 그대로 `docker`를 쓰면 됩니다.

---

## 18. 17 · 등록 방식이 바뀌었습니다 — Registration Token → Auth Token

![슬라이드 18](slides/p18.jpg)

| 구분 | 예전 | 현재 |
|---|---|---|
| 토큰 | registration token | **runner authentication token** |
| 생성 | Settings에서 복사 | **UI에서 Runner를 먼저 생성** |
| 형태 | 프로젝트/그룹 공용 | Runner 하나당 하나 |
| CLI | `--registration-token` | **`--token`** |

> ⚠️ **registration token은 공식 deprecated · GitLab 20.0에서 제거 예정입니다**

🔄 **최신화 (2026-08 기준)** — 슬라이드가 맞습니다. 다만 배경을 알아 두면 좋습니다.

- 원래 **GitLab 18.0(2025년 5월)에서 제거**할 계획이었으나, 마이그레이션 부담 때문에 **철회**되었습니다.
- 현재 공식 제거 목표는 **GitLab 20.0**입니다.
- 단, **GitLab.com의 신규 네임스페이스는 이미 registration token 방식이 기본 비활성화**되어 있습니다. "아직 시간이 있다"가 아니라 "새로 만드는 것은 이미 못 쓴다"에 가깝습니다.
- 인증 토큰은 접두사 **`glrt-`**로 구분됩니다. 실습 중 토큰이 `glrt-`로 시작하지 않으면 옛 방식으로 가고 있는 것입니다.

---

## 19. 18 · 시연 — Runner 등록 (Live Demo)

![슬라이드 19](slides/p19.jpg)

```bash
# ① GitLab UI : Settings → CI/CD → Runners → New project runner
#    Tags: docker  /  Run untagged jobs: 체크

# ② 발급된 토큰으로 등록
docker compose exec gitlab-runner gitlab-runner register \
  --non-interactive \
  --url "http://gitlab:8929" \
  --token "glrt-xxxxxxxxxxxx" \
  --executor "docker" \
  --docker-image "alpine:3.20" \
  --docker-network-mode "gitlab-net"
```

> **`--url`은 공인 IP가 아니라 컨테이너 네트워크 이름을 씁니다**

---

## 20. 19 · config.toml — 반드시 확인 (The Hidden Trap)

![슬라이드 20](slides/p20.jpg)

```toml
[[runners]]
  url       = "http://gitlab:8929"
  clone_url = "http://gitlab:8929"    # ★ 직접 추가해야 함

  [runners.docker]
    network_mode = "gitlab-net"       # ★ job 컨테이너도 같은 네트워크로
    volumes      = ["/cache"]
```

> ⚠️ **`clone_url`이 없으면 job이 'Cloning repository…'에서 멈춥니다**
> **이 실습에서 가장 흔한 함정입니다**

💡 **보충** — 원리는 이렇습니다. Runner는 `--url`로 GitLab API와 통신하지만, **job 컨테이너가 저장소를 clone할 때 쓰는 주소는 GitLab 서버가 내려주는 외부 URL**입니다. 도커 컴포즈 환경에서는 그 값이 컨테이너 안에서 해석되지 않는 주소(예: 호스트의 공인 IP)라 타임아웃이 납니다. `clone_url`은 "clone할 때는 이 주소를 대신 써라"라고 덮어쓰는 설정입니다.

---

## 21. 20 · 실습 2 — Runner 등록 (Hands-on 2 · 40 min)

![슬라이드 21](slides/p21.jpg)

- GitLab UI에서 project runner 생성 (태그 `docker`)
- `gitlab-runner register` 실행
- `config.toml`에 `clone_url` 추가 → Runner 재시작
- Settings → CI/CD → Runners에서 초록색 점 확인

```bash
docker compose exec gitlab-runner gitlab-runner list
docker compose logs -f gitlab-runner
```

---

## 22. 21 · 가장 단순한 파이프라인 — Stages and Jobs

![슬라이드 22](slides/p22.jpg)

```yaml
stages:
  - build
  - test

build-job:
  stage: build
  script:
    - ./gradlew clean build -x test

test-job:
  stage: test
  script:
    - ./gradlew test
```

> **stage는 순서, job은 실제 작업 — 같은 stage의 job들은 동시에 실행됩니다**

---

## 23. 22 · job이 실행되는 환경 — Image & Isolation

![슬라이드 23](slides/p23.jpg)

```yaml
default:
  image: eclipse-temurin:17-jdk    # 이 컨테이너 안에서 실행

build-job:
  stage: build
  script:
    - java -version
    - ./gradlew clean build -x test
```

> **매 job마다 새 컨테이너 — build가 만든 파일이 test에는 없습니다**
> **그래서 artifacts가 필요합니다**

🔄 **최신화** — Java 17은 여전히 LTS이고 실습에 아무 문제가 없습니다. 다만 신규 프로젝트라면 **Java 21 LTS(`eclipse-temurin:21-jdk`)**가 현재의 기본 선택지입니다. 이미지 태그를 바꿀 때는 `build.gradle`의 `sourceCompatibility` / toolchain 설정도 함께 올려야 빌드가 통과합니다.

---

## 24. 23 · artifacts vs cache — The Most Confused Pair

![슬라이드 24](slides/p24.jpg)

| **artifacts** | **cache** |
|---|---|
| 결과물 전달 (jar, 리포트) | 의존성 재사용 (.gradle) |
| 반드시 전달됨 | 없을 수도 있음 |
| UI에서 다운로드 가능 | 다운로드 불가 |
| 없으면 → 뒤 job 실패 | 없으면 → 그냥 느려짐 |

> **cache는 지워도 파이프라인이 돌아야 한다**
> **artifacts는 지우면 파이프라인이 깨진다**

> cache를 지웠는데 파이프라인이 깨진다면 — cache를 잘못 쓰고 있는 것입니다

```mermaid
flowchart TB
    subgraph A["artifacts — 결과물"]
        A1["build가 만든 jar"] --> A2["test / package job으로 전달"]
        A2 --> A3["없으면 뒤 job 실패 ❌"]
    end
    subgraph C["cache — 의존성"]
        C1[".gradle 디렉터리"] --> C2["다음 파이프라인에서 재사용"]
        C2 --> C3["없으면 그냥 느려짐 ⏱"]
    end
```

---

## 25. 24 · artifacts 사용법 — Passing Results

![슬라이드 25](slides/p25.jpg)

```yaml
build-job:
  stage: build
  script:
    - ./gradlew clean build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 week

test-job:
  stage: test
  script:
    - ls -al build/libs/      # build-job의 결과물이 여기 있다
    - ./gradlew test
  artifacts:
    when: always              # ★ 실패해도 리포트는 남긴다
    reports:
      junit: build/test-results/test/**/TEST-*.xml
```

💡 **보충** — `when: always`가 핵심입니다. 기본값은 `on_success`라서, **테스트가 실패하면 테스트 리포트도 같이 사라집니다.** 정작 리포트가 가장 필요한 순간에 없어지는 셈이죠. `reports:junit`을 쓰면 GitLab MR 화면에 실패한 테스트 이름이 바로 뜹니다.

---

## 26. 25 · cache 사용법 — Reusing Dependencies

![슬라이드 26](slides/p26.jpg)

```yaml
variables:
  GRADLE_USER_HOME: "$CI_PROJECT_DIR/.gradle"

cache:
  key:
    files:
      - build.gradle          # 이 파일이 바뀌면 캐시도 새로
  paths:
    - .gradle/wrapper
    - .gradle/caches
```

> ⚠️ **캐시는 Runner 로컬에 저장됩니다 — Runner가 여러 대면 분산 캐시(S3)가 필요합니다**

🔄 **최신화** — 여기에 `fallback_keys`를 붙이면 실습 체감이 크게 달라집니다. `cache:key:files`는 `build.gradle`이 바뀌는 순간 캐시가 완전히 비워지고, 새 브랜치의 첫 파이프라인도 캐시 없이 돕니다. `fallback_keys`(엔트리당 최대 5개)를 지정하면 **정확히 일치하는 캐시가 없을 때 기본 브랜치 캐시로 대체**합니다.

```yaml
cache:
  key:
    files:
      - build.gradle
  fallback_keys:
    - gradle-default        # 정확히 맞는 캐시가 없으면 이걸로
  paths:
    - .gradle/wrapper
    - .gradle/caches
```

---

## 27. 26 · rules — 언제 실행할까 (Conditional Jobs)

![슬라이드 27](slides/p27.jpg)

```yaml
deploy-dev:
  stage: deploy
  script: [ ./deploy.sh ]
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
```

| 변수 | 의미 |
|---|---|
| `$CI_COMMIT_BRANCH` | 브랜치명 (MR 파이프라인에서는 비어 있음) |
| `$CI_MERGE_REQUEST_TARGET_BRANCH_NAME` | MR의 대상 브랜치 |
| `$CI_PIPELINE_SOURCE` | `push` / `merge_request_event` / `schedule` |

---

## 28. 27 · rules의 함정 — Where To Put 'when'

![슬라이드 28](slides/p28.jpg)

**`when: manual`을 어디에 쓰느냐로 동작이 뒤집힌다**

**① `rules` 밖 — job 최상위에 쓴 경우**

```yaml
deploy:
  script: [ ./deploy.sh ]
  when: manual
```

**② `rules` 안에 쓴 경우**

```yaml
deploy:
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```

| 구분 | ① rules 밖 (job 최상위) | ② rules 안 |
|---|---|---|
| `allow_failure` 기본값 | **true** | **false** |
| 성격 | 선택적(optional) manual job | 차단형(blocking) manual job |
| 실행하지 않으면 | 파이프라인은 **성공**으로 끝난다 | 파이프라인이 **대기 상태**로 남는다 |

> ⚠️ **`only` / `except`는 공식 deprecated — `rules`로 쓰세요**
> 같은 파이프라인 안에서 `only/except`를 쓰는 job과 `rules`를 쓰는 job을 섞지 말라는 것이 공식 권고입니다.
> 문법 오류가 나지는 않지만 기본 동작이 달라 원인을 찾기 어려워집니다.

💡 **보충** — 이 슬라이드는 "manual 승인을 걸었는데 왜 파이프라인이 초록불로 끝나지?"라는 질문의 답입니다. **Delivery(수동 승인) 모델을 쓰려면 `rules` 안에 `when: manual`을 넣어야** 승인 전까지 파이프라인이 완료되지 않습니다.

---

## 29. 28 · needs — 스테이지를 기다리지 않는다 (DAG Pipelines)

![슬라이드 29](slides/p29.jpg)

```yaml
build-jar:
  stage: build
  script: [ ./gradlew bootJar ]

build-image:
  stage: build
  script: [ docker build . ]

unit-test:
  stage: test
  needs: [ build-jar ]      # build-image를 기다리지 않는다
  script: [ ./gradlew test ]
```

> **`needs`를 쓰면 의존한 job이 끝나는 즉시 시작합니다 — 스테이지 경계를 넘습니다**

- 인스턴스 기본 최대 `needs` 개수는 50개이고, 이 제한은 끌 수 없다

---

## 30. 29 · 외우면 손해 보지 않는 기본값 — Defaults That Bite

![슬라이드 30](slides/p30.jpg)

| 항목 | 기본값 / 한도 | 실무에서 걸리는 지점 |
|---|---|---|
| `stages` 미선언 시 | `.pre` / `build` / `test` / `deploy` / `.post` | 5개다. build·test·deploy 3개가 아니다 |
| stage 미지정 job | `test` 스테이지에 배정 | 의도치 않게 test에 섞인다 |
| `artifacts` `expire_in` | 30일 (GitLab.com) | `never`로 두면 계속 쌓인다 |
| `artifacts` 최대 크기 | 압축 기준 1GB (GitLab.com) | 빌드 산출물 통째로 올리면 걸린다 |
| `cache` key | `default` | key를 안 주면 모든 job이 한 캐시를 공유 |
| `cache` policy | `pull-push` | 읽기만 할 job은 `pull`로 바꾼다 |
| `needs` 최대 개수 | 50개 (인스턴스 기본값) | 비활성화할 수 없다 |
| `include` 중첩 | 파이프라인당 150개 | 템플릿을 잘게 쪼개면 걸린다 |

> **수치는 GitLab.com 기준 — self-managed는 인스턴스 설정에 따라 다르다**

🔄 **최신화** — 표의 값들은 2026년 8월 현재도 유효합니다. self-managed에서는 관리자 영역(Admin → Settings → CI/CD)에서 아티팩트 최대 크기·만료 기간을 바꿀 수 있고, `needs` 한도도 인스턴스 애플리케이션 설정으로 조정 가능합니다. "끌 수 없다"는 **0으로 만들어 무제한화할 수 없다**는 뜻으로 읽으시면 됩니다.

---

## 31. 30 · 실습 3 — 파이프라인 작성 (Hands-on 3 · 60 min)

![슬라이드 31](slides/p31.jpg)

- `build → test → package` 3단계
- `image`로 Java 17 컨테이너 지정
- build 결과 jar를 `artifacts`로 전달
- Gradle 의존성을 `cache`로 재사용
- 테스트 리포트를 UI에 노출 (`reports:junit`, `when: always`)

> **확인 — 두 번째 파이프라인이 첫 번째보다 빠른가? 두 번의 소요 시간을 적어 두세요**

---

## 32. 31 · 브랜치 ↔ 환경 매핑 — Branch to Environment

![슬라이드 32](slides/p32.jpg)

| 브랜치 | 환경 | 동작 |
|---|---|---|
| `feature/*` | — | 빌드 · 테스트만 |
| `develop` | dev | 자동 plan → 수동 apply |
| `release` | stg | 자동 plan → 수동 apply |
| `main` | prod | 수동 apply (protected) |

> **모든 환경에서 apply는 수동입니다 — plan을 사람이 읽는 습관**

```mermaid
flowchart LR
    F["feature/*"] --> FE["— (빌드·테스트만)"]
    D["develop"] --> DE["dev"]
    R["release"] --> SE["stg"]
    M["main"] --> PE["prod (protected)"]
```

---

## 33. 32 · rules로 분기하기 — Branch Filtering

![슬라이드 33](slides/p33.jpg)

```yaml
build:
  stage: build
  script: [ ./gradlew clean build -x test ]
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|main)$/

deploy-dev:
  stage: deploy
  script: [ ./deploy.sh dev ]
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
      when: manual
      allow_failure: false
```

💡 **보충** — `deploy-dev`에서 `when: manual`과 `allow_failure: false`를 **`rules` 안에** 함께 쓴 것이 27번 슬라이드의 실전 적용입니다. `allow_failure: false`는 rules 안에서는 기본값이지만, **명시해 두면 읽는 사람이 "이건 차단형 승인이구나"를 바로 압니다.**

---

## 34. 33 · 시연 — 일부러 깨뜨립니다 (Break It On Purpose)

![슬라이드 34](slides/p34.jpg)

```java
// NotesApplicationTests.java
@Test
void 이_테스트는_실패합니다() {
    assertEquals(1, 2);   // 일부러
}
```

**테스트를 일부러 깨뜨리면**

```mermaid
flowchart LR
    B["build<br/>✓ passed"] --> T["test<br/>✗ failed"]
    T --> P["package<br/>skipped"]
    style B fill:#4caf50,color:#fff
    style T fill:#d9534f,color:#fff
    style P fill:#9e9e9e,color:#fff
```

> **package는 실행되지 않습니다 — 파이프라인이 막아 준 것**
> 초록불이 신뢰를 가지려면, 빨간불이 실제로 켜져야 합니다

---

## 35. 34 · 파이프라인이 막아 주는 것 — Quality Gates

![슬라이드 35](slides/p35.jpg)

| 게이트 | 막는 것 | 없으면 |
|---|---|---|
| **build** | 컴파일 에러 | 실행 시점에 발견 |
| **test** | 기능 회귀 | 사용자가 발견 |
| **lint / SAST** | 코드 품질 · 보안 | 리뷰 부담 증가 |
| **시크릿 스캔** | 비밀 커밋 | 유출 후 키 전면 교체 |
| **이미지 스캔** | 취약 라이브러리 | 운영에서 CVE 대응 |

> 오늘은 위 두 개, 내일 나머지를 붙입니다

---

## 36. 35 · 실습 4 — 분기 + 실패 실험 (Hands-on 4 · 65 min)

![슬라이드 36](slides/p36.jpg)

**A. 브랜치별 분기**

- `develop` / `release` / `main` 브랜치 생성
- `deploy-dev`를 `develop`에서만, `when: manual`
- `feature/test`에서 deploy job이 안 보이는 것 확인

**B. 실패 실험**

- 테스트를 일부러 깨뜨려 push
- test 빨간불 / package 미실행 캡처
- 테스트를 고쳐 다시 통과시키기

> ⚠️ **A의 마지막 항목 — 회색 skip이 아니라 '목록에 아예 없어야' 합니다**

💡 **보충** — 이 구분이 중요합니다. `rules`로 걸러진 job은 파이프라인에 **아예 생성되지 않습니다.** 반면 회색 `skipped`로 보인다면 job이 생성은 됐고 앞 단계 실패 등으로 건너뛴 것이라, `rules` 조건이 의도대로 걸리지 않았다는 신호입니다.

---

## 37. 36 · 오늘의 검수 — Today's Checklist

![슬라이드 37](slides/p37.jpg)

- [ ] ① 실패 시 후속 job 미실행
- [ ] ② 테스트 리포트 UI 노출
- [ ] ③ 캐시 전후 빌드 시간 비교
- [ ] ④ feature 브랜치에 deploy job 없음
- [ ] ⑤ Runner online

---

## 38. 37 · 오늘 배운 것, 세 줄로 — Three Takeaways

![슬라이드 38](slides/p38.jpg)

1. **CI의 본질은 자동화가 아니라 피드백 주기 단축이다**
2. **artifacts는 결과물, cache는 의존성 — cache는 지워도 파이프라인이 돌아야 한다**
3. **파이프라인은 실패하기 위해 존재한다**

---

## 39. 38 · 내일의 시작 — 오늘의 한계 (Tomorrow's Motivation)

![슬라이드 39](slides/p39.jpg)

```text
# GitLab → Settings → CI/CD → Variables

AWS_ACCESS_KEY_ID       = AKIA••••••••••••••
AWS_SECRET_ACCESS_KEY   = ••••••••••••••••••
```

- 이 키는 만료되지 않습니다
- 프로젝트 Maintainer가 되면 볼 수 있습니다
- 유출되면 어디서 쓰였는지 추적하기 어렵습니다

> **내일 — 이 키를 아예 없앱니다 (OIDC)**

🔄 **최신화** — 방향이 정확합니다. GitLab은 CI job마다 수명이 짧은 **ID 토큰(`id_tokens`)**을 발급하고, AWS IAM이 GitLab을 OIDC 공급자로 신뢰하도록 설정해 `sts:AssumeRoleWithWebIdentity`로 임시 자격증명을 받는 방식을 씁니다. 장기 액세스 키를 CI 변수에 저장할 이유가 사실상 사라졌습니다.

---

## 40. Q&A

![슬라이드 40](slides/p40.jpg)

---

## 부록 A. 오늘 실습의 최종 `.gitlab-ci.yml` (통합본)

원본 슬라이드 21~33에 흩어져 있는 조각을 하나로 합치고, 최신화 항목(`fallback_keys`)을 반영한 형태입니다.

```yaml
stages:
  - build
  - test
  - package
  - deploy

default:
  image: eclipse-temurin:17-jdk      # Java 21 LTS로 올려도 무방
  tags:
    - docker

variables:
  GRADLE_USER_HOME: "$CI_PROJECT_DIR/.gradle"

cache:
  key:
    files:
      - build.gradle
  fallback_keys:
    - gradle-default
  paths:
    - .gradle/wrapper
    - .gradle/caches

build-job:
  stage: build
  script:
    - java -version
    - ./gradlew clean build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 week
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH =~ /^(develop|release|main)$/
    - if: $CI_COMMIT_BRANCH =~ /^feature\//

test-job:
  stage: test
  needs: [ build-job ]
  script:
    - ls -al build/libs/
    - ./gradlew test
  artifacts:
    when: always                     # 실패해도 리포트는 남긴다
    reports:
      junit: build/test-results/test/**/TEST-*.xml

package-job:
  stage: package
  needs: [ test-job ]
  script:
    - echo "packaging $(ls build/libs/)"
  artifacts:
    paths:
      - build/libs/*.jar

deploy-dev:
  stage: deploy
  script:
    - ./deploy.sh dev
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
      when: manual
      allow_failure: false           # 차단형 승인
```

## 부록 B. 자주 막히는 지점 — 빠른 진단표

| 증상 | 원인 | 조치 |
|---|---|---|
| job이 계속 `pending` | Runner 없음 / 태그 불일치 / Runner 죽음 | Settings → CI/CD → Runners 초록점 확인, `gitlab-runner list` |
| `Cloning repository…`에서 멈춤 | `config.toml`에 `clone_url` 없음 | `clone_url` 추가 후 Runner 재시작 |
| job 컨테이너에서 GitLab에 접속 불가 | `network_mode` 미설정 | `[runners.docker] network_mode = "gitlab-net"` |
| test가 build 결과물을 못 찾음 | `artifacts` 미설정 | build-job에 `artifacts:paths` 추가 |
| manual job을 안 눌렀는데 파이프라인 성공 | `when: manual`이 `rules` 밖에 있음 | `rules` 안으로 옮기고 `allow_failure: false` |
| feature 브랜치에 deploy job이 회색으로 보임 | `rules` 조건이 안 걸림 | `rules`로 걸러지면 job 자체가 생성되지 않아야 정상 |
| 캐시를 지웠더니 파이프라인이 깨짐 | cache에 결과물을 넣고 있음 | 결과물은 `artifacts`로 이동 |
| 토큰이 `glrt-`로 시작하지 않음 | 구 registration token 사용 중 | UI에서 Runner 먼저 생성 → `--token` 사용 |

---

## 참고 자료 (최신화 근거)

- [Registering runners | GitLab Docs](https://docs.gitlab.com/runner/register/)
- [Migrating to the new runner registration workflow | GitLab Docs](https://gitlab-docs-d6a9bb.gitlab.io/ee/ci/runners/new_creation_workflow.html)
- [Runner Registration Token 제거 계획 변경 (GitLab issue #525239)](https://gitlab.com/gitlab-org/gitlab/-/issues/525239)
- [Specify when jobs run with rules | GitLab Docs](https://docs.gitlab.com/ci/jobs/job_rules/)
- [Caching in GitLab CI/CD | GitLab Docs](https://docs.gitlab.com/ci/caching/)
- [CI/CD limits | GitLab Docs](https://docs.gitlab.com/administration/cicd/limits/)
- [Job artifacts | GitLab Docs](https://docs.gitlab.com/ci/jobs/job_artifacts/)
- [DORA | A history of DORA's software delivery metrics](https://dora.dev/insights/dora-metrics-history/)
- [The DORA 4 key metrics become 5 — CD Foundation](https://cd.foundation/blog/2025/10/16/dora-5-metrics/)
- [GitLab 18.6 release notes | GitLab Docs](https://docs.gitlab.com/releases/18/gitlab-18-6-released/)
