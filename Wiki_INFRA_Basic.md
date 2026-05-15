# Cloud & SSH 기초

> 인프라 배포 투입 전 필수 개념 정리. NCP 기준으로 설명하며, AWS·Azure·GCP 용어를 병기한다.

---

## 1. Cloud 기초

### 1.1 클라우드란?

인터넷을 통해 서버·스토리지·네트워크 등 IT 자원을 **필요한 만큼 빌려 쓰는** 서비스.
물리 서버를 직접 구매·관리하는 대신, 클라우드 공급자의 인프라를 사용하고 사용량만큼 비용을 지불한다.

---

### 1.2 핵심 구성 요소 및 용어 비교

| 개념 | NCP (Naver Cloud) | AWS | Azure | GCP |
|------|------------------|-----|-------|-----|
| 가상 서버 | **Server** | EC2 | Virtual Machine | Compute Engine |
| 가상 네트워크 | **VPC** | VPC | VNet | VPC |
| 서브넷 | **Subnet** | Subnet | Subnet | Subnet |
| 오브젝트 스토리지 | **Object Storage** | S3 | Blob Storage | Cloud Storage |
| 로드 밸런서 | **Load Balancer** | ELB | Load Balancer | Cloud Load Balancing |
| 방화벽 (인스턴스) | **ACG** | Security Group | NSG | Firewall Rules |
| 방화벽 (네트워크) | **NACL** | Network ACL | NSG (서브넷 레벨) | VPC Firewall |
| DNS | **Global DNS** | Route 53 | Azure DNS | Cloud DNS |
| 관리 콘솔 | **Console** | AWS Management Console | Azure Portal | GCP Console |

---

### 1.3 VPC (Virtual Private Cloud)

클라우드 내 **논리적으로 격리된 가상 네트워크**. 모든 서버 자원은 VPC 안에 위치한다.

```
VPC: 10.0.0.0/16
├── Public Subnet:  10.0.1.0/24  ← 인터넷 접근 가능 (웹 서버 등)
└── Private Subnet: 10.0.2.0/24  ← 인터넷 차단 (DB 서버 등)
```

- **Public Subnet**: 외부 인터넷과 통신이 필요한 서버 배치
- **Private Subnet**: 외부에 노출하지 않을 내부 서버 배치
- 서브넷은 **CIDR** 표기법으로 IP 대역을 정의한다 (예: `10.0.1.0/24` = 256개 IP)

> **💡 팁**: 신규 프로젝트 시작 시 VPC와 서브넷 설계를 먼저 확정한다. 나중에 변경하면 전체 재구성이 필요하다.

---

### 1.4 ACG (Access Control Group) — NCP 방화벽

NCP에서 **서버 단위**로 적용하는 인바운드/아웃바운드 트래픽 제어 규칙.
AWS의 Security Group, Azure의 NSG에 대응한다.

```
# ACG 규칙 예시 (NCP 콘솔 설정 기준)

[Inbound Rules]
프로토콜   포트     허용 IP
TCP       22      1.2.3.4/32   ← SSH: 관리자 IP만 허용
TCP       80      0.0.0.0/0    ← HTTP: 전체 허용
TCP       443     0.0.0.0/0    ← HTTPS: 전체 허용

[Outbound Rules]
프로토콜   포트     허용 IP
TCP       ALL     0.0.0.0/0    ← 아웃바운드 전체 허용 (기본값)
```

- **Inbound**: 외부 → 서버로 들어오는 트래픽
- **Outbound**: 서버 → 외부로 나가는 트래픽
- 명시적으로 허용하지 않은 트래픽은 **기본 차단(Deny)**

> **💡 팁**: SSH 포트(22)는 반드시 관리자 IP만 허용한다. `0.0.0.0/0` 개방은 보안 사고의 주요 원인이다.

---

### 1.5 공인 IP (Public IP)

서버가 외부 인터넷과 통신하려면 **공인 IP**가 필요하다.

| 구분 | NCP | AWS | 설명 |
|------|-----|-----|------|
| 고정 공인 IP | **공인 IP** | Elastic IP | 서버에 고정 할당, 별도 요금 |
| 동적 공인 IP | 서버 생성 시 자동 할당 | Auto-assigned Public IP | 서버 재시작 시 변경될 수 있음 |

- 운영 서버는 **고정 공인 IP**를 사용해야 DNS 설정이 유지된다.

---

### 1.6 Load Balancer

여러 서버에 트래픽을 **분산**시키는 장치. 단일 서버 장애 시에도 서비스를 유지한다.

```
                   ┌─────────────┐
인터넷 → [ Load Balancer ] → ├─ Server A (10.0.1.10)
                   └─────────────┘ └─ Server B (10.0.1.11)
```

| 타입 | 동작 계층 | 주 용도 |
|------|---------|--------|
| L4 (Network LB) | TCP/UDP 레벨 | 단순 포트 기반 분산 |
| L7 (Application LB) | HTTP/HTTPS 레벨 | URL 경로 기반 분산, SSL 종료 |

> **💡 팁**: 일반적인 웹 서비스는 L7 로드 밸런서를 사용하고, SSL 인증서를 LB에서 처리(SSL Termination)한다.

---

## 2. SSH 기초

### 2.1 SSH란?

**Secure Shell**. 네트워크를 통해 원격 서버에 **암호화된 통신으로 접속**하는 프로토콜. 기본 포트는 **22**.

---

### 2.2 키 페어 (Key Pair) 이론

SSH는 비밀번호 대신 **비대칭 키 암호화**를 사용한다.

```
┌─────────────────────────────────────────┐
│           키 페어 구조                    │
│                                         │
│  개인키 (Private Key)  ←  내 PC에 보관   │
│  공개키 (Public Key)   →  서버에 등록    │
│                                         │
│  개인키로 서명 → 서버가 공개키로 검증     │
└─────────────────────────────────────────┘
```

| 구분 | 위치 | 설명 |
|------|------|------|
| **개인키** (`.pem`, `.ppk`) | **내 PC** | 절대 외부 공유 금지. 분실 시 재발급 필요 |
| **공개키** (`.pub`) | **원격 서버** `~/.ssh/authorized_keys` | 서버에 등록되어 인증에 사용 |

```bash
# 키 페어 생성 (로컬 PC에서)
ssh-keygen -t rsa -b 4096 -C "my-server-key"
# 생성 결과:
# ~/.ssh/id_rsa      ← 개인키 (외부 공유 절대 금지)
# ~/.ssh/id_rsa.pub  ← 공개키 (서버 authorized_keys에 등록)
```

> **💡 팁**: NCP·AWS 등 클라우드 콘솔에서 키 페어를 생성하면 개인키(.pem)를 다운로드해 준다. 이 파일은 재다운로드 불가이므로 반드시 안전한 곳에 보관한다.

---

### 2.3 개인키 권한 설정

개인키 파일은 반드시 **소유자만 읽을 수 있도록** 권한을 제한해야 한다.
권한이 넓으면 SSH 클라이언트가 키 사용을 거부한다.

```bash
# 개인키 권한 설정 (필수)
chmod 400 ~/.ssh/my-server-key.pem

# 권한 확인
ls -l ~/.ssh/my-server-key.pem
# -r-------- 1 user group 1679 Jan 1 00:00 my-server-key.pem
```

---

### 2.4 SSH 접속 명령어

```bash
# 기본 접속 문법
ssh -i [개인키 경로] [사용자명]@[서버 IP 또는 도메인]

# 예시: NCP 서버 접속 (기본 사용자명: root)
ssh -i ~/.ssh/my-server-key.pem root@123.456.789.0

# 예시: AWS EC2 접속 (Amazon Linux 기본 사용자명: ec2-user)
ssh -i ~/.ssh/my-ec2-key.pem ec2-user@123.456.789.0

# 예시: Ubuntu 서버 접속 (기본 사용자명: ubuntu)
ssh -i ~/.ssh/my-key.pem ubuntu@123.456.789.0
```

| 클라우드 | OS | 기본 사용자명 |
|---------|-----|------------|
| NCP | CentOS / Ubuntu | `root` |
| AWS | Amazon Linux | `ec2-user` |
| AWS | Ubuntu | `ubuntu` |
| GCP | 모든 OS | 콘솔 계정 사용자명 |

---

### 2.5 주요 SSH 옵션

```bash
# -i : 사용할 개인키 파일 지정
ssh -i ~/.ssh/key.pem root@1.2.3.4

# -p : 접속 포트 지정 (기본값 22, 변경된 경우 명시)
ssh -i ~/.ssh/key.pem -p 2222 root@1.2.3.4

# -v : 디버그 모드 (접속 실패 시 원인 파악에 사용)
ssh -i ~/.ssh/key.pem -v root@1.2.3.4

# 원격 서버에서 명령어 실행 후 바로 종료
ssh -i ~/.ssh/key.pem root@1.2.3.4 "uptime"
```

---

### 2.6 SSH Config 파일 (접속 단축 설정)

매번 긴 명령어를 입력하는 대신 `~/.ssh/config`에 설정을 저장한다.

```bash
# ~/.ssh/config 파일 예시
Host my-web-server
    HostName     123.456.789.0
    User         root
    IdentityFile ~/.ssh/my-server-key.pem
    Port         22

Host my-db-server
    HostName     10.0.2.10
    User         root
    IdentityFile ~/.ssh/my-server-key.pem
```

```bash
# config 설정 후 단축 접속
ssh my-web-server   # ssh -i ~/.ssh/my-server-key.pem root@123.456.789.0 과 동일

# config 파일 권한도 제한 필요
chmod 600 ~/.ssh/config
```

---

### 2.7 접속 실패 시 체크리스트

```
접속 실패 (Connection refused / Timeout / Permission denied)

1. [ ] 서버가 실행 중인가? (클라우드 콘솔에서 서버 상태 확인)
2. [ ] 공인 IP가 올바른가?
3. [ ] ACG(Security Group)에서 22번 포트가 내 IP에 허용되어 있는가?
4. [ ] 개인키 파일 경로와 이름이 정확한가?
5. [ ] 개인키 권한이 400 또는 600인가? (chmod 400 key.pem)
6. [ ] 사용자명이 올바른가? (root / ec2-user / ubuntu)
7. [ ] 서버의 SSH 포트가 22가 맞는가? (-p 옵션 확인)
```

---

## 3. 클라우드 심화

### 3.1 클라우드 서비스 모델 (Cloud Service Models)

클라우드는 **어느 계층까지 공급자가 관리하느냐**에 따라 세 가지 모델로 구분된다.

```
책임 범위 비교 (아래로 갈수록 직접 관리 영역 증가)

         IaaS                 PaaS                 SaaS
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Application   │  │   Application   │  │   Application   │ ← 공급자 관리
│   Runtime       │  │   Runtime       │  │   Runtime       │
│   OS            │  │   OS            │  │   OS            │
│   Virtalization │  │   Virtalization │  │   Virtalization │
│   Server        │  │   Server        │  │   Server        │
│   Storage       │  │   Storage       │  │   Storage       │
│   Network       │  │   Network       │  │   Network       │ ← 공급자 관리
└─────────────────┘  └─────────────────┘  └─────────────────┘
  사용자가 OS부터       런타임까지 공급자      전부 공급자 관리
  직접 관리             관리, 앱만 개발
```

| 모델 | 설명 | NCP 예시 | AWS 예시 | 주 사용 대상 |
|------|------|---------|---------|------------|
| **IaaS** (Infrastructure as a Service) | 가상 서버·네트워크 제공. OS·미들웨어는 직접 설치 | Server, VPC | EC2, VPC | 인프라 팀 |
| **PaaS** (Platform as a Service) | 런타임·DB 등 플랫폼 제공. 앱 코드만 배포 | Cloud DB, Cloud Functions | RDS, Elastic Beanstalk | 개발팀 |
| **SaaS** (Software as a Service) | 완성된 소프트웨어를 구독 형태로 제공 | Workplace (협업툴) | WorkMail | 최종 사용자 |

> **💡 팁**: 인프라 엔지니어는 주로 **IaaS** 영역을 다루며, OS 설치부터 미들웨어 구성까지 직접 책임진다.

---

### 3.2 Auto Scaling

트래픽 변화에 따라 **서버 수를 자동으로 늘리거나 줄이는** 기능.
수동으로 서버를 추가하지 않아도 부하에 대응할 수 있다.

```
트래픽 급증 시 (Scale Out):
  LB → [Server 1] [Server 2]  →  LB → [Server 1] [Server 2] [Server 3] [Server 4]
                                        ↑ 자동으로 서버 추가

트래픽 감소 시 (Scale In):
  LB → [Server 1] [Server 2] [Server 3] [Server 4]  →  LB → [Server 1] [Server 2]
                                                              ↑ 자동으로 서버 제거
```

| 용어 | NCP | AWS | Azure | GCP |
|------|-----|-----|-------|-----|
| Auto Scaling 그룹 | **Auto Scaling Group** | Auto Scaling Group | VM Scale Set | Managed Instance Group |
| 최소 서버 수 | Min | Min Size | Minimum | Min Replicas |
| 최대 서버 수 | Max | Max Size | Maximum | Max Replicas |
| 기준 서버 이미지 | **내 서버 이미지** | Launch Template | Custom Image | Instance Template |

**핵심 설정값**

```
Min Capacity  : 항상 유지할 최소 서버 수 (예: 2 → 장애 대비 최소 2대 유지)
Max Capacity  : 최대 확장 가능한 서버 수 (예: 10 → 비용 폭증 방지)
Desired       : 평상시 목표 서버 수 (예: 2)

스케일 아웃 조건 예시: CPU 사용률 > 70% 가 5분 지속 → 서버 2대 추가
스케일 인  조건 예시: CPU 사용률 < 30% 가 10분 지속 → 서버 1대 제거
```

> **💡 팁**: Auto Scaling이 효과를 발휘하려면 서버가 **Stateless**(상태를 서버 로컬에 저장하지 않음)해야 한다. 세션·파일은 외부 스토리지(Object Storage, DB)에 저장한다.

---

### 3.3 스토리지 유형 비교

클라우드에서 사용하는 스토리지는 용도에 따라 세 가지로 구분된다.

```
┌──────────────────────────────────────────────────────┐
│  Block Storage       Object Storage    File Storage   │
│  (블록 스토리지)      (오브젝트)         (파일)          │
│                                                       │
│  [서버 OS 디스크]    [이미지·로그 파일]  [공유 폴더]    │
│  HDD/SSD처럼 마운트  URL로 접근         NFS 마운트     │
│  단일 서버 전용       다수 서버 공유     다수 서버 공유  │
└──────────────────────────────────────────────────────┘
```

| 구분 | NCP | AWS | 주 용도 |
|------|-----|-----|--------|
| **Block Storage** | **Block Storage** | EBS | 서버 OS 디스크, DB 데이터 파일 |
| **Object Storage** | **Object Storage** | S3 | 이미지·동영상·로그·정적 파일 배포 |
| **File Storage** | **NAS** | EFS | 여러 서버가 동시에 접근하는 공유 폴더 |

---

### 3.4 관리형 데이터베이스 (Managed DB)

클라우드 공급자가 **백업·패치·복제를 자동으로 관리**해 주는 DB 서비스.
EC2에 직접 MySQL을 설치하는 것과 비교해 운영 부담이 크게 줄어든다.

| 항목 | 직접 설치 (Self-managed) | 관리형 DB (Managed) |
|------|------------------------|-------------------|
| 백업 | 직접 스크립트 작성 | 자동 |
| 패치·업그레이드 | 직접 | 자동 |
| 복제 (HA) | 직접 구성 | 설정만으로 활성화 |
| 장애 조치 | 수동 | 자동 Failover |

| NCP | AWS | Azure | GCP |
|-----|-----|-------|-----|
| **Cloud DB for MySQL** | RDS (MySQL/PostgreSQL 등) | Azure Database | Cloud SQL |
| **Cloud DB for Redis** | ElastiCache | Azure Cache for Redis | Memorystore |

> **💡 팁**: 운영 환경 DB는 관리형 서비스를 사용하는 것이 원칙이다. 직접 설치는 특수한 커스터마이징이 필요한 경우에만 고려한다.

---

### 3.5 CDN (Content Delivery Network)

전 세계 **엣지 서버에 정적 파일을 캐싱**하여 사용자와 가까운 서버에서 콘텐츠를 제공, 응답 속도를 개선한다.

```
CDN 없는 경우:
  해외 사용자 → (긴 물리적 거리) → 한국 Origin 서버

CDN 있는 경우:
  해외 사용자 → 가까운 엣지 서버 (캐시 히트) → 즉시 응답
                      ↓ 캐시 미스 시에만
               한국 Origin 서버에서 fetch 후 캐싱
```

| NCP | AWS | Azure | GCP |
|-----|-----|-------|-----|
| **CDN** | CloudFront | Azure CDN | Cloud CDN |

- 정적 파일(이미지·JS·CSS) 배포, 글로벌 서비스에 필수적으로 적용한다.

---

### 3.6 모니터링 & 알림

서버 상태를 실시간으로 감시하고 이상 발생 시 **알림을 자동으로 발송**하는 서비스.

| 수집 항목 | 설명 |
|---------|------|
| **CPU 사용률** | 지속적으로 높으면 서버 스펙 업그레이드 또는 Scale Out 검토 |
| **메모리 사용률** | OOM(Out of Memory) 발생 전 임계치 알림 설정 |
| **디스크 사용률** | 디스크 풀(full) 상태는 서비스 장애로 직결 |
| **네트워크 In/Out** | 트래픽 급증·DDoS 감지 |

```
# 알림 설정 예시 (임계치 기반)
CPU 사용률 > 80%  가 5분 지속  → Slack / 이메일 알림
디스크 사용률 > 85%           → Slack / 이메일 알림
서버 응답 없음 (Health Check 실패) → 즉시 알림
```

| NCP | AWS | Azure | GCP |
|-----|-----|-------|-----|
| **Cloud Insight** | CloudWatch | Azure Monitor | Cloud Monitoring |

> **💡 팁**: 디스크 알림은 **85% 시점**에 설정한다. 100% 도달 후에는 로그 파일조차 기록되지 않아 원인 파악이 어렵다.

---

## 참고: 클라우드 공통 개념 요약

| 개념 | 설명 |
|------|------|
| **리전 (Region)** | 데이터센터가 위치한 지리적 지역 (예: 한국, 미국 동부) |
| **존 (Zone / AZ)** | 리전 내 독립된 물리 데이터센터 단위. 고가용성 구성에 활용 |
| **이미지 (Image)** | 서버 생성의 기반이 되는 OS 스냅샷. NCP: **서버 이미지**, AWS: **AMI** |
| **스냅샷 (Snapshot)** | 서버 디스크의 특정 시점 백업본 |
| **스펙 (Spec / Instance Type)** | vCPU·RAM 조합. NCP: **서버 타입**, AWS: **인스턴스 유형** (예: t3.medium) |
