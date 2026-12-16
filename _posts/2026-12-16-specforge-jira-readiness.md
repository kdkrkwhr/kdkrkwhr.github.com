---
layout: post
author: Kim, DongKi
title: "AI에게 Jira 티켓을 넘기기 전에: SpecForge로 구현 준비도 검토하기"
date: 2026-12-16 10:24:30 +0900
canonical: true
permalink: /ai/2026/12/16/specforge-jira-readiness.html
categories: AI
tags: [SpecForge, Jira, Rovo, Atlassian Forge, TypeScript]
comments: true
description: "제가 만든 SpecForge가 Jira 티켓의 빠진 요구사항과 검증 기준을 찾고, 사람이 승인한 변경만 Jira에 반영하는 과정을 실제 데모 화면으로 살펴봅니다."
excerpt: "판매 종료 상품의 결제를 어떻게 막아야 할까요? 모호한 Jira 티켓 한 장을 예로, 규칙 기반 검토와 사람의 승인, Jira 반영 흐름을 정리했습니다."
---

제가 만든 **SpecForge**는 Jira 티켓을 개발에 넘기기 전에, **빠진 요구사항과 검증 기준을 찾아주는 도구**입니다. 티켓과 연결 자료를 읽어 막힌 이유를 보여주고, 누락된 기준의 초안과 아직 답이 없는 질문을 나눠서 보여줍니다. 사람이 변경 내용을 확인하고 승인하면 Jira에 반영할 수 있습니다. 이 글은 Codegeist 2026에 제출한 **Jira & Rovo 버전** 이야기입니다.

**[GitHub에서 SpecForge for Jira & Rovo 보기 →](https://github.com/kdkrkwhr/specforge-for-jira-rovo)** · [데모 영상](https://youtu.be/m2Kp2cr0Sus)

### TL;DR

- 준비도 점수는 **TypeScript 규칙 14개**로 계산합니다. 모델 호출 없이 같은 입력에 같은 점수와 근거를 돌려줍니다.
- Jira 패널과 Rovo가 검토 결과를 보여줍니다. 티켓에 없던 조건은 **제안**으로 구분합니다.
- 승인하면 티켓을 다시 읽고 **Acceptance Criteria 섹션만** 바꿉니다. 하위 작업과 검토 댓글은 별도로 처리합니다.

<figure>
  <img src="{{ '/assets/images/specforge-jira/flow.svg' | relative_url }}" alt="Jira 티켓과 연결 자료 읽기 → 14개 규칙으로 검토 → Jira 패널 또는 Rovo에서 사람 승인 → 선택한 변경을 Jira에 반영" width="720" height="366">
  <figcaption>검토 결과를 보는 단계와 Jira에 변경을 쓰는 단계를 분리했습니다.</figcaption>
</figure>

----

### 1. ‘오류를 적절히 표시한다’를 어떻게 테스트할까?

데모의 `KAN-4`는 판매 종료 상품이 장바구니에 남아 있을 때 결제가 실패하는 문제를 다룹니다. 티켓에는 결제를 완료할 수 있어야 하고 오류를 적절히 보여줘야 한다고 적혀 있습니다. 그런데 어떤 조건에서 결제를 막고, 사용자가 어떤 메시지를 봐야 하는지는 여전히 알 수 없습니다.

<figure>
  <a href="{{ '/assets/images/specforge-jira/problem.webp' | relative_url }}"><img src="{{ '/assets/images/specforge-jira/problem.webp' | relative_url }}" alt="검토 전 Jira KAN-4 티켓. 결제 완료와 적절한 오류 표시를 요구하지만 기대 응답은 명시돼 있지 않다." width="978" height="458" loading="lazy"></a>
  <figcaption>검토 전. 데모 Jira 화면에서 티켓 본문을 잘라냈습니다. 이미지를 클릭하면 크게 볼 수 있습니다.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/specforge-jira/findings.webp' | relative_url }}"><img src="{{ '/assets/images/specforge-jira/findings.webp' | relative_url }}" alt="SpecForge 결과 64점. 테스트하기 어려운 기준과 진행 중인 선행 이슈 KAN-5가 차단 항목으로 표시된다." width="979" height="478" loading="lazy"></a>
  <figcaption>검토 후. 실제 데모 캡처에서 64점, 차단 2건, 경고 3건이 나왔습니다.</figcaption>
</figure>

| 발견한 것 | 개발 전에 확인할 것 |
| --- | --- |
| 기존 완료 조건 두 줄 모두 결과가 모호함 | 어떤 응답과 화면이면 통과인가? |
| 본문 메모는 선행 작업이 끝났다고 적지만, 연결된 `KAN-5`는 진행 중 | 장바구니 응답 계약이 실제로 확정됐는가? |
| 검증 방법이 적혀 있지 않음 | 어느 테스트로 변경을 확인할 것인가? |

**64점은 티켓 준비도이지 AI 정확도가 아닙니다.** 저장소의 고정 입력 [`DEMO-142` 샘플 리포트](https://github.com/kdkrkwhr/specforge-for-jira-rovo/blob/6ad685da8db1a5857196d2fa16637374cb35f3f2/examples/sample-verification.md)는 60점입니다. 위 Jira 캡처와는 다른 입력이므로 두 결과를 개선 전후로 비교하지 않았습니다.

----

### 2. 점수는 규칙으로 계산하고, Rovo는 결과를 보여준다

| 구성 요소 | 맡긴 일 |
| --- | --- |
| **Atlassian Forge** | Jira 티켓과 연결 자료를 읽고, 승인된 변경을 Jira에 반영 |
| **TypeScript 검토 엔진** | 검증 가능한 완료 조건이 있는지, 선행 작업이 열려 있는지 등을 확인 |
| **Jira 패널 / Rovo** | 같은 엔진의 결과를 패널과 대화로 제공 |

같은 티켓을 함께 리뷰할 때는 점수가 매번 달라지는 것보다 **어느 문장, 어느 의존성이 문제인지** 같이 확인하는 게 중요했습니다. 그래서 준비도 판정은 [규칙 엔진](https://github.com/kdkrkwhr/specforge-for-jira-rovo/blob/6ad685da8db1a5857196d2fa16637374cb35f3f2/src/engine/analyze.ts)에 두고, Rovo에서는 [Forge Action](https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-action/)으로 결과를 가져오도록 했습니다.

<figure>
  <a href="{{ '/assets/images/specforge-jira/criteria.webp' | relative_url }}"><img src="{{ '/assets/images/specforge-jira/criteria.webp' | relative_url }}" alt="기존 완료 조건 두 개에 제안 네 개를 더한 Jira 패널. 작성자가 결정할 질문은 별도로 표시된다." width="993" height="339" loading="lazy"></a>
  <figcaption>원문에 있던 두 조건과 템플릿에서 제안한 네 조건을 구분합니다. 미결 질문도 그대로 남깁니다.</figcaption>
</figure>

제안이 나왔다고 원래 조건이 해결된 건 아닙니다. 예를 들어 권한 오류에 `403`을 반환하자는 제안이 이 티켓에 필요한지는 담당자가 판단합니다. 규칙은 빠진 항목을 찾을 수 있지만, 제품 정책이 맞는지까지 결정하지는 못합니다.

----

### 3. Jira에 쓰기 전에 바뀔 항목을 먼저 보여준다

<figure>
  <a href="{{ '/assets/images/specforge-jira/modal.webp' | relative_url }}"><img src="{{ '/assets/images/specforge-jira/modal.webp' | relative_url }}" alt="Jira 반영 확인창. Acceptance Criteria 교체, 하위 작업 생성, 라벨 추가, 검토 댓글 게시를 확인한 뒤 승인한다." width="571" height="315" loading="lazy"></a>
  <figcaption>승인 화면. 어떤 항목을 수정하는지 먼저 확인합니다.</figcaption>
</figure>

쓰기 직전에 Jira 본문을 다시 읽고 **Acceptance Criteria 섹션만** 교체합니다. 하위 작업 생성과 댓글 기록은 성공 여부를 따로 보여줍니다. 예를 들어 프로젝트에 하위 작업 유형이 없으면, 이미 바뀐 본문까지 실패로 표시하는 대신 하위 작업을 만들지 못했다는 경고를 남깁니다. [Jira 반영 코드](https://github.com/kdkrkwhr/specforge-for-jira-rovo/blob/6ad685da8db1a5857196d2fa16637374cb35f3f2/src/jira/apply.ts)

<figure>
  <a href="{{ '/assets/images/specforge-jira/written.webp' | relative_url }}"><img src="{{ '/assets/images/specforge-jira/written.webp' | relative_url }}" alt="Jira 반영 결과. Acceptance Criteria 교체, 라벨 추가, 하위 작업 네 개 생성, 검토 댓글 게시가 표시된다." width="1003" height="281" loading="lazy"></a>
  <figcaption>반영 결과. 데모에서는 완료 조건 교체와 하위 작업 네 개, 검토 댓글을 확인할 수 있습니다.</figcaption>
</figure>

다음에 보완하고 싶은 건 **검토한 뒤 티켓이 수정된 경우**입니다. 본문을 다시 읽으면 다른 섹션을 보존할 수 있지만, 승인한 제안이 여전히 최신 요구사항에 맞는지는 별개의 문제입니다. 검토 시점의 버전을 기록하고, 반영 전에 버전이 달라졌으면 다시 검토하게 하는 편이 좋겠습니다.

----

### 마무리

다음에 티켓을 AI나 새 팀원에게 넘기기 전에 세 가지만 확인해 보세요. **무엇을 보면 완료인가? 아직 기다리는 선행 작업은 무엇인가? 누가 결정해야 할 질문이 남아 있는가?** SpecForge는 이 질문들을 구현 전에 티켓 위로 끌어올리려고 만든 프로젝트입니다.

**[GitHub: SpecForge for Jira & Rovo](https://github.com/kdkrkwhr/specforge-for-jira-rovo)** · [데모 영상 다시 보기](https://youtu.be/m2Kp2cr0Sus) · [별도 저장소: SpecForge](https://github.com/kdkrkwhr/specforge)

<small>화면 출처: [SpecForge 데모 캡처 원본](https://github.com/kdkrkwhr/specforge-for-jira-rovo/tree/6ad685da8db1a5857196d2fa16637374cb35f3f2/.video/src). 글에 맞춰 필요한 영역만 잘라 사용했습니다.</small>
