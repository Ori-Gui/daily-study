# [2026-12-16] Terraform 기초와 상태(State) 관리 — 선언형 IaC·plan/apply·count/for_each·모듈·S3 원격 백엔드와 네이티브 잠금

> **한 줄 핵심 요약**: Terraform은 "원하는 상태(desired state)"를 HCL로 선언하면 **현재 상태를 기록한 state 파일과 비교해 차이(plan)만 API로 반영(apply)** 하는 도구입니다. 문서가 아니라 **state 파일이 Terraform의 진짜 핵심**입니다 — 어떤 리소스가 지금 어느 실제 ID인지, 지난 apply 이후 속성이 무엇이었는지가 여기에만 있어서, 이 파일을 잃으면 Terraform은 기존 인프라를 모른 채 중복 생성(create)을 계획합니다. 동시에 최대 약점도 state입니다: **리소스 속성과 비밀번호·토큰이 평문으로 저장**되므로(`sensitive = true`는 CLI 출력만 가림, `terraform output -json`은 평문 노출) 원격 백엔드(S3 + 버저닝 + SSE-KMS + 접근 최소화), **S3 네이티브 잠금 `use_lockfile = true`**(1.10 도입, 1.11에서 stable, 기존 DynamoDB 잠금은 deprecated — `<key>.tflock` 파일을 `If-None-Match: *` 조건부 쓰기로 생성), PR에서 `plan` 리뷰 → main에서 저장된 plan으로 `apply`, 그리고 1.10 `ephemeral`·1.11 write-only 인자(`password_wo`)로 비밀값을 state에 남기지 않는 설계가 실무 기본값입니다. 2026-12 기준 최신은 Terraform **1.17.3**(1.14 `terraform query`·action block, 1.17 `-minimal-refresh`), AWS provider **6.75.0**입니다. (AWS 네트워크는 12-08 VPC, CI에서의 OIDC 무키 인증은 12-13 GitHub Actions, 컨테이너 배포는 11-20·11-26 노트와 이어집니다.)

---

## 1. 개념 및 동작 원리

### 1.1 IaC와 선언형 모델 — "어떻게"가 아니라 "무엇을"

| 방식 | 예 | 하는 일 | 한계 |
| --- | --- | --- | --- |
| 수동 콘솔 | AWS 콘솔 클릭 | 사람이 순서대로 조작 | 재현 불가, 문서와 실제 불일치, 삭제 전 추적 불가 |
| 절차형 스크립트 | Bash + AWS CLI, Ansible playbook | "이 순서로 이 명령을 실행" | 중간 실패 시 어디까지 됐는지 모름(단, Ansible은 멱등 모듈로 보완) |
| **선언형 IaC** | Terraform, CloudFormation, Pulumi | "최종 상태는 이것이다"를 적으면 도구가 현재와 **차이를 계산**해 필요한 API만 호출 | **state 관리 비용**, provider·버전 호환성, 대규모 시 plan 시간 |

- 핵심 차이는 **중간 상태를 누가 들고 있느냐**입니다. 절차형은 "어디까지 실행했는지"가 스크립트 실행 흐름에 있고, 선언형은 **state 파일**에 있습니다. 그래서 선언형은 두 번 실행해도 결과가 같고(멱등), 일부만 바꾼 diff(plan)를 사람이 먼저 볼 수 있습니다.

**도구 비교**

| 도구 | 언어 | 범위 | state | 특징 |
| --- | --- | --- | --- | --- |
| **Terraform** | HCL | 멀티클라우드 + SaaS + 자체 리소스 | 있음(원격 백엔드) | provider 생태계 최대. 라이선스는 BUSL 1.1, 커뮤니티 포크 OpenTofu 존재(HCL·provider 대부분 호환) |
| CloudFormation | YAML/JSON, CDK | AWS 전용 | 스택으로 관리형이 숨김 | 롤백·drift detection 내장, AWS 외 리소스는 약함 |
| Ansible | YAML playbook | 서버 설정·배포 | 없음(매 실행 현재 상태를 조회해 멱등 수행) | SSH 에이전트리스, VM 내부 구성에 강함, 인프라 생성은 약함 |
| Pulumi | TS/Python/Go/Java/C# | 멀티클라우드 | 있음 | 범용 언어의 타입·테스트·패키지 사용 가능 |
| K8s manifest + GitOps(Argo CD) | YAML | 클러스터 내부 리소스 | 클러스터 etcd + Git | 컨트롤러가 상시 조정(reconcile), 클러스터 밖 리소스는 못 다룸 |

- 실무에서는 **Terraform으로 클러스터·DB·버킷·IAM을 만들고, Kubernetes 리소스는 Helm/Argo CD**로 나누는 조합이 흔합니다. 같은 리소스를 두 도구가 동시에 관리하면 서로 되돌리며 drift가 끝없이 생깁니다.

### 1.2 핵심 사이클 — init → plan → apply

```text
  .tf 파일 (원하는 상태)
        │
        │ terraform plan
        │   ① refresh: provider로 실제 리소스 조회
        │   ② diff: state(기록) vs 실제 vs 코드
        ▼
  ┌────────────────────────────┐
  │  state (terraform.tfstate) │◀── apply 성공 시 새 상태로 갱신 + 잠금(lock)
  └────────────────────────────┘
        │ apply: 의존성 그래프 순서대로 API 호출
        ▼
  실제 클라우드 리소스 (VPC·RDS·S3·IAM …)
```

| 명령 | 역할 | 실무 포인트 |
| --- | --- | --- |
| `terraform init` | provider·모듈 다운로드, backend 초기화 | `.terraform.lock.hcl`을 커밋해 provider 버전 고정 |
| `terraform fmt -check -recursive` | HCL 포맷 검사 | CI 첫 단계 |
| `terraform validate` | 문법·타입·참조 검증(원격 API 호출 없음) | `plan`보다 빠른 1차 필터 |
| `terraform plan` | refresh + diff 출력 (변경 없음) | 기본적으로 refresh를 수행. `-refresh=false`는 생략, 1.17의 `-minimal-refresh`는 변경이 예상되는 리소스만 refresh |
| `terraform plan -out=tfplan` → `terraform apply tfplan` | plan을 파일로 저장해 **그 plan 그대로** 적용 | CI에서 리뷰한 것과 적용되는 것이 같아짐(승인 후 상태가 바뀌어도 파일에 기록된 값 사용) |
| `terraform plan -detailed-exitcode` | 종료 코드로 변경 여부 판정: `0` 변경 없음, `2` 변경 있음, `1` 오류 | drift 감지 스케줄러·PR 게이트 |
| `terraform apply -refresh-only` | 실제 상태를 조회해 state만 갱신 | 콘솔에서 바꾼 것을 코드로 되돌리지 않고 state에 **흡수** |
| `terraform state list / show / mv / rm` | state 조회·이동·제거 | 손으로 JSON 편집하지 않는다 |
| `terraform import` / `import` 블록 | 기존 리소스를 state에 편입 | 1.5+ `import` 블록은 plan으로 미리 보임 |
| `terraform output` | output 조회 | `-json`·`-raw`는 sensitive 값도 평문 출력 |
| `terraform destroy` | 관리 중인 리소스 전부 삭제 | 프로덕션에서는 `prevent_destroy`·권한 분리로 막는다 |
| `terraform test` | `.tftest.hcl` 기반 모듈 테스트(1.6+) | 모듈 변경 회귀 방지 |
| `terraform query` | `.tfquery.hcl` 목록 조회·import 설정 생성(1.14+) | 기존 인프라 조사·편입 보조 |

- **의존성 그래프**: `aws_db_instance.main.address`처럼 다른 리소스의 속성을 참조하면 암묵적 의존성이 생기고, 그래프상 독립적인 리소스는 **기본 10개(`-parallelism=10`)** 까지 병렬 처리됩니다. 순서만 필요하고 데이터 의존이 없을 때만 `depends_on`을 명시합니다(IAM 정책 전파 지연 같은 실제 순서 문제에 사용).
- **plan 기호 읽기**: `+` 생성, `~` 제자리 수정(update in-place), `-` 삭제, `-/+` **대체(replace — 삭제 후 생성 또는 생성 후 삭제, 다운타임·데이터 소실 가능)**, `(known after apply)`는 apply 전에는 값이 정해지지 않는 속성. "forces replacement" 문구가 나온 속성이 왜 바뀌는지 확인하는 것이 plan 리뷰의 핵심입니다.

### 1.3 State — Terraform의 두뇌이자 최대 약점

**state가 담는 것**

| 항목 | 예 | 왜 필요한가 |
| --- | --- | --- |
| 주소 → 실제 ID 매핑 | `aws_instance.web` → `i-0abc…` | 다음 plan에서 "이미 있는 것"을 찾고 중복 생성하지 않음 |
| 마지막으로 관측한 속성 | AMI ID, 보안 그룹 규칙, 태그 | refresh 결과와 비교해 drift 판정 |
| 의존성 메타데이터 | 리소스 간 `dependencies` | 삭제 순서 계산 |
| output 값 | DB 엔드포인트, 버킷 이름 | 다른 코드·워크스페이스에서 `terraform_remote_state`로 참조 |
| provider·schema 버전 | `terraform_version`, provider 버전 | 업그레이드 시 state 마이그레이션 |

- **state가 없으면**: `apply`는 이미 있는 리소스를 모르므로 같은 이름의 버킷·DB를 하나 더 만들려고 합니다. `destroy`도 무엇을 지워야 할지 몰라 아무것도 못 지웁니다. `terraform import`가 "만능 복구"가 아닌 이유이기도 합니다(state 편입 후 코드와 속성이 맞아야 plan이 0 변경이 됨 — 2.4절).
- **state는 실시간이 아니라 캐시**입니다: 지난 apply 또는 마지막 refresh 시점의 스냅샷입니다. 그래서 `plan`은 시작할 때 provider로 실제 리소스를 다시 조회(refresh)해 state와 비교합니다. 이때 콘솔·다른 도구가 바꾼 차이가 **drift**이고, 코드 기준으로 되돌릴지(diff를 apply) state 쪽으로 흡수할지(`-refresh-only`)를 사람이 고릅니다.
- **state는 비밀 그 자체**입니다: 초기 DB 비밀번호, 토큰, `sensitive = true`로 표시한 값도 그대로 저장됩니다(1.8절).

| 상태 저장 방식 | 특징 | 적합한 경우 |
| --- | --- | --- |
| 로컬 `terraform.tfstate` | 기본값. 파일 하나. 잠금도 로컬 파일 기반 | 개인 학습·1회성 실험 |
| **원격 백엔드(S3 등)** | 팀·CI 공유, 저장 암호화, 버저닝, 상태 잠금 | 팀 개발·CI/CD **표준** |
| HCP Terraform(Terraform Cloud) | 원격 실행, 변수·상태 관리 UI, 정책 | managed 서비스 사용 시 |

### 1.4 HCL 기본 구성 — 블록과 하나의 완성 예시

| 블록 | 역할 |
| --- | --- |
| `terraform { … }` | `required_version`, `required_providers`, `backend` 선언 |
| `provider "aws" { … }` | provider 설정(리전, 자격 증명, `default_tags`) |
| `resource "type" "name" { … }` | Terraform이 **생성·수정·삭제**를 책임지는 리소스 |
| `data "type" "name" { … }` | 읽기 전용 조회(예: 이미 있는 VPC의 ID). 조회 결과도 state에 저장됨 |
| `variable "x" { … }` / `locals { … }` | 입력 값 / 계산된 지역 값 |
| `output "x" { … }` | 모듈 밖·다른 스택에 노출하는 값 |
| `module "x" { … }` | 재사용 단위 호출 |
| `moved` / `removed` / `import` / `check` | 주소 이동(1.1+) / state 제거(1.7+) / 편입(1.5+) / 비차단 검증(1.5+) |

**(1) 버전 고정과 원격 백엔드**

```hcl
# infra/environments/prod/versions.tf
terraform {
  required_version = ">= 1.11" # write-only 인자(1.11+)와 S3 네이티브 잠금(1.10+) 사용

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75" # 2026-12 기준 6.75.0. .terraform.lock.hcl을 커밋해 고정한다
    }
  }

  backend "s3" {
    bucket       = "ori-gui-tfstate-prod"
    key          = "order-api/prod/terraform.tfstate"
    region       = "ap-northeast-2"
    encrypt      = true # 저장 시 SSE. KMS CMK를 쓰려면 kms_key_id 지정
    use_lockfile = true # 상태 파일 옆 <key>.tflock을 조건부 쓰기로 잠금
  }
}
```

> `backend` 블록에는 `var.*`·`locals`를 쓸 수 없습니다. 환경마다 `environments/<env>/` 디렉터리로 state·backend를 나누거나 `-backend-config=prod.s3.tfbackend`로 값을 주입합니다.

**(2) 변수와 테이블 드리븐 설정**

```hcl
# variables.tf
variable "region" {
  type    = string
  default = "ap-northeast-2"
}

variable "env" {
  type    = string
  default = "prod"

  validation {
    condition     = contains(["dev", "prod"], var.env)
    error_message = "env는 dev 또는 prod만 허용한다."
  }
}

variable "vpc_id" {
  type = string
}

variable "private_subnet_ids" {
  type = list(string)
}
```

**(3) 리소스 — S3 버킷 + 보안 그룹 + RDS**

```hcl
# main.tf
provider "aws" {
  region = var.region

  default_tags {
    tags = {
      Project   = "order-api"
      Env       = var.env
      ManagedBy = "terraform"
    }
  }
}

# 이미 있는 VPC는 data로 조회한다(만들지 않음). 12-08 VPC 설계 노트 참고
data "aws_vpc" "existing" {
  id = var.vpc_id
}

resource "aws_security_group" "app" {
  name        = "order-api-app-${var.env}"
  description = "Spring Boot app"
  vpc_id      = data.aws_vpc.existing.id
}

resource "aws_security_group" "rds" {
  name   = "order-api-rds-${var.env}"
  vpc_id = data.aws_vpc.existing.id

  ingress {
    description     = "MySQL from app SG only"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app.id] # SG 참조 → 암묵적 의존성
  }
}

# 앱이 올리는 파일 버킷: 퍼블릭 차단 + 버저닝
resource "aws_s3_bucket" "uploads" {
  bucket = "ori-gui-order-api-uploads-${var.env}"
}

resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_public_access_block" "uploads" {
  bucket                  = aws_s3_bucket.uploads.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_db_subnet_group" "main" {
  name       = "order-api-${var.env}"
  subnet_ids = var.private_subnet_ids
}

resource "aws_db_instance" "main" {
  identifier             = "order-api-${var.env}"
  engine                 = "mysql"
  engine_version         = "8.0"
  instance_class         = "db.t4g.micro"
  allocated_storage      = 20
  storage_encrypted      = true
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  username = "app"
  # RDS가 마스터 비밀번호를 Secrets Manager에 생성·보관하고 자동 로테이션한다.
  # password / password_wo 와는 상호 배타적이다.
  manage_master_user_password = true

  backup_retention_period   = 7
  deletion_protection       = true
  skip_final_snapshot       = false
  final_snapshot_identifier = "order-api-${var.env}-final"

  lifecycle {
    prevent_destroy = true # destroy 계획을 거부(콘솔 삭제까지 막지는 못함)
  }
}

output "db_endpoint" {
  value = aws_db_instance.main.endpoint
}

output "uploads_bucket" {
  value = aws_s3_bucket.uploads.bucket
}
```

**(4) `for_each`로 파라미터 일괄 생성 — 키는 상수, 값은 apply 시 결정**

```hcl
# ssm.tf — Spring Boot가 부팅 시 읽을 파라미터
locals {
  app_params = {
    DB_HOST        = aws_db_instance.main.address # apply 전에는 unknown이지만 key는 상수 → OK
    UPLOADS_BUCKET = aws_s3_bucket.uploads.bucket
  }
}

resource "aws_ssm_parameter" "app" {
  for_each = local.app_params
  name     = "/order-api/${var.env}/${each.key}"
  type     = "String"
  value    = each.value
}
```

### 1.5 반복과 주소 — count·for_each·moved·removed·import

| 구분 | `count` | `for_each` |
| --- | --- | --- |
| 입력 | 정수 | map 또는 set(string) |
| 주소 | `aws_instance.web[0]` | `aws_instance.web["api"]` |
| 중간 항목 삭제 | **뒤 인덱스가 밀려 재생성·수정**(`-/+`) | 해당 키만 삭제, 나머지 유지 |
| 값이 개별로 다를 때 | `count.index`로 리스트 조회 | `each.key` / `each.value` |
| 적합 | "거의 동일한 N개(0/1 토글 포함)" | "이름 붙은 리소스 집합" |

- **함정**: `count = length(var.list)`로 만든 리소스에서 목록의 중간 항목을 지우면 그 뒤의 리소스가 새 인덱스의 내용으로 바뀌어 `forces replacement`가 납니다(DB·NAT 게이트웨이면 큰 사고). 기본 선택지는 `for_each`이고, `count`는 0/1 토글(`count = var.enabled ? 1 : 0`)이나 순서가 의미 있는 소수 경우에만 씁니다.
- **plan 시점 제약**: `for_each`에 넘기는 컬렉션의 **키**는 plan 시점에 알 수 있어야 합니다. 리소스 생성 후에야 정해지는 ID·ARN을 키로 쓰면 `The "for_each" value depends on resource attributes that cannot be determined until apply` 오류가 나옵니다. map의 키를 상수로 고정하고 값만 unknown으로 두는 것이 표준 해결책입니다.

```hcl
# count → for_each 전환 예
# 변경 전: resource "aws_route53_record" "api" { count = length(var.domains) ... }
resource "aws_route53_record" "api" {
  for_each = toset(var.domains) # ["a.example.com", "b.example.com"]
  zone_id  = data.aws_route53_zone.main.zone_id
  name     = each.key
  type     = "A"
  ttl      = 60
  records  = [aws_eip.api[each.key].public_ip]
}
```

**리팩터링은 코드로 한다 — `moved`, `removed`, `import`**

```hcl
# 리소스 이름을 바꿔도 destroy 없이 주소만 옮긴다 (1.1+)
moved {
  from = aws_instance.web
  to   = aws_instance.app
}

# state에서 빼기만 하고 실제 리소스는 유지한다 (1.7+)
removed {
  from = aws_s3_bucket.legacy
  lifecycle {
    destroy = false
  }
}

# 기존 리소스를 config-driven으로 편입한다 (1.5+). plan에서 미리 보임
import {
  to = aws_s3_bucket.existing
  id = "ori-gui-order-api-legacy-bucket"
}
```

- CLI `terraform state mv`·`state rm`은 즉시 state를 바꿔 config와 어긋난 상태를 만들 수 있습니다. `moved`·`removed`·`import` 블록은 **plan에 포함되어 리뷰 가능**하므로 버전 관리·CI와 호환됩니다. `moved` 블록을 지우면 이후 plan이 옛 주소의 리소스를 destroy로 계산하므로, 모듈에서는 과거 `moved`를 남겨 둡니다.

### 1.6 모듈과 환경 분리

- **모듈**은 변수(`variable`)를 받아 리소스를 만들고 `output`으로 내보내는 디렉터리입니다. 루트 모듈이 `module` 블록으로 자식 모듈을 호출하며, 모듈은 자체 state가 없습니다(루트 state에 `module.vpc.aws_vpc.this`처럼 주소가 붙음). Registry 모듈은 `version`을 반드시 고정합니다.

```hcl
# environments/prod/main.tf
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.9" # 2026-11 기준 6.9.0

  name = "order-api-prod"
  cidr = "10.20.0.0/16"
  azs  = ["ap-northeast-2a", "ap-northeast-2c"]

  private_subnets = ["10.20.101.0/24", "10.20.102.0/24"]
  public_subnets  = ["10.20.1.0/24", "10.20.2.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true # 비용 절감. AZ 장애 대비가 필요하면 false(NAT GW per AZ)
}

module "order_api" {
  source = "../../modules/service"

  env                = var.env
  vpc_id             = module.vpc.vpc_id
  private_subnet_ids = module.vpc.private_subnets
}
```

| 환경 분리 | 방법 | 장단점 |
| --- | --- | --- |
| **디렉터리 분리** | `environments/dev/`, `environments/prod/`가 각자 backend·tfvars | state·권한을 환경별로 완전히 격리. **프로덕션 표준** |
| Workspaces | 같은 코드, `terraform workspace select prod` | 설정 하나로 재사용은 쉽지만 같은 자격 증명·같은 backend를 공유해 **prod/dev를 헷갈리기 쉬움**. 일시적 테스트 환경에만 권장 |
| Terragrunt 등 래퍼 | 디렉터리·backend 생성을 자동화 | 규모가 커질 때 도입, 학습 비용 |

- 자주 하는 실수: `prod` 디렉터리에서 작업 중인데 로컬 자격 증명이 dev라면 plan은 성공하고 apply에서 엉뚱한 계정을 바꿉니다. **환경별 OIDC role / AWS profile**로 계정 경계를 나누는 것이 안전합니다.

### 1.7 원격 백엔드와 상태 잠금 — S3 `use_lockfile`

**왜 잠금이 필요한가**: 두 사람 또는 두 CI 실행이 같은 state를 동시에 apply하면 둘 다 옛 state를 기준으로 계획해 한쪽의 변경이 덮여 사라지거나 state가 깨집니다. 잠금은 apply·plan 시작 시 획득하고 끝나면 해제합니다.

**S3 네이티브 잠금(1.10+, 1.11 stable)**

- `use_lockfile = true`를 켜면 state 파일 옆에 `<key>.tflock`(예: `order-api/prod/terraform.tfstate.tflock`)을 만듭니다.
- 구현은 **S3 조건부 쓰기**입니다: `PutObject`에 `If-None-Match: *` 헤더를 붙여 "객체가 없을 때만 쓰기"를 원자적으로 수행합니다. 이미 잠금 파일이 있으면 실패 → `Error acquiring the state lock`.
- 잠금 파일은 **opt-in(기본 false)** 입니다. DynamoDB 잠금(`dynamodb_table`)은 **deprecated**되어 향후 minor에서 제거 예정이며, 마이그레이션 기간에는 두 잠금을 동시에 설정할 수 있습니다(둘 다 획득해야 진행).

```hcl
terraform {
  backend "s3" {
    bucket       = "ori-gui-tfstate-prod"
    key          = "order-api/prod/terraform.tfstate"
    region       = "ap-northeast-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

**S3 백엔드에 필요한 IAM 권한** (최소 권한)

| 대상 | 권한 |
| --- | --- |
| 버킷(목록) | `s3:ListBucket` (state 경로 prefix로 조건 제한) |
| state 객체 `<key>` | `s3:GetObject`, `s3:PutObject` (삭제 권한은 불필요 — Terraform이 state를 지우지 않음) |
| 잠금 파일 `<key>.tflock` | `s3:GetObject`, `s3:PutObject`, **`s3:DeleteObject`**(잠금 해제는 삭제) |

- 버킷 설정: **버저닝 Enabled**(잘못된 state를 이전 버전으로 되돌릴 수 있는 마지막 안전망), **SSE**(`encrypt = true` 또는 KMS CMK), **퍼블릭 접근 차단**, 버킷 정책으로 CI role·관리자만 접근, 그리고 가능하면 `s3:DeleteObject`를 state 키에는 주지 않습니다.
- 잠금이 남았을 때(CI 타임아웃·러너 종료): 다른 실행이 정말 없음을 확인한 뒤 **`terraform force-unlock <LOCK_ID>`** 로 해제합니다. LOCK_ID는 오류 메시지에 나옵니다. 무조건 지우면 동시 apply로 이어집니다.
- 읽기 전용 role(plan 전용)은 `DeleteObject` 없이 `.tflock` 생성/삭제가 가능한 제한 정책 또는 별도 plan role로 분리합니다(2.5절 CI 예시).

### 1.8 민감값 — `sensitive`는 가리기만, `ephemeral`·write-only는 저장하지 않는다

| 수단 | 도입 버전 | CLI/UI 출력 | state·plan 파일 | 용도 |
| --- | --- | --- | --- | --- |
| `sensitive = true` (`variable`/`output`) | 0.15 | 가림 `(sensitive value)` | **평문 저장** | 로그·화면 노출 방지일 뿐, 보호 아님 |
| `ephemeral` 변수·output·`ephemeral` 블록 | 1.10 | (옵션) 가림 | **저장 안 함** | Secrets Manager·임시 자격 증명 조회 |
| **write-only 인자** (예: `password_wo`) | 1.11 | 가림 | **저장 안 함** | 리소스에 비밀번호 전달. `*_wo_version`을 올려야 갱신 |
| RDS `manage_master_user_password` | AWS provider | — | 비밀번호는 state에 없음(Secret ARN만) | RDS가 Secrets Manager에서 생성·7일 로테이션(기본) |
| data source로 시크릿 조회 | — | — | **조회 결과가 state에 저장됨** | 쓰지 말 것 — `ephemeral` 리소스로 대체 |

- `sensitive = true`는 참조하는 식 전체를 민감으로 전파해 plan 출력에서 가리지만, **state와 plan 파일에는 평문으로 남습니다**. 게다가 `terraform output -json`·`-raw`는 sensitive 출력도 그대로 보여줍니다. 그러므로 state 접근 통제(원격 백엔드 + IAM + 저장 암호화)가 1차 방어이고, 비밀값 자체는 state에 남기지 않는 수단(write-only·ephemeral·RDS 관리형)이 2차 방어입니다.
- **write-only 인자는 값이 저장되지 않으므로 Terraform이 변경 여부를 스스로 알 수 없습니다.** 그래서 `password_wo_version = 1`처럼 버전 숫자를 state에 저장해 두고, 비밀번호를 바꿀 때 이 숫자를 올려 provider에게 "다시 넣어라"를 알립니다.

```hcl
# ephemeral(1.10+)로 비밀번호를 만들고 write-only(1.11+) 인자로 넘기는 경우
# (위 main 예시의 manage_master_user_password와는 택일 — password/password_wo와 상호 배타적)
ephemeral "random_password" "db" {
  length           = 24
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "aws_db_instance" "custom_password" {
  # ... 생략(identifier, engine, instance_class 등)
  username            = "app"
  password_wo         = ephemeral.random_password.db.result # state·plan에 남지 않음
  password_wo_version = 1                                    # 비밀번호를 바꿀 때 +1 (이 값만 state에 저장)
}
```

> 위 예에서 생성된 비밀번호를 나중에 앱이 다시 읽어야 한다면 Secrets Manager에 `*_wo` 인자로 저장해 두고 앱이 IAM role로 조회하는 구조여야 합니다. 일회성으로 만든 `ephemeral` 비밀번호는 Terraform이 보관하지 않으므로 그것만으로는 끝나지 않습니다. 실무에서는 대개 RDS 관리형 비밀번호(`manage_master_user_password = true`)가 더 단순합니다.

### 1.9 CI/CD에서의 Terraform — plan과 apply를 분리한다

```text
PR (infra/** 변경)
  └─ fmt -check → init → validate → plan -out=tfplan
       └─ plan 결과를 리뷰(내부 팀 한정 아티팩트). 공개 PR에는 그대로 붙이지 않음
main merge
  └─ plan -out=tfplan → (환경 보호/수동 승인) → apply tfplan
       └─ apply가 끝나면 state 갱신, 잠금 해제
```

- PR에서는 **plan만** 하고 apply 권한이 없는 **read-only OIDC role**을 씁니다. main에서만 apply role을 쓰고, GitHub Environment 보호 규칙(required reviewers)으로 프로덕션 승인을 강제합니다. OIDC 설정(`permissions: id-token: write` + 신뢰 정책의 `sub` 조건)은 12-13 노트 그대로입니다.
- `terraform plan -out=tfplan`의 파일을 그대로 `apply tfplan`에 넘기면 **리뷰한 plan과 적용되는 plan이 일치**합니다. 단, `tfplan`은 바이너리지만 민감 속성 값을 포함할 수 있는 아티팩트이므로 저장 기간·접근을 제한합니다. 포크 PR이 만든 아티팩트를 신뢰하지 않습니다.
- 동시 실행 방지: 워크플로에 `concurrency: group: terraform-prod, cancel-in-progress: false`를 두고, `terraform init/plan/apply`에 `-lock-timeout=5m`으로 잠금 대기를 겁니다.

```yaml
# .github/workflows/terraform.yml
name: terraform

on:
  pull_request:
    paths: ["infra/**"]
  push:
    branches: [main]
    paths: ["infra/**"]

permissions:
  id-token: write # AWS OIDC assume-role (장기 키 저장 없음)
  contents: read

concurrency:
  group: terraform-prod
  cancel-in-progress: false

jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: infra/environments/prod
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: "1.17.3"
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/tf-plan-prod # read-only
          aws-region: ap-northeast-2
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false -lock-timeout=5m
      - run: terraform validate
      - run: terraform plan -input=false -no-color -lock-timeout=5m -out=tfplan
      - run: terraform show -no-color tfplan > plan.txt

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production # 수동 승인 게이트
    defaults:
      run:
        working-directory: infra/environments/prod
    steps:
      - uses: actions/checkout@v7
      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_version: "1.17.3"
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/tf-apply-prod # 쓰기 권한
          aws-region: ap-northeast-2
      - run: terraform init -input=false -lock-timeout=5m
      - run: terraform plan -input=false -no-color -lock-timeout=5m -out=tfplan
      - run: terraform apply -input=false -no-color -lock-timeout=5m tfplan
```

- **drift 감지**: 야간 스케줄 워크플로에서 `terraform plan -detailed-exitcode`를 돌려 종료 코드 `2`(변경 있음)면 알림을 보냅니다. 누군가 콘솔에서 바꾼 인프라를 다음 날 아침에 발견하는 구조입니다.

---

## 2. 실무 적용 및 주의사항 (Edge Cases)

### 2.1 자주 터지는 함정 표

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| 목록 중간 항목을 지우자 뒤 리소스가 모두 `-/+` replace | `count` 인덱스 주소 | `for_each` map/set으로 전환 |
| plan에 "already exists" 오류 | 콘솔·다른 도구가 만든 리소스를 state가 모름 | `import` 블록으로 편입 후 코드 맞춤 |
| `Invalid for_each argument` | `for_each` 컬렉션 키가 apply 후에야 결정 | 키를 상수로 고정, 값만 unknown으로 |
| `Error acquiring the state lock` | 이전 실행이 비정상 종료해 `.tflock` 잔존 또는 동시 실행 | 다른 실행이 없는지 확인 후 `terraform force-unlock <LOCK_ID>` |
| apply했는데 "No changes"인데도 콘솔과 다름 | `-refresh=false` 또는 `ignore_changes` | refresh 기본값 사용, `ignore_changes` 최소화 |
| plan이 멀쩡한 리소스를 바꾸려 함 | `default_tags` 누락·provider 업그레이드로 스키마 변경 | provider 버전 고정(`.terraform.lock.hcl` 커밋), plan diff 원인 확인 |
| CI에서만 provider 다운로드 실패/해시 불일치 | 개발(macOS)과 CI(Linux) 플랫폼 해시 차이 | `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64`로 lock 파일 갱신 |
| secret이 PR 댓글·로그에 그대로 노출 | `terraform output -json`·plan 파일을 공개 코멘트에 붙임 | plan 아티팩트는 접근 제한, `sensitive`·write-only·ephemeral 사용 |
| `destroy`로 프로덕션 DB 삭제 예정 | plan 리뷰 누락, `prevent_destroy` 미설정 | `prevent_destroy`, RDS `deletion_protection`, apply role 권한 분리, `destroy`는 별도 승인 |
| `backend` 블록에서 `var.env` 오류 | backend는 변수 참조 불가 | 환경별 디렉터리 또는 `-backend-config` |
| 모듈 버전을 바꿨는데 반영 안 됨 | `init`이 lock의 기존 버전 사용 | `terraform init -upgrade` 후 plan 확인 |
| 같은 리소스를 두 곳에서 관리 | Argo CD/콘솔 수동 변경과 Terraform이 충돌 | 관리 경계 명확화(인프라=Terraform, 워크로드=GitOps) |

### 2.2 프로젝트 디렉터리와 Git 관리

```text
infra/
├── bootstrap/                 # state 버킷(버저닝·SSE·정책)·CI role을 만드는 1회성 루트
│   └── main.tf                #   로컬 state로 실행 후 state는 안전한 곳에 보관
├── modules/
│   └── service/               # RDS·S3·SG·SSM 재사용 모듈
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── versions.tf        # backend key: order-api/dev/terraform.tfstate
    │   ├── main.tf
    │   └── terraform.tfvars
    └── prod/
        ├── versions.tf        # backend key: order-api/prod/terraform.tfstate
        ├── main.tf
        └── terraform.tfvars
```

```gitignore
# .gitignore — state와 plan은 절대 커밋하지 않는다
**/.terraform/*
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash.log
override.tf
override.tf.json
*.tfvars      # 값에 민감정보가 들어갈 수 있으면. 팀 규칙에 따라 .tfvars.example만 커밋
```

- **커밋해야 하는 것**: `.terraform.lock.hcl`(provider 버전·해시 고정), `moved`/`import`/`removed` 블록(리팩터링 이력), `.tfvars.example`(변수 문서화). **커밋하지 말 것**: `terraform.tfstate*`, `*.tfplan`, `.terraform/`, 실제 비밀값이 든 tfvars.
- `terraform.tfvars`에 비밀번호를 적지 않습니다. `TF_VAR_` 환경 변수 또는 CI secret → 실행 시 주입, 그리고 가능하면 write-only/RDS 관리형으로 state에 남기지 않습니다.

### 2.3 plan diff를 읽는 법 — 사고를 막는 지점

- **`-/+`(forces replacement)를 먼저 찾습니다.** `reason: … forces replacement`에서 왜 바뀌는지(예: `identifier` 변경, `engine` 변경, 이름 충돌)를 확인합니다. RDS·S3 버킷·EBS처럼 상태가 있는 리소스는 replace가 데이터 소실로 이어집니다.
- **`destroy` 개수도 봅니다.** `Plan: 3 to add, 1 to change, 2 to destroy`에서 의도하지 않은 destroy가 있으면 apply하지 않습니다.
- **`ignore_changes`는 마지막 수단**: Auto Scaling이 바꾸는 `desired_count`나 RDS 자동 마이너 업그레이드처럼 **외부가 정당하게 바꾸는 속성**에만 씁니다. `ignore_changes = all`이나 태그 전체 무시는 drift를 영구히 숨깁니다.
- **`prevent_destroy`의 한계**: Terraform의 destroy 계획을 거부할 뿐, 콘솔 삭제·`terraform state rm` 뒤의 고아 리소스 삭제는 막지 못합니다. 반대로 정상적인 교체(replacement)도 막으므로, 교체가 필요할 때는 조건을 확인하고 일시적으로 해제한 뒤 plan을 다시 리뷰합니다.
- **`create_before_destroy`**: 이름이 겹치는 리소스(보안 그룹, IAM 역할 등)를 무중단으로 교체할 때 필요한 lifecycle입니다. 의존하는 쪽에도 함께 선언해야 교체 순서가 유지됩니다.
- **`-target`은 응급용**: 특정 리소스만 apply하면 의존성·후속 변경이 누락되고 코드와 실제가 어긋납니다. 부트스트랩처럼 최초 1회만 쓰고, 이후에는 일반 plan/apply로 돌아옵니다.
- **정책 검증**: `terraform show -json tfplan`을 OPA/Conftest 등에 넣어 "public ACL 버킷 금지", "RDS `storage_encrypted=false` 금지" 같은 규칙을 CI에서 강제할 수 있습니다. 1.14+의 `action` 블록·1.17의 Terraform Policy(GA)도 같은 목적의 플랫폼 기능입니다.
- **`precondition`/`postcondition`(1.2+)**: 리소스 수준에서 가정과 보장을 코드로 검증합니다. `precondition` 실패는 계획 단계에서 막고, `postcondition` 실패는 이미 수행한 작업을 되돌리지 못하고 의존 리소스 진행만 막습니다(롤백 아님).

### 2.4 기존 리소스 가져오기(import) 절차

1. `import { to = aws_s3_bucket.existing, id = "버킷이름" }` 블록을 추가하고 `resource "aws_s3_bucket" "existing" { … }` 골격을 둡니다.
2. `terraform plan -generate-config-out=generated.tf`(1.5+의 설정 생성)로 생성된 코드를 검토합니다. 이 옵션은 실험적 표시가 있어 생성 결과를 그대로 믿지 않고 다듬습니다.
3. 생성된 HCL에서 태그·버저닝·암호화·lifecycle을 정리합니다. **plan이 "No changes" 또는 의도한 최소 변경만** 나올 때까지 반복합니다.
4. `terraform apply`로 편입합니다. 이후 resource 블록에 빠진 인자(예: `lifecycle` 훅, `public_access_block`)가 있으면 plan이 그것을 바꾸려 하므로 apply 전에 반드시 확인합니다.
5. 1.16+는 모듈 내부의 `import` 블록도 지원합니다.

- **state를 직접 만지지 않습니다**: 리소스 주소만 바꾸려면 `moved`, state에서 빼기만 하려면 `removed`. `terraform state pull`/`push`는 최후의 수단이며, S3 버저닝으로 이전 state로 되돌릴 수 있게 준비해 둡니다.

### 2.5 Java/Spring 인프라와의 연결

- Terraform이 만든 DB 엔드포인트·버킷 이름·시크릿 ARN은 **output → SSM Parameter Store / Kubernetes Secret(Secrets Store CSI) → Spring Boot 환경 변수·`spring.config.import`** 로 전달합니다. 앱 코드에 인프라 식별자를 하드코딩하지 않습니다.
- RDS 관리형 비밀번호(`manage_master_user_password = true`)를 쓰면 앱은 `spring.datasource.password` 대신 **IAM role로 Secrets Manager의 시크릿을 조회**하거나 AWS Secrets Manager JDBC 드라이버를 사용합니다. 비밀번호 로테이션(기본 7일)에 앱이 재시작 없이 적응하는 구조가 됩니다.
- **자주 바뀌는 운영 값(기능 플래그, 원하는 인스턴스 수 등)은 Terraform에 넣지 않습니다.** Terraform은 변경 빈도가 낮은 기반 인프라를 소유하고, 런타임 설정은 SSM/Feature flag 서비스에 둡니다. Auto Scaling이 조정하는 `desired_count`는 `ignore_changes`로 관리합니다.
- Spring Boot 애플리케이션 배포 파이프라인과 Terraform apply는 **같은 워크플로에서 순서를 분리**합니다(예: 인프라 변경은 먼저 머지·적용하고, 그다음 앱 배포). DB 스키마 마이그레이션(Flyway/Liquibase)은 Terraform이 아니라 앱 배포 단계에서 실행합니다.

### 2.6 검증 절차와 체크리스트

```bash
# 1) 포맷·문법
terraform fmt -check -recursive
terraform init -input=false
terraform validate

# 2) plan을 파일로 저장하고 사람이 읽을 형태로 출력
terraform plan -input=false -no-color -out=tfplan
terraform show -no-color tfplan | head -200
terraform show -json tfplan | jq '.resource_changes[] | select(.change.actions != ["no-op"]) | {address, actions: .change.actions}'

# 3) 변경 여부를 기계적으로 판정 (CI drift 감지)
terraform plan -detailed-exitcode >/dev/null; echo "exit=$?"   # 0 없음, 2 있음, 1 오류

# 4) apply 후 state 확인
terraform state list
terraform output
```

**apply 전 체크리스트**

- [ ] `-/+` replace가 있는가? 있다면 그 리소스의 데이터·다운타임은 감당 가능한가?
- [ ] 예상치 못한 `destroy`가 있는가?
- [ ] 민감값이 plan 출력·PR 코멘트·아티팩트에 노출되지 않는가?
- [ ] backend key가 환경(dev/prod)에 맞는가? 지금 자격 증명의 계정이 맞는가?
- [ ] state 잠금이 풀릴 때까지 기다렸는가? 다른 실행이 같은 state를 쓰지 않는가?
- [ ] `.terraform.lock.hcl` 변경이 provider 업그레이드 의도인가?

---

## 3. 기술 면접 / 실전 예상 질문 & 답변 팁

- **Q. Terraform에서 state 파일은 왜 필요한가요? 없으면 어떻게 되나요?**
  - **A.** "state는 **코드의 리소스 주소와 실제 클라우드 리소스 ID·속성을 연결하는 기록**입니다. 예를 들어 `aws_instance.web`이 `i-0abc…`라는 것을 state에서 찾습니다. 없으면 Terraform은 내가 관리하는 기존 리소스를 알 수 없어서 `plan`은 같은 리소스를 새로 create하려 하고, `destroy`도 대상을 몰라 아무것도 지우지 못합니다. state에는 마지막으로 관측한 속성과 의존성도 들어 있어 refresh 결과와 비교해 drift를 판정합니다. 대신 DB 비밀번호 같은 민감값이 평문으로 들어가므로 S3 원격 백엔드 + 암호화·버저닝·최소 권한으로 보호하고, `.gitignore`로 state·plan 파일을 Git에서 제외합니다."

- **Q. `terraform plan`과 `apply`는 각각 무엇을 하나요? CI에서 `-out=tfplan`을 쓰는 이유는?**
  - **A.** "`plan`은 provider로 실제 리소스를 refresh한 뒤 state와 코드의 차이를 계산해 보여주기만 합니다. `apply`는 그 계획을 API로 실행하고 성공하면 state를 갱신합니다. CI에서는 PR 단계에서 `plan -out=tfplan`으로 계획을 파일에 저장해 리뷰하고, merge 후 **그 파일을 그대로 `apply tfplan`**에 넘깁니다. 그러면 리뷰한 시점과 적용 시점 사이에 다른 변경이 끼어들어도 리뷰한 계획과 다른 적용이 되는 것을 막을 수 있습니다. plan 파일에는 민감 속성이 포함될 수 있어 접근을 제한해야 합니다."

- **Q. 팀에서 Terraform state를 공유하려면 어떻게 설계하나요? 동시 실행은요?**
  - **A.** "S3 백엔드에 `key`로 환경별 state를 두고, 버킷은 버저닝·SSE·퍼블릭 차단·IAM 최소 권한으로 보호합니다. 잠금은 Terraform 1.10+의 **S3 네이티브 잠금 `use_lockfile = true`** 를 씁니다. state 옆 `<key>.tflock` 파일을 `If-None-Match: *` 조건부 쓰기로 만들어 한 실행만 잠금을 얻습니다. 기존 DynamoDB 잠금(`dynamodb_table`)은 deprecated라 신규 설계에는 쓰지 않습니다. 잠금 파일 권한에 `DeleteObject`가 필요하고 state 키에는 삭제 권한을 주지 않습니다. 비정상 종료로 잠금이 남으면 다른 실행이 없는지 확인한 뒤 `terraform force-unlock <LOCK_ID>`로 풉니다. 환경은 `environments/prod`, `environments/dev`처럼 디렉터리로 나누고 환경별 OIDC role을 씁니다. workspace는 쉽게 환경을 헷갈릴 수 있어 테스트 용도 외에는 권장하지 않습니다."

- **Q. Terraform으로 비밀번호 같은 민감정보를 다룰 때 무엇을 주의하나요?**
  - **A.** "`sensitive = true`는 **CLI 출력만 가리는 것**이고 state와 plan 파일에는 평문으로 저장됩니다. `terraform output -json`은 sensitive 값도 그대로 보여줍니다. 그래서 ① state는 원격 백엔드·암호화·접근 통제로 보호하고, ② 가능하면 값을 state에 남기지 않습니다. Terraform 1.10의 `ephemeral` 변수·`ephemeral` 리소스(예: `aws_secretsmanager_secret_version`)와 1.11의 **write-only 인자**(`aws_db_instance.password_wo` + `password_wo_version`)는 plan·state에 저장되지 않습니다. RDS는 `manage_master_user_password = true`로 비밀번호를 아예 Secrets Manager에 맡기고 자동 로테이션하는 방법이 가장 단순합니다. 반대로 일반 `data`로 시크릿을 조회하면 결과가 state에 저장되므로 쓰지 않습니다."

- **Q. `count`와 `for_each` 중 어떻게 고르나요? `count`의 함정은?**
  - **A.** "`count`는 인덱스(`[0]`, `[1]`)로 주소를 붙이므로 목록 중간에서 항목을 지우면 뒤 인덱스의 리소스가 다른 내용으로 바뀌어 `forces replacement`가 납니다. 이름 있는 리소스 집합에는 **`for_each`** map/set을 써서 키 기준 주소(`["api"]`)로 안정적으로 유지합니다. `count`는 0/1 토글이나 거의 동일한 N개에만 씁니다. `for_each`에는 제약이 있어서 **키는 plan 시점에 알 수 있어야** 합니다. 리소스 생성 후에야 정해지는 ID를 키로 쓰면 apply 전에는 개수를 알 수 없다는 오류가 나오므로, 키를 상수로 두고 값만 unknown으로 넘깁니다."

- **Q. 콘솔로 이미 만든 리소스를 Terraform 관리로 가져오려면 어떻게 하나요?**
  - **A.** "`import` 블록(1.5+)에 `to` 주소와 리소스 ID를 적고 대응하는 `resource` 블록을 만듭니다. `terraform plan -generate-config-out=generated.tf`로 초안을 생성한 뒤, 태그·암호화·lifecycle 같은 실제 설정과 맞춰 **plan이 의도한 최소 변경만 남거나 0 변경**이 될 때까지 다듬고 apply합니다. 그냥 import만 하고 apply하면 코드에 빠진 인자를 Terraform이 바꾸려 할 수 있으므로 plan 확인이 필수입니다. 리소스 이름 변경 같은 리팩터링은 `moved`(1.1+), state에서 빼기만 하려면 `removed`(1.7+, `destroy = false`)로 코드에서 선언해 리뷰 가능하게 처리합니다."

- **Q. 콘솔에서 누가 리소스를 바꿔서 drift가 생겼습니다. 어떻게 대응하나요?**
  - **A.** "먼저 `terraform plan`의 refresh 결과로 무엇이 실제와 다른지 확인합니다. 그 변경이 장애 대응 등 정당한 것이면 코드에 반영하거나 `terraform apply -refresh-only`로 state에 흡수해 코드와 실제를 맞추고, 의도하지 않은 것이면 plan대로 apply해 코드 기준으로 되돌립니다. 임시 Auto Scaling 값처럼 외부가 바꾸는 속성만 `ignore_changes`로 제외합니다. 재발 방지는 콘솔 쓰기 권한을 최소화하고 야간 `terraform plan -detailed-exitcode`로 종료 코드 2(변경 있음)를 알리는 drift 감지를 운영하는 것입니다."

- **Q. CI/CD에서 Terraform을 안전하게 돌리는 파이프라인을 설명해 보세요.**
  - **A.** "PR에서는 read-only OIDC role로 `fmt -check` → `init` → `validate` → `plan -out=tfplan`만 돌리고 plan 결과를 리뷰합니다. main에 merge되면 쓰기 권한의 별도 OIDC role과 환경 보호(수동 승인) 아래에서 다시 plan을 저장하고 그 파일로 apply합니다. GitHub Actions는 `permissions: id-token: write`로 단기 자격 증명을 받고 신뢰 정책의 `sub` 조건으로 레포·브랜치를 제한합니다. `concurrency`로 같은 state에 대한 동시 실행을 막고 `-lock-timeout`을 둡니다. 포크 PR에는 시크릿이 노출되지 않도록 `pull_request_target`에서 포크 코드를 체크아웃하지 않습니다."

- **Q. Terraform vs CloudFormation vs Ansible의 차이는?**
  - **A.** "Terraform은 HCL로 멀티클라우드 인프라의 **원하는 상태**를 선언하고 state로 관리하는 도구입니다. CloudFormation은 AWS 전용이지만 스택·롤백·drift detection을 서비스로 제공합니다. Ansible은 SSH로 서버 내부 설정·배포를 멱등하게 수행하는 **구성 관리** 도구이고 state 파일을 두지 않으며, 인프라 생성 자체에는 약합니다. 실무에서는 VPC·RDS·IAM 같은 리소스는 Terraform, EC2/VM 내부 설정이나 애플리케이션 배포는 Ansible·컨테이너 파이프라인, Kubernetes 내부 리소스는 Helm/Argo CD처럼 책임을 나눕니다."

- **Q. `-target`이나 `ignore_changes`를 습관적으로 쓰면 왜 위험한가요?**
  - **A.** "`-target`은 지정한 리소스와 그 의존성만 처리하므로 그 밖의 변경이 누락되고, 코드와 실제·state가 어긋난 채 남아 이후 plan이 예상 밖의 destroy를 보여줄 수 있습니다. 응급 복구·최초 부트스트랩에만 쓰고 곧바로 일반 apply로 돌아와야 합니다. `ignore_changes`는 drift를 보이지 않게 숨기고, 그 속성은 Terraform이 더 이상 관리하지 않는 것과 같습니다. 외부 시스템이 정당하게 바꾸는 속성에 한정해 이유를 주석으로 남깁니다."

---

## 참고

- Terraform 문서 — State(목적·잠금·민감값): https://developer.hashicorp.com/terraform/language/state
- Terraform 문서 — S3 backend(`use_lockfile`, `.tflock`, DynamoDB deprecated, 필요한 IAM 권한): https://developer.hashicorp.com/terraform/language/backend/s3
- Terraform 문서 — Manage sensitive data(`sensitive` vs `ephemeral`·write-only, state 평문 저장): https://developer.hashicorp.com/terraform/language/manage-sensitive-data
- Terraform 문서 — Write-only arguments(1.11+, `password_wo`·`password_wo_version`): https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only
- Terraform 문서 — Ephemeral block reference(1.10+): https://developer.hashicorp.com/terraform/language/block/ephemeral
- Terraform 문서 — `for_each`(키는 plan 시점에 알려져야 함): https://developer.hashicorp.com/terraform/language/meta-arguments/for_each
- Terraform 문서 — `count`: https://developer.hashicorp.com/terraform/language/meta-arguments/count
- Terraform 문서 — `lifecycle`(`prevent_destroy`, `create_before_destroy`, `ignore_changes`, `replace_triggered_by`, precondition/postcondition): https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle
- Terraform 문서 — Refactoring modules(`moved` 1.1+): https://developer.hashicorp.com/terraform/language/modules/develop/refactoring
- Terraform 문서 — Import(1.5+, `-generate-config-out`): https://developer.hashicorp.com/terraform/language/import
- HashiCorp Blog — Terraform 1.5 config-driven import·check blocks: https://www.hashicorp.com/en/blog/terraform-1-5-brings-config-driven-import-and-checks
- HashiCorp Blog — Terraform 1.7 test mocking·config-driven remove(`removed`): https://www.hashicorp.com/en/blog/terraform-1-7-adds-test-mocking-and-config-driven-remove
- HashiCorp Blog — Terraform 1.11 ephemeral values·write-only arguments: https://www.hashicorp.com/en/blog/terraform-1-11-ephemeral-values-managed-resources-write-only-arguments
- HashiCorp — Terraform 1.14.0 릴리스 노트(`terraform query`, list resources, action block): https://github.com/hashicorp/terraform/releases/tag/v1.14.0
- HashiCorp — Terraform 1.17 CHANGELOG(`-minimal-refresh`, Terraform Policy GA, variables in provider requirements): https://raw.githubusercontent.com/hashicorp/terraform/v1.17/CHANGELOG.md
- HashiCorp — Terraform v1.17.3 릴리스(2026-12-02): https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- Terraform Registry — hashicorp/aws provider(6.75.0, 2026-12-03): https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- Terraform Registry — `aws_db_instance`(`manage_master_user_password`, `password_wo`, `password_wo_version`): https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance.html
- Terraform Registry — terraform-aws-modules/vpc/aws(6.9.0, 2026-11-25): https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest
- Amazon S3 — Conditional writes(`If-None-Match`): https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html
