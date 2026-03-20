# AgentCore를 활용한 엔드투엔드 고객 지원 에이전트

Amazon Bedrock AgentCore 서비스를 사용하여 고객 지원 에이전트를 프로토타입에서 프로덕션으로 전환합니다. 6개의 실습을 통해 메모리, 공유 도구, 관측성, 웹 인터페이스를 갖춘 완전한 시스템을 구축합니다.

> [!IMPORTANT]
> 이 워크숍은 교육 목적으로 제작되었습니다. 에이전트 기반 유스케이스를 프로토타입에서 프로덕션으로 마이그레이션할 때 AgentCore 서비스가 어떻게 사용되는지를 보여줍니다. 프로덕션 환경에서 직접 사용하기 위한 것이 아닙니다.

## 아키텍처 개요

6개 실습을 모두 완료하면 다음과 같은 아키텍처를 구축하게 됩니다:

<div style="text-align:left">
    <img src="images/architecture_lab6_streamlit.png" width="100%"/>
</div>

## 사전 요구 사항

- Amazon Bedrock에 접근 가능한 AWS 계정이 필요합니다.
- Python 3.10+ 이 로컬에 설치되어 있어야 합니다.
- AWS CLI가 적절한 자격 증명으로 구성되어 있어야 합니다.
- [Amazon Bedrock 모델 액세스](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) 설정에서 Amazon Nova 2 Lite가 활성화되어 있어야 합니다.

## 시작하기

### 셀프 페이스 실습으로 진행하는 경우 (AWS Workshop 계정을 사용하지 않는 경우)

Lab 1을 시작하기 전에 필요한 인프라(Lambda 함수, DynamoDB 테이블, IAM 역할, Cognito 사용자 풀, Bedrock Knowledge Base)를 프로비저닝해야 합니다. 다음 단계를 따르세요:

1. IAM 역할에 워크숍에 필요한 [권한](https://catalog.us-east-1.prod.workshops.aws/workshops/850fcd5c-fd1f-48d7-932c-ad9babede979/en-US/00-prerequisites/02-self-paced)이 있는지 확인합니다. 여기에는 워크숍 사전 요구 사항에 설명된 [IAM 정책, AWS 관리형 정책 및 신뢰 관계](https://catalog.us-east-1.prod.workshops.aws/workshops/850fcd5c-fd1f-48d7-932c-ad9babede979/en-US/00-prerequisites/02-self-paced#iam-policy-for-bedrock-agentcore-workshop)가 포함됩니다.
2. 사전 요구 사항 스크립트를 실행하여 CloudFormation 스택을 배포합니다:

```bash
bash scripts/prereq.sh
```

이 스크립트는 S3 버킷을 생성하고, Lambda 코드를 패키징 및 업로드하며, 실습 전반에 걸쳐 사용되는 모든 백엔드 리소스를 프로비저닝하는 두 개의 CloudFormation 스택(인프라 및 Cognito)을 배포합니다.

### 의존성 설치 및 Lab 1 시작

```bash
pip install -r requirements.txt
```

[Lab 1](lab-01-create-an-agent.ipynb)을 열고 따라 진행하세요. 각 실습은 이전 실습을 기반으로 합니다.

## 실습 목록

| 실습 | 제목                                                                 | 노트북                                     | 시간    | 학습 내용                                                 |
| ---- | -------------------------------------------------------------------- | ------------------------------------------ | ------- | --------------------------------------------------------- |
| 1    | [에이전트 프로토타입 생성](#lab-1-에이전트-프로토타입-생성)            | [Notebook](lab-01-create-an-agent.ipynb)   | ~20분   | Strands Agents를 사용한 에이전트 생성 및 도구 통합        |
| 2    | [메모리 추가](#lab-2-메모리-추가)                                     | [Notebook](lab-02-agentcore-memory.ipynb)  | ~20분   | AgentCore Memory를 통한 단기/장기 메모리 지속성           |
| 3    | [Gateway & Identity로 확장](#lab-3-gateway--identity로-확장)         | [Notebook](lab-03-agentcore-gateway.ipynb) | ~30분   | AgentCore Gateway와 Identity를 통한 안전한 도구 공유      |
| 4    | [프로덕션 배포](#lab-4-프로덕션-배포)                                 | [Notebook](lab-04-agentcore-runtime.ipynb) | ~30분   | AgentCore Runtime과 프로덕션급 Observability               |
| 5    | [에이전트 성능 평가](#lab-5-에이전트-성능-평가)                       | [Notebook](lab-05-agentcore-evals.ipynb)   | ~10분   | AgentCore Evaluations를 통한 품질 모니터링                |
| 6    | [고객 인터페이스 구축](#lab-6-고객-인터페이스-구축)                    | [Notebook](lab-06-frontend.ipynb)          | ~20분   | 안전한 에이전트 엔드포인트와의 프론트엔드 통합            |

### Lab 1: 에이전트 프로토타입 생성

Strands Agents와 Amazon Nova 2 Lite를 사용하여 4가지 핵심 도구가 포함된 고객 지원 에이전트 프로토타입을 구축합니다:

- 다양한 제품 카테고리의 반품 정책을 조회합니다.
- 제품 정보 및 사양을 검색합니다.
- 문제 해결을 위해 웹을 검색합니다.
- 기술 지원 문서를 위해 Bedrock Knowledge Base를 쿼리합니다.

### Lab 2: 메모리 추가

AgentCore Memory를 사용하여 대화를 기억하지 못하는 "금붕어 에이전트"를 대화 간 고객을 기억하는 에이전트로 전환합니다:

- 단기 메모리로 대화 내역을 지속적으로 저장합니다.
- 장기 메모리로 고객 선호도와 행동 패턴을 추출합니다.
- 여러 세션에 걸쳐 컨텍스트를 유지하여 에이전트가 응답을 개인화할 수 있도록 합니다.

### Lab 3: Gateway & Identity로 확장

AgentCore Gateway와 AgentCore Identity를 사용하여 로컬 도구에서 공유 가능한 엔터프라이즈급 서비스로 전환합니다:

- AgentCore Gateway를 통해 Lambda 함수를 MCP 호환 도구로 노출하여 도구 관리를 중앙화합니다.
- Amazon Cognito를 사용한 JWT 기반 인증으로 Gateway 엔드포인트를 보호합니다.
- 기존 AWS Lambda 함수(보증 확인, 웹 검색)를 도구 코드 재작성 없이 통합합니다.
- (선택 사항) AgentCore Policy를 사용하여 Cedar 정책으로 세분화된 액세스 제어를 정의하고 특정 도구 호출을 제한합니다.

### Lab 4: 프로덕션 배포

완전한 관측성을 갖추고 실제 트래픽을 처리할 수 있도록 에이전트를 AgentCore Runtime에 배포합니다:

- 최소한의 코드 변경(4줄만 추가)으로 완전 관리형 서버리스 런타임에 에이전트를 배포합니다.
- 각 고객이 별도의 대화 컨텍스트를 갖도록 세션 연속성과 세션 격리를 활성화합니다.
- 자동 트레이싱 및 메트릭을 통해 CloudWatch GenAI Observability로 에이전트 동작을 모니터링합니다.

### Lab 5: 에이전트 성능 평가

AgentCore Evaluations를 사용하여 프로덕션 에이전트의 지속적인 품질 모니터링을 설정합니다:

- 목표 성공률, 정확성, 도구 선택 정확도를 위한 내장 평가기로 온라인 평가를 구성합니다.
- 테스트 상호작용을 생성하고 AgentCore Observability 대시보드를 통해 평가 결과를 검토합니다.
- 품질 메트릭을 사용하여 개선 영역을 식별하고 높은 에이전트 성능을 유지합니다.

### Lab 6: 고객 인터페이스 구축

고객이 배포된 에이전트와 상호작용할 수 있는 Streamlit 웹 앱을 생성합니다:

- AgentCore Runtime을 통한 실시간 응답 스트리밍이 가능한 채팅 인터페이스를 제공합니다.
- Amazon Cognito를 통한 안전한 사용자 인증을 구현합니다.
- AgentCore Memory를 통해 지속적인 대화 내역으로 사용자 세션을 관리합니다.

## 선택 실습

- [Identity 심층 분석](Optional-lab-identity.ipynb) -- OAuth2 3LO 플로우를 사용하여 AgentCore Identity를 통해 Google Calendar를 통합하고, 인증된 사용자를 대신하여 에이전트가 이벤트를 생성하고 캘린더를 조회할 수 있도록 합니다.
- [Observability 심층 분석](Optional-lab-agentcore-observability.ipynb) -- AWS OpenTelemetry Python 계측 및 CloudWatch GenAI Observability를 사용하여 AgentCore Runtime 외부에서 실행되는 에이전트에 대한 AgentCore Observability를 설정합니다.

## 정리

완료되면 [정리 노트북](lab-07-cleanup.ipynb)을 실행하여 워크숍 중 생성된 모든 리소스를 삭제합니다.
