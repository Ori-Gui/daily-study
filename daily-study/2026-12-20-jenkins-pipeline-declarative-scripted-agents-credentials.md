# [2026-12-20] Jenkins Pipeline 심화 — Declarative vs Scripted, Jenkinsfile·Agent·Credentials·병렬/조건 실행과 보안

> **한 줄 핵심 요약**: Jenkins Pipeline은 빌드·배포 절차를 `Jenkinsfile`로 **코드화(Pipeline as Code)** 하는 것이 본질이고, 안전한 운영은 **Controller–Agent–Executor–Workspace 실행 모델**, **Declarative 골격과 Groovy CPS의 한계**, **`withCredentials` 마스킹과 Groovy 문자열 보간 함정**, **`when`·`parallel`·`post`의 결과 상태 구분**을 함께 맞출 때 성립한다.

---

## 1. 개념 및 동작 원리

### 1.1 Jenkins 실행 구조 — Controller·Agent·Executor·Workspace

Jenkins는 **Controller(구 master)** 와 **Agent(구 slave/node)** 로 나뉜다. Controller는 UI·job 설정·자격증명 보관·스케줄링(큐)을 맡고, 실제 빌드는 Agent가 실행한다.

```text
[Controller]  job 설정 · 트리거 · 큐 스케줄링 · Credentials 저장($JENKINS_HOME)
     │  remoting channel (inbound JNLP/WebSocket 또는 SSH)
     ▼
[Agent node]  executor × N  ·  workspace 디렉터리  ·  JDK·Docker 등 도구
     └─ (선택) docker agent 컨테이너
```

| 용어 | 뜻 | 실무 포인트 |
| --- | --- | --- |
| **Controller** | 모든 설정과 상태의 중심. `$JENKINS_HOME`에 job XML·빌드 기록·암호화된 자격증명 저장 | 빌드를 직접 돌리지 않도록 **executor 0** 권장. 관리자 권한 = 인프라 권한이므로 접근 통제 필수 |
| **Agent** | 빌드를 대신 실행하는 노드. Java 프로세스로 연결 | label(`linux`, `docker`, `jdk21`)로 작업을 라우팅. 신뢰 수준별로 분리 |
| **Executor** | 노드에서 동시에 돌 수 있는 빌드 슬롯 수 | 부족하면 큐에서 `Waiting for next available executor`로 대기 |
| **Workspace** | job(멀티브랜치는 branch)별 작업 디렉터리 | **빌드 간에 유지·재사용**되므로 오래된 파일이 남는다 → 청소 전략 필요 |
| **Queue** | 실행 대기열. 라벨 조건이 맞는 executor가 비면 꺼내 실행 | 라벨 오타/에이전트 다운이면 영원히 대기 |

- **모든 상태는 Controller가 가진다**: agent가 죽어도 job 정의는 남고, 새 빌드는 다른 agent에 뜬다.
- **agenda 선점 방식**: 파이프라인 코드가 agent의 workspace에서 `sh`/`docker` 등을 실행하는 구조라, agent는 사실상 "임의 코드 실행 권한"을 가진다. 그래서 에이전트 격리가 보안 경계가 된다.

### 1.2 Freestyle에서 Pipeline으로 — Pipeline as Code

| 구분 | Freestyle job | Pipeline job |
| --- | --- | --- |
| 정의 위치 | Jenkins UI(클릭 설정) | 저장소의 `Jenkinsfile` |
| 버전 관리·리뷰 | 불가능 | git 커밋·PR 리뷰·diff 추적 가능 |
| 재현성 | UI를 보고 따라 해야 함 | 코드가 곧 문서 |
| 분기별 파이프라인 | job을 복제 | 멀티브랜치로 자동 생성 |
| 복잡한 흐름(병렬·조건·승인) | 플러그인 조합, 한계 | 코드로 표현 |

Pipeline은 `Jenkinsfile`를 저장소에 두고 "Pipeline script from SCM" 또는 **Multibranch Pipeline**로 실행한다. 문법은 두 갈래다.

- **Declarative**: `pipeline { ... }`로 시작하는 정형화된 골격. 대부분의 CI에 권장.
- **Scripted**: `node { ... }`로 시작하는 자유 Groovy. 동적 로직이 복잡할 때만 사용.

### 1.3 Declarative Pipeline의 골격

```groovy
pipeline {
    agent any                       // 어디서 실행할지 (1.4)
    options {                       // 파이프라인 전체 옵션
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timestamps()
    }
    parameters {                    // 첫 실행 후 등록됨
        choice(name: 'DEPLOY_ENV', choices: ['staging', 'prod'], description: '배포 환경')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: '테스트 생략')
    }
    environment {                   // 전역 환경변수
        APP_NAME = 'order-api'
    }
    stages {                        // 순차 실행되는 stage 목록
        stage('Test') {
            steps {
                sh './gradlew clean test'
                junit 'build/test-results/test/*.xml'
            }
        }
        stage('Deploy') {
            when { branch 'main' }  // 조건부 실행 (1.5)
            steps { echo 'deploy' }
        }
    }
    post {                          // 종료 후 조건별 동작
        always { cleanWs() }
        failure { echo '실패 — 콘솔 로그 확인' }
    }
}
```

주요 최상위 블록: `agent`, `stages`(+`stage`+`steps`), `post`, `environment`, `options`, `parameters`, `triggers`, `tools`, `libraries`.

### 1.4 agent 종류 — 어디서 실행할지

| 선언 | 의미 |
| --- | --- |
| `agent any` | 사용 가능한 아무 agent에서 |
| `agent none` | 최상위에는 정하지 않고 **각 stage가 자기 agent를 지정** |
| `agent { label 'docker && linux' }` | label 식으로 대상 선택 |
| `agent { docker { image 'eclipse-temurin:21-jdk' } }` | 이미지 컨테이너 안에서 실행. 컨테이너는 유지 목적으로 기본 `cat` 명령으로 뜬다 |
| `agent { dockerfile { filename 'Dockerfile.ci'; args '--target test' } }` | 저장소의 Dockerfile로 빌드 환경 구성 |
| `agent { kubernetes { yaml '''...''' } }` | Kubernetes 플러그인이 빌드마다 Pod를 띄움 |

- **`agent none` + stage별 agent**가 실무 정석이다: 빌드는 JDK 컨테이너, 배포는 SSH 권한 있는 특정 label 노드처럼 stage마다 다른 환경을 줄 수 있다.
- **agent가 바뀌면 workspace도 바뀐다.** stage 사이에 파일을 넘기려면 `stash`/`unstash`(또는 아티팩트 저장소)를 쓴다.
  ```groovy
  steps {
      stash includes: 'build/libs/*.jar', name: 'app'   // 현재 workspace에서 추출
  }
  // 다음 stage (다른 agent)
  steps {
      unstash 'app'                                      // 새 workspace에 복원
  }
  ```
- Docker agent의 `args`로 캐시 볼륨과 사용자 등을 조정한다: `args '-v gradle-cache:/root/.gradle'`.
- stage-level `agent`에 `reuseNode: true`를 주면 상위 agent의 노드·workspace를 그대로 사용한다(컨테이너만 그 안에서 실행).

### 1.5 흐름 제어 — `when`·`parallel`·`matrix`·`options`·`input`

**① `when` — stage 실행 조건** (조건이 거짓이면 stage를 건너뛴다)

```groovy
stage('Deploy prod') {
    when {
        allOf {
            branch 'main'
            expression { currentBuild.result == null || currentBuild.result == 'SUCCESS' }
        }
        beforeAgent true          // 조건 먼저 평가 → 거짓이면 agent 할당도 안 함
    }
    steps { echo 'deploy' }
}
```

- 자주 쓰는 조건: `branch 'main'`, `buildingTag()`, `tag "v*"`, `changeRequest()`, `environment name: 'X', value: 'y'`, `expression { ... }`, `triggeredBy 'TimerJob'`, `anyOf`/`allOf`/`not`.
- `beforeAgent true`가 없으면 조건 평가 전에 agent(executor)를 먼저 잡는다. 대기열이 붐빌 때 유용.

**② `parallel` — 병렬 스테이지**

```groovy
stage('Parallel tests') {
    failFast true
    parallel {
        stage('Unit')    { agent { label 'linux' }; steps { sh './gradlew test' } }
        stage('E2E')     { agent { label 'linux' }; steps { sh './gradlew e2e' } }
    }
}
```

- `failFast true`(또는 `options { parallelsAlwaysFailFast() }`)는 한 브랜치가 실패하면 나머지를 중단한다.
- 병렬 stage가 같은 workspace를 공유하면 파일이 충돌한다 → stage별 `agent`를 지정하거나 작업 경로를 나눈다.

**③ `matrix` — 조합을 자동 생성** (Declarative 1.2+)

```groovy
stage('Matrix build') {
    matrix {
        axes {
            axis { name 'JAVA'; values '17', '21' }
            axis { name 'OS';   values 'linux', 'windows' }
        }
        excludes { exclude { axis { name 'OS'; values 'windows' } } }
        stages { stage('Build') { steps { sh "./gradlew test" } } }
    }
}
```

**④ stage `options`** — `timeout`, `retry`, `timestamps`, `skipDefaultCheckout`, `lock(resource: 'deploy-prod')` 등.

**⑤ `input` — 수동 승인**

```groovy
stage('Approve prod') {
    options { timeout(time: 30, unit: 'MINUTES') }   // 승인 대기 상한 필수
    input {
        message '운영 배포를 승인할까요?'
        ok 'Deploy'
        submitter 'release-team'
    }
    steps { echo 'deploy' }
}
```

`input`은 대기 동안 executor/agent를 잡고 있을 수 있으므로 반드시 timeout을 건다.

### 1.6 Groovy CPS와 Declarative vs Scripted

Jenkins Pipeline은 스크립트를 **CPS(Continuation-Passing Style) 변환**해 실행한다. 그래서 `sh` 같은 step에서 멈췄다 재개(빌드 재시작·Durable Task)할 수 있다. 대가는 **직렬화 가능성 제약**이다.

- `sh`·`checkout` 같은 step을 사이에 두고 **직렬화 불가 객체를 변수에 들고 있으면** `java.io.NotSerializableException`이 난다.
  - 대표 사례: `new JsonSlurper().parseText(...)` 결과를 다음 step에서 사용.
  - 해결: `readJSON` 스텝(pipeline-utility-steps) 사용, 또는 **`@NonCPS`** 메서드 안에서 계산해 돌려주기. 단, `@NonCPS` 안에서는 `sh` 같은 step을 호출할 수 없다.
- 복잡한 Groovy 로직은 **Shared Library**로 빼고 Jenkinsfile은 얇게 유지한다.

| 항목 | Declarative | Scripted |
| --- | --- | --- |
| 시작 | `pipeline { ... }` | `node { ... }` (또는 `node('label') { ... }`) |
| 실행 위치 | `agent` 블록이 지정 | `node` 블록을 직접 작성 |
| 문법 검증 | 컴파일 단계에서 구조 검증 | 런타임 오류로 발견 |
| 조건·반복 | `when`, `matrix`로 제한 | `if`/`for`/함수 등 Groovy 전부 |
| 유연성 | 각 stage에 `script { ... }`로 우회 | 무제한 |
| 권장 | 대부분의 빌드·배포 파이프라인 | 동적 생성/복잡한 분기 로직 |

### 1.7 Credentials와 스코프 — `withCredentials`

Jenkins Credentials에 저장하는 종류:

| 종류 | 대표 용도 |
| --- | --- |
| Username with password | Git(HTTPS)·레지스트리·DB 계정 |
| Secret text | API 토큰, webhook secret |
| SSH Username with private key | 배포 서버 SSH, Git(SSH) |
| Secret file | kubeconfig, 서비스 계정 JSON |
| Certificate | 클라이언트 인증서 |

**① `environment`에서 `credentials()` 헬퍼** (Declarative 전용, job 스코프)

```groovy
environment {
    DOCKERHUB = credentials('dockerhub-push')   // Username with password
}
// 사용 가능한 변수: DOCKERHUB(사용자:비번), DOCKERHUB_USR, DOCKERHUB_PSW
```

**② `withCredentials` — step 단위로 바인딩하고 블록을 벗어나면 해제**

```groovy
withCredentials([
    usernamePassword(credentialsId: 'db-admin', usernameVariable: 'DB_USER', passwordVariable: 'DB_PASS'),
    string(credentialsId: 'api-token', variable: 'API_TOKEN'),
    sshUserPrivateKey(credentialsId: 'deploy-ssh', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER'),
    file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')
]) {
    sh 'deploy.sh'
}
```

- **콘솔 마스킹**: Jenkins는 바인딩된 비밀값과 일치하는 문자열을 로그에서 `****`로 가린다. 단, **원문 그대로일 때만**이다 — base64·URL 인코딩·파일 기록 등 변형하면 마스킹이 풀린다.
- 시크릿을 **Groovy 문자열 보간(`"${...}"`)으로 `sh`에 넘기지 말 것** (아래 2.1).
- `credentials()`/`withCredentials`는 **파일 경로 변수**를 주는 `file`, `sshUserPrivateKey`는 임시 파일을 만들고 블록 종료 시 지운다.

그 밖의 기본 환경변수: `BUILD_NUMBER`, `BUILD_URL`, `GIT_COMMIT`, `WORKSPACE`, 멀티브랜치의 `BRANCH_NAME`/`CHANGE_ID`, 그리고 `params`(파라미터). 모두 문자열이며 `env.FOO`로 읽는다.

### 1.8 Shared Library — 파이프라인 코드 재사용

```text
(global lib repo 또는 folder-level lib)
├── vars/            # 전역 스텝: 파일명 = 스텝명, call() 구현
│   └── dockerBuild.groovy
├── src/             # Groovy 클래스 (패키지)
│   └── org/company/Deploy.groovy
└── resources/       # 정적 파일 (libraryResource로 읽음)
    └── deploy.sh
```

```groovy
@Library('company-ci@v1.2.0') _
// vars/dockerBuild.groovy
// def call(String image) { ... }
```

- `@Library('lib@버전') _` — 버전(브랜치/태그)을 고정해야 빌드 재현성이 생긴다.
- Jenkins 관리 화면(Global Pipeline Libraries) 또는 Folder 수준 라이브러리로 등록.
- 라이브러리도 **코드 리뷰 대상**이다: 한 곳을 고치면 그 라이브러리를 쓰는 모든 파이프라인이 바뀐다.

### 1.9 트리거와 Multibranch

- **`cron('H 2 * * 1-5')`** — 정기 실행. `H`는 해시로 분산(동시 폭주 방지).
- **`pollSCM('H/15 * * * *')`** — 주기적으로 Git에 커밋이 있는지 확인. 저장소·Jenkins에 부하를 준다.
- **Webhook** — GitHub Push/PR 이벤트를 Jenkins가 즉시 수신(보통 GitHub App/플러그인). 반응 속도·부하 모두 유리.
- **Multibranch Pipeline** — 저장소의 브랜치·PR을 스캔해 각각 job을 만들고, 그 브랜치의 `Jenkinsfile`로 실행. `when { branch 'main' }`으로 브랜치별 배포 분기.
- **`upstream(upstreamProjects: 'build-job', threshold: hudson.model.Result.SUCCESS)`** — 상위 job 성공 시 트리거.

### 1.10 전체 예시 — Spring Boot(Gradle) 빌드·이미지 푸시·배포

```groovy
pipeline {
    agent none
    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20', artifactNumToKeepStr: '5'))
    }

    stages {
        stage('Test & Build') {
            agent {
                docker {
                    image 'eclipse-temurin:21-jdk'
                    args '-v gradle-cache:/root/.gradle'
                }
            }
            steps {
                sh './gradlew clean test bootJar --no-daemon'
                junit 'build/test-results/test/*.xml'
                stash includes: 'build/libs/*.jar', name: 'app'
            }
        }

        stage('Docker Build & Push') {
            agent { label 'docker' }
            environment { DOCKERHUB = credentials('dockerhub-push') }
            steps {
                unstash 'app'
                sh 'echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin'
                sh 'docker build -t ori-gui/order-api:$BUILD_NUMBER .'
                sh 'docker push ori-gui/order-api:$BUILD_NUMBER'
            }
        }

        stage('Deploy') {
            when { branch 'main' }
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'deploy-ssh',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh 'ssh -i "$SSH_KEY" -o StrictHostKeyChecking=yes "$SSH_USER"@app-server "deploy.sh $BUILD_NUMBER"'
                }
            }
        }
    }

    post {
        always  { cleanWs() }
        success { echo '파이프라인 성공' }
        failure { echo '파이프라인 실패 — 콘솔 로그 확인' }
        unstable { echo '테스트 실패(unstable) — 결과를 확인하세요' }
    }
}
```

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 시크릿이 새는 대표 경로 — Groovy 보간 vs 셸 변수

```groovy
// ❌ 잘못: Groovy가 먼저 평가 → 명령줄에 비밀값이 박힌다(경고 로그, 에러 메시지에 노출)
sh "docker login -u ${DOCKERHUB_USR} -p ${DOCKERHUB_PSW}"

// ✅ 올바름: 단일 인용부호로 넘겨 셸이 런타임에 환경변수를 확장
sh 'docker login -u "$DOCKERHUB_USR" -p "$DOCKERHUB_PSW"'
```

- Jenkins 자체도 Groovy 문자열 보간으로 자격증명을 넘기면 콘솔에 경고를 찍는다: "Using Groovy string interpolation for credentials is unsafe".
- `set -x`는 실행 명령을 다 찍는다 → `set +x`로 끄고 민감 명령 전후로 관리한다.
- **마스킹의 한계**: `base64`, URL 인코딩, `echo ... > file`, `curl -d @file` 등 변형 출력은 `****` 처리되지 않는다. "마스킹은 안전장치가 아니라 최후의 그물"이라고 생각할 것.
- 비밀번호는 `--password-stdin`으로 전달하는 편이 프로세스 목록(`ps`) 노출도 줄인다.

### 2.2 CPS·직렬화 함정 (`NotSerializableException`)

- 원인: 파이프라인 실행 중 변수에 든 객체가 **다음 step까지 살아 있을 때** CPS가 상태를 직렬화하려 한다.
  ```groovy
  // ❌ JsonSlurper 결과(LazyMap)를 다음 step에서 사용 → NotSerializableException
  def info = new groovy.json.JsonSlurper().parseText(sh(returnStdout: true, script: 'cat build.json').trim())

  // ✅ 1) readJSON 스텝 사용
  def info = readJSON file: 'build.json'
  // ✅ 2) @NonCPS 헬퍼로 순수 계산만 하고 원시 타입/문자열만 반환
  ```
- `@NonCPS` 메서드 안에는 `sh` 등 파이프라인 step을 넣을 수 없다(일반 Groovy만).
- 큰 로그·컬렉션을 `def`로 들고 다니지 말고, 필요하면 파일로 쓰고 `readFile`/`sh`로 읽는다.

### 2.3 Workspace·동시성·artifact

- **workspace는 빌드 간 재사용**된다 → 이전 빌드의 산출물·설정이 남는다. `post { always { cleanWs() } }`(ws-cleanup 플러그인) 또는 `deleteDir()`로 마무리.
- **같은 job의 동시 빌드**는 `options { disableConcurrentBuilds() }`로 막는다(멀티브랜치는 브랜치별 job).
- **서로 다른 job이 같은 배포 대상을 건드릴 때**는 동시성 제어가 필요: lockable-resources의 `lock(resource: 'deploy-prod') { ... }` 또는 `options { lock('deploy-prod') }`.
- `stash`는 workspace 기준 상대 경로를 압축해 넘긴다. 큰 파일/오래 보관할 산출물은 아티팩트 저장소(Nexus·S3 등)에 올리고 `archiveArtifacts`는 로그·리포트 용도로 제한한다.
- `buildDiscarder(logRotator(numToKeepStr: '20'))`로 빌드 기록(로그)과 아티팩트가 디스크를 잡아먹지 않게 한다.

### 2.4 Docker agent에서 자주 밟는 함정

- **호스트 Docker 소켓 마운트(`-v /var/run/docker.sock`)는 호스트 root 권한과 같다.** 신뢰할 수 있는 전용 agent에서만 쓰고, 가능하면 rootless Docker/별도 agent로 분리.
- 컨테이너가 root로 만든 파일은 다음 빌드에서 소유자 불일치로 지워지지 않는다 → `args '-u 1000:1000'` 또는 `home` 설정, `cleanWs`가 실패하면 원인 확인.
- 레지스트리 로그인은 `withDockerRegistry(credentialsId: 'dockerhub-push', url: 'https://index.docker.io/v1/') { docker build/push }`을 쓰면 로그인·로그아웃·마스킹을 대신해 준다.
- 태그는 불변하게: `$BUILD_NUMBER` 또는 git SHA로 태그하고 `latest`만으로 배포하지 않는다.
- Gradle 캐시 볼륨은 동시 실행 시 lock 경합이 나므로 `--no-daemon` + `disableConcurrentBuilds` 조합이 안전하다.

### 2.5 `post`·결과 상태(`SUCCESS`/`UNSTABLE`/`FAILURE`/`ABORTED`)

- `junit` 스텝은 테스트 실패가 있으면 빌드를 **UNSTABLE**로 만든다(빨간불 아님).
- `post` 조건: `always`, `success`, `failure`, `unstable`, `aborted`, `changed`, `fixed`, `regression`, `unsuccessful`, `cleanup`.
- 실무 패턴:
  ```groovy
  post {
      always    { cleanWs() }                    // 자원 정리
      failure   { echo '실패: 콘솔 로그와 테스트 리포트 확인' }
      unstable  { echo '테스트 실패로 불안정' }
      fixed     { echo '이전 실패가 이번에 복구됨' }
      regression { echo '이전 성공이 이번에 실패로' }
  }
  ```
- 실패를 다음 단계로 넘기지 않으면서 기록만 남기고 싶으면 `catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') { ... }`. 반대로 치명 오류는 `error('메시지')`.
- `currentBuild.result = 'UNSTABLE'`로 상태를 직접 바꿀 수 있다.

### 2.6 트리거·성능·SCM

- **pollSCM을 1분 주기로 돌리면** Jenkins가 모든 job마다 Git에 접속한다. Webhook(또는 GitHub App)으로 바꾸고, 불가피하면 `H/15 * * * *`처럼 `H`로 분산.
- `checkout scm`은 파이프라인 정의의 SCM을 사용한다. 대형 저장소는 `CloneOption(shallow: true, depth: 1)` 같은 clone extension으로 얕게 받는다.
- "Lightweight checkout"은 Jenkinsfile만 저장소에서 먼저 읽어 오는 기능 — 일부 SCM 플러그인 조합에서 제약이 있으므로 문제 시 끈다.
- `quietPeriod(30)`으로 먼저 머지된 커밋을 묶어 한 번만 빌드하는 것도 부하를 줄인다.
- `parameters`는 첫 빌드 뒤에 UI에 등록된다(첫 실행에서는 `params.X`가 null일 수 있음 → 기본값 처리).
- **포크 PR 보안**: 외부 기여자의 PR 코드가 `withCredentials` 스텝을 실행하면 토큰을 빼갈 수 있다. GitHub Branch Source의 Trust 전략을 확인해 신뢰하지 않는 포크 PR은 빌드하지 않거나 자격증명 없는 파이프라인만 돌린다.

### 2.7 보안 경계와 유지보수

- **Script Security 샌드박스**를 유지하고, 관리자 승인(In-process Script Approval)은 필요한 메서드만 최소로. 승인된 Groovy는 샌드박스를 우회할 수 있는 강력한 권한이다.
- **플러그인이 최대 취약점 원천**: Jenkins 보안 공지가 잦다 → 정기 업데이트, 안 쓰는 플러그인 제거, 버전 고정 정책.
- **최소 권한**: 배포 전용 SSH 키/토큰을 만들고 저장소 한 개·서버 한 대에만 권한. 사람 계정과 배포 자격증명을 분리하고 주기적으로 교체(회전).
- **Jenkinsfile에 비밀값을 쓰지 않는다**: 저장소는 공개·비공개를 막론하고 git 이력에 남는다. 환경변수도 secret 아님.
- **Controller 접근 통제**: 공개 인터넷에 노출하지 말고 SSO/2FA, HTTPS, 권한 매트릭스(authorization strategy)로 job 권한을 제한.
- 가능하면 Jenkins Credentials 대신 외부 시크릿 매니저(Vault 등) 연동 플러그인으로 중앙 관리.

### 2.8 빠른 트러블슈팅

| 증상 | 흔한 원인 | 확인·조치 |
| --- | --- | --- |
| `No such DSL method 'xxx'` | 플러그인 미설치 또는 Declarative에서 안 된 문법 | 플러그인 확인, step을 `script {}` 밖으로 |
| `Queue: Waiting for next available executor` | 라벨에 맞는 agent 없음 / executor 부족 | agent 라벨·온라인 상태 확인 |
| `java.io.NotSerializableException` | CPS 사이에 직렬화 불가 객체 | `readJSON`/`@NonCPS`, 변수 수명 줄이기 |
| 콘솔에 `****`가 아니라 이상한 값 | Groovy 보간으로 비밀값 전달 | `sh`는 단일 인용부호 |
| `Permission denied` in workspace | Docker가 root로 생성한 파일 | `-u` UID 맞춤, `home` 지정 |
| `Could not checkout`/`Error fetching` | 자격증명 스코프·SSH host key | credentials ID·scope, SSH host key 검증 전략 확인 |
| 파이프라인이 `input`에서 멈춤 | 승인자 미지정·timeout 미설정 | `submitter`, `options { timeout(...) }` |

### 2.9 Jenkins vs GitHub Actions (선택 기준)

| 항목 | Jenkins | GitHub Actions |
| --- | --- | --- |
| 운영 | 자체 서버·업데이트·플러그인 관리 | SaaS, GitHub이 관리(셀프호스팅 runner도 가능) |
| 작성 | Jenkinsfile (Groovy DSL) | YAML 워크플로 + Marketplace 액션 |
| 확장 | 플러그인 1,800+ | 액션 마켓 |
| 실행 | Controller–Agent(executor) | Runner (호스팅/자체) |
| 강점 | 사내망·레거시 연동, 복잡한 승인·배포 절차, 자유도 | GitHub 연동, OIDC 무키 배포, 관리 부담 적음 |
| 약점 | 운영·보안 부담이 큼 | 사내 시스템 연동·폐쇄망 제약 |

> 사내 폐쇄망·레거시(JDK·플러그인) 연동이 많거나 **여러 저장소 공통의 복잡한 승인·배포 흐름**은 Jenkins, GitHub 중심의 공개·협업 프로젝트는 GitHub Actions가 무난하다.

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Declarative Pipeline과 Scripted Pipeline의 차이는?**
  - **A.** "Declarative는 `pipeline { }` 골격과 `agent`·`stages`·`steps`·`post` 같은 정형 블록으로 구성되어 구조를 먼저 검증하고 읽기 쉽습니다. Scripted는 `node { }`에서 Groovy를 그대로 쓸 수 있어 유연하지만, 복잡해지기 쉽고 문법 오류를 런타임에야 발견합니다. 실무에서는 Declarative를 기본으로 하고 복잡한 계산만 `script {}`나 Shared Library로 분리합니다."

- **Q. Jenkins의 Controller–Agent 구조에서 Controller에 빌드를 돌리면 왜 안 되나요?**
  - **A.** "Controller는 UI·상태 관리·스케줄링과 자격증명 저장소라, 빌드가 이를 점유하면 응답 불능이나 보안 경계 붕괴로 이어집니다. 해서 모범 사례로 Controller의 executor를 0으로 두고, 빌드는 label로 지정한 Agent에서 돌립니다. Agent는 파이프라인 코드를 실행하므로 신뢰 수준별로 분리합니다."

- **Q. 파이프라인에서 비밀번호·토큰을 안전하게 넣는 방법은?**
  - **A.** "Jenkins Credentials에 저장하고 `withCredentials` 또는 `environment { X = credentials('id') }`로 바인딩합니다. `sh`에 넘길 때는 **단일 인용부호**로 넘겨 셸이 환경변수로 확장하게 해야 합니다. `sh \"...${PASS}...\"`처럼 Groovy 문자열 보간을 쓰면 명령줄에 비밀값이 박혀 로그·에러에 노출됩니다. 마스킹(`****`)은 원문 일치에만 작동해, base64 같은 변형에는 풀린다는 한계도 기억해야 합니다."

- **Q. `NotSerializableException`이 나는 이유와 해결은?**
  - **A.** "Pipeline은 CPS로 실행되어 step 경계에서 상태를 직렬화합니다. `JsonSlurper` 결과 같은 비직렬화 객체를 변수에 들고 다음 step으로 넘기면 터집니다. `readJSON` 스텝을 쓰거나, 순수 계산을 `@NonCPS` 메서드로 옮겨 원시값만 반환하게 하면 됩니다. `@NonCPS` 안에는 `sh` 같은 step을 호출할 수 없습니다."

- **Q. `agent none`을 쓰고 stage마다 agent를 따로 지정하는 이유는?**
  - **A.** "빌드는 JDK 컨테이너, 배포는 SSH 권한이 있는 특정 label 노드처럼 stage마다 필요한 환경이 다르기 때문입니다. agent가 다르면 workspace도 달라지므로 산출물은 `stash`/`unstash`나 아티팩트 저장소로 넘깁니다."

- **Q. `when`과 `parallel`의 주의점은?**
  - **A.** "`when`은 stage 실행 여부를 정하고, `beforeAgent true`를 주면 조건이 거짓일 때 agent(executor)를 잡지 않습니다. `parallel`은 한 branch가 실패해도 다른 branch가 계속 돌기 때문에 `failFast true`로 중단 정책을 정합니다. 병렬 stage가 같은 workspace를 공유하면 파일 충돌이 나므로 stage별 agent를 두거나 디렉터리를 나눠야 합니다."

- **Q. `post`에서 `success`·`failure`·`unstable`의 차이는?**
  - **A.** "`failure`는 빌드 실패, `unstable`은 테스트 실패 등으로 결과가 노란색인 상태입니다. `junit` 스텝은 테스트 실패가 있으면 빌드를 `UNSTABLE`로 만듭니다. `updated` 계열로 `changed`·`fixed`·`regression`이 있어 이전 빌드 대비 상태 변화를 잡을 수 있습니다. `always`에는 `cleanWs()` 같은 정리 작업을 둡니다."

- **Q. 같은 job의 동시 빌드와 배포 충돌은 어떻게 막나요?**
  - **A.** "같은 job은 `options { disableConcurrentBuilds() }`로 막고, 여러 job이 같은 배포 대상을 건드리면 lockable-resources의 `lock(resource: 'deploy-prod')`으로 직렬화합니다. artifact 보존은 `buildDiscarder(logRotator(...))`로 제한합니다."

- **Q. Shared Library는 어떤 구조이며 왜 쓰나요?**
  - **A.** "`vars/`에 전역 스텝(파일명이 스텝명, `call()`), `src/`에 Groovy 클래스, `resources/`에 정적 파일을 두고 `@Library('lib@버전') _`로 불러옵니다. 반복되는 빌드·배포 로직을 한 곳에서 관리하지만, 모든 파이프라인이 의존하므로 버전 태그 고정과 코드 리뷰가 필수입니다."

- **Q. Webhook과 pollSCM은 어떻게 다른가요?**
  - **A.** "pollSCM은 Jenkins가 주기적으로 Git에 커밋이 있는지 물어보는 방식이라 지연과 부하가 있고, Webhook은 push/PR 이벤트를 받아 즉시 빌드를 시작합니다. Multibranch Pipeline과 GitHub App/webhook을 조합하는 것이 표준입니다."

- **Q. Jenkins 파이프라인의 주요 보안 위험은?**
  - **A.** "① 외부 PR 코드가 자격증명을 실행해 유출하는 것(Trust 전략·샌드박스·최소 권한), ② Groovy 보간·로그로 시크릿 노출, ③ 노후 플러그인 CVE, ④ Controller 노출과 과도한 관리자 권한입니다. Jenkinsfile·라이브러리도 코드이므로 리뷰 없이 배포 경로를 바꾸지 못하게 해야 합니다."

- **Q. Jenkins와 GitHub Actions 중 무엇을 쓰겠는가?**
  - **A.** "GitHub 중심이고 외부 SaaS를 쓸 수 있으면 관리 부담과 OIDC 같은 내장 보안 기능 때문에 GitHub Actions가 낫습니다. 사내망·레거시 시스템 연동이 많고 복잡한 승인 절차가 필요하면 자체 호스팅 Jenkins가 유연합니다. 어느 쪽이든 비밀값은 저장소 밖에 두고 최소 권한으로 바인딩하는 원칙은 같습니다."

---

## 참고

- Jenkins Docs — Pipeline: https://www.jenkins.io/doc/book/pipeline/
- Jenkins Docs — Pipeline Syntax (Declarative): https://www.jenkins.io/doc/book/pipeline/syntax/
- Jenkins Docs — Using credentials: https://www.jenkins.io/doc/book/using/using-credentials/
- Jenkins Docs — Pipeline Security: https://www.jenkins.io/doc/book/pipeline/security/
- Jenkins Docs — Shared Libraries: https://www.jenkins.io/doc/book/pipeline/shared-libraries/
- Jenkins Docs — Pipeline Best Practices: https://www.jenkins.io/doc/book/pipeline/best-practices/
