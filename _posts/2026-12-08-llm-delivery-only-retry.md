---
layout: post
author: Kim, DongKi
title: "LLM은 답을 냈는데 전송이 실패했다. 모델을 또 불러야 할까?"
date: 2026-12-08 10:58:13 +0900
canonical: true
permalink: /ai/2026/12/08/llm-delivery-only-retry.html
categories: AI
tags: [LLM, Kafka, PostgreSQL, Retry, Outbox]
comments: true
description: "추론과 결과 전달의 실패를 구분하고, 이미 저장된 LLM 결과만 다시 보내는 흐름을 실제 DEMO 복구 테스트와 함께 살펴봅니다."
excerpt: "모델이 이미 답했는데 전달 서비스만 멈췄다면, 모델을 다시 돌릴 필요가 있을까요? PostgreSQL에 남겨둔 답으로 실패한 구간부터 이어가는 방법입니다."
---

### TL;DR

- 모델의 답과 전달용 Outbox를 PostgreSQL에 함께 저장합니다.
- 추론이 실패하면 명령 이벤트를, 전달이 실패하면 저장된 결과 이벤트를 다시 발행합니다.
- DEMO CI에서 Coral 중단과 복구를 재현했습니다. 실제 운영 장애나 외부 중복 전달 방지 검증은 아닙니다.

---

### 들어가며: 실패 상태만 보면 어디서부터 다시 해야 할지 모릅니다

[1편]({% post_url 2026-12-08-llm-worker-stale-result %})에서는 누구의 결과를 저장할지 다뤘습니다. 이번에는 **답은 저장됐는데 전달만 실패한 경우**입니다. `FAILED`라는 상태만 보고 처음부터 다시 돌리면, 이미 만들어 둔 답을 쓰지 못하고 모델을 또 호출하게 됩니다.

[Event-driven LLM](https://github.com/kdkrkwhr/event-driven-llm)에서는 대화 기록을 연결하는 Coral이 멈춰도 DB에 저장된 답을 API에서 읽을 수 있습니다. 작업 전체를 재실행하는 대신 실패한 지점부터 이어가도록 설계했습니다.

<figure>
  <img src="{{ '/assets/images/llm-recovery/delivery-replay.svg' | relative_url }}" alt="응답과 Result Outbox를 함께 저장한 뒤 Coral에 전달한다. Coral이 중단되면 DELIVERY 실패로 남기고 복구 후 저장된 답으로 전달만 재시도한다." width="720" height="452">
  <figcaption>Coral을 다시 켠 후 재시도는 모델이 아니라 저장된 답에서 시작합니다.</figcaption>
</figure>

### 같은 재시도 버튼, 다른 이벤트

[저장 코드](https://github.com/kdkrkwhr/event-driven-llm/blob/da70e6bd3b98adb2ea409f702b5389f929a43947/src/main/java/io/github/deepwhalelabs/eventdrivenllm/TaskStore.java#L127-L134)는 결과를 기록하면서 상태를 `DELIVERING`으로 바꾸고, 같은 트랜잭션에서 Result Outbox를 추가합니다. 둘을 따로 저장하면 답은 있는데 전달할 이벤트가 없는 상태가 생길 수 있습니다.

| 실패 구간 | 재시도 시 상태 | 재발행하는 이벤트 |
| :--- | :--- | :--- |
| 명령 처리·추론 (`COMMAND`) | `QUEUED` | Command: 모델을 다시 호출할 수 있음 |
| 결과 전달 (`DELIVERY`) | `DELIVERING` | Result: 저장된 답을 다시 보냄 |

두 경로 모두 `attempt`를 올립니다. 전달 재시도에서는 기존 답과 추론 완료 시각을 보존합니다. 따라서 **시도 번호가 늘었다고 모델 호출 횟수도 늘었다고 해석하면 안 됩니다.** [실제 재시도 분기](https://github.com/kdkrkwhr/event-driven-llm/blob/da70e6bd3b98adb2ea409f702b5389f929a43947/src/main/java/io/github/deepwhalelabs/eventdrivenllm/TaskStore.java#L178-L211)

### 테스트에서는 무엇을 확인했나

[GitHub Actions DEMO 실행](https://github.com/kdkrkwhr/event-driven-llm/actions/runs/47728507896)에서 [복구 스크립트](https://github.com/kdkrkwhr/event-driven-llm/blob/da70e6bd3b98adb2ea409f702b5389f929a43947/scripts/recovery.ps1#L23-L49)로 Coral을 껐다가 다시 켰습니다.

1. Coral이 꺼진 동안 기존 결과를 API로 조회할 수 있었습니다.
2. 그 사이 접수된 작업 가운데 수동 재시도 대상이 `FAILED / DELIVERY`로 남았고, 저장된 답도 유지됐습니다.
3. Coral 복구 후 수동·자동 재시도가 모두 `SUCCEEDED`가 됐습니다. 수동 경로는 재시도 전후 답이 같은지까지 확인했습니다.

```text
PASS: result persistence, manual/automatic delivery replay,
      offline broker outbox, app restart
```

위 로그는 복구 스크립트의 성공 메시지를 읽기 좋게 두 줄로 나눈 것입니다. 같은 답이 남았다는 사실만으로 **외부 모델 API 호출 횟수**까지 증명할 수는 없습니다. 그건 호출 카운터를 둔 스텁으로 따로 검사할 항목입니다.

### 외부 전달이 정확히 한 번이라는 뜻은 아닙니다

Coral이 답을 받았지만 그 직후 앱이 내려가 DB에 `SUCCEEDED`를 기록하지 못하면, 다음 재처리에서 같은 결과가 다시 전달될 수 있습니다. 받는 쪽에서 재시도에도 바뀌지 않는 전달 ID로 중복을 제거할 수 있는지 확인해야 합니다. 지금 설계에서 먼저 확보한 것은 **답을 잃지 않고 전달부터 이어갈 수 있는 것**입니다.
