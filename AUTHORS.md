# Authors

2023년 카카오클라우드스쿨 팀 프로젝트(2인) 결과물.

| 영역 | 담당 |
|---|---|
| 인프라 전 영역 (VPC, EC2, ASG, LB, RDS, Route 53/ACM, CodePipeline) | 본인 (단독) |
| 서비스 코드 (Tomcat/JSP) | 팀원 1명 |

## 본 레포의 성격

이 레포는 **인프라 구성 회고 + CodePipeline 산출물** 중심입니다.

- `appspec.yml` / `buildspec.yml` / `scripts/` / `index.html` / `test.jsp`
  → 당시 CodeBuild·CodeDeploy가 실제로 사용했던 설정 파일과 검증용 페이지 (원본 그대로)
- 인프라 자체(VPC/서브넷/SG/ASG/LB/RDS/ACM)는 **콘솔 클릭으로 구성**했기에 IaC 코드가 없습니다.
  → 이 한계가 다음 프로젝트(`infra-eks-gitops`)에서 Terraform 도입의 동기가 됐습니다.

`docs/` 폴더에 아키텍처 다이어그램과 운영 중 마주친 5건의 의사결정 기록을 정리해뒀습니다.
