# 사건 #3 — Auto Scaling은 발동했는데 ALB 5xx

## 상황

부하 테스트 중 Auto Scaling이 신규 인스턴스를 띄웠는데, 그 직후 **ALB가 5xx 응답**을 토했습니다. 분명히 증설했는데 사용자에게는 장애로 보이는 상황.

## 원인 추적

1. EC2 인스턴스는 ASG에 의해 ALB Target Group에 **즉시 등록**됨
2. 하지만 **Tomcat이 기동되기 전**(JVM 부팅 + WAR 로드)에 ALB 헬스체크가 먼저 진입
3. 헬스체크 실패 → ALB가 해당 인스턴스를 unhealthy 처리 → 트래픽 분배 제외
4. 동시에 들어오던 요청은 unhealthy 처리되기 전 인스턴스로 라우팅돼 5xx

```
T=0    EC2 launch
T=5    ASG → Target Group 등록
T=10   ALB healthcheck #1 → connection refused (Tomcat 아직 부팅 중)
T=15   ALB healthcheck #2 → connection refused
T=20   사용자 요청이 이 인스턴스로 라우팅 → 5xx
T=30   Tomcat 기동 완료
T=45   ALB healthcheck #3+ → 200 (드디어 healthy)
```

## 해결

- Launch Template의 **user-data로 부팅 직후 Tomcat 사전 기동 스크립트** 추가
- ALB 헬스체크 경로를 **`/health` 같은 가벼운 정적 응답**으로 분리 (DB 호출 경로 제외)
- 헬스체크 threshold 완화 (실패 임계 5→7회, interval 5s)
- **Health Check Grace Period** 설정 — ASG가 인스턴스 launch 후 N초 동안은 healthcheck 실패해도 교체하지 않음

## 배운 점

**프로세스 기동 시간 > 헬스체크 윈도우** 면 자가 격리에 빠집니다.

이 경험이 K8s로 넘어갔을 때 **readinessProbe와 startupProbe를 분리하는 이유**를 즉시 이해하게 해줬습니다 — 같은 문제를 K8s는 처음부터 두 probe로 풀고 있었던 거였습니다. EC2에서 발로 부딪힌 문제가 K8s에서는 설계 단계에서 분리돼 있었던 것.

## 지금 다시 한다면

- ASG의 **Lifecycle Hook**으로 `EC2_INSTANCE_LAUNCHING` 단계에서 애플리케이션 준비 완료를 신호 (`complete-lifecycle-action`)하기 전까지 Target Group 등록을 지연
- AMI를 **즉시 부팅 가능한 골든 이미지**로 — Tomcat이 미리 깔리고 시작 스크립트만 실행하면 되는 상태
- 컨테이너로 전환 — Docker 이미지 부팅이 JVM 부팅보다 훨씬 빠르고 readiness 정의가 명시적
