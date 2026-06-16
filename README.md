# aws-3tier-codepipeline

**AWS 한 벤더 안에서 Web/WAS/DB 3-Tier 아키텍처 + 자동 배포 파이프라인을 직접 구성한 학습 프로젝트의 회고 레포.**

- **기간**: 2023년 카카오클라우드스쿨 중반 · 2인 팀 (본인은 인프라 전 영역 단독)
- **레포 성격**: 인프라는 **콘솔 클릭으로 구성** → 본 레포는 **CodePipeline 산출물 + 회고 docs**
- **다음 프로젝트로의 연결**: 본 프로젝트의 IaC 부재 한계가 → [`infra-eks-gitops`](https://github.com/std-yong/infra-eks-gitops)에서 Terraform 도입 동기

---

## 아키텍처

2-AZ 멀티존, Public(Bastion·NLB·NAT)/Private(ALB·Web ASG·WAS ASG·RDS Multi-AZ) 분리, Route 53 + ACM(TLS), CodePipeline(CodeBuild·CodeDeploy) 연동:

![AWS 3-Tier Architecture](docs/images/architecture.png)

CodePipeline 흐름 — Git push → CodeBuild가 JSP 빌드 → CodeDeploy가 Tomcat 인스턴스에 배포:

![CodePipeline Flow](docs/images/codepipeline-flow.png)

---

## 디렉토리

```
.
├── appspec.yml             # CodeDeploy 명세 (원본)
├── buildspec.yml           # CodeBuild 명세 (원본)
├── index.html              # 정적 페이지 (Web)
├── test.jsp                # WAS 응답 검증용 (인스턴스 IP/시간 출력)
├── scripts/
│   ├── server_start.sh     # CodeDeploy AfterInstall hook
│   └── server_stop.sh      # CodeDeploy ApplicationStop hook
├── docs/
│   ├── architecture.md     # VPC/서브넷/SG 매트릭스/CI/CD 흐름
│   └── incidents/          # 운영 중 마주친 5건의 의사결정 기록
│       ├── 01-nlb-to-alb-2tier.md
│       ├── 02-sticky-session-rolling-update.md
│       ├── 03-asg-alb-5xx.md
│       ├── 04-rds-sg-cidr.md
│       └── 05-no-iac.md
└── AUTHORS.md
```

> 인프라 자체(VPC/SG/ASG/LB/RDS/ACM)는 콘솔 클릭으로 만들었기에 IaC 코드가 없습니다.
> 루트의 spec 파일들은 **CodeBuild·CodeDeploy가 실제로 사용한 설정 원본 그대로**입니다.

## 주요 결정

| 결정 | 이유 | 자세히 |
|---|---|---|
| NLB(외부) → ALB(내부) 2단 구성 | L4/L7 책임 분리, 정적 IP | [01](docs/incidents/01-nlb-to-alb-2tier.md) |
| 헬스체크 경로를 `/health` 정적 응답으로 분리 | Tomcat 기동 전 5xx 회피 | [03](docs/incidents/03-asg-alb-5xx.md) |
| db-sg 인바운드를 was-sg 참조로 | Auto Scaling 시 IP 변동 대응 | [04](docs/incidents/04-rds-sg-cidr.md) |
| Sticky session + Rolling update 가드 추가 | 배포 success ≠ 사용자 신버전 | [02](docs/incidents/02-sticky-session-rolling-update.md) |

## 회고

### 인정한 한계
- **콘솔 클릭으로만 구성한 인프라** — 재현 불가, 변경 추적 불가 ([05](docs/incidents/05-no-iac.md))
- **테스트 게이트 부재** — `buildspec.yml`에 test phase 없음, 빌드 실패만 차단
- **부하 테스트 부재** — k6/JMeter 미사용, ASG 임계값은 추정치

### 지금 다시 한다면
- Terraform 모듈로 VPC/SG/ASG/LB/RDS 재구성 — 첫 리소스부터
- `buildspec.yml`에 단위 테스트 phase 추가, 실패 시 배포 차단
- CodeDeploy 배포 전략을 **Blue/Green**으로 — sticky+rolling 문제(사건 #2)가 구조적으로 사라짐
- CloudWatch Alarm → SNS → Slack 연동으로 운영 알람 체계화
- Bastion 대신 **Session Manager**로 SSH 제거

## 관련 산출물

- 시연 영상 (당시 녹화본): `https://www.kakao.gq` 도메인 호출, 자물쇠 표시, ASG 자동 증설/감소 확인
- 본 레포의 산출물 외 모든 콘솔 리소스는 학습 환경 종료와 함께 제거됨
