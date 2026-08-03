# 컨테이너 이미지 파이프라인 · EKS 온보딩 · IRSA

> **AWS - DevOps 엔지니어 교육 7기 양성과정** · 09. Github, ArgoCD, Helm, AIOps (Day 3)
> 원본: `#강의 수업 자료/#09.Github, ArgoCD, Helm, AIOps` — `AWS - DevOps 엔지니어 교육 7기 양성과정 강의 양식-컨테이너 이미지 파이프라인 EKS 온보딩 · IRSA.pdf` (33p)
> 마크다운 추출일: 2026-08-03 · 슬라이드 이미지 33장 전량 포함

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
| 1–3 | 표지, 01–02 | 배포 단위의 전환 · 오늘 만들 것 |
| 4–8 | 03–07 | 멀티스테이지 · Dockerfile · 레이어 캐시 · 태그 전략 · 실습 A |
| 9–13 | 08–12 | ECR 전체 흐름 · 준비 명령 · 스캔 · 수명주기 · 실습 B |
| 14–18 | 13–17 | EKS 구조 · 버전 정책 · Access Entries · 클러스터 접속 · 실습 C |
| 19–25 | 18–24 | 파드 권한 문제 · IRSA · Pod Identity · 선택 기준 · 실습 D |
| 26–28 | 25–27 | Service 타입 · AWS LB Controller · 실습 E |
| 29–33 | 28–31, Q&A | 산출물 · 체크리스트 · 정리 · Day 4 예고 |

---

## 1. 표지

![슬라이드 1](eks-slides/p01.jpg)

**컨테이너 이미지 파이프라인 EKS 온보딩 · IRSA**
DevOps 엔지니어 교육 7기 양성과정

---

## 2. 01 · 어제 배포한 것의 정체 — What We Actually Shipped

![슬라이드 2](eks-slides/p02.jpg)

**jar는 '무엇을'만 담는다 — 이미지는 '어디서 어떻게'까지 담는다**

| 어제까지 — jar 아티팩트 | 오늘부터 — 컨테이너 이미지 |
|---|---|
| 애플리케이션 바이트코드 | 애플리케이션 바이트코드 |
| 라이브러리(의존성) | 라이브러리(의존성) |
| JRE 버전 ← 서버에 있길 '기대' | **JRE 버전 (이미지에 포함)** |
| OS 패키지 · 로케일 · 타임존 ← 서버에 있길 '기대' | **OS 패키지 · 로케일 · 타임존 (이미지에 포함)** |
| 환경변수 · 파일 경로 ← 서버에 있길 '기대' | **환경변수 · 파일 경로 (이미지에 포함)** |
| 서버마다 다르면 → "제 로컬에선 됐는데요" | 전부 이미지 안에 고정 → 어디서 돌려도 같다 |

```mermaid
flowchart LR
    subgraph J["jar 아티팩트 — '무엇을'"]
        J1["바이트코드 + 라이브러리"]
        J2["JRE · OS · 환경변수<br/>= 서버에 있길 '기대'"]
    end
    subgraph I["컨테이너 이미지 — '어디서 어떻게'"]
        I1["바이트코드 + 라이브러리"]
        I2["JRE · OS · 환경변수<br/>= 이미지에 고정"]
    end
    J -.->|"서버마다 다르면 깨진다"| X["'제 로컬에선 됐는데요'"]
    I -->|"어디서 돌려도 같다"| O["재현 가능한 배포"]
```

---

## 3. 02 · 오늘 만들 것 — Today's Deliverable

![슬라이드 3](eks-slides/p03.jpg)

- 커밋 → 이미지 빌드 → ECR push → 스캔 → EKS 배포 → ALB 응답
- 이미지 태그는 커밋 SHA — `latest`는 쓰지 않는다
- 파드가 액세스 키 없이 AWS API를 호출한다
- IRSA와 EKS Pod Identity를 둘 다 해 보고 선택 기준을 세운다

> **오늘 만든 클러스터를 남은 7일 동안 계속 씁니다**

---

## 4. 03 · 멀티스테이지 — Multi-stage Build

![슬라이드 4](eks-slides/p04.jpg)

**멀티스테이지 — 빌드 도구를 최종 이미지에 남기지 않는다**

| stage 1 : builder | stage 2 : runtime |
|---|---|
| gradle / JDK | JRE만 (distroless 가능) |
| 소스 코드 | app.jar |
| 테스트 · 컴파일 산출물 | |
| **약 700MB** — 최종 이미지에 필요 없다 | **약 200MB** — 배포되는 것은 이것뿐 |

`COPY --from=builder` 로 **app.jar 하나만** 넘긴다.

**작아지는 것보다 중요한 것 — 공격 표면이 줄어든다**

- 빌드 이미지에는 컴파일러 · 셸 · 패키지 매니저 · 빌드 시크릿이 들어 있다
- distroless는 셸이 없다 → 침입해도 `kubectl exec`로 들어갈 셸이 없다
- 취약점 스캔 결과 건수 자체가 크게 줄어 게이트 운영이 현실적이 된다

```mermaid
flowchart LR
    B["stage 1 : builder<br/>gradle/JDK + 소스 + 테스트<br/>≈ 700MB"]
    R["stage 2 : runtime<br/>JRE + app.jar<br/>≈ 200MB"]
    B -->|"COPY --from=builder<br/>app.jar 하나만"| R
    R --> D["배포되는 것은 이것뿐<br/>공격 표면 ↓"]
```

---

## 5. 04 · Dockerfile — 실제 코드 (The Dockerfile)

![슬라이드 5](eks-slides/p05.jpg)

```dockerfile
# ---------- stage 1 : builder ----------
FROM eclipse-temurin:21-jdk AS builder
WORKDIR /workspace

# 의존성만 먼저 — 여기까지가 캐시된다
COPY gradlew build.gradle settings.gradle ./
COPY gradle/ gradle/
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon

# 소스는 마지막에
COPY src/ src/
RUN ./gradlew bootJar --no-daemon -x test

# ---------- stage 2 : runtime ----------
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd -r -u 10001 appuser        # root로 돌리지 않는다
COPY --from=builder /workspace/build/libs/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

💡 **보충** — `USER 10001`은 단순한 관례가 아닙니다. EKS에서 Pod Security Standards의 `restricted` 프로파일을 적용하면 **root로 실행되는 컨테이너는 아예 스케줄링을 거부**당합니다. 지금 Dockerfile에 넣어 두면 나중에 정책을 켤 때 손댈 것이 없습니다.

---

## 6. 05 · 레이어 캐시 — Layer Caching

![슬라이드 6](eks-slides/p06.jpg)

**레이어 캐시 — 자주 바뀌는 것을 아래로**

| ❌ 이렇게 쓰면 캐시가 안 먹는다 | ✅ 이렇게 쓴다 |
|---|---|
| `FROM eclipse-temurin:21-jdk` | `FROM eclipse-temurin:21-jdk` |
| `COPY . .` | `COPY gradle/ gradlew build.gradle ./` |
| `RUN ./gradlew build` | `RUN ./gradlew dependencies` ← 여기까지 캐시 |
| | `COPY src/ src/` |
| | `RUN ./gradlew bootJar` |
| **소스 한 줄만 고쳐도 의존성 전체 재다운로드** | 의존성이 안 바뀌면 이 줄까지 캐시 재사용 |

> **규칙 — 잘 안 바뀌는 것부터 COPY 한다. 소스는 항상 마지막.**

---

## 7. 06 · 태그 전략 — Tagging Strategy

![슬라이드 7](eks-slides/p07.jpg)

**태그 전략 — `latest`는 배포가 아니라 도박이다**

| 태그 | 판정 | 이유 |
|---|---|---|
| `latest` | 🔴 **금지** | 지금 이게 뭔지 아무도 모른다. 롤백 대상을 특정할 수 없다 |
| `v1.2.3` | 🟠 보조 | 사람이 붙인다 → 붙이는 걸 잊는다. 재태깅도 가능 |
| `a1b2c3d` (커밋 SHA) | 🟢 **권장** | 커밋 하나에 이미지 하나. 롤백 = 그 SHA로 되돌리기 |
| `sha256:…` (다이제스트) | 🟢 **가장 강함** | 내용 자체의 해시. 재태깅으로도 못 바꾼다 |

> **ECR 리포지토리를 Immutable로 두면 같은 태그 재push 시 `ImageTagAlreadyExistsException`**

🔄 **최신화 (2025-07 이후)** — ECR에 **태그 불변성 예외 필터(image tag mutability exclusion filters)**가 추가되었습니다. 리포지토리 전체를 Immutable로 두면서 `latest`나 `dev-*` 같은 특정 태그만 예외로 가변 허용할 수 있습니다. 운영 태그는 잠그고 개발·자동화용 태그만 열어 두는 구성이 가능해졌습니다.

```bash
aws ecr put-image-tag-mutability \
  --repository-name notes-app \
  --image-tag-mutability IMMUTABLE_WITH_EXCLUSION \
  --image-tag-mutability-exclusion-filters \
      'filterType=WILDCARD,filter=dev-*'
```

---

## 8. 07 · 실습 A — 이미지 빌드 (Hands-on A · 30 min)

![슬라이드 8](eks-slides/p08.jpg)

- 어제 notes-app에 멀티스테이지 Dockerfile을 추가한다
- 로컬에서 `docker build` 하고 이미지 크기를 확인한다 (`docker images`)
- 단일 스테이지 버전도 만들어 크기를 비교한다
- `docker run`으로 띄우고 8080에 접속되는지 본다
- `docker history`로 레이어를 확인한다

> 🛠 **실습 30분 — 크기 차이를 숫자로 확인하세요**

---

## 9. 08 · 전체 흐름 — Commit to ECR

![슬라이드 9](eks-slides/p09.jpg)

**커밋 한 줄이 ECR 이미지가 되기까지**

```mermaid
flowchart LR
    A["git push<br/>커밋 a1b2c3d"] --> B["GitHub Actions<br/>docker build<br/>(멀티스테이지)"]
    B --> C["Amazon ECR<br/>:a1b2c3d"]
    C --> D["이미지 스캔<br/>(Enhanced = Inspector)"]
    D --> E["EKS 배포"]
```

**로그인 명령 — 토큰 유효기간 12시간**

```bash
aws ecr get-login-password --region <region> | docker login \
  --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com
```

---

## 10. 09 · ECR 준비 명령 — Setting Up ECR

![슬라이드 10](eks-slides/p10.jpg)

```bash
# 1) 리포지토리 생성 — 처음부터 Immutable 로
aws ecr create-repository \
    --repository-name notes-app \
    --image-tag-mutability IMMUTABLE \
    --region ap-northeast-2

# 2) push 시 자동 스캔 (레지스트리 단위 설정)
aws ecr put-registry-scanning-configuration \
    --scan-type BASIC \
    --rules '[{"scanFrequency":"SCAN_ON_PUSH","repositoryFilters":[
              {"filter":"*","filterType":"WILDCARD"}]}]'

# 3) 로그인 → 태그 → push
aws ecr get-login-password --region ap-northeast-2 \
  | docker login --username AWS --password-stdin \
    111122223333.dkr.ecr.ap-northeast-2.amazonaws.com

SHA=$(git rev-parse --short HEAD)
docker tag notes-app:build \
    111122223333.dkr.ecr.ap-northeast-2.amazonaws.com/notes-app:$SHA
docker push \
    111122223333.dkr.ecr.ap-northeast-2.amazonaws.com/notes-app:$SHA
```

---

## 11. 10 · 스캔 — Basic vs Enhanced (Image Scanning)

![슬라이드 11](eks-slides/p11.jpg)

**ECR 이미지 스캔 — 두 가지 방식**

| Basic scanning | Enhanced scanning |
|---|---|
| 오픈소스 Clair 기반 | Amazon Inspector 연동 |
| 추가 비용 없음 | 별도 과금 |
| push 시 스캔 또는 수동 스캔 | OS + 애플리케이션 패키지까지 |
| 이미지당 24시간에 1회 | 지속적 재스캔 |
| 레지스트리당 24시간 100,000개 | 리전 지원 범위 확인 필요 |

> ⚠️ **전환하면 기존 스캔 결과가 사라진다 — 되돌리면 복원된다**

⚠️ **주의 — 원문과 달라진 부분 (2026-02-02)**
Basic scanning의 **Clair 기반 엔진은 공식 deprecated** 되었고, 모든 ECR 계정이 **AWS 자체(native) basic scanning**으로 마이그레이션되었습니다. 기능(무료·push 시 스캔·OS 패키지 한정)은 그대로지만 **"오픈소스 Clair 기반"이라는 설명은 더 이상 사실이 아닙니다.** 강의에서 이 슬라이드를 쓰실 때 한 줄 정정이 필요합니다.

💡 **보충 — 실습에서 Basic으로 충분한 이유** — Enhanced는 Inspector 요금이 이미지 수 × 스캔 횟수로 붙습니다. 교육 계정에서 수강생 수만큼 리포지토리를 만들면 비용이 빠르게 올라갑니다. 게이트의 *동작*을 배우는 것이 목적이므로 Basic으로 흐름을 익히고, 운영 전환 시 Enhanced를 검토하는 순서가 맞습니다.

---

## 12. 11 · 수명주기 정책 — Lifecycle Policy

![슬라이드 12](eks-slides/p12.jpg)

```json
{ "rules": [
  { "rulePriority": 1,
    "description": "release- 태그는 최근 20개만 보관",
    "selection": { "tagStatus": "tagged",
                   "tagPrefixList": ["release-"],
                   "countType": "imageCountMoreThan", "countNumber": 20 },
    "action": { "type": "expire" } },

  { "rulePriority": 2,
    "description": "태그 없는 이미지는 7일 뒤 삭제",
    "selection": { "tagStatus": "untagged",
                   "countType": "sinceImagePushed",
                   "countUnit": "days", "countNumber": 7 },
    "action": { "type": "expire" } }
] }
```

> ⚠️ **`rulePriority` 오름차순으로 평가 · 와일드카드는 문자열당 최대 4개 — 5개 이상이면 규칙이 무효**

---

## 13. 12 · 실습 B — ECR 파이프라인 (Hands-on B · 35 min)

![슬라이드 13](eks-slides/p13.jpg)

- ECR 리포지토리를 Immutable로 만들고 스캔을 켠다
- 어제 OIDC Role에 ECR push 권한을 추가한다 (키는 여전히 0개)
- Actions 워크플로에 build → push job을 추가한다 (태그 = 커밋 SHA)
- 같은 태그로 다시 push 해서 거부되는지 확인한다
- 수명주기 정책을 걸고 Preview로 대상 이미지를 확인한다

> 🛠 **실습 35분**

---

## 14. 13 · EKS 구조 — Control Plane and Data Plane

![슬라이드 14](eks-slides/p14.jpg)

**EKS — AWS가 맡는 곳과 내가 맡는 곳**

**AWS 관리 영역 (Control Plane)** — `kube-apiserver` · `etcd`(백업·암호화) · `scheduler` · `controller-manager`
가용성·패치·확장을 AWS가 책임진다. 대신 컨트롤 플레인에 직접 접근할 수는 없다.

**내 VPC / 내 책임 (Data Plane)** — 관리형 노드그룹(EC2·ASG 기반) · Fargate(서버리스 파드) · EKS Auto Mode(Karpenter 내장) · VPC·서브넷·보안그룹

> **Add-on(VPC CNI · kube-proxy · CoreDNS)은 모든 클러스터에 자동 설치된다**

```mermaid
flowchart TB
    subgraph CP["AWS 관리 영역 — Control Plane"]
        A1[kube-apiserver] --- A2["etcd (백업·암호화)"]
        A3[scheduler] --- A4[controller-manager]
    end
    subgraph DP["내 VPC / 내 책임 — Data Plane"]
        B1["관리형 노드그룹<br/>EC2 · ASG"]
        B2["Fargate<br/>서버리스 파드"]
        B3["EKS Auto Mode<br/>Karpenter 내장"]
        B4["VPC · 서브넷<br/>보안그룹"]
    end
    CP -->|"직접 접근 불가"| DP
```

---

## 15. 14 · K8s 버전 지원 정책 — Version Support

![슬라이드 15](eks-slides/p15.jpg)

| 구분 | 기간 | 의미 |
|---|---|---|
| **Standard support** | 14개월 | 정식 지원. 신규 클러스터 생성 가능 |
| **Extended support** | 추가 12개월 | 추가 요금. 보안 패치는 계속 제공 |
| **합계** | **26개월** | 버전 하나를 최대 26개월 쓸 수 있다 |

> ⚠️ **1.35에서 cgroup v1 지원 제거 · containerd 1.x 지원 종료 — 노드 업그레이드 계획에 직접 영향**

- AL2(Amazon Linux 2) AMI는 1.32가 마지막 — 이후는 AL2023 / Bottlerocket
- `kubectl`은 클러스터 버전 기준 ±1 마이너까지 호환

🔄 **최신화 (2026-08 기준)** — 슬라이드 내용이 정확합니다. 실무 판단에 필요한 숫자를 덧붙입니다.

- **cgroup v1**: 1.35부터 kubelet이 cgroup v1 노드에서 기본적으로 **기동을 거부**합니다. AL2023은 이미 cgroup v2가 기본이라 영향이 없고, Bottlerocket은 `failCgroupV1: false`로 하위 호환을 유지합니다. **Fargate는 여전히 cgroup v1**이라는 점이 함정입니다.
- **containerd**: 1.35가 containerd 1.x를 지원하는 마지막 릴리스입니다. **1.35를 넘기기 전에 containerd 2.0 이상으로 옮겨야 합니다.**
- **Extended support 비용**: 클러스터 시간당 **$0.60** (연 약 $4,380 추가). 클러스터가 여러 개면 업그레이드를 미루는 비용이 즉시 눈에 보입니다.

---

## 16. 15 · 접근 제어 — Access Entries (Who Can Use kubectl)

![슬라이드 16](eks-slides/p16.jpg)

**누가 kubectl을 쓸 수 있는가 — Access Entries**

| ❌ aws-auth ConfigMap | ✅ EKS Access Entries |
|---|---|
| 공식 문서에 **deprecated**로 명시 | **EKS API로 관리 · IaC 연동** |
| 클러스터 안의 ConfigMap을 잘못 고치면 아무도 못 들어간다 | 잘못 설정해도 EKS API로 복구 가능 |
| | 클러스터당 3,000개 |

**kubeconfig 갱신**

```bash
aws eks update-kubeconfig --region <region-code> --name my-cluster
```

> ⚠️ **마이그레이션 함정** — 기존 클러스터에서 Access Entries를 켜도 aws-auth 항목은 자동 이관되지 않는다.
> 최초 생성자만 자동 등록되고, 나머지는 손으로 다시 만들어야 한다.

---

## 17. 16 · 클러스터 붙기 — Connecting

![슬라이드 17](eks-slides/p17.jpg)

```bash
# 1) kubeconfig 갱신 — ~/.kube/config 에 컨텍스트 추가
aws eks update-kubeconfig --region ap-northeast-2 --name devops-training

# 2) 확인
kubectl get nodes
kubectl get pods -A

# 3) 내 IAM 주체를 Access Entry 로 등록 (권한이 없다면)
aws eks create-access-entry \
    --cluster-name devops-training \
    --principal-arn arn:aws:iam::111122223333:role/student1

aws eks associate-access-policy \
    --cluster-name devops-training \
    --principal-arn arn:aws:iam::111122223333:role/student1 \
    --access-scope type=namespace,namespaces=student1 \
    --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSEditPolicy
```

💡 **보충** — `--access-scope type=namespace`가 핵심입니다. 수강생마다 자기 네임스페이스에서만 편집 권한을 갖게 되므로, 한 사람이 실수해도 다른 사람 리소스를 건드릴 수 없습니다. `type=cluster`로 주면 클러스터 전체 권한이 됩니다.

---

## 18. 17 · 실습 C — 첫 배포 (Hands-on C · 30 min)

![슬라이드 18](eks-slides/p18.jpg)

- kubeconfig를 갱신하고 `kubectl get nodes`가 되는지 확인한다
- 본인 이름으로 네임스페이스를 만든다
- Deployment와 Service를 작성해 ECR 이미지를 배포한다
- 이미지 태그에 커밋 SHA를 넣는다 (`latest` 금지)
- `kubectl port-forward`로 응답을 확인한다

> 🛠 **실습 30분 — 이미지 pull이 실패하면 노드 역할의 ECR 권한을 확인**

---

## 19. 18 · 문제 — 파드가 S3를 읽어야 한다면 (The Problem)

![슬라이드 19](eks-slides/p19.jpg)

| ❌ 하면 안 되는 방법 | ✅ 해야 하는 방법 |
|---|---|
| Secret에 액세스 키를 넣는다 | 파드의 ServiceAccount에 IAM 역할을 연결 |
| → Secret은 기본이 base64 (암호화 아님) | → 파드가 신원을 증명하면 임시 자격증명 |
| → etcd를 읽을 수 있으면 그대로 노출 | → 저장된 키가 없다 |
| → 어제 배운 문제가 그대로 반복 | → IRSA 또는 EKS Pod Identity |

> ⚠️ **쿠버네티스 Secret은 '암호화된 저장소'가 아닙니다 — base64 인코딩일 뿐입니다**

---

## 20. 19 · IRSA 동작 원리 — How IRSA Works

![슬라이드 20](eks-slides/p20.jpg)

**IRSA — 파드가 OIDC로 신원을 증명한다**

- **EKS 클러스터** — ServiceAccount에 `eks.amazonaws.com/role-arn: <ARN>` 어노테이션
- **Pod** — 프로젝티드 토큰이 `/var/run/secrets/eks.amazonaws.com/…` 에 마운트된다
- **IAM OIDC Provider** (클러스터당 1개) — 서명 키는 7일마다 로테이션, 계정당 OIDC Provider 100개 한도
- 파드가 `sts:AssumeRoleWithWebIdentity`로 **IAM Role**을 assume

**신뢰 정책의 조건 — 문자열이 정확해야 한다**

Action은 `sts:AssumeRoleWithWebIdentity`, 조건은 `aud`와 `sub` 두 개입니다. 슬라이드의 두 줄을 실제 신뢰 정책 형태로 펼치면 이렇습니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::111122223333:oidc-provider/oidc.eks.ap-northeast-2.amazonaws.com/id/EXAMPLE"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.ap-northeast-2.amazonaws.com/id/EXAMPLE:aud": "sts.amazonaws.com",
        "oidc.eks.ap-northeast-2.amazonaws.com/id/EXAMPLE:sub": "system:serviceaccount:student1:notes-sa"
      }
    }
  }]
}
```

```mermaid
sequenceDiagram
    participant P as Pod
    participant SA as ServiceAccount<br/>(role-arn 어노테이션)
    participant O as IAM OIDC Provider
    participant S as AWS STS
    SA->>P: 프로젝티드 토큰 마운트
    P->>S: AssumeRoleWithWebIdentity(토큰)
    S->>O: 토큰 서명 검증
    O-->>S: 검증 OK (aud/sub 조건 확인)
    S-->>P: 임시 자격증명 (저장된 키 없음)
```

---

## 21. 20 · IRSA — 실제 설정 (IRSA in Practice)

![슬라이드 21](eks-slides/p21.jpg)

```bash
# 1) 클러스터의 OIDC 발급자 URL 확인
aws eks describe-cluster --name devops-training \
    --query "cluster.identity.oidc.issuer" --output text
# → https://oidc.eks.ap-northeast-2.amazonaws.com/id/EXAMPLED539D4633E53DE1B71EXAMPLE

# 2) IAM OIDC Provider 등록 (클러스터당 1회) — 콘솔 또는 eksctl
#    Provider URL: 위 값 / Audience: sts.amazonaws.com

# 3) ServiceAccount 생성 + 어노테이션
kubectl create serviceaccount notes-sa -n student1
kubectl annotate serviceaccount notes-sa -n student1 \
    eks.amazonaws.com/role-arn=arn:aws:iam::111122223333:role/notes-irsa

# 4) Deployment 에서 사용
#    spec.template.spec.serviceAccountName: notes-sa

# 5) 확인 — 파드 안에서
kubectl exec -it deploy/notes -n student1 -- env | grep AWS_
kubectl exec -it deploy/notes -n student1 -- aws sts get-caller-identity
```

---

## 22. 21 · EKS Pod Identity — The Newer Way

![슬라이드 22](eks-slides/p22.jpg)

**EKS Pod Identity — OIDC 없이, 어노테이션 없이**

- **EKS 클러스터** — ServiceAccount에 어노테이션 없음 / Pod / **Pod Identity Agent (DaemonSet) · 169.254.170.23**
- **EKS Auth API** — EKS가 대신 역할을 assume 한다 → 파드는 STS를 직접 호출하지 않는다
- association (EKS API)으로 IAM Role과 연결

**신뢰 정책 — IRSA와 다르다**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

OIDC Provider ARN도, 네임스페이스·SA 문자열도 신뢰 정책에 등장하지 않습니다. 그래서 **클러스터를 새로 만들어도 같은 역할을 그대로 재사용**할 수 있습니다.

> `TagSession` 덕분에 클러스터 · 네임스페이스 · SA가 세션 태그로 붙는다 (ABAC 가능)

```mermaid
flowchart LR
    P["Pod<br/>(어노테이션 없는 SA)"] --> AG["Pod Identity Agent<br/>DaemonSet · 169.254.170.23"]
    AG --> AU["EKS Auth API"]
    AU -->|"EKS가 대신 assume<br/>sts:AssumeRole + TagSession"| R["IAM Role"]
    R -->|"임시 자격증명"| P
```

---

## 23. 22 · Pod Identity — 실제 설정 (Pod Identity in Practice)

![슬라이드 23](eks-slides/p23.jpg)

```bash
# 1) Agent 애드온 설치 (Auto Mode 클러스터는 불필요 — 내장)
aws eks create-addon \
    --cluster-name devops-training \
    --addon-name eks-pod-identity-agent

# 2) ServiceAccount — 어노테이션 없음
kubectl create serviceaccount notes-sa -n student1

# 3) 역할과 연결
aws eks create-pod-identity-association \
    --cluster-name devops-training \
    --namespace student1 \
    --service-account notes-sa \
    --role-arn arn:aws:iam::111122223333:role/notes-podid

# 4) 확인
aws eks list-pod-identity-associations --cluster-name devops-training
kubectl rollout restart deploy/notes -n student1   # 파드 재생성 필요
```

> ⚠️ **association은 최종적 일관성 — 만든 직후 바로 쓰면 실패할 수 있습니다**

💡 **보충** — `kubectl rollout restart`가 필수인 이유는, Agent가 파드 **생성 시점**에 association을 조회해 자격증명 경로를 주입하기 때문입니다. 이미 떠 있는 파드는 association을 만들어도 스스로 알아채지 못합니다.

---

## 24. 23 · 둘 중 무엇을 쓸 것인가 — IRSA vs Pod Identity

![슬라이드 24](eks-slides/p24.jpg)

| 항목 | IRSA | EKS Pod Identity |
|---|---|---|
| 필요 인프라 | 클러스터별 IAM OIDC Provider | Pod Identity Agent 애드온 |
| SA 어노테이션 | `eks.amazonaws.com/role-arn` 필요 | 불필요 |
| 신뢰정책 Principal | Federated: `oidc-provider/…` | Service: `pods.eks.amazonaws.com` |
| 신뢰정책 Action | `sts:AssumeRoleWithWebIdentity` | `sts:AssumeRole` + `sts:TagSession` |
| 클러스터 간 재사용 | 클러스터마다 신뢰정책 수정 | 한 번 설정하면 그대로 |
| 확장 한계 | OIDC Provider 계정당 100개 | association 클러스터당 5,000개 |
| 신뢰정책 크기 | 2,048자 — 통상 4개(최대 8개) | 제한 없음 |
| STS 직접 호출 | 파드 SDK가 직접 호출 | EKS가 대행 — 할당량 소모 없음 |
| 세션 태그(ABAC) | 미지원 | 지원 |
| 지원 환경 | EKS · EKS Anywhere · ROSA · 자체 K8s | EKS 전용 |
| Fargate / Windows | Fargate는 IRSA로만 가능 | 둘 다 미지원 |

> ✅ **AWS 문서 권장 — "가능하면 언제나 EKS Pod Identity를 사용하라"**

🔄 **최신화 (2026-08 기준)** — 표의 판단 기준은 그대로 유효합니다. 두 가지가 달라졌습니다.

1. **크로스 계정 접근이 Pod Identity의 약점이 아니게 되었습니다.** 2025년 6월에 Pod Identity API가 확장되어, association을 만들 때 대상 리소스 계정의 IAM 정보를 함께 지정하는 방식으로 **다른 계정의 역할에 접근**할 수 있습니다. 예전에는 이 부분이 IRSA가 확실히 쉬웠던 영역이었습니다.
2. **현재 실무 권장 조합**: EC2 노드 워크로드는 Pod Identity, **Fargate는 여전히 IRSA만 가능**(Pod Identity가 DaemonSet 기반이라 Fargate에서 원리적으로 불가), 마이그레이션 기간에는 둘을 공존시켜도 됩니다. AWS의 신규 투자도 Pod Identity 쪽에 집중돼 있습니다.

---

## 25. 24 · 실습 D — 키 없이 AWS 호출 (Hands-on D · 40 min)

![슬라이드 25](eks-slides/p25.jpg)

1. 파라미터 하나를 SSM Parameter Store에 넣는다
2. IRSA로 파드가 그 값을 읽게 한다
3. **신뢰 정책의 `sub`를 일부러 틀리게 바꿔 실패를 확인한다**
4. 같은 것을 Pod Identity로 다시 구성한다
5. 두 방식의 설정 파일 · 명령 개수를 비교해 적는다

> 🛠 **실습 40분 — ③번을 반드시 하세요**

💡 **보충** — ③번이 이 실습의 핵심입니다. `sub` 조건은 `system:serviceaccount:<namespace>:<serviceaccount>` 형식이라 네임스페이스나 SA 이름을 하나만 틀려도 `AccessDenied: Not authorized to perform sts:AssumeRoleWithWebIdentity`가 납니다. 이 에러 메시지를 한 번 직접 보면, 나중에 운영에서 같은 증상을 만났을 때 어디를 볼지 즉시 알게 됩니다.

---

## 26. 25 · Service 타입 세 가지 — Service Types

![슬라이드 26](eks-slides/p26.jpg)

| 타입 | 동작 | 실무 판단 |
|---|---|---|
| `ClusterIP` | 클러스터 내부에서만 접근 | 기본값. 내부 통신용 |
| `NodePort` | 모든 노드의 특정 포트를 연다 | 직접 쓰는 일은 드물다 |
| `LoadBalancer` | 서비스마다 NLB/CLB를 하나씩 만든다 | 서비스가 늘면 LB도 늘어난다 |
| **`Ingress`** | **LB 하나를 여러 서비스가 경로로 나눠 쓴다** | **HTTP는 대부분 이쪽** |

> ⚠️ **Service 타입 LoadBalancer를 남발하면 로드밸런서 요금이 서비스 수만큼 붙습니다**

---

## 27. 26 · AWS Load Balancer Controller — The Controller

![슬라이드 27](eks-slides/p27.jpg)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: notes
  namespace: student1
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
    alb.ingress.kubernetes.io/group.name: training    # ALB를 공유한다
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: notes
                port:
                  number: 80
```

💡 **보충** — `group.name`이 비용 관점의 핵심입니다. 같은 `group.name`을 가진 Ingress들이 **ALB 하나를 공유**하므로, 수강생 20명이 각자 Ingress를 만들어도 ALB는 1개만 생깁니다. `target-type: ip`는 VPC CNI 환경에서 파드 IP로 직접 타게팅해 NodePort 홉을 없앱니다.

---

## 28. 27 · 실습 E — Ingress 노출 (Hands-on E · 30 min)

![슬라이드 28](eks-slides/p28.jpg)

- Ingress를 만들고 `group.name`을 반 전체 공통값으로 준다
- ALB 주소가 나올 때까지 `kubectl get ingress`로 확인한다
- 브라우저에서 접속해 응답을 확인한다
- 일부러 `healthcheck-path`를 틀리게 바꿔 unhealthy를 관찰한다

> 🛠 **실습 30분 — ALB 생성에 2~3분 걸립니다**

---

## 29. 28 · 오늘 만든 것 — What We Built

![슬라이드 29](eks-slides/p29.jpg)

| 구성 요소 | 상태 |
|---|---|
| 멀티스테이지 Dockerfile | 빌드 도구가 최종 이미지에 없음 · 비루트 실행 |
| ECR 리포지토리 | Immutable · push 시 스캔 · 수명주기 정책 |
| **이미지 태그** | **커밋 SHA — `latest` 없음** |
| EKS 클러스터 접근 | Access Entry + kubeconfig |
| **파드의 AWS 권한** | **IRSA와 Pod Identity 양쪽 구성 완료** |
| 외부 노출 | ALB Ingress · `group.name`으로 공유 |

---

## 30. 29 · 체크리스트 — Checklist

![슬라이드 30](eks-slides/p30.jpg)

**Day 3 종료 체크리스트**

- [ ] Dockerfile이 멀티스테이지로 되어 있다
- [ ] 이미지 태그가 커밋 SHA다 (`latest` 없음)
- [ ] ECR 리포지토리가 Immutable로 설정되어 있다
- [ ] 이미지 스캔이 켜져 있고 결과를 확인했다
- [ ] 수명주기 정책으로 오래된 이미지가 정리된다
- [ ] `aws eks update-kubeconfig`로 kubectl이 붙는다
- [ ] Access Entry로 본인 IAM 주체가 등록되어 있다
- [ ] 파드가 액세스 키 없이 AWS API를 호출했다
- [ ] IRSA와 Pod Identity를 둘 다 해 보고 차이를 말할 수 있다
- [ ] Ingress(ALB)로 외부에서 응답을 받았다

> ❗ **클러스터 · 노드그룹은 내일 그대로 쓴다 — 삭제하지 말 것**

---

## 31. 30 · 오늘의 핵심 3가지 — Three Takeaways

![슬라이드 31](eks-slides/p31.jpg)

1. **배포 단위가 jar에서 이미지로 바뀌었다 — 실행 환경까지 고정된다**
2. **`latest`를 쓰지 않는다 — 태그는 커밋 SHA, 리포지토리는 Immutable**
3. **파드도 키를 갖지 않는다 — IRSA / Pod Identity로 신원을 증명한다**

> **'신원을 증명한다' — 어제 GitHub, 오늘 파드. 같은 개념이 계속 반복됩니다**

---

## 32. 31 · 내일 예고 — Day 4 (Tomorrow)

![슬라이드 32](eks-slides/p32.jpg)

**내일 하는 것**

- `kubectl apply`로는 환경을 못 나눈다는 문제
- Kustomize — base와 overlay
- Helm — 차트 · values · 템플릿
- 둘의 판단 기준과 함께 쓰는 법
- 롤아웃 · 롤백 · 헬스체크 심화

**오늘과 이어지는 지점**

- 오늘 만든 클러스터에 그대로 올린다
- 이미지 태그를 values로 주입한다
- 환경별로 다른 것은 values로 분리
- ConfigMap 해시가 롤링 재시작을 만든다
- Day 7 ArgoCD가 이 매니페스트를 읽는다

---

## 33. Q&A

![슬라이드 33](eks-slides/p33.jpg)

---

## 부록 A. 오늘의 전체 흐름 한 장 정리

```mermaid
flowchart TB
    C["git push (커밋 a1b2c3d)"] --> GA["GitHub Actions<br/>OIDC로 AWS 인증 (키 0개)"]
    GA --> DB["docker build<br/>멀티스테이지 · 비루트"]
    DB --> EP["ECR push :a1b2c3d<br/>Immutable · 재push 거부"]
    EP --> SC["스캔 (Basic / Enhanced)"]
    SC --> LC["수명주기 정책<br/>오래된 이미지 정리"]
    EP --> K["kubectl apply<br/>Deployment · Service"]
    K --> POD["Pod"]
    POD -->|"IRSA 또는 Pod Identity"| AWS["AWS API 호출<br/>(저장된 키 없음)"]
    K --> ING["Ingress (ALB)<br/>group.name 으로 LB 공유"]
    ING --> U["외부 사용자"]
```

## 부록 B. 자주 막히는 지점 — 빠른 진단표

| 증상 | 원인 | 조치 |
|---|---|---|
| `ImageTagAlreadyExistsException` | 리포지토리가 Immutable인데 같은 태그 재push | 정상 동작. 새 커밋 SHA로 태그 |
| 파드가 `ImagePullBackOff` | 노드 역할에 ECR pull 권한 없음 | 노드그룹 IAM Role에 `AmazonEC2ContainerRegistryReadOnly` |
| `kubectl` 이 `Unauthorized` | Access Entry 미등록 | `aws eks create-access-entry` + `associate-access-policy` |
| `AccessDenied: sts:AssumeRoleWithWebIdentity` | 신뢰정책 `sub` 문자열 불일치 | `system:serviceaccount:<ns>:<sa>` 정확히 확인 |
| Pod Identity 설정했는데 권한이 없음 | association 생성 전에 뜬 파드 | `kubectl rollout restart deploy/...` |
| Pod Identity가 Fargate에서 안 됨 | Agent가 DaemonSet 기반 | Fargate는 IRSA 사용 |
| Ingress에 ADDRESS가 안 뜸 | ALB 생성 대기(2~3분) 또는 서브넷 태그 누락 | `kubectl describe ingress`로 이벤트 확인 |
| 1.35 업그레이드 후 노드가 안 뜸 | cgroup v1 노드 / containerd 1.x | AL2023·Bottlerocket + containerd 2.x로 전환 |
| 캐시가 매번 깨짐 | `COPY . .`을 먼저 함 | 의존성 파일 → `RUN dependencies` → 소스 순서로 |

---

## 참고 자료 (최신화 근거)

- [Amazon EKS Kubernetes version release calendar | AWS Docs](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-standard.html)
- [Kubernetes v1.35 CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.35.md)
- [Amazon ECR Release Notes](https://docs.aws.amazon.com/AmazonECR/latest/userguide/amazon-ecr-release-notes.rss)
- [Amazon ECR now supports exceptions to tag immutability (2025-07)](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-ecr-exceptions-tag-immutability/)
- [ImageTagMutabilityExclusionFilter — ECR API Reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_ImageTagMutabilityExclusionFilter.html)
- [Scan images for software vulnerabilities in Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)
- [Amazon EKS Pod Identity cross-account access (2025-06)](https://aws.amazon.com/about-aws/whats-new/2025/06/amazon-eks-pod-identity-cross-account-access)
- [Multi Account Strategy — EKS Best Practices Guides](https://aws.github.io/aws-eks-best-practices/security/docs/multiaccount/)
