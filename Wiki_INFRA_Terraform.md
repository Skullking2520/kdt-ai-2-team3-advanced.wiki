# Terraform 기초

> 인프라 배포 투입 전 필수 개념 정리. NCP(Naver Cloud Platform) 기준 코드 예시를 사용한다.

---

## 1. Terraform이란?

**Infrastructure as Code(IaC)** 도구. 클라우드 인프라(서버·네트워크·방화벽 등)를 콘솔에서 클릭하는 대신 **코드로 선언하고 자동으로 생성·변경·삭제**한다.

```
# 기존 방식 (콘솔 클릭)
NCP 콘솔 접속 → VPC 생성 → Subnet 생성 → Server 생성 → ACG 설정 → ...
→ 실수하기 쉽고, 반복 작업 발생, 이력 추적 불가

# Terraform 방식 (코드)
main.tf 파일 작성 → terraform apply
→ 자동으로 순서에 맞게 모든 자원 생성, Git으로 이력 관리 가능
```

---

## 2. 설치 및 NCP 프로바이더 설정

### 2.1 Terraform 설치 확인

```bash
# 설치 후 버전 확인
terraform version
# Terraform v1.x.x
```

### 2.2 디렉터리 구조 (권장)

```
my-infra/
├── main.tf          ← 주요 자원 정의
├── variables.tf     ← 변수 선언
├── outputs.tf       ← 출력값 정의
├── terraform.tfvars ← 실제 변수값 (Git 제외 권장)
└── provider.tf      ← 클라우드 공급자 설정
```

### 2.3 NCP 프로바이더 설정

```hcl
# provider.tf
# Terraform이 NCP API를 호출할 수 있도록 인증 정보를 설정한다.

terraform {
  required_providers {
    ncloud = {
      source  = "NaverCloudPlatform/ncloud"
      version = "~> 3.0"   # 사용할 프로바이더 버전
    }
  }
}

provider "ncloud" {
  access_key  = var.ncp_access_key   # NCP API Access Key
  secret_key  = var.ncp_secret_key   # NCP API Secret Key
  region      = "KR"                 # 리전: 한국
}
```

> **💡 팁**: Access Key·Secret Key는 절대 코드에 직접 작성하지 않는다. `terraform.tfvars` 또는 환경변수(`TF_VAR_`)로 주입하고 `.gitignore`에 등록한다.

---

## 3. HCL 문법 핵심

Terraform은 **HCL(HashiCorp Configuration Language)** 로 작성한다.

### 3.1 Resource (자원 선언)

```hcl
# 문법: resource "자원_타입" "로컬_이름" { ... }
# 자원_타입은 프로바이더가 지원하는 타입을 사용한다.

resource "ncloud_vpc" "main" {
  name            = "my-vpc"
  ipv4_cidr_block = "10.0.0.0/16"
}
```

- `ncloud_vpc`: NCP 프로바이더의 VPC 자원 타입
- `main`: 이 파일 내에서 참조할 로컬 이름 (실제 클라우드 자원명과 무관)

### 3.2 Variable (변수)

```hcl
# variables.tf — 변수 선언
variable "ncp_access_key" {
  description = "NCP API Access Key"
  type        = string
}

variable "server_name" {
  description = "서버 이름"
  type        = string
  default     = "my-server"   # 기본값 (생략 가능)
}
```

```hcl
# terraform.tfvars — 실제 값 입력 (Git에 올리지 않는다)
ncp_access_key = "ABCDEFG1234567"
ncp_secret_key = "secretkey1234567890"
server_name    = "web-prod-01"
```

```hcl
# 변수 참조: var.변수명
resource "ncloud_server" "web" {
  name = var.server_name   # terraform.tfvars의 값이 주입됨
}
```

### 3.3 Output (출력값)

```hcl
# outputs.tf — apply 완료 후 출력할 값 정의
output "server_public_ip" {
  description = "생성된 서버의 공인 IP"
  value       = ncloud_public_ip.web.public_ip
}
```

```bash
# apply 후 출력 확인
terraform output server_public_ip
# 123.456.789.0
```

### 3.4 자원 간 참조

```hcl
# 다른 자원의 값을 참조: 자원_타입.로컬_이름.속성
resource "ncloud_subnet" "public" {
  vpc_no         = ncloud_vpc.main.id   # ← vpc의 id를 참조
  subnet         = "10.0.1.0/24"
  zone           = "KR-2"
  network_acl_no = ncloud_network_acl.main.id
  subnet_type    = "PUBLIC"
  name           = "public-subnet"
  usage_type     = "GEN"
}
# Terraform이 자동으로 ncloud_vpc → ncloud_subnet 순서로 생성한다.
```

---

## 4. 핵심 명령어

### 4.1 워크플로우 전체 흐름

```
작성          검증          계획          적용          삭제
main.tf  →  terraform  →  terraform  →  terraform  →  terraform
작성         init          plan          apply         destroy
             ↓             ↓             ↓
           프로바이더     변경사항      실제 인프라
           다운로드       미리보기       생성/변경
```

### 4.2 `terraform init`

```bash
# 프로바이더 플러그인 다운로드 및 작업 디렉터리 초기화
# 프로젝트 최초 시작 시, 또는 provider.tf 변경 후 반드시 실행한다.
terraform init

# 실행 결과 예시
# Initializing provider plugins...
# - Installing NaverCloudPlatform/ncloud v3.x.x...
# Terraform has been successfully initialized!
```

### 4.3 `terraform plan`

```bash
# 실제 적용 전 변경사항을 미리 확인한다. 인프라에 영향 없음.
terraform plan

# 출력 기호 의미
# + 생성될 자원
# ~ 변경될 자원
# - 삭제될 자원

# 예시 출력
# + resource "ncloud_vpc" "main" {
#     + id              = (known after apply)
#     + ipv4_cidr_block = "10.0.0.0/16"
#     + name            = "my-vpc"
#   }
# Plan: 3 to add, 0 to change, 0 to destroy.
```

> **💡 팁**: `terraform apply` 전 반드시 `plan` 출력을 검토한다. `-` 기호(삭제)가 예상과 다르면 즉시 중단한다.

### 4.4 `terraform apply`

```bash
# plan 내용을 실제 인프라에 적용한다.
terraform apply

# 변경사항 확인 후 'yes' 입력 시 실행
# Do you want to perform these actions? yes

# 자동 승인 (CI/CD 파이프라인 등에서 사용)
terraform apply -auto-approve
```

### 4.5 `terraform destroy`

```bash
# 모든 자원을 삭제한다. 운영 환경에서는 신중하게 사용.
terraform destroy

# 특정 자원만 삭제
terraform destroy -target=ncloud_server.web
```

### 4.6 `terraform state` (상태 확인)

```bash
# 현재 Terraform이 관리 중인 자원 목록 확인
terraform state list
# ncloud_vpc.main
# ncloud_subnet.public
# ncloud_server.web

# 특정 자원의 상세 상태 확인
terraform state show ncloud_server.web
```

---

## 5. NCP 실전 예시 — VPC + Subnet + Server

```hcl
# main.tf
# NCP에 VPC, 서브넷, 서버를 순서대로 생성하는 예시

# 1. VPC 생성
resource "ncloud_vpc" "main" {
  name            = "prod-vpc"
  ipv4_cidr_block = "10.0.0.0/16"
}

# 2. Network ACL 생성 (서브넷에 필수 연결)
resource "ncloud_network_acl" "main" {
  vpc_no = ncloud_vpc.main.id
  name   = "prod-nacl"
}

# 3. Public 서브넷 생성
resource "ncloud_subnet" "public" {
  vpc_no         = ncloud_vpc.main.id           # VPC 참조
  network_acl_no = ncloud_network_acl.main.id   # NACL 참조
  subnet         = "10.0.1.0/24"
  zone           = "KR-2"
  subnet_type    = "PUBLIC"
  name           = "prod-public-subnet"
  usage_type     = "GEN"
}

# 4. ACG (방화벽) 생성
resource "ncloud_access_control_group" "web" {
  name   = "prod-web-acg"
  vpc_no = ncloud_vpc.main.id
}

# 5. ACG 규칙 설정 (SSH 허용)
resource "ncloud_access_control_group_rule" "web" {
  access_control_group_no = ncloud_access_control_group.web.id

  inbound {
    protocol    = "TCP"
    ip_block    = "1.2.3.4/32"   # 관리자 IP만 허용
    port_range  = "22"
    description = "SSH 관리자 접근"
  }

  inbound {
    protocol    = "TCP"
    ip_block    = "0.0.0.0/0"
    port_range  = "80"
    description = "HTTP 전체 허용"
  }
}

# 6. 서버 생성
resource "ncloud_server" "web" {
  subnet_no                 = ncloud_subnet.public.id              # 서브넷 참조
  name                      = "prod-web-01"
  server_image_product_code = "SW.VSVR.OS.LNX64.CNTOS.0703.B050" # CentOS 7.3
  server_product_code       = "SVR.VSVR.STAND.C002.M004.NET.HDD"  # 2vCPU, 4GB
  login_key_name            = "my-login-key"                       # 사전 등록된 키 페어명

  network_interface {
    network_interface_no    = ncloud_network_interface.web.id
    order                   = 0
  }
}
```

```bash
# 위 코드 적용 순서
terraform init    # 최초 1회
terraform plan    # 변경사항 확인
terraform apply   # 실제 생성
```

---

## 6. tfstate (상태 파일) 관리

Terraform은 생성한 자원 정보를 **`terraform.tfstate`** 파일에 기록한다.

```
terraform.tfstate 역할:
- 현재 인프라 상태를 JSON 형식으로 저장
- plan 시 이 파일과 실제 클라우드 상태를 비교해 변경사항을 계산
- 팀 작업 시 공유 필요 → Remote Backend 사용
```

```hcl
# 팀 작업 시 Remote Backend 설정 (NCP Object Storage 사용 예시)
# provider.tf에 추가

terraform {
  backend "s3" {
    endpoint                    = "https://kr.object.ncloudstorage.com"
    bucket                      = "my-terraform-state"   # Object Storage 버킷명
    key                         = "prod/terraform.tfstate"
    region                      = "kr-standard"
    access_key                  = "NCP_ACCESS_KEY"
    secret_key                  = "NCP_SECRET_KEY"
    skip_credentials_validation = true
    skip_metadata_api_check     = true
    skip_region_validation      = true
    force_path_style            = true
  }
}
```

> **💡 팁**: `terraform.tfstate`는 인프라의 실체이므로 절대 수동으로 편집하지 않는다. 팀 작업 시 Remote Backend 없이 각자 로컬 state를 갖게 되면 자원 충돌·중복 생성 사고가 발생한다.

---

## 7. 자주 쓰는 명령어 요약

```bash
terraform init                        # 초기화 (최초 1회 또는 provider 변경 시)
terraform plan                        # 변경사항 미리보기
terraform apply                       # 인프라 적용
terraform apply -auto-approve         # 승인 없이 자동 적용 (CI/CD용)
terraform destroy                     # 전체 자원 삭제
terraform destroy -target=자원.이름   # 특정 자원만 삭제
terraform state list                  # 관리 중인 자원 목록
terraform state show 자원.이름        # 특정 자원 상태 상세 조회
terraform output                      # 출력값 확인
terraform fmt                         # 코드 자동 포맷팅
terraform validate                    # 문법 검사
```

---

## 참고: 오류 대응 체크리스트

```
terraform apply 실패 시

1. [ ] provider.tf의 Access Key / Secret Key가 올바른가?
2. [ ] terraform init을 실행했는가?
3. [ ] 자원 참조(id, no)가 올바른가? (ncloud_vpc.main.id 등)
4. [ ] NCP 콘솔에서 해당 자원이 이미 존재하는가? (중복 생성 오류)
5. [ ] server_image_product_code, server_product_code가 유효한가?
       → terraform plan 출력의 오류 메시지를 먼저 정독한다.
```

주의점: ai 코드 믿지 말고 반드시 공식문서를 참고해 provider가 정의한 항목이 뭔지 꼭 확인한다. 
- [ncloud terraform](https://registry.terraform.io/providers/NaverCloudPlatform/ncloud/latest/docs)

## HCL (HashiCorp Configuration Language) 문법 가이드

HCL은 Terraform, Packer 등 HashiCorp 도구에서 사용하는 설정 언어입니다. JSON과 호환되면서도 인간이 읽기 쉽도록 설계되었습니다.

### 1. 기본 구조 (Structure)
HCL은 크게 **블록(Block)**과 **인수(Argument)**로 구성됩니다.

```hcl
# 블록 (Block)
block_type "label1" "label2" {
  # 인수 (Argument) -> key = value
  key = "value"
}
```

*   **Block Type**: 블록의 종류 (예: `resource`, `variable`)
*   **Label**: 블록을 식별하는 따옴표로 감싼 문자열 (0개 이상)
*   **Body**: `{ }`로 감싸진 내용

### 2. 인수 (Arguments)
`key = value` 형태로 값을 할당합니다.

```hcl
name = "my-instance"
count = 1
enabled = true
```

### 3. 데이터 타입 (Data Types)

### 기본 타입
*   **string**: `"hello"`
*   **number**: `10`, `3.14`
*   **bool**: `true`, `false`
*   **null**: `null` (값 없음)

### 복합 타입
*   **list**: `["a", "b", "c"]`
*   **map**: `{ key = "value", foo = "bar" }`
*   **object**: 구조화된 데이터 `{ name = "app", port = 80 }`

### 4. 주석 (Comments)
*   `#` : 한 줄 주석 (가장 일반적)
*   `//` : 한 줄 주석
*   `/* ... */` : 여러 줄 주석

```hcl
# 이것은 한 줄 주석입니다.
// 이것도 한 줄 주석입니다.

/*
  이것은
  여러 줄 주석입니다.
*/
```

### 5. 문자열 및 템플릿 (Strings & Templates)
따옴표(`"`)를 사용하며, `${}`를 이용해 변수를 삽입(Interpolation)할 수 있습니다.

```hcl
name = "server-${var.environment}"
description = "This is a \"quoted\" string."
```

### Here-doc (여러 줄 문자열)
```hcl
file_content = <<-EOT
  Hello,
  This is a multiline string.
EOT
```

### 6. 표현식 (Expressions)
### 연산자
*   산술: `+`, `-`, `*`, `/`, `%`
*   비교: `==`, `!=`, `<`, `>`, `<=`, `>=`
*   논리: `&&` (AND), `||` (OR), `!` (NOT)

### 삼항 연산자
`condition ? true_val : false_val`

```hcl
instance_type = var.env == "prod" ? "t3.large" : "t3.micro"
```

### 7. 기타 규칙
*   **대소문자 구분**: 키워드와 식별자는 대소문자를 구분합니다.
*   **블록 간 구분**: 블록은 줄바꿈으로 구분하며, 세미콜론(`;`)은 필요 없습니다.
*   **동일 식별자 제한**: 같은 수준의 블록 내에서는 동일한 인수를 두 번 정의할 수 없습니다.

---
**참고**: 이 문법은 HCL2 기준입니다.