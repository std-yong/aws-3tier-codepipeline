# Architecture

## 전체 토폴로지

```
                          [Internet]
                              │
                       [Route 53 (DNS)]
                       www.kakao.gq → NLB
                              │
                              ▼
                    ┌──────────────────────┐
                    │  NLB (internet-facing)│  ← TCP L4, 정적 IP
                    │  TLS termination (ACM)│
                    └──────────┬───────────┘
                               │ :80
                               ▼
                    ┌──────────────────────┐
                    │  ALB (internal)       │  ← HTTP L7, 헬스체크
                    └──────────┬───────────┘
                               │
                ┌──────────────┼──────────────┐
                ▼              ▼              ▼
          [Web ASG]      [Web ASG]      [Web ASG]
          (httpd)
                │
                ▼
        [ALB (internal, WAS용)]
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
   [WAS ASG] [WAS ASG] [WAS ASG]
   (Tomcat)
                │
                ▼
        ┌──────────────┐
        │  RDS MariaDB │  ← Private subnet, Multi-AZ Subnet Group
        └──────────────┘
```

## VPC / 서브넷

| 항목 | 값 |
|---|---|
| VPC CIDR | `30.30.0.0/16` |
| Public Subnet (NLB/Bastion) | `30.30.1.0/24` |
| Private Subnet - Web | `30.30.2.0/24`, `30.30.22.0/24` |
| Private Subnet - WAS | `30.30.3.0/24`, `30.30.33.0/24` |
| Private Subnet - RDS | `30.30.4.0/24`, `30.30.44.0/24` |
| NAT Gateway | Public Subnet 1개 |
| Internet Gateway | VPC 1개 |

Multi-AZ를 위해 같은 역할 서브넷을 2개 AZ에 배치 (ASG·RDS Subnet Group 요건).

## 보안그룹 매트릭스

| SG | Inbound Source | Port |
|---|---|---|
| nlb-sg | 0.0.0.0/0 | 443, 80 |
| alb-sg | nlb-sg | 80 |
| web-sg | alb-sg | 80 |
| was-alb-sg | web-sg | 80 |
| was-sg | was-alb-sg | 8080 |
| db-sg | **was-sg** (SG-to-SG) | 3306 |
| bastion-sg | 0.0.0.0/0 | 22 |
| (모든 private) | bastion-sg | 22 |

핵심: **db-sg 인바운드를 CIDR이 아닌 was-sg 자체로 참조** — Auto Scaling으로 새 인스턴스가 다른 서브넷에서 떠도 자동으로 허용 (사건 #4 참조).

## CI/CD 흐름

```
[GitHub] ─(webhook)─▶ [CodePipeline]
                          │
                          ├─▶ [CodeBuild]    (buildspec.yml)
                          │      │
                          │      ▼
                          │   [Artifact (S3)]
                          │
                          └─▶ [CodeDeploy]   (appspec.yml)
                                 │
                                 ▼
                           [EC2 in ASG]
                                 │
                          AfterInstall: server_start.sh
                          ApplicationStop: server_stop.sh
```

본 레포 루트의 `appspec.yml` / `buildspec.yml` / `scripts/*` / `index.html` / `test.jsp`가 위 흐름의 실제 산출물입니다.

## 도메인 / HTTPS

- 도메인: `kakao.gq` (Freenom, 학습 목적)
- Route 53 호스팅 영역에서 ALIAS A 레코드로 NLB 연결
- ACM에서 RSA 2048 인증서 발급 → NLB Listener (443)에 바인딩
- 검증: `https://www.kakao.gq` 자물쇠 정상
