# 사건 #4 — RDS 보안그룹, IP 대역으로 잡으면 Auto Scaling이 깬다

## 상황

WAS 인스턴스에서 RDS 접속이 **timeout**. Web→WAS는 잘 도는데 WAS→RDS만 안 됨.

## 원인 추적

- db-sg 인바운드를 **CIDR(`30.30.3.0/24`)로 was 서브넷 IP 대역만 허용**으로 잡았음
- 그런데 Auto Scaling으로 새로 뜬 WAS 인스턴스가 다른 서브넷(`30.30.33.0/24`)에서 생성됨 (Multi-AZ를 위해 was 서브넷이 2개 AZ에 있음)
- 이 인스턴스 IP는 db-sg 인바운드 화이트리스트에 없음 → 거부

## 해결

보안그룹 간 참조로 변경 — db-sg 인바운드의 **source를 was-sg 자체**로 지정.

```
[Before]
  db-sg ← inbound from 30.30.3.0/24

[After]
  db-sg ← inbound from was-sg (Security Group ID 참조)
```

was-sg가 attach된 모든 인스턴스가 자동으로 허용. 새 서브넷에 떠도 was-sg만 붙어 있으면 통과.

## 배운 점

**보안그룹은 동적 인스턴스 환경에서 IP 대역이 아니라 SG-to-SG 참조가 정답**입니다.

Auto Scaling·Multi-AZ·Spot 같이 인스턴스 IP가 동적으로 변하는 환경에선 IP 기반 화이트리스트가 곧 깨집니다. CIDR로 SG를 잡는 건 **VPN 게이트웨이, 사내망 출입, 고정 NAT IP** 같은 *고정된 외부 진입점*에만.

## 지금 다시 한다면

- 모든 SG 인바운드를 처음부터 **SG-to-SG 참조 기반**으로 설계 (CIDR은 진짜 외부 진입점만)
- Terraform으로 SG 매트릭스를 코드화 → 어떤 SG가 어떤 SG를 참조하는지 PR에서 검토 가능
- AWS Network Firewall이나 VPC Flow Logs로 거부된 트래픽 가시화 → 다음 사고는 timeout 디버깅 대신 로그 한 번 보고 끝
