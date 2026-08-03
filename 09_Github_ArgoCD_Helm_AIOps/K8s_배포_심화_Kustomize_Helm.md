# K8s 배포 심화 · Kustomize · Helm

> **AWS - DevOps 엔지니어 교육 7기 양성과정** · 09. Github, ArgoCD, Helm, AIOps (Day 4)
> 원본: `#강의 수업 자료/#09.Github, ArgoCD, Helm, AIOps` — `AWS - DevOps 엔지니어 교육 7기 양성과정 강의 양식-K8s 배포 심화.pdf` (37p)
> 마크다운 추출일: 2026-08-03 · 슬라이드 이미지 37장 전량 포함

**📌 이 문서의 표기 규칙**

| 표기 | 의미 |
|---|---|
| 본문 | 원본 슬라이드 내용 그대로 |
| 🔄 **최신화** | 2026년 8월 기준으로 검증·보완한 내용 |
| 💡 **보충** | 실습 중 자주 막히는 지점에 대한 추가 설명 |
| ⚠️ **주의 — 원문과 달라진 부분** | 원본 슬라이드가 현재 사실과 어긋나는 지점 |

---

## 목차

| # | 슬라이드 | 주제 |
|---|---|---|
| 1–2 | 표지, 01 | 어제 배포에서 빠져 있던 다섯 가지 |
| 3–7 | 02–06 | probe 3종 · requests/limits와 QoS · PDB · 실습 A |
| 8–11 | 07–10 | 롤링 설정 · 5xx가 나는 진짜 이유 · 무중단 설정 한 벌 · 실습 B |
| 12–16 | 11–15 | 설정 외부화 · Secret의 실체 · ConfigMap 전파 · 실습 C · 오전 정리 |
| 17–23 | (섹션), 16–21 | **Kustomize** — base/overlays · deprecated 필드 · patch 두 방식 · 실습 D |
| 24–29 | 22–27 | **Helm** — 차트 구조 · 값 우선순위 · 템플릿 · 함정 4개 · 라이프사이클 · 실습 E |
| 30–32 | 28–30 | Helm vs Kustomize 비교 · 실무 판단 기준 · 토론 |
| 33–37 | 31–34, Q&A | 산출물 · 체크리스트 · 정리 · Day 5 예고 |

---

## 1. 표지

![슬라이드 1](k8s-slides/p01.jpg)

**K8s 배포 심화 Kustomize · Helm**
DevOps 엔지니어 교육 7기 양성과정

---

## 2. 01 · 어제 배포는 사실 위험했다 — What We Skipped

![슬라이드 2](k8s-slides/p02.jpg)

- probe가 없다 → 파드가 뜨자마자 트래픽을 받는다
- requests / limits가 없다 → 노드가 빡빡해지면 가장 먼저 죽는다
- PDB가 없다 → 노드 교체 한 번에 전부 내려갈 수 있다
- 롤링 설정이 기본값이다 → 교체 중 용량이 줄어든다
- 종료 처리가 없다 → 배포할 때마다 5xx가 섞인다

> **오전 세 교시 동안 이 다섯 개를 하나씩 메웁니다**

---

## 3. 02 · probe 세 개 — Three Probes

![슬라이드 3](k8s-slides/p03.jpg)

**probe 세 개는 '언제 무엇을 하냐'가 다르다**

| probe | 질문 | 실패하면 | 비고 |
|---|---|---|---|
| **startup** | 기동이 끝났는가 | 성공할 때까지 나머지 두 probe를 막아 둔다 | 느리게 뜨는 앱(JVM)이 liveness에 죽는 것을 방지 |
| **readiness** | 지금 트래픽을 받아도 되는가 | Service의 Endpoint에서 빠진다 | 죽이지는 않는다 — 잠깐 빠졌다가 돌아올 수 있다 |
| **liveness** | 살아 있는가 | 컨테이너를 재시작한다 | 잘못 설정하면 멀쩡한 파드가 계속 재시작한다 |

> ⚠️ **가장 흔한 사고 — readiness 없이 배포**
> 파드가 Running이 되자마자 트래픽이 들어온다. 앱은 아직 기동 중이다. 그래서 배포할 때마다 5xx가 난다.

```mermaid
flowchart TB
    S["startup<br/>기동이 끝났는가"] -->|"성공할 때까지<br/>나머지 둘을 막는다"| G{"기동 완료"}
    G --> R["readiness<br/>트래픽 받아도 되는가"]
    G --> L["liveness<br/>살아 있는가"]
    R -->|실패| RE["Endpoint 에서 제거<br/>(죽이지 않음)"]
    L -->|실패| LE["컨테이너 재시작"]
```

---

## 4. 03 · probe 설정 — 실제 코드 (Probe Configuration)

![슬라이드 4](k8s-slides/p04.jpg)

```yaml
startupProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  failureThreshold: 30        # 30 × 5초 = 최대 150초까지 기동 대기
  periodSeconds: 5

readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: 8080 }
  periodSeconds: 5
  failureThreshold: 3         # 15초 연속 실패 → Endpoint 에서 제거

livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3         # 30초 연속 실패 → 컨테이너 재시작
```

> ⚠️ **readiness는 DB 연결까지, liveness는 프로세스 생존만 — 경로를 나눠야 합니다**

💡 **보충** — 경로를 나누는 이유가 핵심입니다. liveness에 DB 체크를 넣으면, **DB가 잠깐 흔들릴 때 모든 파드가 동시에 재시작**됩니다. DB는 여전히 느린데 앱까지 전부 내려가면서 장애가 증폭되죠. liveness는 "프로세스가 데드락에 빠졌는가"만 봐야 하고, 의존성 상태는 readiness가 담당합니다. Day 3에서 만든 `/actuator/health/readiness`가 DB 연결까지 확인하는 헬스체크였던 이유입니다.

---

## 5. 04 · requests · limits와 QoS — Resources and QoS

![슬라이드 5](k8s-slides/p05.jpg)

**requests는 '자리 예약', limits는 '상한선'**

| requests | limits |
|---|---|
| 스케줄러가 노드를 고를 때 쓰는 값 | CPU 초과 → throttling (느려진다) |
| 이만큼은 확보된다 | 메모리 초과 → OOMKilled (죽는다) |
| 너무 크게 잡으면 노드가 놀고, 작게 잡으면 몰린다 | **CPU와 메모리의 동작이 완전히 다르다** |

**QoS 클래스 — 노드가 부족할 때 누가 먼저 쫓겨나는가**

| 클래스 | 조건 | 퇴거 순서 |
|---|---|---|
| **Guaranteed** | requests == limits (전 컨테이너) | 마지막에 쫓겨난다 |
| **Burstable** | requests만 있거나 requests < limits | 중간 |
| **BestEffort** | 아무것도 지정하지 않음 | 가장 먼저 쫓겨난다 |

> ⚠️ **운영 워크로드에 아무것도 안 적으면 BestEffort — 노드가 조금만 빡빡해져도 먼저 죽는다**

---

## 6. 05 · PodDisruptionBudget — PDB

![슬라이드 6](k8s-slides/p06.jpg)

**PodDisruptionBudget — 자발적 중단으로부터 지켜 준다**

| ✅ PDB가 막아 주는 것 (자발적) | ❌ PDB가 못 막는 것 (비자발적) |
|---|---|
| `kubectl drain` (노드 교체·업그레이드) | 노드 하드웨어 장애 |
| 클러스터 오토스케일러의 노드 축소 | 커널 패닉 · OOM |
| 관리자가 파드를 evict 할 때 | 네트워크 단절 |

```yaml
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: notes
```

**`minAvailable`과 `maxUnavailable` 중 하나만 쓴다**

> ⚠️ replicas 1개짜리에 `minAvailable: 1`을 걸면 **node drain이 영원히 안 끝난다**

> **PDB는 '몇 개는 반드시 살아 있어야 한다'는 약속 — 그 약속이 불가능하면 drain이 멈춘다**

---

## 7. 06 · 실습 A — 안정성 설정 (Hands-on A · 25 min)

![슬라이드 7](k8s-slides/p07.jpg)

- 어제 Deployment에 probe 3종을 추가한다
- requests / limits를 넣고 `kubectl describe`로 QoS 클래스를 확인한다
- **③ 일부러 liveness 경로를 틀리게 해서 재시작 루프를 관찰한다**
- PDB를 만들고 `kubectl drain`을 시도해 본다
- **⑤ replicas 1 + minAvailable 1로 drain이 막히는 것을 확인한다**

> 🛠 **실습 25분 — ③번과 ⑤번을 반드시 하세요**

---

## 8. 07 · maxSurge · maxUnavailable — Rolling Update

![슬라이드 8](k8s-slides/p08.jpg)

**maxSurge · maxUnavailable — 교체 중 파드 수의 상·하한**

`replicas: 4` · `maxSurge: 1` · `maxUnavailable: 0` 일 때

| 단계 | 상태 | 총 파드 |
|---|---|---|
| 시작 | 구버전 4 | 4개 |
| 신규 1개 추가 | 구버전 4 + 신버전 1 | **5개** |
| 구버전 1개 제거 | 구버전 3 + 신버전 1 | 4개 |
| 반복 | … | 4개 |
| 완료 | 신버전 4 | 4개 |

**두 값이 의미하는 것**

- `maxUnavailable: 0` → **'죽이기 전에 먼저 띄운다'**. 용량이 절대 줄지 않는다 (노드 여유가 필요)
- `maxSurge: 0` → '먼저 죽이고 띄운다'. 리소스는 아끼지만 교체 중 용량이 줄어든다
- **둘 다 0은 불가능** — 아무것도 못 바꾼다
- 무중단이 목표라면 `maxUnavailable: 0` · `maxSurge: 1` 이상이 출발점

```mermaid
flowchart LR
    A["시작<br/>구4"] --> B["신규 +1<br/>구4 신1 = 5개"]
    B --> C["구버전 -1<br/>구3 신1 = 4개"]
    C --> D["반복"]
    D --> E["완료<br/>신4"]
```

---

## 9. 08 · 그런데 그것만으로는 안 됩니다 — Why 5xx Still Happens

![슬라이드 9](k8s-slides/p09.jpg)

**배포 중 5xx가 나는 진짜 이유 — 파드는 죽는데 LB는 아직 모른다**

파드 종료 시 두 가지 일이 **'동시에'** 시작된다.

| ① Endpoint에서 제거 → LB 전파 | ② 컨테이너에 SIGTERM 전송 |
|---|---|
| 전파에는 시간이 걸린다 (수 초) | 앱이 즉시 종료하면 끝 |

> ⚠️ **②가 ①보다 빠르면 → LB는 아직 그 파드로 보내는데 파드는 이미 없다 → 5xx**

**그래서 필요한 네 가지**

| 항목 | 역할 |
|---|---|
| `preStop` 훅에 sleep | 종료 신호를 받고도 몇 초 버틴다 — 그 사이 LB가 목록에서 뺀다 |
| `terminationGracePeriodSeconds` | preStop + 앱 종료 시간보다 길어야 한다 (기본 30초) |
| 앱의 graceful shutdown | 진행 중인 요청을 마저 처리하고 종료 (Spring Boot는 설정 한 줄) |
| `readinessProbe` | 새 파드가 준비되기 전에는 트래픽을 안 받는다 |

```mermaid
sequenceDiagram
    participant K as kubelet
    participant E as Endpoint/LB
    participant P as Pod
    Note over K,P: 파드 종료 시작 — 두 일이 동시에
    K->>E: Endpoint 에서 제거 (전파 수 초)
    K->>P: SIGTERM
    Note over P: preStop sleep 로 버틴다
    E-->>E: LB 갱신 완료
    Note over P: graceful shutdown<br/>진행 중 요청 처리 후 종료
```

---

## 10. 09 · 설정 한 벌 — Putting It Together

![슬라이드 10](k8s-slides/p10.jpg)

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # 죽이기 전에 먼저 띄운다
  template:
    spec:
      terminationGracePeriodSeconds: 45   # preStop(5) + 앱 종료(20) + 여유
      containers:
        - name: notes
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

```yaml
# application.yml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

---

## 11. 10 · 실습 B — 무중단 실측 (Hands-on B · 30 min)

![슬라이드 11](k8s-slides/p11.jpg)

- 배포 전에 별도 터미널에서 1초 간격 요청 스크립트를 돌린다
- `maxUnavailable`을 1로 두고 배포 → 실패 건수를 센다
- `maxUnavailable`을 0으로, preStop과 graceful shutdown을 추가 → 다시 센다
- 두 결과를 비교해 기록한다

```bash
while true; do
  code=$(curl -s -o /dev/null -w "%{http_code}" http://$ALB/api/notes)
  [ "$code" != "200" ] && echo "$(date +%T)  $code"
  sleep 0.2
done
```

> 🛠 **실습 30분 — 숫자로 확인하는 것이 목적입니다**

---

## 12. 11 · 설정을 이미지에 넣으면 안 되는 이유 — Externalize Config

![슬라이드 12](k8s-slides/p12.jpg)

| ❌ 이미지에 설정을 넣으면 | ✅ 설정을 밖으로 빼면 |
|---|---|
| 환경마다 이미지를 다시 빌드해야 한다 | 이미지는 한 번 빌드해서 모든 환경에 쓴다 |
| dev에서 테스트한 이미지와 prod 이미지가 다르다 | 테스트한 그 이미지가 그대로 운영에 간다 |
| → '테스트한 것과 배포한 것이 다르다' | 설정만 바꿔 배포할 수 있다 |
| 설정 하나 바꾸려고 전체 파이프라인을 돈다 | → ConfigMap · Secret · 환경변수 |

---

## 13. 12 · Secret은 암호화가 아닙니다 — Base64, Not Encryption

![슬라이드 13](k8s-slides/p13.jpg)

**쿠버네티스 Secret은 '암호화'가 아니라 'base64 인코딩'이다**

```yaml
apiVersion: v1
kind: Secret
data:
  password: cDRzc3cwcmQh      # base64 -d → p4ssw0rd!
```

> **누구나 한 줄이면 읽는다**

```bash
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d
```

- etcd 저장 시 암호화(encryption at rest)는 **별도 설정**이며, 켜도 '읽을 권한이 있는 사람'에게는 그대로 보인다
- Secret을 Git에 커밋하면 base64일 뿐이므로 **사실상 평문 커밋**이다
- **RBAC으로 secret 읽기 권한을 좁히는 것이 1차 방어선**
- → 내일(Day 5) Parameter Store · Secrets Manager · External Secrets Operator로 해결한다

---

## 14. 13 · ConfigMap을 고쳐도 반영이 안 되는 문제 — Config Propagation

![슬라이드 14](k8s-slides/p14.jpg)

**ConfigMap을 고쳤는데 파드가 옛 값을 쓰는 이유**

| ❌ `kubectl`로 ConfigMap만 수정하면 | ✅ `configMapGenerator`를 쓰면 |
|---|---|
| 파일로 마운트한 값 → 즉시 갱신된다 | 내용을 해시해 이름 뒤에 붙인다 |
| **환경변수 · 커맨드 인자 → 파드가 재시작될 때까지 그대로** | 내용이 바뀌면 이름이 바뀐다 → 새 ConfigMap |
| → 앱이 환경변수로 읽으면 아무 일도 안 일어난다 | Deployment 참조도 자동으로 새 이름을 가리킨다 |

`app-config` → (빌드 시) → `app-config-k44mhd6h5f`

> **이름이 바뀌면 Pod Template이 바뀐 것 → 롤링 업데이트가 자연히 시작된다**

- `kubectl get configmap`으로 찾으면 이름이 정확히 일치하지 않는다 (해시 접미사 때문)
- 해시를 끄려면 `generatorOptions.disableNameSuffixHash: true` — 전역 설정이 개별 설정보다 우선한다
- overlay에서 base의 ConfigMap을 merge/replace 하려면 `name`과 `namespace`가 정확히 같아야 한다

```mermaid
flowchart LR
    C["ConfigMap 내용 변경"] --> H["내용 해시 계산"]
    H --> N["새 이름: app-config-k44mhd6h5f"]
    N --> D["Deployment 참조 자동 갱신"]
    D --> R["Pod Template 변경 감지<br/>→ 롤링 업데이트"]
```

---

## 15. 14 · 실습 C — 설정 분리 (Hands-on C · 25 min)

![슬라이드 15](k8s-slides/p15.jpg)

- 앱 설정을 ConfigMap으로 빼고 환경변수로 주입한다
- DB 비밀번호를 Secret으로 만들고 `base64 -d`로 열어 본다
- ConfigMap을 `kubectl edit`로 고치고, 파드에 반영되는지 확인한다
- 반영이 안 되는 것을 확인한 뒤 `rollout restart`로 반영시킨다

> 🛠 **실습 25분 — 오후 Kustomize에서 이 문제를 다시 풉니다**

---

## 16. 15 · 점심 전 정리 — Morning Wrap

![슬라이드 16](k8s-slides/p16.jpg)

- probe 세 개 — startup은 시간을 벌고, readiness는 트래픽을 끊고, liveness는 죽인다
- requests / limits를 안 적으면 BestEffort — 가장 먼저 쫓겨난다
- PDB는 자발적 중단만 막는다
- 무중단은 롤링 설정 + preStop + graceful shutdown + readiness **네 개가 다 맞아야 한다**
- Secret은 base64다 — 내일 제대로 푼다

> **오후에는 이 매니페스트를 환경별로 나눕니다**

---

## 17. (섹션) 04 · Kustomize — Overlays Without Templates

![슬라이드 17](k8s-slides/p17.jpg)

**13:00 ~ 14:30 · base와 overlays**

> ℹ️ 이 섹션 표지 슬라이드는 **메인 제목 텍스트가 흰색으로 렌더링되어 화면에 보이지 않습니다** (부제 `Overlays Without Templates`와 시간 표기만 보임). 원본 PDF의 표시 오류로 보이며, 문맥상 제목은 **Kustomize** 입니다.

---

## 18. 16 · 문제 — 환경이 셋이면 (The Problem)

![슬라이드 18](k8s-slides/p18.jpg)

| ❌ 복사해서 나누면 | ✅ Kustomize로 나누면 |
|---|---|
| dev / stg / prod 폴더에 YAML 세 벌 | 공통은 base 한 벌 |
| 이미지 태그 바꾸려면 세 군데 수정 | 환경별 차이만 overlay에 적는다 |
| 한 군데 빠뜨리면 조용히 어긋난다 | 차이가 파일로 드러난다 — 그게 문서다 |
| 차이가 뭔지 `diff`로 찾아야 한다 | kubectl에 내장, 별도 설치 불필요 |

---

## 19. 17 · base와 overlays — Directory Layout

![슬라이드 19](k8s-slides/p19.jpg)

**Kustomize — 원본 한 벌, 환경별 차이만 따로**

```text
base/                       # 공통 부분만 — 환경 이름이 없다
├── kustomization.yaml
├── deployment.yaml
├── service.yaml
└── hpa.yaml

overlays/
├── dev/    (kustomization + patch.yaml)   replicas: 1  · cpu: 100m
├── stg/    (kustomization + patch.yaml)   replicas: 2  · cpu: 300m
└── prod/   (kustomization + patch.yaml)   replicas: 6  · cpu: 1000m
```

> **템플릿 언어가 없다 — 결과물이 항상 유효한 YAML이다**

```bash
kubectl kustomize overlays/prod      # 렌더 결과만 확인
kubectl apply -k overlays/prod       # 렌더 + 적용
# kubectl 에 내장되어 있어 별도 설치가 필요 없다
```

```mermaid
flowchart LR
    B["base/<br/>공통 매니페스트"] --> D["overlays/dev<br/>replicas 1 · cpu 100m"]
    B --> S["overlays/stg<br/>replicas 2 · cpu 300m"]
    B --> P["overlays/prod<br/>replicas 6 · cpu 1000m"]
```

💡 **보충 — 내장 kustomize의 버전 함정** — `kubectl kustomize`는 kubectl에 **번들된 kustomize 버전**을 씁니다. 이 버전이 독립 `kustomize` CLI보다 뒤처지는 경우가 많아, 최신 필드를 쓰면 "unknown field" 오류가 날 수 있습니다. 버전 차이가 의심되면 `kubectl version`과 `kustomize version`을 비교해 보세요. 팀 전체가 같은 결과를 얻으려면 CI에서 독립 CLI 버전을 고정하는 편이 안전합니다.

---

## 20. 18 · overlay의 kustomization.yaml — Overlay Example

![슬라이드 20](k8s-slides/p20.jpg)

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: notes-prod
namePrefix: prod-

resources:
  - ../../base

replicas:                     # patch 없이 replicas 만 바꿀 때
  - name: notes
    count: 6

images:                       # 이미지 태그를 여기서 고정
  - name: notes
    newName: 111122223333.dkr.ecr.ap-northeast-2.amazonaws.com/notes-app
    newTag: a1b2c3d

patches:                      # ★ 현재 권장 필드
  - path: resources-patch.yaml
    target:
      kind: Deployment
      name: notes
```

💡 **보충** — `images:` 필드가 Day 3와 이어지는 지점입니다. 커밋 SHA 태그를 여기 한 줄만 바꾸면 되고, CI에서는 `kustomize edit set image notes=…:$SHA` 한 명령으로 처리됩니다. Day 7의 ArgoCD도 이 필드를 갱신하는 방식으로 배포를 트리거합니다.

---

## 21. 19 · 인터넷 예제 대부분이 옛 문법입니다 — Deprecated Fields

![슬라이드 21](k8s-slides/p21.jpg)

**인터넷 예제 대부분이 옛 필드다 — v5.0.0에서 deprecated**

| deprecated (v5.0.0) | 현재 권장 | 이유 |
|---|---|---|
| `patchesStrategicMerge` | **`patches`** | 두 종류 패치를 한 리스트에서 다룬다 |
| `patchesJson6902` | **`patches`** | `target` 셀렉터로 대상 지정 |
| `commonLabels` | **`labels`** | `commonLabels`는 셀렉터까지 바꿔 버린다 |

**`kustomize edit fix`** — 기존 `kustomization.yaml`을 새 필드로 자동 변환해 준다

> ⚠️ **`commonLabels`가 위험한 이유**
> 라벨과 함께 **셀렉터까지 바꾼다**. 이미 떠 있는 Deployment · Service의 selector는 불변이라 apply가 실패한다.
> `labels` 필드는 `includeSelectors` 기본값이 false라 셀렉터를 건드리지 않는다.

🔄 **최신화 (2026-08 기준)** — 슬라이드 내용이 정확합니다. 다만 마이그레이션 압박의 정도를 정확히 알아 두면 좋습니다.

- 이 필드들은 **`kustomize.config.k8s.io/v1beta1`에서는 절대 제거되지 않습니다.** 즉 지금 당장 깨지지는 않습니다.
- 대신 향후 **`kustomize.config.k8s.io/v1`에는 포함되지 않습니다.** v1이 나오면 v1beta1 지원 제거까지 최소 두 릴리스의 유예가 주어집니다.
- 실무적으로는 "언제 터질지 모르니 지금 고쳐라"가 아니라 **"새로 쓰는 것은 `patches`/`labels`로, 기존 것은 `kustomize edit fix`로 한 번에 정리"** 가 맞는 판단입니다.

---

## 22. 20 · patch 두 가지 방식 — Two Patch Styles

![슬라이드 22](k8s-slides/p22.jpg)

```yaml
patches:
  # ① Strategic Merge — 바꿀 부분만 같은 구조로 적는다 (읽기 쉽다)
  - target: { kind: Deployment, name: notes }
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata: { name: notes }
      spec:
        template:
          spec:
            containers:
              - name: notes
                resources:
                  limits: { cpu: "1", memory: 1Gi }

  # ② JSON 6902 — 경로를 지정해 정확히 한 곳만 (배열 조작에 강하다)
  - target: { kind: Deployment, name: notes }
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/imagePullPolicy
        value: IfNotPresent
```

---

## 23. 21 · 실습 D — 환경 분리 (Hands-on D · 40 min)

![슬라이드 23](k8s-slides/p23.jpg)

- `base/`를 만들고 어제 매니페스트를 옮긴다
- `overlays/dev` · `stg` · `prod`를 만든다
- 환경별로 namespace · replicas · 리소스를 다르게 준다
- `configMapGenerator`로 설정을 넣고, 값을 바꿔 롤링이 도는지 확인한다
- `kubectl kustomize`로 세 환경의 렌더 결과를 비교한다

> 🛠 **실습 40분 — deprecated 필드를 쓰지 않도록 주의하세요**

---

## 24. 22 · Helm은 무엇이 다른가 — A Different Approach

![슬라이드 24](k8s-slides/p24.jpg)

- Kustomize는 **'완성된 YAML을 고친다'**
- Helm은 **'틀에 값을 넣어 YAML을 만든다'**
- 그래서 차트는 그 자체로 유효한 YAML이 아니다 — 렌더링이 필요하다
- 대신 패키징 · 배포 · 버전 관리 · 롤백이 따라온다
- 남이 만든 것을 가져다 쓰기에 압도적으로 유리하다

> **ArgoCD · Prometheus · cert-manager … 대부분 Helm 차트로 배포됩니다**

---

## 25. 23 · 차트 구조와 값 우선순위 — Chart and Values

![슬라이드 25](k8s-slides/p25.jpg)

**차트 디렉터리**

| 파일/디렉터리 | 역할 |
|---|---|
| `Chart.yaml` | 이름 · 버전 · 의존성 |
| `values.yaml` | 기본값 |
| `templates/` | Go 템플릿 매니페스트 |
| `templates/_helpers.tpl` | 이름 규칙 등 partial |
| `charts/` | 서브차트 |
| `crds/` | CRD (템플릿화 불가) |

**값 우선순위 — 아래로 갈수록 이긴다**

1. 차트의 `values.yaml`
2. (서브차트면) 부모 차트의 `values.yaml`
3. `-f`로 넘긴 값 파일
4. `--set`으로 넘긴 개별 값

> 값을 지우려면 `null`로 덮는다 (`--set livenessProbe.httpGet=null`)

**렌더 결과를 눈으로 확인하는 습관**

```bash
helm template myapp ./chart -f values-prod.yaml
helm install myapp ./chart --dry-run --debug    # 클러스터 충돌까지 확인
```

---

## 26. 24 · 템플릿 문법 — 최소한만 (Template Basics)

![슬라이드 26](k8s-slides/p26.jpg)

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "notes.fullname" . }}
  labels:
    {{- include "notes.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          {{- with .Values.resources }}
          resources:
            {{- toYaml . | nindent 12 }}
          {{- end }}
```

---

## 27. 25 · Helm 함정 네 가지 — Four Traps

![슬라이드 27](k8s-slides/p27.jpg)

| 함정 | 내용 | 대처 |
|---|---|---|
| **`template` 대신 `include`** | `template`은 액션이라 결과를 파이프에 못 넘긴다 | `{{ include "app.labels" . \| nindent 4 }}` — 공식 문서가 `include`를 선호하라고 명시 |
| **`--set`은 YAML로 파싱된다** | `--set replicas=3` → 정수 3 | 문자열이 필요하면 `--set-string` / 점·콤마는 `\.` `\,`로 이스케이프 |
| **훅 리소스는 릴리스가 추적하지 않는다** | `helm uninstall` 해도 남는다 | `helm.sh/hook-delete-policy`를 붙이거나 Job에 `ttlSecondsAfterFinished` 설정 (`hook-weight`는 `"5"`처럼 문자열로) |
| **CRD는 템플릿화할 수 없다** | `crds/` 안은 plain YAML만 | `upgrade` · `rollback` 시 설치도 삭제도 안 된다 — 스키마가 바뀌면 사람이 직접 관리 |

---

## 28. 26 · 설치 · 업그레이드 · 롤백 — Lifecycle Commands

![슬라이드 28](k8s-slides/p28.jpg)

| 명령 | 설명 | 자주 쓰는 플래그 |
|---|---|---|
| `helm install` | 새 릴리스 생성 | `-f` · `--set` · `--create-namespace` |
| `helm upgrade --install` | 없으면 설치, 있으면 업그레이드 | **CI에서 이 형태를 쓴다** |
| `helm rollback` | 이전 리비전으로 되돌린다 | `helm history`로 리비전 확인 |
| `helm uninstall` | 릴리스 삭제 | `--keep-history`로 이력 보존 |
| **`helm template`** | **렌더만 하고 적용하지 않는다** | **CI 검증 · ArgoCD가 쓰는 방식** |

> `--timeout` 기본 5m0s · `--history-max` 기본 10 · 릴리스 정보는 네임스페이스 안의 Secret에 저장됩니다

🔄 **최신화 (2025-11, Helm 4)** — 강의 시점 이후 **Helm 4가 정식 릴리스**되었습니다. 위 명령 체계는 그대로지만 내부 동작에 큰 변화가 있습니다.

- **Server-Side Apply 도입** — 오랫동안 오작동의 원인이던 3-way merge를 대체합니다. "분명 값을 바꿨는데 반영이 안 된다" 류의 문제가 줄어듭니다.
- **kstatus 기반 상태 판정** — `--wait`의 준비 완료 판단이 정교해졌습니다.
- **차트 apiVersion v3는 아직 실험적**입니다. Helm 4.0에서 기본 비활성이며 프로덕션 사용은 권장되지 않습니다. **오늘 실습에서 만드는 `apiVersion: v2` 차트는 Helm 4에서도 그대로 동작합니다.**
- 설치·렌더링·의존성 해석 성능이 각각 약 15% / 20% / 30% 개선되었습니다.

---

## 29. 27 · 실습 E — Helm 차트 만들기 (Hands-on E · 35 min)

![슬라이드 29](k8s-slides/p29.jpg)

- `helm create notes`로 스캐폴드를 만들고 구조를 살펴본다
- 어제 매니페스트를 `templates/`로 옮기고 값을 `values.yaml`로 뺀다
- `helm template`으로 렌더 결과를 확인한다
- `values-dev.yaml` / `values-prod.yaml`을 만들어 차이를 준다
- `helm upgrade --install`로 배포하고 `helm history` · `rollback`을 해 본다

> 🛠 **실습 35분**

---

## 30. 28 · 설계 철학이 다르다 — Helm vs Kustomize

![슬라이드 30](k8s-slides/p30.jpg)

| 관점 | Helm | Kustomize |
|---|---|---|
| 접근 방식 | 템플릿 엔진 (Go template) | 선언적 오버레이 (패치) |
| 입력 파일 | 그 자체로는 유효한 YAML이 아님 | 항상 유효한 YAML |
| 설치 | 별도 바이너리 | kubectl 내장 (`apply -k`) |
| 배포 이력 | 릴리스로 저장 → rollback 가능 | 없음 (Git 이력이 곧 이력) |
| 의존성 | `Chart.yaml` dependencies · OCI 레지스트리 | `resources`로 경로 참조 |
| 패키징 · 배포 | 차트를 만들어 배포 · 공유하기 좋다 | 내 매니페스트를 환경별로 나누기 좋다 |
| 훅 | pre/post install · upgrade · delete 등 | 없음 (sync wave는 ArgoCD 기능) |
| 값 주입 | values 계층 + `--set` | `patch` · `images` · `replicas` 필드 |

> **둘은 배타적이지 않다 — `kustomize build --enable-helm` 또는 `helm --post-renderer`로 함께 쓸 수 있다**

---

## 31. 29 · 실무 판단 기준 — Practical Criteria

![슬라이드 31](k8s-slides/p31.jpg)

| Kustomize를 쓴다 | Helm을 쓴다 |
|---|---|
| 우리 앱을 우리 환경에 배포한다 | 차트를 만들어 여러 팀 · 고객에게 배포한다 |
| YAML 검증 · IDE 지원이 중요하다 | 설치 옵션이 많다 (기능 on/off) |
| 템플릿 문법을 팀이 배우기 싫다 | 훅으로 마이그레이션 Job을 돌려야 한다 |
| 환경 차이가 크지 않다 | rollback이 필요하다 |
| kubectl 외 도구를 늘리고 싶지 않다 | 남의 차트를 이미 쓰고 있다 |

> **가장 흔한 실무 조합 — 내 앱은 Kustomize, 남의 것은 Helm**

---

## 32. 30 · 토론 — Discussion

![슬라이드 32](k8s-slides/p32.jpg)

- 조 편성 — 3~4명
- ① 우리 조직이라면 Kustomize / Helm / 둘 다 중 무엇인가, 이유 3가지
- ② 오늘 배운 것 중 우리 서비스에 당장 없는 것 3가지
- ③ ②를 넣으려면 무엇이 걸림돌인가
- 조별 3분 발표

> 🗣 **토론 20분 + 발표 10분**

---

## 33. 31 · 오늘 만든 것 — What We Built

![슬라이드 33](k8s-slides/p33.jpg)

| 구성 요소 | 상태 |
|---|---|
| probe 3종 | startup · readiness · liveness · 경로 분리 |
| 리소스 · QoS | requests / limits 설정, QoS 확인 |
| PDB | drain이 막히는 것까지 관찰 |
| **무중단 배포** | **롤링 + preStop + graceful shutdown → 실패 0건** |
| **환경 분리** | **base + overlays 3개 (dev / stg / prod)** |
| 설정 반영 | `configMapGenerator` 해시로 자동 롤링 |
| Helm 차트 | values 계층 · `helm history` · rollback |

---

## 34. 32 · 체크리스트 — Checklist

![슬라이드 34](k8s-slides/p34.jpg)

**Day 4 종료 체크리스트**

- [ ] readiness · liveness · startup 세 probe의 역할을 구분해 말할 수 있다
- [ ] requests / limits를 설정하고 QoS 클래스를 확인했다
- [ ] PDB를 만들고 drain이 막히는 것을 관찰했다
- [ ] maxSurge / maxUnavailable을 바꿔 가며 롤링을 관찰했다
- [ ] 배포 중 요청 실패 0건을 실측했다
- [ ] Secret을 `base64 -d`로 열어 봤다
- [ ] base + overlays로 dev / stg / prod를 분리했다
- [ ] prod overlay가 replicas · 리소스에서 dev와 다르다
- [ ] deprecated 필드 대신 `patches` / `labels`를 썼다
- [ ] `configMapGenerator`로 롤링 재시작이 트리거되는 것을 봤다
- [ ] 같은 앱을 Helm 차트로도 배포해 봤다

> ❗ **이 매니페스트 저장소를 Day 7에서 그대로 쓴다 — 구조를 정리해 둘 것**

---

## 35. 33 · 오늘의 핵심 3가지 — Three Takeaways

![슬라이드 35](k8s-slides/p35.jpg)

1. **무중단은 '설정 하나'가 아니라 '네 개가 다 맞아야' 성립한다**
2. **환경 차이는 복사가 아니라 '차이만 따로'로 관리한다**
3. **Secret은 암호화가 아니다 — 내일 이걸 푼다**

> **그리고 하나 더 — 인터넷 예제는 옛 문법일 수 있습니다. 공식 문서를 보세요**

---

## 36. 34 · 내일 예고 — Day 5 (Tomorrow)

![슬라이드 36](k8s-slides/p36.jpg)

**내일 하는 것**

- Parameter Store — 설정을 AWS에 둔다
- Secrets Manager — 자동 로테이션
- 두 서비스의 선택 기준과 요금 차이
- ESO — AWS 시크릿을 K8s Secret으로
- ASCP — CSI 드라이버로 파일 마운트

**오늘과 이어지는 지점**

- 오늘 만든 ConfigMap을 Parameter Store로
- 오늘 `base64`로 열어 본 Secret을 없앤다
- Day 3의 IRSA / Pod Identity가 전제다
- 매니페스트에는 '참조'만 남는다
- → Git에 시크릿을 커밋하지 않게 된다

---

## 37. Q&A

![슬라이드 37](k8s-slides/p37.jpg)

---

## 부록 A. 무중단 배포 설정 — 전체 한 벌

오전 세 교시(probe · 리소스 · PDB · 롤링 · 종료 처리)의 결과물을 하나로 합친 형태입니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels: { app: notes }
  template:
    metadata:
      labels: { app: notes }
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: notes
          image: 111122223333.dkr.ecr.ap-northeast-2.amazonaws.com/notes-app:a1b2c3d
          ports:
            - containerPort: 8080
          resources:
            requests: { cpu: 300m, memory: 512Mi }
            limits:   { cpu: 300m, memory: 512Mi }     # == requests → Guaranteed
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: notes
spec:
  minAvailable: 2
  selector:
    matchLabels: { app: notes }
```

## 부록 B. 자주 막히는 지점 — 빠른 진단표

| 증상 | 원인 | 조치 |
|---|---|---|
| 배포할 때마다 5xx가 섞인다 | readiness 없음 또는 preStop 없음 | 네 가지(롤링 · preStop · graceful · readiness)를 모두 확인 |
| 멀쩡한 파드가 계속 재시작 | liveness 경로/임계값 오설정 | 경로 확인, `failureThreshold` 상향, DB 체크는 readiness로 |
| 느리게 뜨는 앱이 죽는다 | startupProbe 미설정 | `startupProbe` + `failureThreshold` 넉넉히 |
| 노드가 빡빡해지면 우리 앱만 죽는다 | BestEffort (requests/limits 없음) | requests/limits 설정 → Burstable/Guaranteed |
| `kubectl drain`이 끝나지 않는다 | replicas 1 + `minAvailable: 1` | replicas를 늘리거나 `maxUnavailable`로 표현 |
| 롤링 중 용량이 줄어든다 | `maxUnavailable > 0` | `maxUnavailable: 0` + `maxSurge: 1` |
| ConfigMap을 고쳤는데 반영 안 됨 | 환경변수로 주입 중 | `configMapGenerator` 또는 `kubectl rollout restart` |
| `kustomize` apply가 실패한다 | `commonLabels`가 셀렉터를 변경 | `labels` 필드로 교체 (`kustomize edit fix`) |
| "unknown field" 오류 | 내장 kustomize 버전이 낮음 | `kubectl version` / `kustomize version` 비교, CI 버전 고정 |
| `helm uninstall` 후 리소스가 남는다 | 훅 리소스는 릴리스가 추적 안 함 | `helm.sh/hook-delete-policy` 또는 `ttlSecondsAfterFinished` |
| `--set`으로 넣은 값이 정수가 된다 | `--set`은 YAML 파싱 | `--set-string` 사용 |

---

## 참고 자료 (최신화 근거)

- [Helm 4 Released | Helm Blog (2025-11-17)](https://helm.sh/blog/helm-4-released/)
- [Helm 4 Overview | Helm Docs](https://helm.sh/docs/overview/)
- [H4HIP: Charts v3 Enablement | Helm](https://helm.sh/community/hips/hip-0020/)
- [Warning: 'patchesStrategicMerge' is deprecated (kustomize #5149)](https://github.com/kubernetes-sigs/kustomize/issues/5149)
- [patchesStrategicMerge | Kustomize 문서](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/patchesstrategicmerge)
- [Replace Kustomize commonLabels, patchesJson6902 and patchesStrategicMerge](https://nickjanetakis.com/blog/replace-kustomize-commonlabels-patchesstrategicmerge-and-patchesjson6902)
