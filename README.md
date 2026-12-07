# 재구매 예측 및 결과 저장

중도절단을 고려한 생존모형으로 재구매 확률을 예측하고, 모델 평가부터 PostgreSQL 기반 예측 결과 저장 및 배치 연동까지 구현했습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0066B3?style=for-the-badge)
![LightGBM](https://img.shields.io/badge/LightGBM-64A853?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

> 이 저장소는 [반려동물 커머스 AI 팀 원본 저장소](https://github.com/urineun-jigeum-bildeujung/ai)를 Fork한 개인 포트폴리오용 저장소입니다. 팀 전체 AI 서비스 중 제가 담당한 데이터 전처리, 재구매 모델 학습 및 평가, 조건부 확률 추론, 결과 저장과 배치 연동 검증을 중심으로 정리했습니다.

## Key Results

| 검증 항목 | 결과 |
|---|---|
| UCI Validation - LightGBM | 상품 확률 기준선 대비 IPCW Brier 0.097810 → **0.082266** (15.89% 상대 개선, ECE 악화) |
| UCI Validation - XGBoost AFT | 상수확률 기준선 대비 IPCW Brier 0.099221 → **0.080934** (C-index 0.786037) |
| 서비스 모의 데이터 사전 고정 Test | AFT는 C-index 0.749188로 순위 지표 우위, LightGBM은 Brier와 ECE 우위 |
| 사용자 확률 공개 판단 | IPCW 가중 관측률 27.72% 대비 평균 예측 확률 17.09~19.00%로 과소예측 확인, 공개 보류(NO-GO) |
| 독립 합성 데이터 확률 보정 | 경과 7일 전체 Brier 0.202120 → 0.154326 개선, 이력 0개 집단의 오차 증가로 후보 기각 |
| 개발 EKS 환경 배치 검증 | 모의 예측 **50,517건** 적재, 동일 실행 재시도 추가 **0건** |

UCI의 LightGBM과 AFT 실험은 평가 모집단과 기준선이 다릅니다. 각 기준선 대비 개선 결과로 해석하며, 두 수치를 직접 비교한 모델 순위로 사용하지 않습니다.

## 1. Project Overview

### 프로젝트 정보

| 구분 | 내용 |
|---|---|
| 프로젝트 유형 | kt cloud TECH UP 2기 생성형 AI 과정 팀 프로젝트 |
| 팀 구성 | 전체 22인, AI 파트 3인 |
| 개인 역할 | 데이터 처리 및 재구매 예측 |
| 분석 데이터 | UCI Online Retail II, Complete Journey |
| 서비스 검증 데이터 | 자체 서비스 스키마 기반 모의 데이터 |
| 주요 기능 | 향후 30일 조건부 재구매 확률 계산 및 결과 저장 |

### 해결하려는 문제

반려동물 사료와 소모품의 구매 주기는 사용자와 상품에 따라 달라집니다. 마지막 구매 이후 다음 구매가 아직 관측되지 않은 경우도 있어, 단순히 평균 구매 간격만으로 재구매 시점을 판단하기 어렵습니다.

다음 세 가지 문제를 중심으로 개발했습니다.

- 취소 및 반품을 반영한 유효 구매 이력 구성
- 관측 기간 내 재구매하지 않은 데이터까지 활용하는 모델링
- 배치 재시도와 저장 오류에도 중복되거나 불완전한 결과가 남지 않는 저장 구조

### 담당 범위

| 담당 | 주요 역할 |
|---|---|
| 김형은 | 데이터 전처리, 재구매 모델링 및 평가, 조건부 확률 추론, PostgreSQL 저장, 배치 연동 검증 |
| [서지우](https://github.com/seojiwoo23) | DeepFM 기반 개인화 추천 및 추천 API |
| [성화섭](https://github.com/Aku-Korea) | 영양성분 분석 및 AI 서비스 연동 |
| 인프라 파트 | 컨테이너 이미지 발행 및 클라우드 배치 실행 환경 구성 |
| Backend / Frontend | 서비스 기능 및 사용자 화면 연동 |

팀 전체 AI 서비스 구성은 [팀 원본 저장소](https://github.com/urineun-jigeum-bildeujung/ai)에서 확인할 수 있습니다.

## 2. System Architecture

```mermaid
flowchart LR
    A["구매 이력"] --> B["피처 생성"]
    B --> C["AFT / LightGBM 비교"]
    C --> D["설정 고정"]
    D --> E["최종 Test"]
    D --> F["고정 AFT"]
    B --> G["현재 피처"]
    F --> H["조건부 확률"]
    G --> H
    H --> I["DB / SHADOW"]
```

저는 데이터 처리부터 모델 학습 및 평가, 추론과 결과 저장까지 담당했습니다. 클라우드 실행 환경은 인프라 파트가 구성했으며, 해당 환경에 추론 및 저장 코드를 연결해 공동으로 검증했습니다.

## 3. Data & Modeling

### 3-1. 유효 구매 사건 구성

결제되지 않은 주문이나 전액 취소 및 반품된 상품까지 구매 이력으로 사용하면 실제 구매 주기와 다른 결과가 만들어질 수 있습니다.

이를 방지하기 위해 결제 시각과 주문 상태, 취소 및 반품 수량을 확인하고 유효 구매 수량이 남은 상품을 선별했습니다.

동일 사용자, 주문, 상품군, 반려동물에 해당하는 유효 상품 행을 하나의 구매 사건으로 묶었습니다. 반려동물이 지정되지 않은 구매 행은 다른 반려동물의 구매 이력에 임의로 합치지 않았습니다.

**관련 코드**

- [주문 데이터 정규화](repurchase/data_analysis/scripts/modeling/operational_orders.py)
- [구매 사건 구성](repurchase/data_analysis/scripts/modeling/purchase_events.py)

### 3-2. 모의 데이터 생성 가이드

UCI Online Retail II와 Complete Journey의 공개 구매 데이터를 분석해 반복 구매율, 구매 간격, 사용자별 주문 빈도 및 취소 사례를 확인했습니다.

분석 결과를 자체 커머스 서비스의 모의 데이터 생성 가이드로 정리하고, 상품군과 사용자 활동성에 따라 서로 다른 구매 주기와 주문 빈도를 반영하도록 기준을 마련했습니다.

서비스 스키마에 맞춰 구성한 모의 데이터는 모델 평가 및 추론 배치, 데이터베이스 연동 검증에 활용했습니다.

**관련 문서**

- [재구매 예측용 모의 데이터 생성 가이드](repurchase/data_analysis/reports/synthetic_data_generation_guidelines.md)

### 3-3. 시간순 데이터 분할

미래 구매 정보가 과거 시점의 피처나 정답 생성에 사용되지 않도록 Train과 Validation의 관측 종료 시점을 구분했습니다.

최종 Test에서는 사전에 확정한 모델과 설정을 평가하고, 그 결과를 모델 선택에 반복해서 사용하지 않았습니다.

```mermaid
flowchart LR
    A["Train"] --> B["Validation"]
    B --> C["모델 및 설정 고정"]
    C --> D["최종 Test"]
```

**관련 코드**

- [시간순 학습 및 검증 데이터 분할](repurchase/data_analysis/scripts/modeling/operational_temporal_split.py)

### 3-4. 중도절단과 조건부 재구매 확률

관측 기간에 다음 구매가 발생하지 않았더라도 이후에 재구매할 수 있습니다. 재구매 여부가 확인되지 않은 데이터를 단순 미구매로 처리하지 않기 위해 중도절단을 고려했습니다.

| 모델 | 예측 방식 |
|---|---|
| XGBoost AFT | 중도절단을 반영한 다음 구매까지의 시간 모델링 |
| LightGBM | IPCW 가중치를 활용한 고정 기간 재구매 확률 예측 |

마지막 구매 이후 `t`일이 지났다는 조건에서 향후 `h`일 내 재구매할 확률을 생존함수로 계산했습니다.

```text
P(t < T ≤ t+h | T > t) = 1 - S(t+h) / S(t)
```

- `T`: 다음 구매까지 걸리는 시간
- `t`: 마지막 구매 이후 경과 일수
- `h`: 미래 예측 기간
- `S(t)`: t일까지 재구매하지 않았을 확률

비교한 두 모델 중 XGBoost AFT는 생존함수를 이용해 현재 시점의 조건부 확률을 계산할 수 있었습니다. 이번 LightGBM 모델은 고정 기간 확률을 산출하므로 현재 시점 조건부 확률 추론 경로에서는 허용하지 않도록 구현했습니다.

**관련 코드 및 문서**

- [XGBoost AFT 학습 및 조건부 확률 계산](repurchase/data_analysis/scripts/modeling/xgboost_aft.py)
- [현재 시점 재구매 확률 추론](repurchase/data_analysis/scripts/modeling/current_prediction.py)
- [모델 추론 계약](repurchase/INFERENCE_CONTRACT.md)

## 4. Model Evaluation

공개 구매 데이터에서의 모델 개선, 서비스 모의 데이터에서의 모델 비교, 독립 합성 데이터에서의 확률 보정 실험을 구분했습니다.

### 4-1. 공개 구매 데이터 모델 개선

#### LightGBM 확률 예측

UCI Online Retail II에서 97,340행의 동일 Validation 표본과 IPCW 가중치를 사용해 기존 상품 확률 수축 기준선(k=8)과 LightGBM 모델을 비교했습니다.

| 평가 지표 | 상품 확률 기준선 | LightGBM C |
|---|---:|---:|
| IPCW Brier ↓ | 0.097810 | **0.082266** |
| ECE ↓ | **0.0104** | 0.0372 |

Brier Score는 **15.89% 상대 개선**됐습니다. 그러나 ECE는 0.0104에서 0.0372로 악화되어 확률 오차의 개선을 확률 보정 성능의 개선으로 해석하지 않고 보정을 별도 과제로 분리했습니다.

구매 간격의 중앙값과 상대적 변동성을 추가한 피처 조합의 성능도 비교하고, 사용자 단위 Bootstrap으로 개선 효과를 검토했습니다.

**검증 근거**

- [기준선 평가 보고서](repurchase/data_analysis/reports/uci_baseline_e2e_evaluation.md)
- [LightGBM 피처 단계별 비교](repurchase/data_analysis/reports/uci_lightgbm_feature_comparison.md)
- [LightGBM 모델 비교 및 검증 PR #61](https://github.com/urineun-jigeum-bildeujung/ai/pull/61)

#### XGBoost AFT 생존모형

AFT는 양수 생존시간 조건에 따라 0일 표본 11개를 제외한 Validation 97,329행에서 평가했습니다.

| 평가 항목 | 결과 |
|---|---:|
| Train 상수확률 기준선 IPCW Brier | 0.099221 |
| XGBoost AFT IPCW Brier | **0.080934** |
| C-index | 0.786037 |
| ECE | 0.023814 |

LightGBM과 AFT의 위 결과는 기준선과 평가 표본이 서로 다르므로 각 실험의 기준선 대비 개선 효과로 해석했습니다.

**검증 근거:** [UCI XGBoost AFT Validation 평가](repurchase/data_analysis/reports/uci_xgboost_aft_evaluation.md)

### 4-2. 서비스 모의 데이터 모델 비교

자체 커머스 서비스의 주문 및 회원 데이터 구조에 맞춘 모의 데이터를 사용해 두 모델의 성능을 비교했습니다.

#### Validation 결과

| 평가 지표 | XGBoost AFT | LightGBM |
|---|---:|---:|
| 30일 IPCW Brier ↓ | **0.121258** | 0.123063 |
| IPCW C-index ↑ | **0.702086** | 0.696018 |
| ECE ↓ | **0.028450** | 0.032274 |

AFT는 세 가지 Validation 지표에서 모두 앞섰으며, 마지막 구매 이후 경과 시간을 반영한 조건부 확률 추론도 지원해 사전 고정 후보로 선택했습니다.

#### 사전 고정 Test 결과

2026년 10월 4일, 사전 고정한 두 모델을 서비스 모의 데이터의 동일 Test 34,895행에서 평가했습니다.

| 평가 지표 | XGBoost AFT | LightGBM |
|---|---:|---:|
| 30일 IPCW Brier ↓ | 0.166328 | **0.160562** |
| IPCW C-index ↑ | **0.749188** | 0.746836 |
| ECE ↓ | 0.106291 | **0.087274** |

- IPCW: 중도절단에 따른 관측 가능성의 차이를 고려하는 역확률 가중 방식
- Brier: 예측 확률과 관측 결과 사이의 제곱 오차
- C-index: 재구매까지 걸리는 시간의 순서를 구분하는 능력
- ECE: 예측 확률과 관측 발생률 사이의 보정 오차

Test에서 AFT의 순위 지표는 앞섰지만 Validation에서 확인했던 확률 오차 및 보정 지표의 우위는 재현되지 않았습니다.

#### 운영 판단

| 구분 | 재구매 확률 |
|---|---:|
| IPCW 가중 관측 재구매율 | 27.72% |
| XGBoost AFT 평균 예측 확률 | 17.09% |
| LightGBM 평균 예측 확률 | 19.00% |

두 모델 모두 해당 평가 모집단에서 관측 재구매율보다 낮게 예측했습니다.

Test 결과를 보고 모델을 교체하면 사후 선택이 되므로 기존 후보를 교체하지 않았습니다. 평가 결과에 따라 운영 모델 확정과 사용자 확률 공개는 보류했습니다.

내부 배치 검증에는 사전에 고정한 AFT 모델을 사용해 추론 및 결과 저장 경로를 확인했습니다.

**검증 근거**

- [고정 모델 최종 Test 평가](repurchase/data_analysis/reports/service_final_test_20261004.md)
- [시연용 모델 결정 및 공개 기준](repurchase/DEMO_MODEL_DECISION.md)

### 4-3. 독립 합성 데이터 확률 보정 실험

전체 평균 오차가 개선되더라도 구매 이력이 적은 사용자 집단의 성능이 악화될 수 있습니다.

단일 Isotonic 보정은 v5 개발 데이터의 경과 7일, 구매 간격 이력 0개 집단에서 Brier가 0.250597에서 0.251069로 악화됐습니다.

이를 보완하기 위해 원본 AFT 확률에 구매 간격 이력과의 상호작용을 반영한 L2 Logistic 보정 후보를 개발하고, 별도의 v6 및 v7 합성 개발 데이터에서 비교했습니다.

#### 사전 평가 기준

경과 0일, 7일, 14일, 30일에서 다음 세 모집단의 IPCW Brier가 원본 AFT보다 모두 나빠지지 않아야 한다는 조건을 정했습니다.

- 전체 모집단
- 구매 간격 이력 0개 집단
- 구매 간격 이력 1~2개 집단

개발 기준을 통과한 L2 Logistic 후보를 최종 채택 심사 대상으로 선정하고, 평가 데이터와 코드 및 판정 규칙을 사전에 고정했습니다. 별도의 미사용 최종 합성 데이터에서 원본 AFT와 Isotonic을 비교 대상으로 포함해 한 번 평가했습니다.

#### 최종 평가 결과

| 평가 구간 | AFT 원확률 Brier | L2 Logistic 보정 후 Brier |
|---|---:|---:|
| 경과 7일 전체 | 0.202120 | **0.154326** |
| 경과 7일, 구매 간격 이력 0개 | **0.245336** | 0.246436 |

전체 오차는 개선됐지만 구매 간격 이력이 없는 집단의 오차가 증가해 사전에 정한 점추정 비악화 기준에 따라 보정 후보를 기각했습니다.

불확실성 진단을 위한 사용자 단위 Bootstrap에서도 해당 집단의 Brier 개선량 95% 구간이 −0.001852 ~ −0.000304로 모두 음수였습니다. 이는 고정된 평가 조건에서 사용자 구성의 변동을 고려했을 때도 악화 방향이 유지됐음을 보여 줍니다.

**검증 근거**

- [확률 보정 개발 후보 비교](repurchase/data_analysis/reports/independent_history_logistic_development_20261005.md)
- [독립 합성 데이터 최종 평가](repurchase/data_analysis/reports/independent_history_logistic_final_20261005.md)
- [확률 보정 개발 게이트 및 독립 평가 PR #300](https://github.com/urineun-jigeum-bildeujung/ai/pull/300)

## 5. Prediction Storage

### 문제와 설계 방향

예측 배치가 재시도되면 같은 결과가 중복 저장될 수 있고, 적재 중 오류가 발생하면 일부 결과만 남을 수 있습니다.

이를 해결하기 위해 멱등키로 요청을 구분하고, 한 번의 배치에서 생성된 예측 결과와 배치 기록을 하나의 트랜잭션으로 저장하도록 구현했습니다.

### 저장 처리 구조

```mermaid
flowchart TD
    A["입력 검증"] --> B["트랜잭션 / 멱등키 잠금"]
    B --> C{"기존 기록?"}
    C -->|있음| D{"내용 일치?"}
    D -->|일치| E["기존 결과 유지"]
    D -->|불일치| F["충돌 / ROLLBACK"]
    C -->|없음| G["STAGING → COPY → 상태 변경"]
    G -->|성공| H["COMMIT"]
    G -->|오류| F
    E --> H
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

**관련 코드 및 PR**

- [PostgreSQL 결과 저장 구현](repurchase/data_analysis/scripts/modeling/prediction_storage.py)
- [예측 결과 입력 계약](repurchase/data_analysis/scripts/modeling/prediction_publications.py)
- [데이터베이스 저장 구조](repurchase/database/README.md)
- [원자적 저장 및 멱등 적재 구현 PR #194](https://github.com/urineun-jigeum-bildeujung/ai/pull/194)

## 6. Validation & Testing

### 개발 EKS 환경 배치 검증

인프라 파트가 구성한 EKS 수동 Job 환경에 고정 AFT 모델의 추론 및 저장 코드를 연결해 공동으로 검증했습니다.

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

2026년 10월 5일 [PR #304](https://github.com/urineun-jigeum-bildeujung/ai/pull/304)의 실행 기록에서 재구매 파트 pytest **990개 통과, 6개 제외**를 확인했습니다.

**관련 테스트 및 검증 문서**

- [PostgreSQL 통합 테스트](repurchase/data_analysis/tests/test_prediction_storage_postgres.py)
- [SHADOW 배치 검증 기록](repurchase/data_analysis/SHADOW_VALIDATION_HANDOFF.md)
- [재구매 CI 설정](.github/workflows/repurchase-ci.yml)
- [SHADOW 배치 및 시연 조회 구현 PR #303](https://github.com/urineun-jigeum-bildeujung/ai/pull/303)

## 7. Contributions & References

### 주요 기여 PR

| PR | 주요 변경 내용 |
|---|---|
| [#61](https://github.com/urineun-jigeum-bildeujung/ai/pull/61) | LightGBM 확률 모델과 피처 조합 비교 및 검증 |
| [#102](https://github.com/urineun-jigeum-bildeujung/ai/pull/102) | 클라우드 데이터 계약 및 파트별 담당 범위 정리 |
| [#194](https://github.com/urineun-jigeum-bildeujung/ai/pull/194) | PostgreSQL 원자적 저장 및 멱등 적재 구현 |
| [#300](https://github.com/urineun-jigeum-bildeujung/ai/pull/300) | 저이력 집단 평가 기준 및 독립 확률 보정 실험 |
| [#303](https://github.com/urineun-jigeum-bildeujung/ai/pull/303) | SHADOW 배치 및 목계정 시연 조회 경계 구현 |
| [#311](https://github.com/urineun-jigeum-bildeujung/ai/pull/311) | 배치 검증 결과 및 검증 환경 구분 |

### 실행 방법 및 상세 문서

Python 3.11.15 기반의 개발 환경 구성, 데이터 준비, 모델 학습과 추론, 테스트 실행 방법은 [재구매 파트 실행 문서](repurchase/data_analysis/README.md)를 참고해 주세요.

원본 팀 저장소: [urineun-jigeum-bildeujung/ai](https://github.com/urineun-jigeum-bildeujung/ai)

### 검증 범위 및 한계

- 공개 구매 데이터와 합성 데이터의 평가 결과는 실제 반려동물 커머스 고객의 예측 성능을 대표하지 않습니다.
- 운영 모델 확정과 사용자 확률 공개, 정기 배치 활성화는 보류 상태입니다.
- 개발 EKS 환경의 적재 및 재시도 검증과 로컬 PostgreSQL의 충돌 및 롤백 검증은 서로 다른 환경에서 수행했습니다.
- 동일 멱등키의 병렬 요청을 직렬화하도록 구현했으며, 실제 동시 요청 부하 테스트는 후속 검증 범위입니다.
- 테스트 통과 수치는 명시한 PR 및 검증 기록 작성 시점의 결과입니다.
- 실제 사용자 데이터와 운영 환경에서의 서비스 전체 연동은 추가 검증이 필요합니다.
