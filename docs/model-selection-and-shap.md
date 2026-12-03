# HydroPulse | 모델 선정 및 SHAP 분석

## 한국어

HydroPulse는 **운동 직후 확인할 수 있는 6개 입력으로 데이터셋에 기록된 수분 섭취량(`Water_Intake (liters)`)을 예측하는 회귀 시스템**이다. 입력 변수는 **체중(kg), 키(m), 안정 시 심박수(bpm), 체지방률(%), 주당 운동 빈도(일/주), 해당 세션의 실제 운동 시간**이다. 웹 화면에서 운동 시간은 분 단위로 입력받고, 모델에는 학습 데이터와 동일한 시간(hour) 단위로 변환해 전달한다.

### 1. Random Forest와 XGBoost를 후보로 선정한 이유

수분 섭취량은 리터 단위의 연속값이므로 지도학습의 **회귀 문제**로 정의했다. Random Forest와 XGBoost는 모두 표 형식 데이터에 적용할 수 있는 트리 기반 모델이다. 두 모델은 입력과 섭취량 사이에 일정한 선형 관계를 가정할 필요가 없고, 체중과 체지방률처럼 여러 변수를 조합한 조건도 학습할 수 있다.

| 후보 모델 | 학습 방식 | 선정 이유 |
|---|---|---|
| **Random Forest Regressor** | 학습 기록을 복원추출해 여러 의사결정나무를 학습하고, 나무별 예측값을 평균한다. | 여러 나무의 예측을 평균해 개별 나무가 특정 학습 기록에 민감하게 반응하는 정도를 줄일 수 있다. |
| **XGBoost Regressor** | 현재 예측의 손실을 줄이는 방향으로 나무를 순차적으로 추가한다. | 앞 단계에서 충분히 설명하지 못한 패턴을 후속 나무가 보완할 수 있어, Random Forest와 다른 학습 방식의 비교 후보로 선정했다. |

**운동 경험 수준을 실제 운동 시간으로 교체한 이유**는 학습 데이터와 서비스 입력의 기준을 일치시키기 위해서다. 데이터셋은 경험 수준을 `1·2·3`으로 구분하지만 각 단계의 판정 기준이 명확하지 않다. 실제 운동 시간은 운동 시작부터 종료까지의 경과 시간으로 정의할 수 있으며, 같은 회원이라도 세션마다 달라지는 정보를 제공한다. 이 값을 사용하므로 서비스의 예측 시점은 **운동 종료 후**다.

### 2. 최종 모델의 유형과 채택 근거

팀이 채택한 **Random Forest Regressor는 배깅 기반의 의사결정나무 앙상블 회귀 모델**이다. 운동 시간을 포함해 재학습한 모델은 **나무 200개, 최대 깊이 4**를 사용한다. 하나의 운동 기록을 입력하면 각 나무가 학습한 조건에 따라 섭취량을 예측하고, 200개 예측의 평균을 최종 결과로 출력한다.

전체 **973건**을 학습용 **778건**과 테스트용 **195건**으로 분리했다. 학습 데이터에서 **5겹 교차검증**을 수행했으며, 주 평가 지표는 예측값과 기록값 사이의 차이를 섭취량 단위로 해석할 수 있는 **평균 절대 오차(MAE)**로 정했다. 변수 교체 효과를 확인하기 위해 모든 입력 구성에 동일한 데이터 분할을 적용했다.

| 모델 및 입력 구성 | 교차검증 MAE | 테스트 MAE |
|---|---:|---:|
| 평균 기준 모델 · 학습 데이터의 평균 섭취량을 모든 기록에 적용 | 502.66 mL | — |
| Random Forest · 기존 6개 변수, 경험 수준 포함 | 307.84 mL | 283.46 mL |
| Random Forest · 경험 수준을 제외한 5개 변수 | 310.73 mL | 284.44 mL |
| **Random Forest · 최종 6개 변수, 실제 운동 시간 포함** | **307.88 mL** | **286.50 mL** |

최종 모델은 평균 기준 모델보다 교차검증 MAE가 약 **38.8% 낮았다**. 경험 수준을 운동 시간으로 교체하면 교차검증 MAE는 307.84 mL에서 307.88 mL로 거의 같았고, 테스트 MAE는 약 3 mL 증가했다. 따라서 **이번 분할에서 비슷한 예측 성능을 유지하면서 사용자가 일관되게 입력할 수 있는 변수**라는 점을 근거로 운동 시간을 채택했다.

최종 테스트 **RMSE는 394.95 mL**, **R²는 0.555**였다. **XGBoost는 비교 후보이며, 변경된 6개 입력으로 재평가한 XGBoost 점수는 확인되지 않았다.** 따라서 38.8%는 평균 기준 모델과 비교한 개선율이며, 두 트리 모델 간 성능 차이는 추가 검증 대상이다.

### 3. SHAP 분석 결과

최종 Random Forest가 각 예측에 어떤 정보를 활용했는지 확인하기 위해 테스트 **195건**에 대해 SHAP 기여도를 계산했다. 개별 기록에서는 **모델의 기준 예측값에 여섯 변수의 부호 있는 기여도를 더하면 해당 기록의 예측값**이 된다. 전체 중요도는 양의 기여와 음의 기여가 상쇄되지 않도록 **절댓값을 구한 뒤 평균**해 산출했다.

| 순위 | 입력 변수 | 평균 절대 SHAP 값 |
|---:|---|---:|
| 1 | 체중 | 227.1 mL |
| 2 | 체지방률 | 193.6 mL |
| 3 | 키 | 62.6 mL |
| 4 | **실제 운동 시간** | **39.8 mL** |
| 5 | 안정 시 심박수 | 7.0 mL |
| 6 | 주당 운동 빈도 | 2.4 mL |

**체중과 체지방률이 모델의 예측에 가장 크게 기여했고, 운동 시간은 4위였다.** 운동 시간의 39.8 mL는 각 기록에서 운동 시간에 배분된 기여의 평균 크기다. 운동 시간이 한 시간 늘어날 때 필요한 물의 양을 뜻하지 않는다. 또한 모델이 운동 시간을 예측에 활용했다는 사실과, 경험 수준을 교체했을 때 전체 예측 오차가 거의 같았다는 결과는 양립한다. 전자는 **예측이 어떻게 구성됐는지**, 후자는 **예측이 실제 기록에 얼마나 가까웠는지**를 설명한다.

**결론의 범위:** `Water_Intake (liters)`의 기록 시간대는 확인되지 않았다. 본 프로젝트에서 검증한 결과는 **기록된 수분 섭취량에 대한 예측 성능**이다. 운동 직후의 실제 수분 손실이나 개인별 보충 필요량을 검증하려면 그에 대응하는 목표값이 필요하다.

---

## English

HydroPulse is a **regression system that uses six inputs available after a workout to predict recorded water intake**, measured in liters. The inputs are **body weight, height, resting heart rate, body fat percentage, weekly workout frequency, and actual session duration**. The interface accepts duration in minutes and converts it to hours to match the training data.

### 1. Why Random Forest and XGBoost were considered

Recorded water intake is a continuous outcome, making this a supervised regression problem. Both models can learn nonlinear relationships and interactions from tabular data.

- **Random Forest Regressor** trains decision trees on bootstrap samples and averages their predictions. Averaging reduces sensitivity to the behavior of any individual tree.
- **XGBoost Regressor** adds trees sequentially to reduce the current model’s loss. It provides a comparison candidate that can capture patterns earlier trees did not fully explain.

We replaced experience level with actual session duration because the dataset does not clearly define how its three experience codes were assigned. Duration has a consistent definition across workout types and varies between sessions for the same person. Using actual duration places prediction **after the workout ends**.

### 2. Selected model and rationale

The team adopted a **Random Forest Regressor**, a bagging-based ensemble. The revised model averages predictions from **200 trees with a maximum depth of four**. Of 973 records, 778 were used for training and five-fold cross-validation, and 195 were held out for testing. All input configurations used the same split.

The duration-based model achieved a **cross-validation MAE of 307.88 mL**, compared with **502.66 mL** for the mean baseline, a **38.8% reduction**. Replacing experience level with duration changed cross-validation MAE from **307.84 to 307.88 mL** and test MAE from **283.46 to 286.50 mL**. We adopted duration because it can be collected consistently while giving similar observed performance on this split.

The final model achieved a **test MAE of 286.50 mL, RMSE of 394.95 mL, and R² of 0.555**. XGBoost performance has not been verified with the revised six inputs, so its performance margin relative to Random Forest remains undetermined.

### 3. SHAP results

Across the 195 held-out records, the mean absolute SHAP contributions were **227.1 mL for body weight, 193.6 mL for body fat percentage, 62.6 mL for height, 39.8 mL for session duration, 7.0 mL for resting heart rate, and 2.4 mL for weekly workout frequency**.

Body weight and body fat percentage contributed most to the model’s predictions. Session duration ranked fourth. Its 39.8 mL contribution describes the average magnitude of its contribution to individual predictions. It does not establish an additional drinking requirement per hour of exercise. The dataset does not specify the time window for recorded intake, so these findings apply to **prediction of recorded water intake**. Validating a post-workout replacement requirement would require a corresponding outcome measure.
