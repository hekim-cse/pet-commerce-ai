# 재구매 결과 저장 및 배치 검증

[프로젝트 소개](../../README.md) | [기존 저장 구조 문서](README.md)

이 문서는 개인 담당 저장 구현과 팀 인프라 환경에서의 공동 검증을 정리합니다.

## 저장 구조

### 문제와 설계 방향

예측 배치가 재시도되면 같은 결과가 중복 저장될 수 있고, 적재 중 오류가 발생하면 일부 결과만 남을 수 있습니다.

이를 해결하기 위해 멱등키로 요청을 구분하고, 한 번의 배치에서 생성된 예측 결과와 배치 기록을 하나의 트랜잭션으로 저장하도록 구현했습니다.

### 저장 처리 구조

```mermaid
flowchart LR
    A["입력 검증"] --> B["트랜잭션 / 멱등키 잠금"]
    B --> C{"기존 기록?"}
    C -->|있음| D{"내용 일치?"}
    D -->|일치| E["기존 결과 유지"]
    E --> H["COMMIT"]
    D -->|불일치| F["충돌 예외"]
    F --> R["ROLLBACK"]
    C -->|없음| G["STAGING → COPY → 상태 변경"]
    G -->|성공| H
    G -->|오류| R
```

### 주요 구현 및 설계 이유

| 구현 | 목적 |
|---|---|
| Python 입력 계약 검증 | 저장 전 예상 결과 건수 및 데이터 계약 검사 |
| `idempotency_key` | 동일 요청의 재시도와 다른 실행 구분 |
| PostgreSQL Advisory Lock | 같은 멱등키의 병렬 요청을 기록 확인 전에 직렬화하도록 설계 |
| `STAGING` | 저장 중인 배치와 완료 상태 구분 |
| PostgreSQL COPY | 예측 결과 일괄 적재 |
| 트랜잭션 | 배치 기록, 예측 결과, 최종 상태 변경을 함께 처리 |
| `SHADOW` | 내부 검증용 결과와 사용자 제공 결과 분리 |

같은 멱등키로 동일한 내용이 입력되면 기존 결과를 유지하고, 내용이 다르면 충돌로 거절하도록 구현했습니다.

신규 배치는 `STAGING` 상태로 생성한 뒤 예측 결과를 COPY하고 최종 상태로 변경합니다. 중간에 오류가 발생하면 전체 트랜잭션을 롤백합니다.

**관련 코드**

- [PostgreSQL 결과 저장 구현](../data_analysis/scripts/modeling/prediction_storage.py)
- [예측 결과 입력 계약](../data_analysis/scripts/modeling/prediction_publications.py)
- [데이터베이스 저장 구조](README.md)

## 배치 연동

인프라 파트가 구성한 배치 실행 환경에 고정 AFT 모델의 추론 및 저장 코드를 연결했습니다.

사용자에게 제공하는 결과와 내부 검증 결과를 구분하기 위해 `SHADOW` 상태로 저장하고, 별도의 시연용 조회 경계를 구성했습니다.

**관련 코드**

- [재구매 배치 실행기](../data_analysis/scripts/run_repurchase_batch.py)
- [SHADOW 배치 실행 코드](../data_analysis/scripts/shadow_batch_runtime.py)
- [시연용 SHADOW 조회 코드](../data_analysis/scripts/modeling/demo_shadow_reader.py)

## 검증 기록

### 개발 EKS 환경 배치 검증

인프라 파트가 구성한 EKS 수동 Job 환경에서 고정 AFT 모델의 추론 및 저장 흐름을 공동으로 검증했습니다.

2026년 10월 4일 검증 기록 기준:

| 검증 항목 | 결과 |
|---|---:|
| 모의 예측 결과 적재 | **50,517건** |
| 동일 실행 재시도 추가 적재 | **0건** |
| 저장된 배치 | 1건 |
| 사용자 대상 최신 결과 조회 뷰의 결과 | 0건 |

예측 결과는 내부 검증용 `SHADOW` 상태로 저장했습니다.

### 로컬 PostgreSQL 통합 테스트

일회용 로컬 PostgreSQL에서는 다음 동작을 검증했습니다.

- 정상 배치 및 예측 결과 저장
- 동일 실행의 중복 적재 방지
- 동일 멱등키의 다른 내용 충돌 처리
- COPY 단계 오류 발생 시 트랜잭션 롤백
- SHADOW 배치의 사용자 조회 제외 및 불변성

2026년 10월 2일 최초 저장 구현 당시 로컬 PostgreSQL 통합 테스트 2개 통과를 기록했고, 10월 4일 SHADOW 검증 당시에는 확장된 검증 범위의 테스트 4개 통과를 기록했습니다.

### 자동화 검증

재구매 파트의 테스트와 Python 코드 품질 검사를 GitHub Actions에서 수행하도록 워크플로가 구성되어 있습니다.

2026년 10월 5일 [PR #304](https://github.com/urineun-jigeum-bildeujung/ai/pull/304) 본문에 기록한 로컬 pytest 검증 결과는 **990개 통과, 6개 제외**였습니다.

제외 항목에는 별도 PostgreSQL 테스트 DB가 필요한 검증이 포함됩니다.

**관련 테스트 및 검증 문서**

- [PostgreSQL 통합 테스트](../data_analysis/tests/test_prediction_storage_postgres.py)
- [SHADOW 배치 검증 기록](../data_analysis/SHADOW_VALIDATION_HANDOFF.md)
- [재구매 CI 설정](../../.github/workflows/repurchase-ci.yml)

## 저장 및 배치 관련 기여 PR

| PR | 주요 변경 내용 |
|---|---|
| [#102](https://github.com/urineun-jigeum-bildeujung/ai/pull/102) | 클라우드 데이터 계약 및 파트별 담당 범위 정리 |
| [#194](https://github.com/urineun-jigeum-bildeujung/ai/pull/194) | PostgreSQL 원자적 저장 및 멱등 적재 구현 |
| [#259](https://github.com/urineun-jigeum-bildeujung/ai/pull/259) | 고정 AFT 추론 및 SHADOW 적재 연결 |
| [#303](https://github.com/urineun-jigeum-bildeujung/ai/pull/303) | SHADOW 배치 및 목계정 시연 조회 경계 구현 |
| [#311](https://github.com/urineun-jigeum-bildeujung/ai/pull/311) | 배치 검증 결과 및 검증 환경 구분 |

## 실행 방법

Python 3.11.15 기반의 개발 환경 구성, 데이터 준비, 모델 학습과 추론, 테스트 실행 방법은 [재구매 파트 실행 문서](../data_analysis/README.md)를 참고해 주세요.

## 검증 범위

- 개발 EKS 환경에서 적재 및 동일 실행 재시도를 확인했습니다.
- 충돌 처리 및 실패 롤백은 로컬 PostgreSQL에서 검증했습니다.
- 동일 멱등키의 병렬 요청을 직렬화하도록 구현했으며, 실제 동시 요청 부하 테스트는 후속 검증 범위입니다.
- 테스트 통과 수치는 명시한 PR 및 검증 기록 작성 시점의 결과입니다.
- 실제 사용자 데이터와 운영 환경에서의 서비스 전체 연동은 추가 검증이 필요합니다.
