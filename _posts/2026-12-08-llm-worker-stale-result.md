---
layout: post
author: Kim, DongKi
title: "먼저 시작한 LLM 작업이 나중에 끝나면, 누구의 답을 저장할까?"
date: 2026-12-08 10:58:12 +0900
canonical: true
permalink: /ai/2026/12/08/llm-worker-stale-result.html
categories: AI
tags: [LLM, Kafka, PostgreSQL, Concurrency]
comments: true
description: "Kafka Worker의 lease가 만료된 뒤 이전 실행이 돌아오는 상황에서, PostgreSQL의 attempt와 claim_token으로 늦은 결과를 거르는 방법을 살펴봅니다."
excerpt: "Worker A가 늦어진 사이 B가 결과를 저장했습니다. A의 응답이 이제 도착했다면요? 저장 권한을 DB에서 확인하는 비동기 LLM 설계를 정리했습니다."
---

### TL;DR

- Lease는 작업을 다시 배정할 기준입니다. 이미 시작된 모델 호출을 멈추지는 않습니다.
- 결과를 저장할 때 `task_id`, `attempt`, `claim_token`, `RUNNING` 상태가 모두 맞는지 확인합니다.
- 조건부 UPDATE가 1행을 바꿨을 때만 결과 이벤트를 Outbox에 넣습니다.

---

### 들어가며: A는 실패한 게 아니라 늦었습니다

[Event-driven LLM](https://github.com/kdkrkwhr/event-driven-llm)은 Kafka로 작업을 받아 모델을 호출하고, 결과를 PostgreSQL에 먼저 저장합니다. 오래 걸리는 작업을 다시 처리할 수 있도록 Worker가 작업을 가져갈 때 Lease, 즉 실행권에 만료 시각을 둡니다.

문제는 만료가 곧 취소는 아니라는 점입니다. A가 답을 기다리는 사이 복구 작업이 같은 요청을 다시 큐에 넣고 B가 처리할 수 있습니다. B의 답이 먼저 저장된 뒤 A가 돌아오면, `task_id`만 비교해서는 예전 답이 최신 답을 덮어쓸 수 있습니다.

<figure>
  <img src="{{ '/assets/images/llm-recovery/worker-timeline.svg' | relative_url }}" alt="A가 attempt 1을 선점하고, lease 만료 후 복구가 attempt 2를 큐에 넣는다. B가 저장한 뒤 A의 저장은 0행 갱신으로 거절된다." width="720" height="510">
  <figcaption>설명을 위해 만든 경쟁 시나리오입니다. 실제 운영 로그가 아닙니다.</figcaption>
</figure>

### 실행할 때 받은 토큰을 저장할 때 다시 검사합니다

[실제 코드](https://github.com/kdkrkwhr/event-driven-llm/blob/da70e6bd3b98adb2ea409f702b5389f929a43947/src/main/java/io/github/deepwhalelabs/eventdrivenllm/TaskStore.java#L109-L134)는 `SELECT … FOR UPDATE`로 작업 한 건을 잠그고, 메시지의 시도 번호와 DB 상태가 맞을 때만 실행권을 줍니다. 이때 `RUNNING`과 새 UUID 토큰을 저장합니다. 모델 호출 중에는 이 선점 트랜잭션을 계속 열어두지 않습니다.

| 조건 | 저장하는 순간 확인할 내용 |
| :--- | :--- |
| `task_id` | 같은 작업인가? |
| `attempt` | 여전히 현재 시도의 결과인가? |
| `claim_token` | 지금 DB에 기록된 실행권으로 완료한 건가? |
| `status = 'RUNNING'` | 아직 결과를 받을 수 있는 상태인가? |

핵심 조건만 남기면 아래처럼 보입니다. 실제 구현에는 토큰 정리와 타임스탬프 갱신도 있습니다.

```sql
UPDATE tasks SET status = 'DELIVERING', output = :output
WHERE task_id = :id AND attempt = :attempt
  AND claim_token = :token AND status = 'RUNNING';
```

바뀐 행이 **1개일 때만** 같은 트랜잭션에서 결과 이벤트를 Outbox에 넣습니다. 복구 뒤 A가 돌아오면 B가 아직 실행 중이든 이미 저장을 마쳤든, A의 UPDATE는 **0행**입니다. A의 결과 이벤트도 생기지 않습니다.

### 만료 시각이 지났다고 저장이 곧바로 막히지는 않습니다

현재 완료 SQL에는 `lease_until` 비교가 없습니다. **복구 작업이 먼저 실행권을 회수했는지**가 경계입니다. 만료 시각은 지났어도 A의 토큰과 상태가 그대로라면 A는 완료할 수 있습니다. 반대로 [복구 작업](https://github.com/kdkrkwhr/event-driven-llm/blob/da70e6bd3b98adb2ea409f702b5389f929a43947/src/main/java/io/github/deepwhalelabs/eventdrivenllm/TaskStore.java#L185-L211)이 먼저 시도 번호를 올리고 토큰을 비우면 A는 저장할 수 없습니다.

이 설계로 막는 것은 **오래된 실행의 결과가 최신 작업 상태를 덮어쓰는 일**입니다. A와 B가 모델을 각각 호출하는 비용은 여전히 생길 수 있습니다. 타임아웃과 Lease 길이는 따로 맞춰야 합니다.

[2편: LLM은 답을 냈는데 전송이 실패했다. 모델을 또 불러야 할까?]({% post_url 2026-12-08-llm-delivery-only-retry %})
