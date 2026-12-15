---
title: "[넵넵 3] Argo Rollouts로 카나리 배포 붙이기"
date: 2026-12-15 09:20:00 +0900
categories: [넵넵 프로젝트, 배포]
tags: [kubernetes, argo-rollouts, argocd, canary, helm, alb, prometheus]
---

> 넵넵 프로젝트 정리 시리즈 세 번째 글. 공통 Helm 차트에 카나리 배포를 붙이고 notification-service로 시연한 기록이다.
{: .prompt-info }

카나리 배포(canary: 새 버전을 일부 요청에만 먼저 보내 보고, 괜찮으면 조금씩 늘리는 방식)

## 왜 필요했나

- dev에 머지하면 새 이미지가 바로 모든 파드에 깔렸다(RollingUpdate). 새 버전에 버그가 있으면 모든 사용자가 곧바로 맞는다
- [부하 시험](/posts/nineouting-load-test/)에서 본 연결 풀 고갈 같은 문제는 실제 트래픽이 들어와야 드러난다. 일부 요청만 새 버전으로 보내고 오류율, 응답 시간을 비교하면 전체로 퍼지기 전에 잡을 수 있다
- 되돌리기가 느렸다. 이미지 digest를 되돌리는 PR을 만들어 다시 머지해야 했다

## 도구 고르기

| 방식 | 판단 | 이유 |
|---|---|---|
| **Argo Rollouts + ALB 가중치** | 고름 | Argo CD와 같은 계열이라 잘 맞는다. ALB가 비율대로 나눠서 파드 수와 상관없이 5%도 된다. 지표로 자동 판정하고 자동으로 되돌린다 |
| Rollouts, 파드 수 비율로만 나누기 | 대안 | 설치만 하면 되지만 파드 2개면 50% 단위로밖에 못 나눈다 |
| Flagger + 서비스 메시 | 안 함 | Istio 같은 메시를 운영하는 부담이 지금 규모에 비해 크다 |
| Deployment 두 벌을 손으로 | 안 함 | 판정과 되돌리기를 사람이 해서 실수가 많다 |

## 공통 차트를 건드릴 때 지킨 두 가지

Helm 공통 차트 하나를 백엔드 서비스 8개가 같이 쓴다. 한 서비스에 카나리를 켜려다 나머지가 깨지면 안 된다.

**1. 스위치를 끄면 결과가 한 글자도 달라지지 않는다.**
`rollout.enabled` 스위치를 넣고, dev와 sandbox의 values 15개를 바꾸기 전후로 렌더링해 diff가 없는지 비교했다.

**2. 파드 모양을 두 벌로 만들지 않는다.**
Rollout이 기존 Deployment의 파드 템플릿을 그대로 빌려 쓰게 했다(`workloadRef`). 환경변수, 프로브, 자원 설정은 지금처럼 Deployment 한 곳에서만 관리한다.

```yaml
# 서비스 values에서 켜는 법
postDeployVerification:
  enabled: false   # 기존 배포 후 검사 Job은 끄고, Rollout 분석이 대신한다
rollout:
  enabled: true
```

## 어떻게 동작하나

| 객체 | 하는 일 |
|---|---|
| Rollout | 새 버전(canary) 파드를 따로 띄우고 단계를 밟는다 |
| Deployment | 파드 모양만 정의한다. Rollout이 준비되면 0개로 줄어든다 |
| Service (기존 이름) | 옛 버전(stable) 파드를 가리킨다. 서비스 사이 호출은 늘 stable로 간다 |
| Service (`-canary`) | 새 버전 파드만 가리킨다 |
| Ingress (ALB) | 두 Service에 가중치로 나눠 보낸다. 가중치는 Rollouts가 고친다 |
| AnalysisTemplate | Prometheus로 canary 지표를 본다 |

단계는 5% → 25% → 50% → 100%로, 각각 5분, 5분, 10분 머문다. 처음부터 끝까지 분석이 1분마다 지표를 본다.

| 지표 | 기준 |
|---|---|
| 5xx 비율 | canary의 5xx / canary 전체 요청 1% 이하 (최근 5분, 상태 확인 요청 빼고) |
| 응답 시간 | canary p95 / stable p95가 1.5배 이하 |

한 번이라도 기준을 넘으면 그 자리에서 멈추고 stable 100%로 되돌린다.

### DEV는 트래픽이 적다

5% 비율이면 5분에 canary로 가는 요청이 몇 건뿐이다. 2건 중 1건이 실패하면 50%라 판정을 믿을 수 없다. 그래서 **5분 동안 canary 요청이 50건보다 적으면 판정하지 않고 통과**로 두었다. DEV에서는 시간만 기다리는 단계 배포가 되고, 트래픽이 많아지면 같은 기준으로 실제 판정이 일어난다.

## 부딪힌 문제

### Ingress가 계속 OutOfSync

배포가 끝나도 Argo CD가 Ingress를 계속 OutOfSync(Git과 다름)로 보였다. Rollouts가 가중치를 쓰는 JSON 모양(키 대소문자, canary를 먼저 적는 순서)이 차트가 렌더링한 모양과 달랐다. 뜻은 같은데 글자가 달라서였다. 차트가 Rollouts와 **같은 모양으로** 렌더링하게 바꿨다. 이제 stable 100%로 돌아오면 Git 값과 글자가 같아진다.

### 클러스터 권한

Rollouts는 CRD(쿠버네티스에 새 객체 종류를 더하는 정의)와 클러스터 전체 권한을 만든다. 서비스용 Argo CD 프로젝트는 이런 클러스터 범위 리소스를 못 만들게 막혀 있었다. 상위 관리 앱에 넣으면 자동으로 깔리지만 관리자 검토를 건너뛰게 된다. 그래서 전용 프로젝트를 따로 두고 **Rollouts 차트 저장소 하나, 네임스페이스 하나, 클러스터 범위 종류 셋(CRD, ClusterRole, ClusterRoleBinding)만** 허용했다.

### 롤링으로 되돌릴 때 32초 503

시연이 끝나고 notification을 원래 롤링 배포로 되돌리다 약 32초 동안 503이 났다. Rollout을 지우면 Rollouts가 자기 파드를 내리는데, Deployment는 Rollout이 0개로 줄여 둔 상태였다. 받을 파드가 하나도 없었던 것이다.

되돌리는 순서를 정해 문서로 남겼다.

1. **Deployment를 먼저 원래 개수만큼 올린다**
2. Deployment 파드가 준비되면 Rollout을 지운다
3. values에서 스위치를 끄고 머지, Sync
4. 남은 canary Service, 분석 리소스를 지운다

## 시연 결과 (notification-service)

| 동작 | 결과 |
|---|---|
| Deployment에서 Rollout으로 전환 | 1초마다 보낸 요청 425건 모두 정상 |
| 새 버전 배포 | 23초 뒤 5% |
| 5분 대기 | 스스로 25% |
| 25%에서 사람이 중단 | 2초 안에 stable 100% |
| 다시 시도 후 바로 100% 승격 | 24초 뒤 Healthy, Synced |
| 두 차례 검증 중 요청 | 767건 모두 정상 응답 |

시험용 새 버전은 Git을 바꾸지 않고, Deployment 파드 템플릿에 annotation 하나를 붙여 만들었다.

**아직 못 한 것**은 5xx를 내는 버전을 일부러 배포해서 분석이 **스스로** 되돌리는지 보는 시험이다. 절차(잘못된 DB 비밀번호를 넣은 canary, 판정할 만큼 트래픽 흘리기)는 써 두었다.

## 배운 것

- **공통 부품을 바꿀 때는 "끄면 그대로"를 증명하고 시작한다.** 렌더링 diff 한 번으로 다른 서비스 걱정을 덜었다
- **GitOps와 컨트롤러가 같은 필드를 만지면 글자까지 맞춘다.** 뜻이 같아도 모양이 다르면 Argo CD는 다르다고 본다
- **되돌리는 길도 배포만큼 시험한다.** 켜는 건 잘 됐는데 끄다가 끊겼다
