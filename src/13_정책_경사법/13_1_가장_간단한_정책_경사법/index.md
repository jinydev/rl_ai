---
layout: docs
title: "13.1 가장 간단한 정책 경사법: 정책을 직접 최적화하는 새로운 패러다임"
---

# 13.1 가장 간단한 정책 경사법: 정책을 직접 최적화하는 새로운 패러다임

지금까지는 각 행동의 가치(점수)를 먼저 계산한 뒤, 가장 좋은 행동을 간접적으로 골랐습니다.

**정책 경사법(Policy Gradient)**은 이 중간 과정을 건너뛰고, 신경망이 각 행동을 선택할 확률(정책)을 직접 출력합니다.

이번 절에서는 높은 보상을 얻은 행동의 확률이 커지도록 신경망을 직접 학습시키는 기초 원리를 배웁니다.

![13.1 가장 간단한 정책 경사법](./13_1_%EA%B0%80%EC%9E%A5_%EA%B0%84%EB%8B%A8%ED%95%9C_%EC%A0%95%EC%B1%85_%EA%B2%BD%EC%82%AC%EB%B2%95.png)

---

정책을 직접 학습하려면 에이전트가 받을 보상의 기울기(미분)를 구해야 합니다.

하지만 실제 환경이 어떤 규칙으로 움직이는지(전이 확률)는 알 수 없습니다. 이를 해결하는 **로그 미분 트릭(Log-Derivative Trick)**을 살펴봅니다.

이어서 가장 단순한 정책 경사 알고리즘을 수식으로 유도하고, 파이썬 코드로 직접 구현해 봅시다!

![정책 경사법 원리 인트로](./img/02_simple_policy_gradient_flow.jpg)  
**그림 13-1-1** 높은 누적 수익 *G*(*τ*)이라는 황금 물뿌리개로 좋은 행동 확률 꽃 *π*(*a* ∣ *s*)을 키워내는 도로시와, 로그 미분 트릭(*grad log π*) 및 목적 함수-손실 함수 변환을 유도하는 지니, 그리고 정책 성과 언덕을 오르는 경사 상승법(Gradient Ascent)을 설명하는 교수님

---

## 13.1.1 가치 기반에서 정책 기반으로의 패러다임 전환

강화학습 에이전트가 최적의 행동을 찾아가는 방법은 크게 **두 가지 갈래**로 나뉩니다:

-   **가치 기반(Value-Based) 기법**: 각 상태나 행동의 **가치(점수)**를 먼저 학습한 뒤, 가장 높은 점수를 주는 행동을 **간접적**으로 선택하는 방식입니다.
-   **정책 기반(Policy-Based) 기법**: 가치를 계산하는 중간 과정을 거치지 않고, 상태에서 각 행동을 선택할 **확률 분포(정책)** 자체를 **직접** 학습하는 방식입니다.

![강화학습의 두 가지 핵심 접근법: 가치 기반과 정책 기반](./img/ch13_1_01_two_rl_paradigms_fork.png)  
*그림 13-1-1-A 교수님이 강화학습의 두 갈래 이정표인 가치 기반($Q(s, a)$)과 정책 기반($\pi(a \mid s)$)을 도로시와 토토에게 안내하는 장면*

---

지금까지 우리가 배웠던 동적 계획법(DP), 몬테카를로(MC), TD, SARSA, DQN은 모두 **가치 기반(Value-Based)** 기법이었습니다:

-   상태 가치 $V(s)$ 나 행동 가치 $Q(s, a)$ 를 열심히 계산하고,
-   행동을 선택할 때는 $\arg\max_a Q(s, a)$ 라는 결정론적 탐욕 규칙을 사용했습니다.

![가치 기반 기법의 결정론적 탐욕 선택](./img/ch13_1_01_value_based_argmax_greedy.png)  
*그림 13-1-2 거대한 Q-테이블 장부($Q(s, a)$)를 뒤적이며 $\arg\max$ 계산기로 가장 높은 가치의 행동을 딱딱하게 선택하던 가치 기반(Value-Based) 방식*

---

하지만 **정책 기반(Policy-Based)** 기법은 완전히 다른 길을 걷습니다:

-   **정책 $\pi_\theta(a \mid s)$ 자체를 신경망으로 모델링**합니다!
-   상태 $s$ 가 주어지면, 신경망은 각 행동을 취할 **확률값(0.0 ~ 1.0, 합계 1.0)**을 출력합니다.
-   그리고 **"에이전트가 얻는 총 누적 보상의 기댓값이 가장 커지도록"** 신경망의 가중치 $\theta$ 를 직접 **경사 상승법(Gradient Ascent)**으로 밀어 올립니다!

![정책 기반 기법의 직접 확률 출력과 경사 상승법](./img/ch13_1_01_policy_based_direct_optimization.png)  
*그림 13-1-3 이호진 교수님이 행동 확률 다이얼($\pi_\theta(a \mid s)$)과 경사 상승법(Gradient Ascent)으로 성과 언덕을 직접 오르는 정책 기반 패러다임의 혁신을 안내하는 장면*

---

## 13.1.2 정책 경사 정리와 로그 미분 트릭의 유도

### 1) 궤적(Trajectory)

에이전트가 정책 $\pi_\theta$ 에 따라 환경과 상호작용하여 시작부터 끝까지 겪은 전체 시계열 경험을 **궤적(Trajectory, $\tau$)** 이라고 부릅니다:

$$
\tau = (S_0, A_0, R_0, S_1, A_1, R_1, \dots, S_T, A_T, R_T, S_{T+1})
$$

> \[!NOTE\]  
> 기호 $\tau$ 는 그리스 알파벳 **타우(tau)**라고 읽으며, 강화학습에서는 에피소드 시작부터 끝까지 수집된 전체 경험의 흐름(궤적)을 나타냅니다.

![경험의 시간 시계열 디딤돌 궤적](./img/ch13_1_02_trajectory_stepping_stones.png)  
*그림 13-1-4 상태($S_t$), 행동($A_t$), 보상($R_t$)의 디딤돌을 깡충깡충 건너며 에피소드 전체의 궤적($\tau$)을 수집해 나가는 도로시와 토토의 모험*

---

### 2) 누적 수익(Return)

이 궤적 $\tau$ 에서 얻은 할인 누적 수익의 총합은 다음과 같습니다:

$$
G(\tau) = R_0 + \gamma R_1 + \gamma^2 R_2 + \dots + \gamma^T R_T
$$

\[식 13.1\] 궤적 누적 수익

![할인 누적 수익 바구니](./img/ch13_1_02_discounted_return_basket.png)  
*그림 13-1-5 시간 할인 계수($\gamma$)로 미래의 가치를 조율하며 궤적 전체에서 모은 황금 별 보석들을 하나의 커다란 누적 수익 바구니($G(\tau)$)에 가득 담은 도로시와 지니*

---

### 3) 정책의 목적 함수: 기대 수익 *J*(*θ*)

우리의 목표는 정책 $\pi_\theta$ 를 따랐을 때 얻게 되는 **누적 수익의 기댓값 $J(\theta)$ 를 극대화**하는 최적의 가중치 $\theta^*$ 를 찾는 것입니다:

$$
J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} [G(\tau)]
$$

\[식 13.2\] 정책의 목적 함수

> \[!NOTE\]  
> $J(\theta)$ 는 **제이 세타**라고 읽으며, 현재 정책 신경망의 매개변수 $\theta$ 를 사용했을 때 에이전트가 평균적으로 얻는 총점(기대 수익)을 나타내는 성적표입니다. 일반 딥러닝의 손실 함수는 낮출수록 좋지만, 목적 함수 $J(\theta)$ 는 **높을수록 좋은 점수**이므로 이를 최대화하도록 $\theta$ 를 학습합니다.

![목적 함수 기대 수익 극대화의 정상](./img/ch13_1_02_objective_function_summit.png)  
*그림 13-1-6 교수님이 황금 망원경으로 푸른 언덕 정상의 목적 함수 깃발($\max J(\theta)$)을 가리키며 정책 최적화의 궁극적 목표를 제시하는 모습*

---

경사 상승법(Gradient Ascent)으로 $J(\theta)$ 를 최대화하려면 목적 함수의 기울기인 **$\nabla_\theta J(\theta)$** 를 계산해야 합니다:

$$
\theta \leftarrow \theta + \alpha \nabla_\theta J(\theta)
$$

> \[!NOTE\]  
> 역삼각형 기호 $\nabla$ 는 **나블라(nabla)**, **델(del)**, 또는 **그래디언트(gradient)**라고 읽습니다(정삼각형 모양의 변화량·TD 오차 기호인 **델타($\Delta, \delta$)**와는 다른 기호입니다). 따라서 $\nabla_\theta J(\theta)$ 는 **나블라 세타 제이 세타**(또는 세타에 대한 제이 세타의 기울기)라고 읽으며, 기대 수익 $J(\theta)$ 가 가장 빠르게 커지는 매개변수 $\theta$ 의 상승 방향을 가리킵니다.

![경사 상승법을 통한 파라미터 등반](./img/ch13_1_02_gradient_ascent_climbing.png)  
*그림 13-1-7 목적 함수의 기울기($\nabla_\theta J(\theta)$) 황금 화살표를 따라 기대 수익의 산봉우리를 씩씩하게 걸어 올라가는 경사 상승법(Gradient Ascent)*

---

### 4) 로그 미분 트릭 (The Log-Derivative Trick)

여기서 거대한 난관에 부딪힙니다: 

에이전트가 어떤 궤적 $\tau$ 를 겪게 될지는 **에이전트의 정책 $\pi_\theta$**만으로 정해지지 않습니다.  
**행동** 뒤에 다음 상태가 어떻게 바뀔지 결정하는 **환경의 규칙(전이 확률 $p(s' \mid s, a)$)**도 함께 작용합니다.

![에이전트 정책과 환경 전이 확률이 맞물려 만드는 궤적](./img/ch13_1_02_trajectory_policy_and_env_gears.png)  
*그림 13-1-8-A 에이전트의 정책($\pi_\theta$) 톱니바퀴와 환경의 전이 확률($p(s' \mid s, a)$) 톱니바퀴가 맞물려 궤적($\tau$)의 길을 만들어 내는 원리를 살피는 도로시와 토토*

---

하지만 우리는 환경 내부의 전이 확률을 알 수 없기 때문에, 기댓값 $\mathbb{E}_\tau$ 를 직접 미분할 수 없습니다.  
환경의 규칙을 모르는 상태에서 어떻게 기울기 $\nabla_\theta J(\theta)$ 를 구할 수 있을까요?

![미지의 환경 블랙박스와 직접 미분 불가 난관](./img/ch13_1_02_cannot_differentiate_blackbox_env.png)  
*그림 13-1-8-B 잠겨 있는 미지의 환경 블랙박스($p(s' \mid s, a) = ?$) 앞에서 기울기 $\nabla_\theta J(\theta)$ 를 어떻게 구할지 고민하는 이호진 교수님과 지니 조교*

---

이 난제를 해결하는 수학적 요령이 바로 **로그 미분 트릭(Log-Derivative Trick)**입니다.  
이름 그대로, 확률 함수에 **로그($\log$)를 씌워 미분**하는 아이디어입니다.

정책 $\pi$ 와 환경의 전이 확률 $p$ 가 곱셈($\pi \times p$)으로 얽혀 있을 때 로그를 취하면 **덧셈($\log \pi + \log p$)으로 깔끔하게 분리**됩니다.  
덕분에 우리가 모르는 환경 항은 떼어내고, 에이전트의 정책만 따로 미분할 수 있게 됩니다.

![로그 프리즘으로 곱셈을 덧셈으로 분리하는 로그 미분 트릭](./img/ch13_1_02_log_derivative_trick_prism.png)  
*그림 13-1-8-C 지니 조교가 `log` 프리즘으로 복잡하게 얽힌 곱셈($\pi \times p$)을 두 갈래 덧셈($\log \pi + \log p$)으로 깔끔하게 분리해 보이자 감탄하는 도로시*

---

실제 계산에서는 미적분학의 연쇄 법칙(Chain Rule)으로 얻어지는 다음 항등식을 활용합니다.  
로그 함수를 미분하면 원래 함수가 분모로 내려가므로, 양변에 $f(\theta)$ 를 곱해 자리를 바꾸면 함수의 미분을 **"원래 함수 × 로그의 미분"** 형태로 바꿀 수 있습니다:

$$
\nabla_\theta \log f(\theta) = \frac{\nabla_\theta f(\theta)}{f(\theta)} \implies \nabla_\theta f(\theta) = f(\theta) \cdot \nabla_\theta \log f(\theta)
$$

\[식 13.4\] 로그 미분 트릭

![로그 미분 트릭 항등식의 자리 바꿈 원리](./img/ch13_1_02_log_derivative_identity_flip.png)  
*그림 13-1-8-D 이호진 교수님이 칠판에서 양변에 $f(\theta)$ 를 곱해 $\nabla_\theta f(\theta) = f(\theta) \cdot \nabla_\theta \log f(\theta)$ 로 바꾸는 로그 미분 트릭의 항등식을 도로시와 토토에게 설명하는 장면*

---

이 항등식을 적용하면, 환경의 전이 확률 항들이 미분 과정에서 분모·분자로 기적처럼 상쇄되어 소거되며, 다음과 같은 **정책 경사 정리(Policy Gradient Theorem)**가 완성됩니다:

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^T G(\tau) \cdot \nabla_\theta \log \pi_\theta(A_t \mid S_t) \right]
$$

\[식 13.3\] 정책 경사 정리 (Policy Gradient Theorem)

![정책 경사 정리와 로그 미분 트릭의 기적](./img/ch13_1_02_policy_gradient_theorem_miracle.png)  
*그림 13-1-9 이호진 교수님이 분필로 칠판의 미지의 전이 확률을 상쇄시키고, 찬란한 황금빛 정책 경사 정리(\[식 13.3\])를 완성해 보이는 기적 같은 순간*

---

### 식 13.3의 물리적 의미: "칭찬은 고래도 춤추게 한다"

![그림 13-1](./img/fig_10_1.jpg)  
**그림 13-1-2** 정책 경사법의 계산 흐름. 각 스텝에서 취한 행동의 로그 확률 기울기에 전체 에피소드 수익 $G(\tau)$ 를 가중치로 곱하여 합산합니다.

---

#### **$\nabla_\theta \log \pi_\theta(A_t \mid S_t)$**:

"현재 상태 $S_t$ 에서 에이전트가 선택했던 행동 $A_t$ 를 취할 **확률을 가장 가파르게 증가시키는 파라미터 갱신 방향**"을 가리킵니다.

![행동 확률 증가의 최대 경사 나침반](./img/ch13_1_02_steepest_probability_direction.png)  
*그림 13-1-10 도로시가 든 황금 나침반($\nabla \log \pi$)이 선택한 행동의 채택 확률을 하늘 높이 치솟게 만드는 최적의 파라미터 갱신 방향을 가리키는 시각화*

---

#### **가중치 $G(\tau)$**:

그 에피소드 전체의 결과인 누적 수익입니다!

-   만약 이번 에피소드에서 100점이라는 **높은 수익($G > 0$)** 을 거두었다면?  
    방금 취했던 모든 행동들의 선택 확률을 대폭 끌어올리도록 파라미터를 강력하게 밀어붙입니다(칭찬과 강화!).
-   반대로 10점밖에 못 얻고 조기 침몰했다면?  
    작은 가중치만 주어 확률 증가를 억제하거나, 상대적인 약화를 유도합니다.

![칭찬은 고래도 춤추게 하는 보상 가중치](./img/ch13_1_02_praise_and_reinforce_whale.png)  
*그림 13-1-11 높은 누적 수익($G=+100$) 황금 별을 받아 신나게 물 위로 뛰어오르는 춤추는 고래: 행동 확률을 대폭 증폭시키는 칭찬과 강화의 메커니즘*

---

#### 단일 궤적 기반 정책 경사 근사

단 1개의 샘플 에피소드(궤적 $\tau$)로부터 경사를 근사하는 **가장 간단한 정책 경사 갱신식**은 다음과 같습니다:

$$
\nabla_\theta J(\theta) \approx \sum_{t=0}^T G(\tau) \cdot \nabla_\theta \log \pi_\theta(A_t \mid S_t)
$$

\[식 13.5\] 단일 궤적 기반 정책 경사 근사

![단일 궤적 기반 정책 경사 근사식 갱신](./img/ch13_1_02_single_trajectory_update_formula.png)  
*그림 13-1-12 에피소드 완주 후 메모리 카트리지($\tau$)를 슬롯에 꽂아 $\sum G \cdot \nabla \log \pi$ 공식으로 정책 신경망 다이얼을 즉각 튜닝하는 산뜻한 갱신 머신*

---

## 13.1.3 소프트맥스 정책 신경망과 대리 손실 함수

### 1) 정책 신경망: `Policy` 클래스

이산 행동 공간(좌/우 2개)에서 확률을 출력하기 위해 마지막 계층에 **소프트맥스(Softmax)** 함수를 적용합니다:

$$
y_i = \frac{e^{x_i}}{\sum_k e^{x_k}}
$$

\[식 13.6\] 소프트맥스 확률  
![소프트맥스 확률 파이 오븐](./img/ch13_1_03_softmax_probability_oven.png)

그림 13-1-13 지니 조교가 레트로 베이커리 오븐에서 원시 점수($x_1, x_2$)를 노릇노릇 구워 합이 1.0(70% / 30%)인 완벽한 소프트맥스 확률 파이를 완성하는 모습

---

#### 소프트맥스(Softmax) 함수의 특징

-   **0과 1 사이의 양수 변환**: 지수 함수 $e^{x_i}$ 를 사용하므로, 신경망의 출력값이 음수이더라도 항상 0보다 큰 양수로 바뀝니다.
-   **총합이 1인 확률 분포**: 모든 지수 값의 합($\sum_k e^{x_k}$)으로 나누어 정규화하므로, 출력 벡터의 합이 정확히 1.0이 됩니다.
-   **매끄러운 연속·미분 가능성**: 입력값의 대소 순서는 유지하면서 큰 값을 강조하되, 꺾이거나 끊어지지 않아 미분이 가능합니다.

![소프트맥스 함수의 3가지 핵심 특징 그래프](./img/ch13_1_03_softmax_properties_graph.png)  
*그림 13-1-13-A 소프트맥스의 3가지 핵심 특징: 음수가 포함된 원시 점수(Logit)를 총합 1.0의 양수 확률 분포로 변환하는 과정(상단)과, 불연속 계단인 `argmax` 대비 전체 구간에서 매끄럽게 미분 가능한 연속 곡선(하단)*

---

#### 정책 신경망에 소프트맥스를 적용하는 이유 ①: 원시 점수(Logit)를 행동 확률로 변환

신경망의 마지막 선형 계층(`L.Linear`)은 크기나 부호의 제한이 없는 임의의 실수(예: `-1.0`, `+1.0`)를 그대로 내보냅니다.  
이런 원시 점수 상태로는 합이 1이 되지 않고 음수도 섞여 있어, 행동을 확률적으로 선택할 수 없습니다.

여기에 **소프트맥스**를 통과시키면 모든 값이 0과 1 사이의 양수로 정리되고 총합이 정확히 100%(1.0)가 되어, 비로소 각 행동의 선택 확률 $\pi_\theta(a \mid s)$ 로 바로 사용할 수 있습니다.

![원시 점수(Logit)를 행동 확률로 변환하는 소프트맥스 깔때기](./img/ch13_1_03_softmax_reason1_logit_to_prob.png)  
*그림 13-1-13-B 도로시가 원시 점수 블록(`-1.0`, `+1.0`)을 소프트맥스 변환기에 넣자 합이 100%인 깔끔한 행동 확률 토큰(`12%`, `88%`)으로 바뀌는 모습을 지켜보는 토토*

---

#### 정책 신경망에 소프트맥스를 적용하는 이유 ②: 자연스러운 탐색(Exploration) 유도

가치 기반 기법의 `argmax`는 가장 점수가 높은 행동 하나만 100% 선택하기 때문에, 아직 덜 가본 더 좋은 길을 놓치기 쉽습니다.

반면 소프트맥스는 점수가 낮은 행동에도 **0보다 큰 확률**을 남겨 두어, 에이전트가 확률적으로 다양한 행동을 섞어 시도할 수 있게 해줍니다.  
별도의 $\varepsilon$\-탐욕 규칙을 억지로 덧붙이지 않아도, 학습 초기에는 폭넓게 탐색하고 점차 좋은 행동의 확률을 높여 가는 자연스러운 탐색이 이루어집니다.

![소프트맥스 확률 룰렛으로 다양한 경로를 탐색하는 틴맨과 도로시](./img/ch13_1_03_softmax_reason2_exploration_wheel.png)  
*그림 13-1-13-C 틴맨 로봇이 모든 행동에 확률이 배정된 소프트맥스 원판(`75%`, `25%`)을 돌려 두 갈래 모험 경로를 자연스럽게 탐색하자 응원하는 도로시*

---

#### 정책 신경망에 소프트맥스를 적용하는 이유 ③: 정책 경사법의 매끄러운 역전파(미분) 가능

정책 경사법은 로그 정책의 기울기 $\nabla_\theta \log \pi_\theta(a \mid s)$ 를 구해 신경망의 매개변수 $\theta$ 를 업데이트합니다.  
만약 행동 선택 과정이 `argmax`처럼 계단 형태로 뚝 끊어져 있다면, 미분값이 0이 되거나 정의되지 않아 오차 역전파가 막혀 버립니다.

소프트맥스는 전체 구간에서 **연속적이고 매끄럽게 미분 가능**한 함수이기 때문에, 역전파 기울기가 막힘없이 신경망 파라미터 $\theta$ 까지 안정적으로 전달되어 정책을 부드럽게 개선할 수 있습니다.

![소프트맥스 곡선 다리를 타고 매끄럽게 흐르는 정책 경사 역전파](./img/ch13_1_03_softmax_reason3_smooth_backprop.png)  
*그림 13-1-13-D 이호진 교수님과 지니 조교가 매끄러운 `Softmax` 크리스탈 다리를 타고 기울기 신호($\nabla \log \pi(a \mid s)$)가 매개변수 톱니바퀴($\theta$)로 막힘없이 역전파되는 원리를 설명하는 장면*

---

#### 코드

```python
from dezero import Model
import dezero.functions as F
import dezero.layers as L

class Policy(Model):
    def __init__(self, action_size):
        super().__init__()
        self.l1 = L.Linear(128)
        self.l2 = L.Linear(action_size)

    def forward(self, x):
        x = F.relu(self.l1(x))
        x = F.softmax(self.l2(x)) # 2개 행동의 합이 1.0이 되는 확률 벡터 반환
        return x


```

---

### 2) 경사 상승법을 딥러닝 손실 함수로 변환하는 비결

딥러닝 프레임워크(DeZero, PyTorch)의 옵티마이저는 손실을 최소화하는 **경사 하강법**만 지원합니다.

![경사 하강 전용 옵티마이저의 고민](./img/ch13_1_03_optimizer_descent_only_puzzle.png)  
*그림 13-1-14 "딥러닝 옵티마이저는 내리막길(경사 하강)만 탈 수 있잖아?" 목적 함수 언덕을 오르고 싶은데 하강 트랙만 있어 당황한 도로시와 지니*

---

해결 방법은 아주 간단합니다. **최대화하고 싶은 식 앞에 마이너스(`-`) 부호만 붙이면 최소화 문제로 바뀝니다.**

예를 들어 점수가 `+10`에서 `+100`으로 커지는 것은, 마이너스를 붙인 값이 `-10`에서 `-100`으로 작아지는 것과 같습니다.  
산봉우리(최댓값)를 위아래로 뒤집어 깊은 골짜기(최솟값)로 만들어 두면, 내리막길만 걷는 경사 하강법 옵티마이저가 알아서 가장 높은 보상을 향해 학습하게 됩니다:

$$
\text{Loss} = - \sum_t G(\tau) \cdot \log \pi_\theta(A_t \mid S_t)
$$

> \[!NOTE\]  
> **대리 손실 함수(Surrogate Loss)란?**  
> 지도학습처럼 '정답과의 오차'를 재는 진짜 손실 함수는 아니지만, **딥러닝 프레임워크의 자동 미분(`backward()`)을 실행했을 때 우리가 원하는 정책 경사($\nabla_\theta J(\theta)$)가 정확히 계산되도록 대신(대리로) 만들어 둔 손실 식**을 말합니다. 그래서 이 `Loss` 값 자체의 크기가 줄어드는지보다, 미분 방향이 맞도록 돕는 도구로 이해하면 됩니다.

![마이너스 부호 거울의 대리 손실 변환](./img/ch13_1_03_minus_sign_surrogate_loss_mirror.png)  
*그림 13-1-15 이호진 교수님이 마이너스(-) 마법 거울을 비추어 우뚝 솟은 산봉우리($J$)를 깊은 골짜기 대리 손실($\text{Loss}$)로 반전시키는 우아한 변환의 지혜*

---

이 `Loss`에 대해 `loss.backward()`를 실행하면, 자동으로 목적 함수 $J(\theta)$ 를 최대화하는 올바른 방향으로 신경망 파라미터가 상승 갱신됩니다!

![loss.backward 버튼으로 실현하는 자동 상승 갱신](./img/ch13_1_03_loss_backward_automatic_ascent.png)  
*그림 13-1-16 초록색 `loss.backward()` 아케이드 버튼을 누르자 황금빛 신호가 신경망을 타고 흐르며 파라미터 톱니바퀴들을 자동으로 상승 최적화하는 쾌감*

---

## 13.1.4 에이전트 구현 및 CartPole 실험

코드실습을 통하여 실험을 해보도록 합니다.

**ch09/simple\_pg.py**  
초기화부분

```python
import numpy as np
import gym
from dezero import optimizers
import dezero.functions as F

class SimplePGAgent:
    def __init__(self):
        self.gamma = 0.98
        self.lr = 0.0002
        self.action_size = 2

        self.memory = []                         # 1 에피소드의 (보상, 행동 확률) 저장소
        self.pi = Policy(self.action_size)       # 정책 신경망
        self.optimizer = optimizers.Adam(self.lr)
        self.optimizer.setup(self.pi)


```

---

행동부분

```python
    def get_action(self, state):
        state = state[np.newaxis, :]
        probs = self.pi(state)[0]                # 행동 확률 벡터 [p0, p1]
        action = np.random.choice(len(probs), p=probs.data) # 확률적 샘플링!
        return action, probs[action]             # 선택한 행동과 그 행동의 Variable 확률 반환

    def add(self, reward, prob):
        self.memory.append((reward, prob))

```

---

갱신부분

```python
    def update(self):
        self.pi.cleargrads()

        # ❶ 궤적 전체의 수익 G(tau)를 역방향으로 누적 계산
        G = 0
        for reward, prob in reversed(self.memory):
            G = reward + self.gamma * G

        # ❷ 식 (13.5)에 따른 대리 손실 함수 계산: Loss = -G * sum(log pi)
        loss = 0
        for reward, prob in self.memory:
            loss += -F.log(prob) * G

        # ❸ 역전파 및 정책 신경망 갱신
        loss.backward()
        self.optimizer.update()
        self.memory.clear() # 에피소드 종료 후 메모리 비우기

```

### CartPole 환경 훈련 결과

이를 이용하여 카트폴을 훈현해 보도록 합니다.

```python
env = gym.make('CartPole-v0', render_mode='rgb_array')
agent = SimplePGAgent()
episodes = 3000
reward_history = []

for episode in range(episodes):
    state, info = env.reset()
    done = False
    total_reward = 0

```

---

```python
    while not done:
        action, prob = agent.get_action(state)
        next_state, reward, terminated, truncated, info = env.step(action)
        done = terminated or truncated

        agent.add(reward, prob)
        state = next_state
        total_reward += reward

    agent.update() # 에피소드 종료 시 1회 일괄 갱신
    reward_history.append(total_reward)


```

---

![그림 13-2](./img/fig_10_2.jpg)  
**그림 13-1-3** 1회 실험에서의 에피소드별 보상 합계 추이. 심한 노이즈 속에서도 점진적인 보상 상승을 보입니다.

---

![그림 13-3](./img/fig_10_3.jpg)  
**그림 13-1-4** 100회 실험을 평균한 결과. 완만한 학습 곡선을 그리지만 3000 에피소드가 지나도 만점(200)에 도달하지 못합니다.

---

### 가장 단순한 정책 경사법의 치명적 약점: "인과율의 무시"

그림 13-1-4를 보면 학습이 너무 느리고 만점에 도달하지 못합니다.

$$
\nabla_\theta J(\theta) \approx \sum_{t=0}^T G(\tau) \cdot \nabla_\theta \log \pi_\theta(A_t \mid S_t)
$$

\[식 13.5\] 단일 궤적 기반 정책 경사 근사

그 이유는 **식 (13.5)에서 에피소드의 모든 스텝에 '전체 총수익 *G*(*τ*)'를 똑같이 곱해버렸기 때문**입니다:

![모든 타임스텝에 동일한 총수익 G(τ)를 일괄 적용하는 비효율](./img/ch13_1_04_uniform_total_return_stamp.png)  
*그림 13-1-16-A 잘한 스텝(`t=0`, `t=1`)과 실수한 스텝(`t=50`, `t=T`)을 가리지 않고 모든 시점에 똑같은 `× G(τ)` 도장을 일괄 찍어 버리는 단순 정책 경사법의 결함을 지니 조교가 도로시에게 짚어 주는 장면*

  

---

  

-   에피소드 초반 0~10스텝에서는 완벽하게 균형을 잡았는데, 100번째 스텝에서 어이없이 실수를 저질러 게임이 끝났다고 해봅시다.
-   이때 초반의 훌륭했던 행동들에게도 후반부 실수 때문에 깎여버린 낮은 총수익 *G*가 일괄 적용되어 억울하게 확률이 깎여버립니다!
-   반대로 초반에 엉뚱한 짓을 저질렀는데 나중에 운 좋게 오래 버텼다면, 초반의 엉터리 행동까지 칭찬을 받는 부조리가 일어납니다.

![인과율 무시의 부조리와 억울한 균형 요정](./img/ch13_1_04_causality_ignored_unfair_blame.png)  
*그림 13-1-17 초반에 완벽한 균형을 잡았던 요정이 마지막 100번째 스텝의 실수 때문에 단체 기합으로 낮은 점수를 받아 눈물짓는 '인과율 무시'의 치명적 한계*

---

과거의 행동이 미래의 보상에만 영향을 미친다는 **인과율(Causality)**을 반영하여 이 모순을 해결하는 진짜 알고리즘, **REINFORCE**를 다음 13.2절에서 완성해 봅시다!

![인과율을 반영한 진짜 REINFORCE 관문](./img/ch13_1_04_reinforce_causality_gateway.png)  
*그림 13-1-18 이호진 교수님이 '13.2 REINFORCE와 인과율' 황금 문을 열어젖히며, 과거 행동은 미래 보상으로만 평가받는 진정한 정책 경사법의 여정을 밝히는 피날레*