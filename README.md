# 재구매 예측 및 결과 저장

반려동물 커머스의 구매 이력을 바탕으로 마지막 구매 이후 경과 시간을 반영한 향후 30일 재구매 확률을 계산하는 프로젝트입니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0066B3?style=for-the-badge)
![LightGBM](https://img.shields.io/badge/LightGBM-64A853?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

> kt cloud TECH UP 2기 생성형 AI 과정 팀 프로젝트 (전체 22인, AI 파트 3인). 이 저장소는 [팀 원본](https://github.com/urineun-jigeum-bildeujung/ai)을 Fork한 개인 포트폴리오입니다.

## 담당 범위

| 개인 담당 | 팀 협업 |
|---|---|
| 데이터 전처리, 재구매 모델 학습 및 평가, 조건부 확률 추론, PostgreSQL 저장 코드 | 인프라 파트가 구성한 EKS 배치 환경에서 공동 연동 검증 |

개인화 추천과 영양성분 분석은 다른 AI 파트 팀원이 담당했습니다.

## 주요 결과

| 검증 | 결과 |
|---|---|
| 공개 구매 데이터 모델 평가 | AFT IPCW Brier **0.099221 → 0.080934** (상수확률 기준선 대비)<br>LightGBM IPCW Brier **0.097810 → 0.082266** (상품 확률 기준선 대비 15.89% 상대 개선, ECE 악화) |
| 확률 공개 판단 | 서비스 모의 Test에서 두 모델 모두 과소예측, 사용자 공개 보류 |
| 확률 보정 검증 | 전체 Brier가 개선됐지만 구매 간격 이력 0개 집단의 Brier가 악화되어 후보 기각 |
| 배치 저장 | 개발 EKS 모의 데이터 **50,517건** 적재, 동일 실행 재시도 추가 **0건** |

AFT와 LightGBM의 공개 데이터 실험은 평가 표본과 기준선이 서로 다릅니다.

## 처리 흐름

```mermaid
flowchart LR
    A["구매 이력"] --> B["전처리 / 피처"]
    B --> C["학습 / Validation"]
    C --> D["후보 고정"]
    D --> E["최종 Test"]
    D --> F["AFT 추론"]
    B --> F
    F --> G["PostgreSQL / SHADOW"]
```

## 핵심 구현

- **조건부 재구매 확률:** 중도절단을 고려한 AFT 생존모형으로 마지막 구매 후 경과 시간을 반영했습니다. [추론 코드](repurchase/data_analysis/scripts/modeling/current_prediction.py)
- **평가와 채택 판단:** 사전 고정 Test와 독립 확률 보정 실험을 수행해 사용자 공개 및 보정 후보의 채택 여부를 판단했습니다. [평가 기록](repurchase/data_analysis/reports/README.md)
- **멱등 및 원자적 저장:** 동일 실행의 중복 적재를 막고 실패 시 트랜잭션을 롤백하도록 구현했습니다. [저장 코드](repurchase/data_analysis/scripts/modeling/prediction_storage.py)

## 상세 문서

### 개인 기여 상세 문서

| 문서 | 내용 |
|---|---|
| [데이터 처리 및 모델링](repurchase/data_analysis/scripts/modeling/README.md) | 구매 사건, 시간순 분할, 생존모형 및 추론 |
| [모델 평가 및 실험 결과](repurchase/data_analysis/reports/README.md) | 공개 데이터, 모의 Test, 확률 보정 |
| [저장 및 배치 검증](repurchase/database/STORAGE_VALIDATION.md) | 멱등키, COPY, 트랜잭션, 통합 테스트 |

### 팀 원본 기술 문서

- [재구매 예측 개요](repurchase/README.md)
- [개발 환경 및 실행 안내](repurchase/data_analysis/README.md)
- [데이터베이스 저장 구조](repurchase/database/README.md)

대표 PR: [LightGBM 평가 #61](https://github.com/urineun-jigeum-bildeujung/ai/pull/61) / [AFT 조건부 확률 검증 #241](https://github.com/urineun-jigeum-bildeujung/ai/pull/241) / [저장 구현 #194](https://github.com/urineun-jigeum-bildeujung/ai/pull/194) / [확률 보정 #300](https://github.com/urineun-jigeum-bildeujung/ai/pull/300)

## 검증 범위

- 모델 성능은 공개 구매 데이터와 서비스 모의 데이터, 독립 합성 데이터에서 평가했습니다.
- 개발 EKS 적재 검증과 로컬 PostgreSQL 충돌 및 롤백 검증은 별도로 수행했습니다.
- 사용자 확률 공개, 운영 모델 확정 및 정기 배치 활성화는 보류했습니다.
