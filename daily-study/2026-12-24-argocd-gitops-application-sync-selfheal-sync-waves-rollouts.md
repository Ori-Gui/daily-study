# [2026-12-24] Argo CD GitOps — Application·AppProject·ApplicationSet과 동기화 루프, drift 감지·sync-wave·Argo Rollouts Canary까지

> **한 줄 핵심 요약**: Argo CD는 **CI가 Git에 커밋한 선언 상태(desired state)를 클러스터 밖에서 Pull 해와, 클러스터 안의 live 상태와 계속 비교(diff)하고 차이만 조정(reconcile)** 하는 Kubernetes CD 컨트롤러입니다. 배포 권한을 CI에서 떼어내고 Git을 단일 진실 원천(SSOT)·이력·롤백 지점으로 만들지만, **`Synced`(Git과 같은가)와 `Healthy`(실제로 정상인가)는 다른 축**이고, `prune`·`selfHeal`·`ignoreDifferences`의 기본값과 적용 범위를 모르면 자동화가 수동 핫픽스를 되돌리거나, mutating webhook·HPA·CRD 직렬화 차이 때문에 **동기화 직후에도 영원히 `OutOfSync`** 로 남습니다. 2026-12 최신 stable은 **v3.6.7**(2026-12-15)입니다. (무중단 롤아웃·프로브는 11-26, Terraform과의 역할 분담은 12-16, CI에서 OIDC 배포는 12-13, Jenkins Pipeline은 12-20, 관측성은 11-30 노트와 이어집니다.)

---

## 1. 개념 및 동작 원리

### 1.1 Push 배포 vs Pull 배포(GitOps)

| 방식 | 흐름 | 클러스터 자격 증명은 어디에 | drift(수동 변경) 감지 | 배포 이력·롤백 |
| --- | --- | --- | --- | --- |
| **Push(전통적 CI/CD)** | Jenkins/GitHub Actions가 `kubectl apply`·`helm upgrade` 직접 실행 | **CI 러너가 kubeconfig(또는 cluster-admin) 보유** | 없음 — 다음 파이프라인 실행 전까지 모름 | 파이프라인 실행 로그, `kubectl rollout history` |
| **Pull(GitOps)** | CI는 이미지 빌드·푸시 후 **매니페스트 변경을 Git에 커밋**. 클러스터 안 에이전트가 Git을 Pull 해 반영 | **클러스터 안에만 존재**(CI는 Git push 권한만) | 컨트롤러가 주기적으로 비교해 감지 | Git 커밋 SHA, `git revert` |

**OpenGitOps 4원칙**: ① 선언형(Declarative — 원하는 상태를 선언) ② 버전 관리·불변(Versioned and Immutable — Git에 저장된 것만 반영) ③ 자동 Pull(Pulled Automatically — 에이전트가 당겨온다) ④ 지속 조정(Continuously Reconciled — 실제 상태를 계속 맞춘다).

- 핵심은 **"배포 = 클러스터에 무언가를 밀어 넣는 사건"이 아니라 "Git과 클러스터 사이의 차이를 없애는 상태"** 라는 점입니다. 그래서 배포가 끝났는지 여부는 "명령이 성공했나"가 아니라 **Application의 sync/health 상태**로 판단합니다.
- CI의 책임은 `테스트 → 이미지 빌드 → 레지스트리 푸시 → config repo의 태그/다이제스트 커밋`까지이고, **클러스터에는 아무 권한이 없습니다**(12-13 GitHub Actions의 OIDC 무키 배포 이전에, 더 나아가 CI가 클러스터 API를 아예 못 보게 만드는 구조).

```text
[CI: GitHub Actions / Jenkins]             [Git: config repo]               [Kubernetes Cluster]
  test → build → push image   ──commit──▶  apps/overlays/prod/  ◀──pull────  ┌──────────────────────────┐
  (cluster 권한 없음)                        image: 1.4.2                     │ repo-server: clone/render  │
                                                                              │ application-controller:    │
                                                                              │   desired(Git) vs live     │
                                                                              │   → OutOfSync면 Sync       │
                                                                              │ argocd-server: UI/API/웹훅 │
                                                                              └────────────┬─────────────┘
                                                                                           │ apply (kube-apiserver)
                                                                                           ▼
                                                                             Deployment / Service / Rollout ...
```

### 1.2 Argo CD 구성요소와 조정 루프

| 컴포넌트 | 역할 | 실무에서 보는 지점 |
| --- | --- | --- |
| **argocd-server** | API·UI·gRPC/REST, Git 웹훅 수신(`/api/webhook`) | `argocd` CLI가 붙는 곳. 외부 노출은 Ingress + SSO/OIDC 뒤로 |
| **repo-server** | Git clone/캐시, Helm/Kustomize/plain 렌더링(`helm template`, `kustomize build`) | **모든 repo 자격 증명을 들고 있는 고가치 표적**. CPU·메모리 병목도 여기서 나기 쉬움 |
| **application-controller** | Application의 desired vs live 비교, 동기화 작업 실행, health 평가 | StatefulSet(HA 시 샤딩). `--self-heal-timeout-seconds` 등 핵심 플래그 |
| **applicationset-controller** | ApplicationSet 제너레이터를 평가해 Application CR 생성·정리 | 생성된 Application은 ApplicationSet이 소유(직접 수정해도 다음 reconcile에 덮임) |
| **notifications-controller** | 동기화 실패·health 악화 등을 Slack/웹훅/이메일로 발송 | `argocd-notifications-cm` |
| **Redis** | 렌더링·비교 결과 캐시 | **진실 원천이 아님** — 죽어도 상태는 Application CR·Git에서 복구 |
| **dex(선택)** | OIDC 브로커(또는 OIDC 직접 연동) | SSO 그룹을 `argocd-rbac-cm` 정책에 매핑 |

**두 개의 루프**

1. **비교(refresh) 루프**: repo-server가 Git revision을 렌더링한 desired와, 클러스터에서 읽은 live를 비교해 `Synced`/`OutOfSync`를 갱신합니다. 기본 주기 `timeout.reconciliation: 120s` + 최대 60s 지터(최대 약 3분)이고, Git 웹훅이나 UI의 Refresh로 즉시 당길 수 있습니다.
2. **동기화(sync) 루프**: `OutOfSync`이고 Sync가 트리거되면(수동 또는 automated) 정해진 순서(phase → wave → kind → name)로 apply하고, 결과·revision을 `status.operationState`·`status.history`에 남깁니다.

- **Application이 수정한 리소스 추적**: apply 시 `argocd.argoproj.io/tracking-id`(또는 label)로 소유를 표시하고, 기본 client-side apply는 `kubectl.kubernetes.io/last-applied-configuration`을 이용한 **3-way merge** 패치를 만듭니다. 이 어노테이션이 262,144바이트 제한을 넘으면 `ServerSideApply=true`가 필요합니다(1.7절).
- **Application이 곧 배포 단위**입니다. Application 하나가 `OutOfSync`여도 다른 Application은 영향받지 않고, sync wave·hook·history·rollback도 Application 단위로 기록됩니다.

### 1.3 핵심 오브젝트 — Application·AppProject·ApplicationSet

**Application**: "어느 Git 경로를 → 어느 클러스터·네임스페이스에 → 어떤 정책으로" 동기화할지 정의합니다.

```yaml
# apps/prod/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: example-api-prod
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # Application 삭제 시 managed 리소스도 cascade 삭제
spec:
  project: spring-apps
  source:
    repoURL: https://github.com/Ori-Gui/example-config.git
    targetRevision: main                       # branch/tag/commit SHA 모두 가능(배포 재현엔 SHA·tag 권장)
    path: apps/overlays/prod
  destination:
    server: https://kubernetes.default.svc     # in-cluster
    namespace: app-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false                        # 렌더 결과가 비면 prune 폭주 방지(기본 안전장치)
    retry:
      limit: 3
      backoff: { duration: 10s, factor: 2, maxDuration: 3m }
    syncOptions:
      - CreateNamespace=true
      - PruneLast=true
      - ApplyOutOfSyncOnly=true
      - RespectIgnoreDifferences=true
    managedNamespaceMetadata:                  # CreateNamespace와 함께 쓸 때 namespace 라벨/어노테이션
      labels:
        pod-security.kubernetes.io/enforce: restricted
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas                       # HPA가 조정하는 값
```

**AppProject**: Application이 접근할 수 있는 **repo·destination·리소스 종류**를 경계 짓습니다. `default` 프로젝트는 사실상 전부 허용하므로 실무에서는 서비스/팀 단위 프로젝트를 만듭니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: spring-apps
  namespace: argocd
spec:
  description: Spring Boot 서비스 (dev/prod)
  sourceRepos:
    - https://github.com/Ori-Gui/example-config.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: app-dev
    - server: https://kubernetes.default.svc
      namespace: app-prod
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
  orphanedResources:
    warn: true                                 # Git에 없는데 클러스터에 남은 리소스 경고
  roles:
    - name: readonly
      policies:
        - p, proj:spring-apps:readonly, applications, get, spring-apps/*, allow
```

- **주의**: Application CR을 `argocd` 외 다른 네임스페이스에 두려면 AppProject `sourceNamespaces`에 그 네임스페이스를 명시해야 합니다. `clusterResourceWhitelist`를 비워 두면 Namespace·CRD·ClusterRole 같은 클러스터 스코프 리소스는 동기화가 거부됩니다.

**ApplicationSet**: 하나의 템플릿으로 여러 Application을 찍어냅니다(환경·클러스터·PR 미리보기). 제너레이터는 List, Cluster, Git(files/directories), Matrix, Merge, SCM Provider, Pull Request, Cluster Decision Resource, Plugin, OCI 등이 있습니다.

```yaml
# apps/applicationset.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: example-api
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
            namespace: app-dev
          - env: prod
            namespace: app-prod
  template:
    metadata:
      name: "example-api-{{.env}}"
      labels:
        app.kubernetes.io/part-of: example-api
    spec:
      project: spring-apps
      source:
        repoURL: https://github.com/Ori-Gui/example-config.git
        targetRevision: main
        path: "apps/overlays/{{.env}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{.namespace}}"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

- ApplicationSet이 만든 Application의 `spec.syncPolicy.automated`를 UI에서 잠깐 바꿔도 **ApplicationSet이 다시 reconcile하면 원복**됩니다. 일시 정지는 ApplicationSet 템플릿/제너레이터 값이나 annotation 기반 제어로 해야 합니다.
- **App of Apps**(부모 Application이 자식 Application CR을 리소스로 포함)와 **ApplicationSet**은 목적이 겹칩니다. 신규 설계라면 ApplicationSet을 먼저 검토하는 편이 삭제·추가가 선언적입니다. App of Apps는 자식 Application에 finalizer를 걸어 부모 삭제 시 cascade가 되게 합니다.

### 1.4 상태 읽기 — Sync와 Health는 별개 축

| 축 | 값 | 의미 |
| --- | --- | --- |
| **Sync status** | `Synced` | 렌더된 desired와 live가 같다(비교 규칙상) |
| | `OutOfSync` | 차이가 있다 — 또는 Git에 없는데 live에 있어서 prune 대상이다 |
| | `Unknown` | 비교 실패(렌더 오류·API 오류) |
| **Health status** | `Healthy` | 리소스별 health 평가가 모두 정상 |
| | `Progressing` | 롤아웃·파드 기동 중 |
| | `Degraded` | 실패 상태(CrashLoopBackOff, ImagePullBackOff 등) |
| | `Suspended` | CronJob 등 일시 중지 |
| | `Missing` | desired 리소스가 live에 아직 없음 |

- **`Synced + Degraded`**: Git과 똑같이 적용됐지만 파드가 안 뜸(이미지 태그 오타, 잘못된 ConfigMap, 프로브 실패). sync 성공은 배포 성공이 아닙니다.
- **`OutOfSync + Healthy`**: 서비스는 정상인데 비교가 어긋남. HPA가 replicas를 바꿨거나, admission webhook이 필드를 주입했거나, prune 미실행으로 잔여 리소스가 있는 경우가 대표적입니다(1.5절).
- **`status.history`**: sync 성공마다 revision·파라미터 스냅샷이 쌓이고, `operationState.syncResult.resources`에 리소스별 결과가 남습니다. `argocd app history <APP>`로 확인합니다.
- **Health 평가 주체**: 내장 health check(Deployment/StatefulSet/DaemonSet/Service/Ingress/Job/Application 등)가 우선이고, CRD는 `argocd-cm`의 `resource.customizations.health.<group>_<Kind>` Lua 스크립트로 평가를 정의할 수 있습니다. 정의가 없으면 대부분 항상 Healthy로 보여 **롤아웃 완료를 잘못 판단**할 수 있습니다.

### 1.5 Diff·정규화 — "동기화 직후 OutOfSync"의 원인과 `ignoreDifferences`

성공적으로 sync한 직후에도 `OutOfSync`가 되는 정상적인 원인들:

| 원인 | 예 | 대응 |
| --- | --- | --- |
| 클러스터가 채우거나 지우는 필드 | `metadata.managedFields`, `status`, deployment의 `generation` | Argo CD가 기본 정규화하지만 CRD는 직접 확인 |
| **mutating webhook / admission controller** | 사이드카 주입, 어노테이션 자동 추가(예: Istio, cert-manager) | `ignoreDifferences`(`managedFieldsManagers` 또는 `jqPathExpressions`) |
| **HPA** | Deployment `spec.replicas`를 HPA가 변경 | `/spec/replicas` 무시 + `RespectIgnoreDifferences=true` |
| Helm 템플릿의 비결정 함수 | `randAlphaNum`, `now` 같은 함수가 매 렌더마다 다른 값 | 고정값·checksum 주석으로 옮김 |
| CRD의 타입 직렬화 차이 | `cpu: 100m` → live는 `0.1` | `argocd-cm`의 `resource.customizations.knownTypeFields`(예: Rollout의 `spec.template.spec` → `core/v1/PodSpec`) |
| HPA 오브젝트 `spec.metrics` 순서 재정렬 | 컨트롤러가 순서를 바꿈 | Git에서 같은 순서로 쓰거나 무시 |
| prune 비활성화 | Git에서 리소스를 지웠는데 live에 남음 | `--prune` 또는 `automated.prune: true` |

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      name: example-api
      jsonPointers:
        - /spec/replicas
    - group: apps
      kind: Deployment
      jqPathExpressions:
        - .spec.template.spec.initContainers[]? | select(.name == "injected")
    - group: "*"
      kind: "*"
      managedFieldsManagers:
        - kube-controller-manager
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true   # sync 패치 계산에도 ignore 규칙 적용(기본은 diff에서만!)
```

- **`ignoreDifferences`는 기본적으로 diff 표시에서만 봅니다.** sync 시에는 desired를 그대로 3-way merge 패치로 보내므로, `RespectIgnoreDifferences=true`가 없으면 `/spec/replicas`가 Git 값(예: 2)으로 덮여 **HPA와 sync가 서로 되돌리는 싸움**이 납니다(이 옵션은 이미 live에 있는 리소스에만 유효). 근본 해결은 Deployment 매니페스트에서 `replicas` 자체를 빼고 HPA에만 맡기는 것입니다.
- 리소스 단위로는 annotation `argocd.argoproj.io/ignore-differences`(JSON Pointer만 지원)를 쓸 수 있고, Application 수준 규칙과 병합됩니다. 시스템 전역은 `argocd-cm`의 `resource.customizations.ignoreDifferences.*`에 둡니다.
- JQ식 평가 기본 제한은 1초(`ignore.normalizer.jq.timeout`으로 조정). 복잡한 JQ를 쓰면 "JQ patch execution timed out"이 납니다.

### 1.6 Sync 정책 — automated·prune·selfHeal·retry의 정확한 의미

| 옵션 | 기본값 | 실제 동작 |
| --- | --- | --- |
| `automated: {}` | 꺼짐 | `OutOfSync`일 때만 자동 sync. `Synced`·오류 상태에서는 시도하지 않음 |
| `automated.prune` | `false` | Git에서 사라진 리소스를 **삭제**. 기본이 false인 건 안전장치 |
| `automated.selfHeal` | `false` | live가 Git과 달라지면 자동 sync 재시도(기본 5초 간격, `--self-heal-timeout-seconds`) |
| `automated.allowEmpty` | `false` | 렌더 결과가 빈 매니페스트일 때 prune으로 전부 삭제되는 것을 차단 |
| `automated.enabled` | `null`(켜짐) | `false`로 두면 prune/selfHeal 설정을 유지한 채 auto-sync만 끔(롤백·점검용) |
| `retry.limit` / `backoff` | 자동 sync 기본 재시도 5회 | 지수 백오프(기본 5s, factor 2, maxDuration 3m). `-1`은 무제한 |
| `manualDefaults` | 없음 | 수동 sync의 기본값(prune·dryRun 등)을 Application에 선언. 설정하면 기본 prune=true가 되므로 주의 |

- **같은 SHA + 같은 파라미터당 한 번**만 자동 sync를 시도합니다. 실패한 동기화는 별도 변경이나 retry가 없으면 같은 SHA로 다시 시도하지 않습니다. `selfHeal: true`는 예외적으로 Git 변경 없이도 live drift를 되돌립니다.
- **`retry`를 켜 두면** 일시적 API 오류·CRD 전파 지연 같은 실패를 사람 개입 없이 회복할 수 있습니다.
- **자동 sync가 되돌리는 것도 정상 동작**입니다: `kubectl edit`로 수정한 설정이 selfHeal로 원복됩니다. 핫픽스는 반드시 Git에 커밋해야 하며, 긴급 시에는 `automated.enabled: false`(또는 auto-sync 비활성)로 잠시 멈춘 뒤 반영합니다.
- **rollback과 auto-sync**: auto-sync가 켜진 Application은 기본적으로 롤백이 거부됩니다(롤백해도 곧 Git 최신으로 다시 동기화되므로). Argo CD는 rollback-aware 설정을 제공하지만, 운영 원칙은 **`git revert`로 되돌리기**입니다.

### 1.7 Sync 옵션과 순서 — phase·sync-wave·hook·prune

**적용 순서**: ① phase(PreSync → Sync → PostSync) ② sync-wave 정수(작은 값 먼저, 음수 가능) ③ 리소스 kind(네임스페이스 → 일반 리소스 → CR) ④ 이름. **wave 사이에는 기본 2초 지연**(`ARGOCD_SYNC_WAVE_DELAY`)이 있어 다른 컨트롤러가 반응할 틈을 줍니다. ** prune은 wave 역순(높은 wave부터)** 으로 일어납니다.

```yaml
# wave 예시: CRD → Namespace → 설정 → 워크로드 → 모니터링
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: rollouts.argoproj.io
  annotations:
    argocd.argoproj.io/sync-wave: "-2"
---
apiVersion: v1
kind: Namespace
metadata:
  name: app-prod
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: example-api
  namespace: app-prod
  annotations:
    argocd.argoproj.io/sync-wave: "0"
---
apiVersion: v1
kind: Service
metadata:
  name: example-api
  namespace: app-prod
  annotations:
    argocd.argoproj.io/sync-wave: "1"
```

**Hook** — 리소스에 `argocd.argoproj.io/hook` 어노테이션을 붙여 phase에 배치합니다. 정상 sync에서는 **hook이 아니라 일반 매니페스트만** 대상으로 하되, phase 실패 시 전체 sync가 실패합니다.

| Hook | 실행 시점 | 용도 |
| --- | --- | --- |
| `PreSync` | 매니페스트 적용 전 | DB 마이그레이션 Job, 스키마 검증 |
| `Sync` | PreSync 성공 후, 매니페스트와 같은 시점 | 특수한 순서가 필요한 작업 |
| `PostSync` | 모든 리소스가 Healthy가 된 뒤 | 스모크 테스트, 캐시 워밍, 알림 |
| `SyncFail` | sync 실패 시 | 실패 정리·알림 |
| `PreDelete` / `PostDelete` | Application 삭제 시 | 백업, 정리(전체 Application 삭제일 때만) |
| `Skip` | 적용하지 않음 | 조건부 비활성화 |

```yaml
# apps/overlays/prod/migrate-job.yaml (PreSync 훅 — 멱등해야 함)
apiVersion: batch/v1
kind: Job
metadata:
  name: example-api-migrate
  namespace: app-prod
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
    argocd.argoproj.io/sync-wave: "-1"
spec:
  backoffLimit: 1
  ttlSecondsAfterFinished: 600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: ghcr.io/ori-gui/example-api:1.4.2
          envFrom:
            - secretRef: { name: example-api-db }
          args: ["--spring.profiles.active=migrate"]   # Flyway migrate 후 종료하는 프로필
```

- **hook delete policy**: `HookSucceeded`(성공 시 삭제), `HookFailed`(실패 시 삭제), `BeforeHookCreation`(다음 실행 전에 이전 hook 삭제 — 매 배포마다 같은 이름의 Job이 다시 돌게 하는 표준 조합).
- **선택적 sync(selective sync)에서는 hook이 실행되지 않습니다.** `argocd app sync --resource`로 리소스 하나만 동기화하면 마이그레이션 Job도 돌지 않습니다.
- **hook 실패는 기본적으로 sync를 실패로 만듭니다** — 마이그레이션 검증을 PreSync에 두면 잘못된 배포를 차단하는 게이트가 됩니다. 단, 롤백은 자동이 아니므로 이전 이미지로 `git revert`해야 합니다.
- **Helm의 `helm.sh/hook`과 Argo CD hook을 섞으면 순서를 추론하기 어려워집니다.** 순서 제어가 필요한 Job은 Argo CD annotation으로 명시하는 편이 명확합니다.

**자주 쓰는 syncOptions**

| 옵션 | 하는 일 | 언제 |
| --- | --- | --- |
| `CreateNamespace=true` | 대상 네임스페이스가 없으면 생성 | 신규 환경 |
| `PruneLast=true` | prune을 마지막 암묵적 wave로 미룸 | 새 버전이 뜬 뒤 옛 리소스 삭제 |
| `ApplyOutOfSyncOnly=true` | OutOfSync 리소스만 apply | 리소스가 많은 앱의 sync 시간·API 부하 감소 |
| `PrunePropagationPolicy=foreground\|background\|orphan` | prune 삭제 전파 정책(기본 **foreground**) | Namespace 삭제 지연·고아 리소스 제어 |
| `ServerSideApply=true` | `kubectl apply --server-side --force-conflicts` | 어노테이션 256KiB 초과, 다른 관리자와 필드 소유 충돌 |
| `Replace=true` / `Force=true` | replace/create, 삭제 후 재생성 | 큰 리소스, 매번 다시 돌려야 하는 Job — **파괴적** |
| `RespectIgnoreDifferences=true` | sync 패치에도 ignoreDifferences 적용 | HPA·webhook 변이 필드 |
| `SkipDryRunOnMissingResource=true` | CRD가 아직 없는 CR의 dry-run 생략 | 컨트롤러가 나중에 CRD를 만드는 경우 |
| `Validate=false` | kubectl 스키마 검증 생략 | 부분 매니페스트(SSA 패치) |

**리소스별 어노테이션**(Application 정책보다 우선): `Prune=false`(절대 prune 안 함), `Prune=confirm`(삭제 전 수동 승인 — Namespace 등), `Delete=false`(Application 삭제 시 남김 — PVC 등), `Delete=confirm`, `SkipHealthCheck=true`(적용 즉시 healthy로 간주해 다음 wave 진행).

### 1.8 Helm·Kustomize 렌더링과 멀티소스

| 방식 | Argo CD가 하는 일 | 실무 포인트 |
| --- | --- | --- |
| plain YAML | 디렉터리 내 YAML 그대로 | 작은 앱·학습용 |
| **Kustomize** | `kustomize build <path>` | `base` + `overlays/{dev,prod}`. `kustomize.images`로 이미지 태그 치환 |
| **Helm** | `helm template`로 렌더(클러스터에 Helm release Secret을 만들지 않음) | `helm releaseName`, `valueFiles`, `values`, `parameters`, `includeCrds`. **`helm rollback`은 없고 Argo CD history/`git revert`로 되돌림** |
| Jsonnet | `jsonnet`/`go-jsonnet` | 드묾 |

```yaml
# Kustomize overlay 예시
# apps/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: app-prod
resources:
  - ../../base
images:
  - name: ghcr.io/ori-gui/example-api
    newTag: 1.4.2          # CI가 커밋으로 바꾸는 값 (가능하면 digest 고정)
replicas:
  - name: example-api
    count: 2               # HPA를 쓴다면 여기서 빼고 Deployment에도 replicas를 두지 않는다
patches:
  - path: patch-resources.yaml
```

**멀티소스(`spec.sources`)**: Helm chart는 차트 저장소에서, values는 사내 Git에서 가져오는 조합이 가능합니다(2.6+).

```yaml
spec:
  sources:
    - repoURL: https://charts.example.com
      chart: example-api
      targetRevision: 1.4.2                 # chart version — 고정
      helm:
        valueFiles:
          - $values/apps/prod/values.yaml   # ref로 지정한 소스의 파일 참조
    - repoURL: https://github.com/Ori-Gui/example-config.git
      targetRevision: main
      ref: values
```

- **chart 버전을 `targetRevision`에 고정**하지 않으면 업스트림 차트 릴리스만으로 운영이 바뀔 수 있습니다. 반대로 `values`를 별도 Git에 두면 앱 릴리스와 설정 변경을 따로 리뷰할 수 있습니다.

### 1.9 Progressive Delivery — Argo Rollouts

Deployment의 RollingUpdate는 `maxSurge/maxUnavailable`로 파드 수를 조절할 뿐 **트래픽 비율·자동 판정·자동 중단**이 없습니다. Argo Rollouts는 `Rollout` CRD로 Canary/Blue-Green을 선언하고, AnalysisTemplate(예: Prometheus 성공률)으로 승격·중단을 자동화합니다. Argo CD는 Rollout CR도 일반 리소스처럼 동기화하며, Rollout용 health 평가가 내장돼 있습니다.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: example-api
  namespace: app-prod
spec:
  replicas: 4
  revisionHistoryLimit: 2
  selector:
    matchLabels: { app: example-api }
  template:
    metadata:
      labels: { app: example-api }
    spec:
      containers:
        - name: app
          image: ghcr.io/ori-gui/example-api:1.4.2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: 8080 }
  strategy:
    canary:
      maxSurge: "25%"
      maxUnavailable: 0
      analysis:
        templates:
          - templateName: success-rate
        args:
          - name: app
            value: example-api
      steps:
        - setWeight: 10
        - pause: { duration: 2m }
        - setWeight: 30
        - pause: { duration: 5m }
        - setWeight: 100
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: app-prod
spec:
  args:
    - name: app
  metrics:
    - name: success-rate
      interval: 1m
      count: 3
      successCondition: result[0] >= 0.99
      failureLimit: 1
      provider:
        prometheus:
          address: http://prometheus.monitoring.svc:9090
          query: |
            sum(rate(http_server_requests_seconds_count{app="{{args.app}}", status!~"5.."}[2m]))
            / sum(rate(http_server_requests_seconds_count{app="{{args.app}}"}[2m]))
```

- **트래픽 라우터가 없으면** 가중치는 **파드 수 비율로 근사**합니다(10개 중 10% → 새 ReplicaSet 1개). 정확한 비율은 NGINX Ingress canary annotation, ALB, Gateway API, 서비스 메시 같은 traffic router와 함께 써야 합니다.
- **분석 실패** → 자동 abort(안정 버전으로 복귀). 무한 대기 `pause: {}`는 `kubectl argo rollouts promote`로 수동 승격합니다. `abort`·`undo`·`retry`로 개입하며, `kubectl argo rollouts get rollout example-api -n app-prod --watch`로 진행을 봅니다.
- **Blue-Green**은 `activeService`/`previewService`로 두 Service를 두고, `autoPromotionEnabled: false`면 preview를 확인한 뒤 `promote`로 전환합니다. `previewReplicaCount`·`scaleDownDelaySeconds`로 자원·전환 지연을 조정합니다.
- Rollout은 Deployment를 대체하는 CRD이므로 **같은 파드를 Deployment와 Rollout이 동시에 관리하면 안 됩니다**(selector 충돌·이중 배포).

### 1.10 알림·권한·멀티클러스터

- **알림**: `argocd-notifications-cm`에 트리거(`on-sync-failed`, `on-health-degraded`, `on-sync-status-unknown` 등)·템플릿·subscriptions(Slack 채널, 웹훅)을 선언합니다. "Git 변경 후 sync 성공/실패"를 배포 결과의 1차 신호로 삼고, 헬스 악화는 관측성(11-30)과 연결합니다.
- **RBAC**: `argocd-rbac-cm`의 `policy.csv`(Casbin)로 `applications, sync/get/delete` 권한을 프로젝트·Application 패턴 단위로 부여합니다. `policy.default: role:readonly`로 기본 거부, SSO(OIDC) 그룹을 role에 매핑(`g, dev-team, role:deployer`), 로컬 admin 계정은 비밀번호를 강한 값으로 두거나 비활성화합니다. UI/CLI에 보이는 것과 API 권한은 같은 정책으로 평가됩니다.
- **멀티클러스터**: 클러스터를 Argo CD에 등록(`argocd cluster add`)하고 Application `destination.server`로 지정합니다. ApplicationSet의 **Cluster generator**로 모든 등록 클러스터에 같은 앱을 배포하거나, Matrix generator로 `(클러스터 × 환경)` 조합을 만들 수 있습니다. 허브 하나가 모든 클러스터 자격 증명을 들게 되므로 AppProject `destinations`로 범위를 좁히고, 클러스터 신뢰 경계에 따라 허브를 나눕니다.
- **고가용성**: `argocd-server`·`repo-server` 다중 replica, application-controller StatefulSet 샤딩, Redis HA. repo-server 캐시는 성능에 중요하지만 **진실 원천은 아님**을 전제로 장애 시나리오를 세웁니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 저장소 구조와 이미지 승격(promotion)

**앱 코드 저장소와 배포 설정 저장소를 분리**합니다. 앱 저장소 CI는 테스트·빌드 후 이미지 다이제스트를 고정하고, config 저장소에 태그/다이제스트를 커밋합니다.

```text
example-api/ (앱 저장소)                example-config/ (배포 저장소)
├─ src/ main/ test/                     ├─ apps/
├─ Dockerfile                           │  ├─ base/
└─ .github/workflows/ci.yaml            │  │  ├─ kustomization.yaml
   (test → build → push →               │  │  ├─ deployment.yaml
    config repo에 newTag 커밋)           │  │  ├─ service.yaml
                                        │  │  └─ migrate-job.yaml
                                        │  ├─ overlays/
                                        │  │  ├─ dev/kustomization.yaml
                                        │  │  └─ prod/kustomization.yaml
                                        │  └─ applicationset.yaml
                                        └─ argocd/
                                           ├─ project.yaml
                                           └─ notifications.yaml
```

```yaml
# .github/workflows/ci.yaml (발췌) — 이미지 푸시 후 config repo에 태그 커밋
jobs:
  build-and-promote:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - name: Build and push image
        run: |
          IMAGE=ghcr.io/ori-gui/example-api
          docker build -t "$IMAGE:${{ github.sha }}" .
          docker push "$IMAGE:${{ github.sha }}"
          DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE:${{ github.sha }}" | cut -d@ -f2)
          echo "DIGEST=$DIGEST" >> "$GITHUB_ENV"
      - name: Commit image update to config repo
        env:
          CONFIG_REPO_TOKEN: ${{ secrets.CONFIG_REPO_TOKEN }}
        run: |
          git clone "https://x-access-token:${CONFIG_REPO_TOKEN}@github.com/Ori-Gui/example-config.git" config
          cd config
          cd "apps/overlays/${TARGET_ENV:-prod}"
          kustomize edit set image "ghcr.io/ori-gui/example-api=ghcr.io/ori-gui/example-api@${DIGEST}"
          git config user.name "ci-bot"
          git config user.email "ci-bot@users.noreply.github.com"
          git commit -am "chore: promote example-api ${DIGEST:7:12}"
          git push
```

- **태그가 아니라 다이제스트(`@sha256:...`)로 고정**하면 같은 태그를 다시 푸시해도 배포 내용이 바뀌지 않습니다. 최소한 `latest`는 금지합니다.
- Argo CD **Image Updater**를 쓰면 이미지 저장소를 감시해 Application에 annotation으로 등록된 이미지를 자동 갱신할 수 있습니다(write-back 방식: Argo CD annotation 직접 변경 또는 Git 브랜치에 PR/커밋). Git PR 방식이 리뷰 기록을 남겨 운영에 유리합니다.
- **승격은 PR**입니다: dev overlay에 먼저 반영해 검증 → prod overlay PR 리뷰·머지 → Argo CD가 감지. 이 PR이 곧 배포 승인 절차이고 감사 기록입니다.

### 2.2 자주 터지는 함정 표

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| sync 직후 `OutOfSync` | webhook 변이·HPA replicas·CRD 직렬화(`100m`/`0.1`)·status 필드 | `ignoreDifferences` + `RespectIgnoreDifferences=true`, `knownTypeFields` |
| HPA와 sync가 `replicas`를 서로 덮음 | Deployment에 `replicas`가 있고 auto-sync | 매니페스트에서 `replicas` 제거, HPA에 위임 |
| `kubectl edit`로 고친 값이 사라짐 | `selfHeal: true` | 정상 동작 — Git에 커밋. 긴급 시 auto-sync 일시 중지 |
| `prune`로 Namespace·PVC까지 삭제 | auto-prune + 네임스페이스 매니페스트를 Git에서 삭제 | `Prune=false`/`Prune=confirm`, PVC는 `Delete=false`, `PruneLast` |
| Git 경로 오타·렌더 실패로 앱이 비었는데 전부 삭제됨 | 빈 렌더 + prune | `allowEmpty: false`(기본) 유지, kustomize path 해당 디렉터리에 `kustomization.yaml` 확인 |
| Secret 평문이 Git에 | K8s Secret은 base64 | Sealed Secrets / SOPS / External Secrets Operator / Vault, AppProject `sourceRepos` 제한 |
| CR을 설치하자마자 sync 실패 | CRD가 같은 sync에 없거나 dry-run 실패 | CRD를 별도 wave/app으로 먼저 배포, `SkipDryRunOnMissingResource=true` |
| Helm `values` 파일 참조 실패 | 멀티소스 `ref`·`$values/` 경로 오타 | `ref: values`와 `valueFiles: [$values/...]` 확인 |
| repo-server OOM·렌더 느림 | 큰 chart·많은 repo clone·동시 렌더 | repo 캐시·리소스 한도 상향, `ApplyOutOfSyncOnly=true`, repo 수 정리 |
| Application 삭제했는데 리소스가 남음 | finalizer 없음 | cascade를 원하면 `resources-finalizer.argocd.argoproj.io`(기본 foreground) |
| Application 삭제했는데 리소스까지 전부 삭제됨 | finalizer 있음 + cascade | 유지하려면 finalizer 제거 후 삭제 또는 annotation `Delete=false` |
| 선택적 sync를 했는데 마이그레이션 Job이 안 돎 | selective sync는 hook 미실행 | 전체 sync 또는 Job을 별도 수동 실행 |
| UI에서 Application 설정을 바꿨는데 되돌아감 | ApplicationSet이 소유 | ApplicationSet 템플릿/제너레이터를 수정 |
| `default` AppProject로 모든 repo·namespace 접근 | 기본 프로젝트 방치 | 서비스/팀별 AppProject로 `sourceRepos`·`destinations` 화이트리스트 |
| sync 창(window) 때문에 자동 sync가 안 됨 | 유지보수 시간 설정 | 동기화 시간·사유 확인, `argocd app sync`는 별도 정책 |

### 2.3 운영 절차 — 확인·롤백·수동 개입

```bash
# 1) 상태와 비교 결과 확인
argocd app get example-api-prod -o json | jq '{sync: .status.sync.status, health: .status.health.status, rev: .status.sync.revision}'
argocd app diff example-api-prod                  # Git(:desired) vs live 차이
kubectl get applications -n argocd example-api-prod -o jsonpath='{.status.conditions}'

# 2) 자동 sync 전에 미리보기 (실제 반영 없음)
argocd app sync example-api-prod --dry-run
argocd app sync example-api-prod --timeout 300    # 수동 sync (필요 시 --prune)
argocd app wait example-api-prod --health --timeout 300

# 3) 이력·롤백 — 운영 원칙은 git revert
argocd app history example-api-prod
git revert <bad-commit> && git push                # Argo CD가 감지해 재동기화
# 긴급 임시 조치(비권장, auto-sync가 켜져 있으면 곧 다시 맞춰짐)
argocd app rollback example-api-prod <history-id>

# 4) 컨트롤러 로그·이벤트
kubectl logs -n argocd deploy/argocd-application-controller --tail=100
kubectl logs -n argocd deploy/argocd-repo-server --tail=100
kubectl describe app -n argocd example-api-prod
```

- **배포 검증은 Git → live 끝까지 대조**합니다: 커밋 SHA가 `status.sync.revision`과 같은지, 파드 이미지 태그가 그 SHA의 이미지인지(`kubectl get deploy -n app-prod example-api -o jsonpath='{..image}'`), readiness가 통과했는지, 이전 파드가 정상 종료됐는지(11-26의 종료 시퀀스).
- **일시 중지가 필요하면** `automated.enabled: false`(Application 직접 관리 시) 또는 ApplicationSet 템플릿에서 `automated`를 끄고 PR로 반영합니다. UI에서만 임시로 끄면 ApplicationSet이 덮니 주의합니다.

### 2.4 Spring Boot 프로젝트와의 연결

- **마이그레이션**: Flyway/Liquibase는 `PreSync` Job으로 실행하고, `BeforeHookCreation`으로 매 배포마다 새 Job이 돌게 합니다. Flyway의 `flyway_schema_history`가 버전을 기록하므로 재실행이 멱등합니다. 여러 파드가 동시에 마이그레이션을 돌리지 않도록(lock) 앱 시작 시 자동 마이그레이션(`spring.flyway.enabled=true`) 대신 PreSync Job + 앱은 `flyway.enabled=false`로 두는 분리가 명확합니다. 단, PreSync가 성공하고 본 sync가 실패하면 **코드 이전·스키마 최신** 상태가 되므로 "확장 가능한 변경(backward-compatible migration)"이 전제입니다.
- **무중단과의 정합**: 11-26 노트의 Readiness/Liveness/Startup Probe + preStop + Graceful Shutdown 설정은 Rollout/Deployment 매니페스트에 그대로 들어가며, Argo CD의 health 판정이 이 프로브 결과를 읽습니다. Liveness에 DB 의존을 넣지 않습니다.
- **HPA**: requests/limits를 반드시 넣고(11-26 1.7절), 매니페스트에서 `replicas`를 제거합니다. 파드 수 상한 × HikariCP 풀 크기 ≤ DB `max_connections`를 유지합니다(11-29 노트).
- **PR 미리보기 환경**: ApplicationSet의 **Pull Request generator**로 PR마다 네임스페이스·Application을 만들고, 머지 시 정리합니다. 리소스·비용을 위해 dev 클러스터/네임스페이스로 한정하고 `CreateNamespace=true`·`Prune` 정책을 명확히 합니다.
- **설정·비밀**: ConfigMap은 Git에, 비밀은 External Secrets Operator(ESO)로 클라우드 Secret Manager에서 동기화하거나 Sealed Secrets로 암호화해 커밋합니다. Argo CD repo-server에는 복호화 키를 두지 않는 편이 침해 반경이 작습니다.

### 2.5 도구 비교 — Argo CD vs Flux vs Push CI vs Spinnaker

| 기준 | Argo CD | Flux CD | Jenkins/GitHub Actions(`kubectl apply`) | Spinnaker |
| --- | --- | --- | --- | --- |
| 모델 | Application 중심 CRD, live vs Git 비교 | GitOps Toolkit(소스·Kustomize·Helm·알림 컨트롤러) | 배포 작업을 실행하는 push 파이프라인 | 파이프라인 기반 CD 플랫폼 |
| UI | 내장 웹 UI·리소스 트리·diff | 기본 UI 없음(외부 도구) | CI 로그 | 강력하지만 복잡 |
| 지속 조정(drift) | controller가 상시 | controller가 상시 | 없음(재실행 필요) | 일부 |
| 멀티클러스터·RBAC | AppProject·RBAC·SSO 내장 | Kubernetes RBAC·클러스터별 구성 | 별도 설계 | 강력 |
| Helm 릴리스 | `helm template` 렌더(릴리스 상태 없음) | `HelmRelease` CR로 실제 Helm 릴리스 관리 | `helm upgrade` | — |
| 적합한 상황 | UI·승인·멀티클러스터·학습 곡선 중시 | 경량·K8s 네이티브 조합 선호 | 빌드·테스트, 소규모, CD 요구 없음 | 대규모 엔터프라이즈 |
| 한계 | 구성 요소 많고 repo-server 부하·CRD 학습 | UI 부재, 개념 분산 | 클러스터 자격 증명 노출·drift 미감지 | 운영 복잡도 |

- **모범 조합**: Git(SSOT) + CI(GitHub Actions/Jenkins: 테스트·빌드·이미지 푸시·매니페스트 커밋) + CD(Argo CD: 동기화·drift) + Progressive Delivery(Rollouts). Terraform은 클러스터 밖 인프라(12-16), Argo CD는 클러스터 안 리소스로 경계를 나눕니다.

### 2.6 배포 전 체크리스트

- [ ] AppProject `sourceRepos`·`destinations`·클러스터 리소스 화이트리스트가 최소 권한인가
- [ ] auto-sync 시 `prune`·`selfHeal`이 의도한 대로인가, `allowEmpty`가 꺼져 있는가
- [ ] Namespace·PVC 등 파괴적 리소스에 `Prune=confirm`/`Delete=false`가 걸려 있는가
- [ ] HPA 대상 Deployment에서 `replicas`를 뺐는가, `ignoreDifferences`+`RespectIgnoreDifferences`는 맞는가
- [ ] Secret이 평문으로 커밋되지 않았는가
- [ ] 마이그레이션 PreSync 훅이 멱등하고, 실패 시 전체 sync가 막히는가
- [ ] Rollout/Deployment의 readiness·graceful shutdown이 동작하는가
- [ ] Slack 등 알림이 sync 실패·health 악화에 연결되는가
- [ ] 롤백 절차가 `git revert`로 문서화되어 있는가
- [ ] CI에는 클러스터 자격 증명이 없는가

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. GitOps가 무엇이고 Argo CD는 어떻게 동작하나요?**
  - **A.** Git을 선언 상태의 단일 진실 원천으로 두고, 클러스터 안 에이전트가 Git을 Pull 해 실제 상태와 계속 비교·조정하는 배포 방식입니다. Argo CD는 repo-server가 Git의 Helm/Kustomize 매니페스트를 렌더링하고, application-controller가 이를 클러스터의 live 상태와 비교해 `OutOfSync`이면 정해진 순서로 apply합니다. CI는 이미지 빌드와 Git 커밋까지만 담당해 클러스터 권한을 갖지 않습니다. 꼬리질문으로 **"Push 배포와 비교해 장점·단점"** — 장점은 권한 분리·감사(Git 이력)·drift 감지·롤백(`git revert`)이고, 단점은 컨트롤러 운영 비용·repo-server 병목·Git 경로 하나의 실수로 큰 삭제가 일어날 수 있다는 점(prune 안전장치로 보완)입니다.

- **Q. `Synced`인데 서비스가 안 될 수 있나요? Sync와 Health의 차이는?**
  - **A.** Sync는 "Git의 desired와 live가 같은가", Health는 "리소스가 실제로 정상인가"입니다. `Synced + Degraded`는 매니페스트는 적용됐지만 파드가 CrashLoop·ImagePullBackOff·프로브 실패인 상태입니다. 반대로 `OutOfSync + Healthy`는 webhook 변이·HPA replicas·status 필드 같은 비교 차이 때문에 생깁니다. 배포 성공 판단은 두 축과 실제 프로브·트래픽을 함께 봐야 합니다.

- **Q. Argo CD에서 drift(수동 변경)는 어떻게 감지하고 되돌리나요?**
  - **A.** application-controller가 주기(기본 120초+지터, 웹훅 시 즉시 refresh)로 Git 렌더 결과와 live를 비교해 `OutOfSync`로 표시합니다. `automated.selfHeal: true`면 기본 5초 간격으로 다시 sync해 Git 상태로 되돌립니다. selfHeal이 없으면 표시만 하고 사람이 sync합니다. 수동 핫픽스는 반드시 Git에 커밋하거나, 긴급 시 auto-sync를 잠시 끄고 반영합니다.

- **Q. sync 직후에도 `OutOfSync`가 뜨는 원인은?**
  - **A.** Argo CD가 채우지 않는 필드(status, managedFields) 또는 다른 컨트롤러가 바꾸는 필드 때문입니다. 대표적으로 mutating webhook의 사이드카·어노테이션 주입, HPA가 바꾸는 `spec.replicas`, CRD 직렬화 차이(`100m`→`0.1`), HPA 오브젝트의 `spec.metrics` 순서, Helm의 비결정 함수(`randAlphaNum`)입니다. `ignoreDifferences`(JSON Pointer·JQ·`managedFieldsManagers`)로 무시하고, sync 패치에도 적용하려면 `RespectIgnoreDifferences=true`를 씁니다. HPA라면 매니페스트에서 `replicas`를 제거하는 것이 근본 해결입니다.

- **Q. 자동 동기화와 prune·selfHeal의 기본값과 위험은?**
  - **A.** `automated`는 기본 꺼짐, `prune`·`selfHeal`도 기본 `false`입니다. `prune: true`는 Git에서 사라진 리소스를 실제로 삭제하므로 Namespace를 지우면 그 안의 파드·PVC까지 사라질 수 있습니다. 그래서 `allowEmpty: false`(빈 렌더 시 전부 삭제 방지, 기본값), 리소스별 `Prune=false`/`Prune=confirm`, PVC `Delete=false`, `PruneLast`, Namespace·PVC를 자동 prune 대상에서 빼는 설계를 씁니다. `selfHeal`은 수동 변경을 되돌리므로 핫픽스 워크플로를 Git 기반으로 정해야 합니다.

- **Q. DB 마이그레이션처럼 순서가 필요한 작업은 Argo CD에서 어떻게 처리하나요?**
  - **A.** `argocd.argoproj.io/hook: PreSync` Job으로 매니페스트 적용 전에 실행합니다. hook 실패 시 전체 sync가 실패해 잘못된 배포를 막습니다. `hook-delete-policy: BeforeHookCreation`으로 매 배포마다 다시 돌고, Flyway의 history 테이블 덕분에 멱등합니다. 일반 리소스 간 순서는 `argocd.argoproj.io/sync-wave`(정수, 음수 가능, 기본 2초 간격, prune은 역순)로 정하고, phase → wave → kind → name 순으로 적용됩니다. 주의점은 선택적 sync에서는 hook이 실행되지 않는다는 것, 그리고 PreSync 성공 후 본 sync가 실패할 수 있으므로 스키마 변경은 하위 호환이어야 한다는 점입니다.

- **Q. Git에 비밀번호·API 키는 어떻게 넣나요?**
  - **A.** K8s Secret은 base64일 뿐 암호화가 아니므로 평문을 커밋하지 않습니다. Sealed Secrets(클러스터 키로 암호화한 암호문 커밋), SOPS(파일 값 암호화), External Secrets Operator(클라우드 Secret Manager에서 런타임 동기화), Vault 등으로 처리합니다. AppProject `sourceRepos`로 repo를 제한하고 repo-server 권한을 최소화합니다.

- **Q. Jenkins/GitHub Actions로 직접 `kubectl apply` 하는 것과 무엇이 다른가요?**
  - **A.** Push 방식은 CI가 클러스터 자격 증명을 들고 명령이 성공한 시점에만 배포를 보장하며, 누군가 콘솔로 바꾼 drift를 감지하지 못합니다. Argo CD는 컨트롤러가 상시 비교·조정하고 Git 이력이 곧 배포 이력·롤백 지점이 됩니다. 반대로 CI는 테스트·빌드·이미지 푸시·매니페스트 커밋에 집중합니다. 면접에서는 **"CI와 CD의 책임을 분리했다"** 는 관점과 함께, 소규모에서는 파이프라인 단순성이 더 나을 수 있다는 트레이드오프도 말하면 좋습니다.

- **Q. Argo Rollouts Canary는 어떻게 동작하고 언제 되돌아가나요?**
  - **A.** `Rollout` CR의 `strategy.canary.steps`에 `setWeight`와 `pause`를 선언하고, `analysis`로 AnalysisTemplate(Prometheus 성공률 등)을 연결합니다. 각 단계에서 지표가 `successCondition`을 `failureLimit` 이상 위반하면 자동 abort되어 안정 ReplicaSet으로 복귀합니다. 트래픽 라우터가 없으면 가중치는 파드 수 비율로 근사합니다. Blue-Green은 active/preview Service로 나눠 `promote` 시점에 전환합니다. 롤백 자체는 Argo CD에서 `git revert`로 이전 매니페스트를 반영하는 것이 원칙입니다.

- **Q. 다중 클러스터·다중 환경 배포는 어떻게 설계하나요?**
  - **A.** Argo CD에 클러스터를 등록하고 `ApplicationSet`의 Cluster/List/Git 제너레이터로 환경별 Application을 생성합니다. 환경별 overlay로 파라미터를 다르게 두고, AppProject로 각 Application이 갈 수 있는 클러스터·네임스페이스를 제한합니다. 허브 Argo CD가 모든 클러스터의 자격 증명을 갖는 만큼 신뢰 경계별로 허브를 나누고 SSO·RBAC·알림을 갖춥니다.

- **Q. (프로젝트 답변 팁) 이 프로젝트에서 왜 Argo CD를 골랐나요?**
  - **A.** "GitHub Actions로 빌드·테스트·이미지 푸시 후 config repo에 태그를 커밋했고, Argo CD가 dev/prod overlay를 자동 동기화하게 했습니다. CI에는 kubeconfig를 주지 않아 배포 권한을 분리했고, PR 리뷰가 승인 절차, `git revert`가 롤백 절차가 되었습니다. HPA를 쓰는 Deployment는 `replicas`를 매니페스트에서 제거해 sync와 HPA가 충돌하지 않게 했고, 마이그레이션은 PreSync Job으로 분리했습니다." — **숫자(재시도 횟수, 이전 배포 소요 시간, 장애 복구 시간)와 함께** 말하면 강합니다. 반대로 "Argo CD를 썼다"만 말하고 sync·health·prune을 설명하지 못하면 약점이 됩니다.

---

## 참고

- Argo CD 공식 문서 — Sync Phases and Waves: https://argo-cd.readthedocs.io/en/latest/user-guide/sync-waves/
- Argo CD 공식 문서 — Sync Options / Diffing Customization / Automated Sync Policy: https://argo-cd.readthedocs.io/en/latest/user-guide/sync-options/ , https://argo-cd.readthedocs.io/en/latest/user-guide/diffing/ , https://argo-cd.readthedocs.io/en/latest/user-guide/auto_sync/
- Argo CD 공식 문서 — App Deletion(파이널라이저·전파 정책): https://argo-cd.readthedocs.io/en/latest/user-guide/app_deletion/
- Argo CD 공식 문서 — ApplicationSet Generators: https://argo-cd.readthedocs.io/en/latest/operator-manual/applicationset/Generators/
- Argo CD GitHub Releases (v3.6.7, 2026-12-15): https://github.com/argoproj/argo-cd/releases/tag/v3.6.7
- Argo Rollouts 공식 문서 — Canary: https://argo-rollouts.readthedocs.io/en/stable/features/canary/ , Analysis: https://argo-rollouts.readthedocs.io/en/stable/features/analysis/
- OpenGitOps Principles: https://opengitops.dev/
