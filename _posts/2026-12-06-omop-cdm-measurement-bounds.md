---
layout: post
author: Kim, DongKi
title: "같은 숫자 10, 다른 판정: OMOP CDM에서 SQL이 놓친 검사값"
date: 2026-12-06 23:21:35 +0900
canonical: true
permalink: /ai/2026/12/06/omop-cdm-measurement-bounds.html
categories: AI
tags: [OMOP CDM, SQL, LLM, Data Quality]
comments: true
description: "OMOP CDM의 숫자 값과 비교 연산자를 분리해 읽고, SQLite에서 충족·미충족·판단 보류를 재현합니다."
excerpt: "10, <10, ≤10을 숫자로만 읽으면 셋 다 10입니다. OMOP CDM의 검사값을 해석하고, LLM과 백엔드가 맡을 일을 나눠 봅니다."
---

### TL;DR

- 가상의 기준이 `≥10`일 때 `10`은 충족, `<10`은 미충족, `≤10`은 판단 보류입니다.
- OMOP CDM의 `value_as_number`만 보면 셋 다 숫자가 10입니다. 결과를 판정하려면 `operator_concept_id`와 단위도 함께 봐야 합니다.
- LLM이 조건을 추출하더라도 최종 판정과 근거는 백엔드가 정해진 규칙으로 반환하게 설계할 수 있습니다.

---

### 들어가며: 실행된 SQL이 왜 틀렸을까?

[지난 Text-to-SQL 글]({% post_url 2026-10-30-text-to-sql-query-execution-boundary %})에서는 실행에 성공한 쿼리도 집계 의미를 틀릴 수 있다고 이야기했습니다. 이번에는 쿼리를 직접 작성해도 틀릴 수 있는 예를 만들어 봤습니다.

연구자가 **같은 단위에서 검사값이 10 이상인 기록**을 찾는다고 가정해 보겠습니다. 검사명과 값은 설명용입니다. 실제 임상 기준이나 환자 데이터가 아닙니다.

| 원본 기록 | 가능한 실제 값 | 숫자만 비교 | 조건 판정 |
| :--- | :--- | :---: | :--- |
| `10` | 정확히 10 | 참 | **충족** |
| `<10` | 10 미만 | 참 | **미충족** |
| `≤10` | 10 또는 그 미만 | 참 | **판단 보류** |

`≤10`에는 기준을 만족하는 **10**도, 만족하지 않는 **9**도 들어갑니다. 이 결과를 보고 10이라고 단정하거나, 반대로 기준 미달로 확정할 수 없습니다.

<figure>
  <img src="{{ '/assets/images/omop-measurement/bounds.svg' | relative_url }}" alt="기준 10 이상: 정확히 10은 충족, 10 미만은 미충족, 10 이하는 충족과 미충족 범위에 걸쳐 판단 보류" width="640" height="338">
  <figcaption>빈 원은 10을 포함하지 않고, 채운 원은 포함합니다. 모든 기록의 단위는 같다고 가정했습니다.</figcaption>
</figure>

### 숫자와 부등호는 따로 저장됩니다

[OMOP CDM v5.4의 MEASUREMENT 명세](https://ohdsi.github.io/CommonDataModel/cdm54.html#measurement)에서 수치 결과는 `value_as_number`, 부등호는 `operator_concept_id`, 단위는 `unit_concept_id`로 표현합니다. 숫자 결과가 있고 원래 연산자가 없었다면 정확한 값으로 봅니다. 원본에 연산자가 있었는데 매핑에 실패한 경우는 같음으로 처리하지 않습니다. 숫자가 없다면 검사 기록이 있다는 사실과 수치 결과가 있다는 사실을 구분해야 합니다.

| 확인 항목 | 판단에 미치는 영향 |
| :--- | :--- |
| 값과 연산자 | `10`인지, `<10` 같은 범위인지 구분합니다. |
| 단위 | 단위가 없거나 매핑되지 않았거나, 기준 단위와 비교할 수 없으면 보류합니다. |
| 정상 참고범위 | `range_low`, `range_high`는 검사의 참고범위입니다. 이 레코드가 보고한 수치의 상·하한으로 사용하지 않습니다. |

### SQL에서 세 가지 결과를 남깁니다

아래는 매핑된 연산자를 기호로 단순화한, SQLite에서 바로 실행할 수 있는 예제입니다. 단위 ID `101`은 가상입니다. 실제 구현에서는 사용 중인 OMOP vocabulary에 고정한 매핑에서 연산자를 읽고, 기준과 단위는 바인딩합니다.

```sql
WITH sample(id, op, val, unit_id) AS (
    VALUES (1, NULL, 10, 101),
           (2, '<',  10, 101),
           (3, '<=', 10, 101)
),
rule(cutoff, unit_id) AS (VALUES (10, 101))
SELECT s.id, s.op, s.val,
       s.val >= r.cutoff AS naive_match,
       CASE
           WHEN s.val IS NULL OR s.unit_id IS NULL
                OR s.unit_id <> r.unit_id THEN 'UNKNOWN'
           WHEN s.op IS NULL OR s.op = '=' THEN
               CASE WHEN s.val >= r.cutoff THEN 'MET' ELSE 'NOT_MET' END
           WHEN s.op IN ('>', '>=') AND s.val >= r.cutoff THEN 'MET'
           WHEN (s.op = '<'  AND s.val <= r.cutoff)
             OR (s.op = '<=' AND s.val <  r.cutoff) THEN 'NOT_MET'
           ELSE 'UNKNOWN'
       END AS result
FROM sample s CROSS JOIN rule r
ORDER BY s.id;
```

경계값 9·10·11, 부등호, 숫자 누락, 단위 누락·불일치 등을 조합한 **가상 레코드 27건**을 별도로 돌렸습니다. 기대 판정과 SQLite 결과가 27건 모두 일치했습니다. 이 검증은 한 레코드에 한 기준을 적용한 테스트입니다. 실제 연구 대상자 선정 정확도를 측정한 수치는 아닙니다.

### LLM은 조건을 읽고, 백엔드는 판정합니다

<figure>
  <img src="{{ '/assets/images/omop-measurement/flow.svg' | relative_url }}" alt="연구자 질문 → 조건 추출(LLM은 선택) → 백엔드 검증 → 고정 SQL → 판정과 근거 레코드" width="640" height="344">
  <figcaption>LLM은 조건을 구조화할 수 있지만, 실제 레코드 판정은 검증된 백엔드 규칙이 맡습니다.</figcaption>
</figure>

여기서 LLM이 맡을 수 있는 일은 질문을 제한된 조건으로 바꾸는 것입니다. 예를 들어 “10 이상”을 `comparison=GTE`, `threshold=10`으로 표현합니다. 백엔드는 허용된 연산자와 단위를 확인하고, 모호한 입력은 질의자에게 되묻습니다. **형식 검증이 모델의 조건 해석까지 보장하지는 않으므로**, 추출 결과와 SQL 판정은 따로 테스트합니다.

응답에는 결론만 남기기보다, **어떤 기록에 어떤 기준을 적용했는지**도 함께 남기는 편이 좋습니다. 예를 들어 `UNKNOWN`에 대해 “기준: ≥10 · 기록: ≤10 · 이유: 범위가 기준을 걸침”을 보여주면, 사용자가 보류 사유를 직접 확인할 수 있습니다. 값이 없어서 보류한 경우와도 구분됩니다.

### 다음에 남은 일

한 사람에게 검사 기록이 여러 건이면 **어떤 기간의 어떤 결과를 사용할지**, 보류를 **누락과 별개로 처리할지**, 다른 단위를 **변환해 비교할 수 있는지**는 연구 프로토콜이 정해야 합니다. 여기서는 그 결정을 대신하지 않았습니다.

이 예제에서 숫자 10은 맞게 저장돼 있었습니다. 잘못된 건 숫자만 보고 내린 결론이었습니다. 작은 테스트라도 **원래 데이터가 무엇을 의미하는지 확인하는 기대값**부터 정해두면 이런 오류를 찾을 수 있습니다.
