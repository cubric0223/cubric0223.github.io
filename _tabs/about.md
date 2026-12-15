---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

## 넵넵 (nep!nep!), AI 회의 어시스턴트

> 회의가 끝난 뒤 요약해 주는 도구가 아니라, **회의가 진행되는 동안** 지금 무엇을 이야기하고 있는지, 무엇이 결정됐고 무엇이 남았는지 보여 주는 웹 서비스

| 항목 | 내용 |
|---|---|
| 기간 | 2026년 9월 30일 ~ 12월 (KDT 실무 통합 프로젝트) |
| 팀 | 나인아웃팅, 9명 (기획 디자인, 클라우드, AI 세 과정) |
| 내가 맡은 일 | 백엔드 마이크로서비스, 프론트 화면, CI/CD, 부하 시험, 카나리 배포 |
| 머지한 PR | 12개 레포에서 약 540건 |

### 무엇을 만들었나

- 회의 중 음성을 실시간으로 받아 적고(STT), AI가 안건별로 논의 상태(결정, 논의 중, 확인 필요)를 정리한다
- 회의가 끝나면 AI가 회의록 초안을 만들고, 참석자가 검토하고 확정한다
- 워크스페이스, 폴더 단위로 회의와 회의록을 모으고, 지난 회의록을 근거로 질문에 답하는 AI 검색이 있다

### 서비스 구성

![전체 서비스 지도](/assets/img/nineouting/service-overview.webp)
_백엔드 서비스 5개(User, Workspace, Meeting, Minutes, Notification)와 AI 서비스 2개(STT, AI)_

- 백엔드는 서비스마다 DB를 따로 둔다. 서비스 사이의 업무 이벤트(회의 종료, 회의록 확정 등)는 SNS와 SQS로 주고받는다
- 회의방 실시간 중계는 WebSocket, 알림은 SSE로 보내고, 여러 파드 사이는 Redis Pub/Sub으로 묶는다
- STT와 AI(실시간 요약, 회의록 초안, RAG 검색)는 AI 과정 팀원이 맡았다

![EKS 안에서 실행되는 것들](/assets/img/nineouting/eks-overview.webp)
_AWS EKS 클러스터 하나에서 서비스, AI, 관측 도구가 함께 돈다_

### 기술 스택

| 분야 | 사용한 것 |
|---|---|
| 백엔드 | Java 21, Spring Boot 4, PostgreSQL, Redis, Flyway, Testcontainers |
| 메시징 | AWS SNS, SQS (FIFO), outbox, inbox 패턴 |
| 프론트 | React 19, TypeScript, Vite, S3, CloudFront |
| 배포 | GitHub Actions, Docker, Amazon ECR, Argo CD, Helm, Argo Rollouts |
| 검사 | k6 부하 시험, Trivy 이미지 검사, CodeQL |
| 관측 | Prometheus, Grafana, Loki, Tempo (클라우드 과정 팀원 구축) |

### 이 블로그의 글

프로젝트를 하며 고민한 것, 부딪힌 문제를 시리즈로 정리했다.

1. [Kafka 대신 SNS, SQS를 고른 이유](/posts/nineouting-sns-sqs/)
2. [부하 시험: DB 연결을 쥔 채 다른 서비스를 부르면 생기는 일](/posts/nineouting-load-test/)
3. [Argo Rollouts로 카나리 배포 붙이기](/posts/nineouting-canary/)
4. [로그 한 줄로 시작한 500 오류 추적](/posts/nineouting-rag-migration/)
5. [10주 프로젝트 회고](/posts/nineouting-retrospective/)

### 코드

- 백엔드: [meeting](https://github.com/nineouting/nineouting-meeting-service), [minutes](https://github.com/nineouting/nineouting-minutes-service), [workspace](https://github.com/nineouting/nineouting-workspace-service), [user](https://github.com/nineouting/nineouting-user-service), [notification](https://github.com/nineouting/nineouting-notification-service), [common](https://github.com/nineouting/nineouting-common)
- 프론트: [nineouting-front](https://github.com/nineouting/nineouting-front)
