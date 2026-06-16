# 사건 #5 — 콘솔 클릭으로 만든 인프라, IaC가 없는 인프라의 진짜 비용

## 상황

프로젝트가 끝난 뒤 동일한 환경을 다시 만들어보려 했는데, **콘솔에서 다시 클릭하는 시간이 처음과 똑같이 들었습니다**. "한 번 만들고 나면 다음엔 빨라진다"가 아니었습니다.

## 원인

- VPC·서브넷·라우팅·SG·ASG·LB·ACM — 모든 리소스가 **콘솔 클릭으로만 존재**
- **변경 추적 불가** — 누가 언제 어떤 SG 룰을 바꿨는지 확인할 곳이 없음
- **재현 불가** — 같은 환경을 두 번 만들면 두 번 같은 시간이 듦
- **리뷰 불가** — 변경에 대해 동료 리뷰를 받을 단위가 없음 (콘솔 화면 캡처를 PR로 올릴 수는 없음)

## 다음 프로젝트로의 연결

이 한계가 곧 **[`infra-eks-gitops`](https://github.com/std-yong/infra-eks-gitops) 프로젝트에서 Terraform을 처음 도입한 동기**가 됐습니다.

같은 3-Tier 패턴(VPC + 서브넷 + LB + ASG)을 Terraform 모듈로 다시 짜면서, **인프라 코드도 PR 리뷰가 가능한 자산**이라는 걸 체감했습니다.

## 배운 점

**IaC의 가치는 "자동화"가 아니라 "버전 관리와 리뷰"**입니다. 콘솔 클릭은 한 번은 빠르지만, 두 번째부터 비용이 누적됩니다.

지금 같은 프로젝트를 다시 시작한다면 **첫 리소스부터 Terraform 모듈로** 짤 것입니다.

## 지금 다시 한다면 — 최소 IaC 구성

```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  cidr   = "10.0.0.0/16"
  azs    = ["ap-northeast-2a", "ap-northeast-2c"]
  public_subnets   = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets  = ["10.0.11.0/24", "10.0.12.0/24"]
  database_subnets = ["10.0.21.0/24", "10.0.22.0/24"]
  enable_nat_gateway = true
}

module "alb" {
  source             = "terraform-aws-modules/alb/aws"
  load_balancer_type = "application"
  vpc_id             = module.vpc.vpc_id
  subnets            = module.vpc.public_subnets
}

# ... ASG, RDS도 동일하게 모듈로
```

3-Tier 패턴은 공식 모듈이 잘 정리돼 있어 **처음부터 IaC로 시작하는 비용이 콘솔보다 낮습니다.** 이게 두 번째 프로젝트에서 깨달은 진짜 교훈.
