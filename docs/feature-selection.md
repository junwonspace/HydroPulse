## 한국어 · HydroPulse 입력 변수 선정 근거

HydroPulse는 **헬스장 방문 한 번을 하나의 운동 세션**으로 기록하고, 운동 종료 후 결과를 제공하도록 설계했다. 초기에는 성별·나이·운동유형도 입력 후보로 고려했다. 첫 버전에서는 사용자의 체격을 나타내는 **체중(kg)**, 운동을 지속한 **총시간(분)**, 세션 중 신체 부담을 간접적으로 나타내는 **평균 심박수(bpm)**를 사용한다. 세 값은 유산소와 근력을 함께 수행한 날에도 방문 전체를 기준으로 기록할 수 있다.

| 제외한 변수 | 선정 단계에서 검토한 질문 | 제외 근거 |
|---|---|---|
| 성별(`Gender`) | 체중 외에 어떤 프로필 정보를 필수로 수집해야 하는가? | 체중은 체격을 반영하는 입력으로 용도가 분명하다. 성별을 추가로 수집해야 할 서비스상 필요성은 아직 확인되지 않아, 필수 프로필 정보를 체중으로 제한했다. |
| 나이(`Age`) | 운동 강도를 해석할 때 나이를 어떻게 사용할 것인가? | 첫 버전은 운동 중 측정한 평균 심박수를 그대로 사용한다. 연령에 따른 최대 심박수 추정이나 상대적 운동 강도 계산은 이번 설계 범위에서 제외했다. |
| 운동유형(`Workout_Type`) | ‘유산소/근력’ 중 하나의 값으로 방문 전체를 정확하게 기록할 수 있는가? | 러닝 20분과 웨이트 40분을 한 회원은 어느 유형을 선택해도 세션 일부가 누락된다. 반면 총 운동시간 60분과 세션 평균 심박수는 같은 방문 전체를 일관되게 설명한다. |

Random Forest와 XGBoost는 사람이 유형별 가중치를 미리 정하지 않아도 입력과 예측값 사이의 관계를 학습할 수 있다. 따라서 세 변수의 제외는 **모델 학습 전에 서비스의 입력 범위를 정한 설계 결정**이다. 제외 전후의 정확도 차이와 각 변수의 추가 예측력은 아직 검증하지 않았다.

## English · HydroPulse Input Feature Selection

HydroPulse treats **one gym visit as one workout session** and provides a result after exercise. Gender, age, and workout type were initially considered as candidate inputs. The first version uses **body weight (kg)** to represent body size, **total exercise duration (minutes)** to capture time spent exercising, and **average heart rate (bpm)** as an indicator of exertion. All three can be recorded for an entire visit, including one that combines cardio and strength training.

| Excluded feature | Design question | Rationale |
|---|---|---|
| Gender | What profile information is essential beyond body weight? | Body weight has a defined role as a measure of body size. We have yet to establish a service requirement for collecting gender, so body weight is the only required profile field. |
| Age | How would the service use age to interpret exercise intensity? | The first version uses measured average heart rate directly. Estimating maximum heart rate from age or calculating relative exercise intensity falls outside the current scope. |
| Workout type | Can a single cardio or strength label accurately describe an entire visit? | For a member who runs for 20 minutes and lifts weights for 40 minutes, either label omits part of the workout. Total duration and average heart rate can both describe the full 60-minute session. |

Random Forest and XGBoost can learn relationships between inputs and predictions without manually assigned weights. Excluding these three features was therefore a **service design decision made before model training**. The change in accuracy and the additional predictive value of each excluded feature remain untested.
