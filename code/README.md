# HydroPulse Colab code / 코드 안내

## 한국어

이 폴더에는 HydroPulse의 Colab용 분석 코드를 둡니다.
`hydropulse_rf_xgboost.ipynb`는 사용자가 선택한 `gym_members_exercise_tracking.csv` 한 파일로
기록된 수분 섭취량을 예측하는 Random Forest·XGBoost 회귀 실험입니다.
별도의 Python 모듈이나 저장소 복제 없이 노트북 하나로 실행하도록 구성했습니다.

### 실행 방법

1. Google Colab에서 `hydropulse_rf_xgboost.ipynb`를 열고 Python CPU 런타임을 선택합니다.
2. 실행 환경 셀을 실행합니다. 패키지가 없거나 버전 범위가 맞지 않으면 중단됩니다.
3. 필요할 때만 사용자가 `INSTALL_DEPENDENCIES = True`로 바꾸어 Colab에 설치합니다.
   설치가 끝나면 런타임을 다시 시작하고 False로 되돌립니다.
   이 설정을 켜는 것은 현재 Colab 환경의 패키지 변경을 허용하는 동작입니다.
4. 셀을 위에서부터 순서대로 실행하고 업로드 창에서 CSV 한 개만 선택합니다.
   업로드는 Google 환경으로의 데이터 전송이므로 파일 사용·전송 권한을 먼저 확인하세요.
5. 집계 품질 검사, 학습 데이터 탐색, 5-fold 튜닝, 고정 테스트 평가, 전역 SHAP를 확인합니다.
   두 모델 각각 12개 후보를 평가하므로 CPU 환경에서 시간이 걸릴 수 있습니다.
6. 외부 공유 전 모든 실행 출력을 지우고, 실제 공개할 파일과 내용에 대해 별도로 승인받습니다.

### 설계와 해석

- 타깃: `Water_Intake (liters)`. 기록된 섭취량이며 필요량·권장량 라벨이 아닙니다.
  기간이 불명확하므로 L/day라고 표시하지 않습니다.
- 기본 입력: Age, Gender, Weight (kg), Height (m), Resting_BPM, Fat_Percentage,
  Workout_Frequency (days/week), Experience_Level.
  모두 운동 전 확보된 값이라는 가정이 필요합니다. CSV만으로 측정 시점은 검증할 수 없습니다.
- 제외: 운동 결과일 수 있는 Max_BPM, Avg_BPM, Session_Duration (hours),
  Calories_Burned, 계획/실행 구분이 없는 Workout_Type, 중복 파생 정보인 BMI, 타깃 자체.
  BMI는 그 자체가 반드시 타깃 누수인 것은 아닙니다.
- 평균 예측 기준모델·Random Forest·XGBoost에 같은 학습/테스트와 CV 분할을 사용합니다.
  전처리는 각 fold 학습 부분에만 fit합니다. 모델 선택은 CV MAE로 고정합니다.
- 테스트 MAE·RMSE는 L 단위, R²는 무차원입니다. 테스트로 재튜닝하지 않습니다.
  XGBoost는 early stopping 없이 트리 수를 CV로 선택합니다.
- 회원 ID·시간 정보가 없으므로 신규 회원/미래 예측 성능을 주장하지 않습니다.
  동일 입력 행은 그룹으로 묶어 분리하되 이 그룹은 개인 식별을 대신하지 않습니다.
- 결측 타깃과 완전히 중복된 행은 메모리에서 제외합니다. 원본은 수정하지 않습니다.
  평균 심박수가 최대보다 큰 행은 경고하며 임의로 제거하지 않습니다.
- SHAP는 학습 배경 표본과 테스트 설명 표본을 사용합니다.
  개별 값을 출력하지 않고 원래 변수별 평균 절대 기여도만 표시합니다.
  SHAP 합이 모델 예측과 일치하는지 확인합니다. 인과관계나 권장 섭취량을 증명하지 않습니다.
- 출처·라이선스·실측/합성 여부·수집 기간은 확인되지 않았습니다.
  타깃 생성 규칙을 다른 입력이 재현하는 합성 데이터일 가능성도 성능만으로 배제할 수 없습니다.

### 실행·공개 범위

노트북은 원본 데이터, 학습된 모델, 실행 결과를 포함하지 않습니다.
Google Drive 연결, 결과 저장, GitHub 푸시·PR·병합 기능은 없습니다.
실행 시 데이터와 모델은 런타임 메모리에 두며 라이브러리는 런타임 캐시를 사용할 수 있습니다.
Colab UI나 사용자의 저장 동작은 실행 출력을 노트북에 남길 수 있으므로 공유 전 지워야 합니다.
로컬 환경에서는 학습 라이브러리를 새로 설치하지 않았으며, 실제 Colab 전체 실행은 미검증입니다.
버전 범위 확인, 실제 버전 출력과 SHAP 가산성 검사를 포함했지만 모든 향후 런타임의 호환성을 보장하지 않습니다.

## English

This folder contains HydroPulse analysis code for Google Colab.
Open `hydropulse_rf_xgboost.ipynb` in a Python CPU runtime and run its cells in order.
It is self-contained and reads only the selected `gym_members_exercise_tracking.csv`.

If dependencies are missing or incompatible, explicitly enable `INSTALL_DEPENDENCIES`,
run the setup cell, restart the runtime, and set the option back to False.
Uploading a file sends it to Google's environment; confirm permission before selecting it.
No installation or full Colab training run was performed during local authoring.

The target is recorded water intake in liters, not a validated hydration requirement.
Its time window, collection method, license, and real/synthetic status are unverified.
The default eight profile/history inputs are assumed available before exercise.
Completed-session measurements, ambiguous workout type, redundant BMI, and the target are excluded.
Mean baseline, Random Forest, and XGBoost share the same holdout and CV folds.
Preprocessing is fitted within each fold. Training CV MAE selects the model;
test MAE/RMSE/R² are reported without further tuning. No early stopping uses the test set.

There are no member IDs or timestamps. Row-based evaluation cannot establish new-person
or future-time generalization. Identical feature rows are grouped, which does not recover identity.
Global SHAP uses training-only background data, aggregates one-hot contributions back to
original features, and verifies additivity. Only aggregate outputs are displayed.
Explanations are neither causal effects nor validated intake recommendations.

The notebook embeds no data, fitted models, or executed outputs. It does not mount Drive,
export results, or perform GitHub operations. Clear all outputs before any separately approved sharing.
The notebook includes official implementation references at the end.
