# Lending Club 기반 은행 개인 대출 신용리스크 분석

대출 신청자의 부도 가능성을 예측하고, 이를 승인·거절 기준(cut-off)과 연결해 해석하는 신용리스크 분석 프로젝트입니다. 신용평가 모형(스코어카드)을 구축하고, 비교 모델과 성능·안정성 지표로 검증합니다.

> 진행 상태: 진행 중 (2026.11 ~ 2027.02, 1인 프로젝트) — 2주차 완료, 프로젝트 정의서 확정(M1 통과, 2026-11-30)

## 1. 프로젝트 배경과 목표

- 은행은 대출 심사 시 신청자의 부도 가능성(PD)을 추정해 승인 여부와 한도·금리를 결정합니다.
- 이 프로젝트는 은행 개인 대출 심사 상황을 가정하고, 아래 과정을 처음부터 끝까지 수행하는 것을 목표로 합니다.
  1. 부실(부도) 정의 설계
  2. 변수 처리와 위험 요인 분석 (WoE/IV)
  3. 로지스틱 회귀 기반 스코어카드와 비교 모델 구축
  4. 성능 평가 (AUC, KS, Gini)와 안정성 점검 (PSI)
  5. cut-off별 승인율·부실률 trade-off 해석

## 2. 데이터

- 데이터: Lending Club 승인 대출 데이터 (2007~2018Q4, 약 226만 건, 151개 컬럼)
- 출처: Kaggle `wordsforthewise/lending-club` (Version 3), 사용 파일 `accepted_2007_to_2018Q4.csv.gz`
- 분석 범위: 36개월 만기, 2012~2015년 발행 대출 (총 589,635건 중 결과가 확정된 589,488건 사용)
- 부실 정의: Charged Off = Bad, Fully Paid = Good
- 데이터 원본은 용량과 이용 조건 때문에 저장소에 포함하지 않았습니다. 데이터 이용 조건은 Kaggle 데이터셋 페이지에서 확인하세요.

## 3. 분석 흐름

| 단계 | 내용 | 노트북 | 상태 |
|---|---|---|---|
| 0 | 데이터 확인 (범위·부실 정의) | `notebooks/00_data_check.ipynb` | 완료 |
| 1 | EDA | `notebooks/01_eda.ipynb` | 예정 |
| 2 | 전처리 | `notebooks/02_preprocessing.ipynb` | 예정 |
| 3 | WoE/IV, 스코어카드 | `notebooks/03_woe_iv_scorecard.ipynb` | 예정 |
| 4 | 모델 비교 | `notebooks/04_model_comparison.ipynb` | 예정 |
| 5 | cut-off, SHAP, PSI | `notebooks/05_cutoff_shap_psi.ipynb` | 예정 |

## 4. 핵심 결과

(작성 예정: 모델 성능 요약, 주요 위험 요인, cut-off 분석 결과)

## 5. 한계

- 미국 개인 대출 데이터이므로 국내 은행의 심사 환경(신용평가사 점수, 소득 검증 체계 등)과 차이가 있습니다.
- 승인된 대출만 관측되는 선택 편향이 있습니다.
- 부실 정의(Charged Off)는 보통 120일 이상 연체 후 처리되는 상태로, 바젤의 90일 이상 연체 기준보다 늦고 좁은 정의입니다.
- 만기 전체 기간 동안의 부실 여부를 예측하므로 바젤의 1년 PD와 정의가 다릅니다.
- 36개월 만기, 2012~2015년 발행 대출만 사용하므로 이후 시기 대출에 적용하면 성능이 달라질 수 있습니다.
- 컬럼 설명서가 제공되지 않아 컬럼 해석에 추정이 포함됩니다.
- (분석 진행 후 추가 작성)

## 6. 폴더 구조

```
lending-club-credit-risk/
├── README.md
├── requirements.txt   # 패키지 버전 (Python 3.12.10 기준)
├── data/              # 원본 데이터 (저장소에 포함하지 않음)
├── notebooks/         # 단계별 분석 노트북
├── src/               # 공통 함수 (전처리, 평가지표 등)
├── reports/           # 분석 보고서
├── figures/           # 그래프
└── docs/
    ├── project_definition.md  # 프로젝트 정의서
    ├── project_plan.md        # 12주 계획과 진행 현황
    ├── decision_log.md        # 의사결정 기록
    └── concept_notes.md       # 신용리스크 개념 정리
```

## 7. 실행 방법

1. Python 3.12를 설치합니다. (개발 환경: 3.12.10)
2. 프로젝트 폴더에서 가상환경을 만들고 켭니다.

   Windows (Git Bash):

   ```bash
   py -3.12 -m venv .venv
   source .venv/Scripts/activate
   ```

   Mac / Linux:

   ```bash
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

3. 패키지를 설치합니다.

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Kaggle `wordsforthewise/lending-club`에서 데이터를 내려받아 `accepted_2007_to_2018Q4.csv.gz`를 **압축을 풀지 않고** `data/` 폴더에 넣습니다. (`rejected` 파일은 사용하지 않습니다.)
5. VS Code에서 노트북 커널을 `.venv`로 선택한 뒤, `notebooks/`의 노트북을 번호 순서대로 실행합니다.

## 8. 관련 문서

- [프로젝트 정의서](docs/project_definition.md)
- [프로젝트 계획](docs/project_plan.md)
- [의사결정 기록](docs/decision_log.md)
- [개념 정리](docs/concept_notes.md)