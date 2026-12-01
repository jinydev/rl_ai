---
layout: docs
title: "13.2 REINFORCE"
---

# 13.2 REINFORCE

에피소드 전체의 미래 수익 $G_t$ 를 정책 경사에 반영하여 실용적이고 안정적인 갱신을 가능하게 하는 **REINFORCE(레인포스)** 알고리즘을 공부합니다.

과거의 무관한 보상 노이즈를 인과율(Causality)로 걸러내고, 에이전트의 성공적인 경험 확률을 개선할 수 있는 최적 정책 계산법을 알아 봅니다.

**그림 13-2** 몬테카를로 샘플 에피소드 전체의 반환값을 기반으로 정책 가중치를 직접 업데이트하는 도로시와 지니  
![13.2 REINFORCE](./13_2_REINFORCE.png)

---

**REINFORCE**\[16\]는 13.1절에서 배운 기초 정책 경사법의 약점을 개선한 대표적인 알고리즘입니다.  
에피소드 하나의 경험 전체를 바탕으로 학습하는 **몬테카를로 정책 경사 기법**의 핵심 주자이기도 합니다.

![그림 13-2-0-A: 에피소드 전체 경험으로 정책을 학습하는 몬테카를로 정책 경사 기법 REINFORCE](img/ch13_2_01_mc_episode_policy_upgrade.png)

*그림 13-2-0-A: 에피소드 전체 경험(`S₀ → S₁ → ... → S_T`)으로 정책 다이얼을 개선하는 몬테카를로 정책 경사 기법 REINFORCE를 도로시와 토토에게 소개하는 이호진 교수님*

---

이번 절에서는 먼저 **인과율(Causality)**의 원리를 쉬운 수식으로 정리합니다.  
그다음 앞 절의 코드에서 핵심 몇 줄만 고쳐, 에피소드를 뒤에서부터 거꾸로 계산하는 간결하고 빠른 파이썬 구현을 완성해 봅시다.

![그림 13-2-1: 몬테카를로 정책 경사법의 대표 주자 REINFORCE 알고리즘의 등장](img/ch13_2_01_reinforce_intro_flagship.png)

*그림 13-2-1: 몬테카를로 정책 경사법의 대표 주자 REINFORCE 알고리즘의 등장*

---

#### REINFORCE라는 이름은

'**RE**ward **I**ncrement = **N**onnegative **F**actor × **O**ffset **R**einforcement × **C**haracteristic **E**ligibility'의 머리글자를 따서 지어졌습니다(Ronald J. Williams, 1992).

![그림 13-2-2: Williams(1992)가 명명한 REINFORCE의 어원과 역사적 배경](img/ch13_2_01_williams_1992_acronym_origin.png)

*그림 13-2-2: Williams(1992)가 명명한 REINFORCE의 어원과 역사적 배경*

---

## 13.2.1 REINFORCE 알고리즘의 원리와 인과율(Causality)

앞 절(13.1절)의 내용을 복습해보겠습니다. 

가장 기본적인 정책 경사법은 에피소드 궤적 전체의 누적 할인 수익 *G*(*τ*)를 가중치로 삼아 정책 경사를 추정했습니다.

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^T G(\tau) \nabla_\theta \log \pi_\theta(A_t \mid S_t) \right]
$$

\[식 13.7\] 궤적 전체 반환값 기반 정책 경사

![그림 13-2-3: 13.1절 단순 정책 경사 공식의 반환값 항 G(τ) 재검토](img/ch13_2_01_revisiting_simple_pg_formula.png)

*그림 13-2-3: 13.1절 단순 정책 경사 공식의 반환값 항 G(τ) 재검토*

---

\[식 13.7\]의 $G(\tau)$ 는 에피소드 시작 시점($t=0$)부터 끝 시점($t=T$)까지 얻은 모든 보상의 할인 총합입니다:

$$
G(\tau) = R_0 + \gamma R_1 + \gamma^2 R_2 + \dots + \gamma^T R_T
$$

![그림 13-2-4: 에피소드 전체 보상을 통째로 짊어지는 총반환값 G(τ)의 구조적 비효율](img/ch13_2_01_total_return_heavy_sack.png)

*그림 13-2-4: 에피소드 전체 보상을 통째로 짊어지는 총반환값 G(τ)의 구조적 비효율*

---

\[식 13.7\] 안의 핵심 항인 $G(\tau) \nabla_\theta \log \pi_\theta(A_t \mid S_t)$ 를 돋보기로 찬찬히 들여다봅시다.

겉으로 보기에는 깔끔한 공식 같지만, 이 안에는 학습 속도를 크게 떨어뜨리는 **숨은 낭비와 비효율**이 숨어 있습니다.

![그림 13-2-5-A: 정책 경사 항 G(τ) · ∇ log π(A_t | S_t)에서 G(τ) 항의 숨은 비효율을 돋보기로 짚어내는 지니와 도로시](img/ch13_2_01_inspecting_pg_term_flaw.png)

*그림 13-2-5-A: 정책 경사 항 $G(\tau) \nabla_\theta \log \pi_\theta(A_t \mid S_t)$ 중 $G(\tau)$ 부분에 숨어 있는 비효율을 돋보기로 찾아내는 지니 조교와 도로시*

---

문제는 시점 $t$ 가 언제이든 상관없이 **모든 행동에 똑같은 전체 수익 $G(\tau)$ 를 통째로 곱한다**는 점입니다.

1번째 스텝의 행동이든, 50번째 스텝의 행동이든, 마지막 스텝의 행동이든 전부 **시작부터 끝까지의 총점 $G(\tau)$** 하나로만 똑같이 평가받게 됩니다.

이처럼 시점이 달라져도 가중치가 전혀 바뀌지 않고 고정되어 버리기 때문에, 불필요한 노이즈가 섞이는 통계적 낭비가 발생합니다.

![그림 13-2-5-B: 시점 t=1, t=50, t=T 모두에 똑같은 무거운 총수익 G(τ) 추를 올리는 비효율](img/ch13_2_01_fixed_weight_all_timesteps.png)

*그림 13-2-5-B: 초반(`t = 1`), 중반(`t = 50`), 마지막(`t = T`) 시점을 구분하지 않고 모든 저울에 똑같은 총수익 $G(\tau)$ 추를 올려 평가하는 비효율을 설명하는 이호진 교수님과 토토*

---

### 인과율(Causality): 미래의 보상만이 현재의 행동을 평가할 수 있다

어떤 행동이 좋은 행동인지 나쁜 행동인지는 오직 **그 행동을 취한 직후부터 미래에 걸쳐 얻게 되는 보상의 총합**으로만 평가되어야 합니다. 

이것이 바로 강화학습과 물리 세계의 대원칙인 **인과율(Causality)**입니다.

![그림 13-2-6: 강화학습의 대원칙 인과율(Causality): 오직 미래의 보상만이 현재 행동을 평가한다](img/ch13_2_01_causality_golden_rule.png)

*그림 13-2-6: 강화학습의 대원칙 인과율(Causality): 오직 미래의 보상만이 현재 행동을 평가한다*

---

행동을 취하기 '이전에' 이미 얻었던 과거의 보상($R_0, R_1, \dots, R_{t-1}$)은 시점 $t$ 에서 취한 행동 $A_t$ 의 좋고 나쁨과 아무런 인과적 관련이 없습니다.

![그림 13-2-6-A: 현재 행동 At를 기준으로 과거 보상(R0~Rt-1)은 차단하고 미래 보상(Rt~RT)만 평가에 반영하는 인과율 타임라인](img/ch13_2_01_past_rewards_cut_off_timeline.png)

*그림 13-2-6-A: 현재 행동 $A_t$ 를 경계로 이전의 과거 보상($R_0, R_1, \dots, R_{t-1}$)은 인과 관계가 없음을 차단하고, 이후의 미래 보상($R_t, R_{t+1}, \dots, R_T$)만 앞을 향해 가리키는 도로시와 토토*

---

예를 들어 바둑에서 50수째에 멋진 묘수를 두었는지 여부를 평가할 때, 10수째에 상대 돌을 잡았던 보상은 50수째 묘수의 가치와 아무 상관이 없습니다.

![그림 13-2-7: 바둑의 50수 묘수 평가 시 10수째의 과거 보상이 무관함을 보여주는 비유](img/ch13_2_01_go_board_move50_vs_move10.png)

*그림 13-2-7: 바둑의 50수 묘수 평가 시 10수째의 과거 보상이 무관함을 보여주는 비유*

---

그럼에도 불구하고 \[식 13.7\]처럼 전체 수익 $G(\tau)$ 를 곱해버리면, 시점 $t$ 이전의 무관한 보상들이 거대한 **통계적 노이즈(분산, Variance)** 로 끼어들게 됩니다.

![그림 13-2-7-A: 전체 수익 G(τ)를 곱할 때 과거 보상 노이즈가 섞여 분산(High Variance)이 폭증하는 현상](img/ch13_2_01_past_rewards_variance_noise.png)

*그림 13-2-7-A: 시점 $t$ 이전의 무관한 과거 보상 잡음(`Past Noise`)이 미래 신호(`Future Signal`)에 끼어들어 정책 경사 추정치의 분산(`High Variance`)을 거칠게 흔드는 모습을 관찰하는 지니 조교와 도로시*

---

전체 수익 $G(\tau)$ 를 시점 $t$ 기준으로 **이미 지나간 과거 보상**과 **앞으로 받을 미래 보상**으로 나누어 생각해 봅시다.

이 중 **과거 보상 합($\sum_{k=0}^{t-1} \gamma^k R_k$)과 현재 행동의 로그 정책 기울기($\nabla_\theta \log \pi_\theta(A_t \mid S_t)$)를 곱한 값의 평균(기댓값)**은 수학적으로 정확히 **0**이 됩니다:

$$
\mathbb{E} \left[ \sum_{k=0}^{t-1} \gamma^k R_k \cdot \nabla_\theta \log \pi_\theta(A_t \mid S_t) \right] = 0
$$

즉, 과거 보상은 평균적으로 올바른 학습 방향에 전혀 기여하지 못하면서(기여도 0), 매 에피소드의 흔들림(분산)만 키우는 성분입니다.

![그림 13-2-8: 과거 보상이 정책 경사의 기댓값에 기여하는 바가 정확히 0임을 증명](img/ch13_2_01_past_rewards_expectation_zero.png)

*그림 13-2-8: 과거 보상이 정책 경사의 기댓값에 기여하는 바가 정확히 0임을 증명*

---

#### 왜 과거 보상 항의 평균(기댓값)은 0이 될까요? (수식 유도)

시점 $t$ 에 이미 확정된 과거 보상 합을 고정된 숫자 $C$ 라고 하면, 지금 어떤 행동 $A_t$ 를 고르든 $C$ 는 바뀌지 않는 상수이므로 기댓값 밖으로 빼낼 수 있습니다.

![그림 13-2-8-A: 확정된 과거 보상 상수 C를 기댓값 괄호 E[ ∇ log π ] 바깥으로 꺼내는 과정](img/ch13_2_01_factor_out_constant_c.png)

*그림 13-2-8-A: 이미 확정되어 변하지 않는 과거 보상 상수 `C` 큐브를 도로시가 기댓값 괄호 `E[ ∇ log π ]` 바깥으로 깔끔하게 꺼내어 `C · E[ ∇ log π ]` 형태로 정리하는 과정을 격려하는 이호진 교수님*

---

여기에 로그 미분 공식($\pi_\theta \cdot \nabla_\theta \log \pi_\theta = \nabla_\theta \pi_\theta$)을 적용하면, 모든 행동 확률의 합은 항상 1이므로 상수 1을 미분한 결과가 정확히 0이 됩니다:

$$
C \sum_a \pi_\theta(a \mid S_t) \nabla_\theta \log \pi_\theta(a \mid S_t) = C \cdot \nabla_\theta \left( \sum_a \pi_\theta(a \mid S_t) \right) = C \cdot \nabla_\theta(1) = 0
$$

![그림 13-2-9: 전체 확률 합이 1(상수)이므로 상수의 미분값이 0이 되는 수학적 원리](img/ch13_2_01_sum_of_probs_constant_derivative_zero.png)

*그림 13-2-9: 전체 확률 합이 1(상수)이므로 상수의 미분값이 0이 되는 수학적 원리*

---

#### 직관적 이해: 확률 총합 100%에서의 줄다리기 상쇄

수식을 직관적으로 이해해 봅시다. 전체 행동 확률의 합은 언제나 **100%**로 고정되어 있습니다.  
따라서 왼쪽 행동의 확률을 $+10\%$ 올리면, 반대쪽 행동의 확률은 반드시 $-10\%$ 내려가야 합니다.

![그림 13-2-9-A: 전체 확률 합이 100%로 고정되어 왼쪽이 +10% 오르면 오른쪽이 -10% 내려가는 쌍둥이 실린더 게이지](img/ch13_2_01_prob_sum_100_seesaw.png)

*그림 13-2-9-A: 총합 `Sum = 100%`로 연결된 유리 실린더에서 도로시가 왼쪽 확률을 `+10%`(60%) 올리자 오른쪽 확률이 자동으로 `-10%`(40%) 내려가는 모습을 지켜보는 토토*

---

모든 행동에 똑같은 과거 점수 $C$ 를 곱해 평균을 내면, 올라가는 힘($+10\% \times C$)과 내려가는 힘($-10\% \times C$)이 정확히 맞서 상쇄되므로 **최종 합계가 0**이 됩니다!

![그림 13-2-9-B: 확률 총합 100% 조건에서 +10% × C와 -10% × C가 정확히 상쇄되어 Net = 0이 되는 줄다리기 비유](img/ch13_2_01_tug_of_war_prob_cancellation.png)

*그림 13-2-9-B: 전체 확률 100%(`Total Prob = 100%`) 안에서 도로시(`+10% × C`)와 틴맨(`-10% × C`)이 같은 힘으로 줄다리기를 해 알짜 힘이 `Net = 0`으로 상쇄되는 모습을 지니 심판이 판정하는 장면*

---

#### 1단계: 과거 보상 잡음 도려내기 ($G(\tau) \to G_t$)

앞서 증명했듯, 시점 $t$ 이전의 과거 보상은 **평균 기여도가 0**이면서 학습을 흔드는 잡음(분산)만 키웁니다.

따라서 전체 수익 $G(\tau)$ 에서 쓸모없는 과거 보상을 과감히 잘라내고, **행동 $A_t$ 이후에 얻은 미래 보상만의 합 $G_t$**로 바꾸어도 올바른 학습 방향(기댓값)은 조금도 변하지 않습니다.

![그림 13-2-10-A: 전체 수익 G(τ)에서 과거 보상 잡음을 잘라내고 미래 수익 Gt만 남기는 과정](img/ch13_2_01_trim_past_g_tau_to_gt.png)

*그림 13-2-10-A: 도로시가 황금 가위로 쓸모없는 과거 잡음(`Past Noise (0)`)을 잘라내고 깨끗한 미래 보상 막대(`Future Gt`)만 남기는 모습을 반기는 토토*

---

#### 2단계: 정통 REINFORCE 공식의 완성 (\[식 13.8\])

이렇게 앞 절의 공식 \[식 13.7\]에서 가중치 자리만 $G(\tau) \to G_t$ 로 교체한 식이 바로 **REINFORCE 알고리즘**입니다:

$$
\nabla_\theta J(\theta) = \mathbb{E}_{\tau \sim \pi_\theta} \left[ \sum_{t=0}^T G_t \nabla_\theta \log \pi_\theta(A_t \mid S_t) \right]
$$

\[식 13.8\] REINFORCE 알고리즘 (인과율 기반 정책 경사 정리)

기호 하나($G(\tau) \to G_t$)만 바뀐 것처럼 보이지만, 이제 매 시점 $t$ 의 행동은 **오직 그 행동 이후에 벌어질 결과($G_t$)**로만 공정하게 평가받게 됩니다!

![그림 13-2-10-B: 단순 정책 경사식의 G(τ)를 미래 수익 Gt로 교체해 완성하는 REINFORCE 공식](img/ch13_2_01_reinforce_swap_gtau_to_gt_formula.png)

*그림 13-2-10-B: 이호진 교수님과 지니 조교가 칠판에서 기존 공식의 $G(\tau)$ 를 미래 수익 $G_t$ 로 교체해 인과율이 적용된 `REINFORCE` 공식(\[식 13.8\])을 완성하는 장면*

---

여기서 미래 누적 할인 수익 $G_t$ 는 다음과 같이 정의됩니다:

$$
G_t = \sum_{k=t}^T \gamma^{k-t} R_k = R_t + \gamma R_{t+1} + \gamma^2 R_{t+2} + \dots + \gamma^{T-t} R_T
$$

![그림 13-2-11: 현재 시점 t 이후의 미래 보상들로만 구성되는 할인 반환값 G_t 타임라인](img/ch13_2_01_future_return_gt_timeline.png)

*그림 13-2-11: 현재 시점 t 이후의 미래 보상들로만 구성되는 할인 반환값 G\_t 타임라인*

---

이처럼 가중치를 $G_t$ 로 변경하면, 시점 $t$ 이전의 노이즈가 완벽히 소거되어 추정량의 편향(Bias)은 0을 유지하면서 분산(Variance)을 획기적으로 낮출 수 있습니다.

![그림 13-2-12: 과거 보상 노이즈가 제거되어 편향은 0을 유지하며 분산이 비약적으로 감소하는 효과](img/ch13_2_01_variance_reduction_noise_cleared.png)

*그림 13-2-12: 과거 보상 노이즈가 제거되어 편향은 0을 유지하며 분산이 비약적으로 감소하는 효과*

---

#### 편향-분산 트레이드오프 관점:

식 13.7의 단순 정책 경사와 식 13.8의 REINFORCE는 샘플 수가 무한대로 가면 모두 참된 정책 경사 $\nabla_\theta J(\theta)$ 에 동일하게 수렴합니다.

즉 두 식 모두 '불편 추정량(Unbiased Estimator)'입니다. 

그러나 샘플이 유한한 실제 학습 환경에서 REINFORCE의 분산이 압도적으로 작기 때문에, 훨씬 적은 에피소드로도 빠르고 안정적인 최적 정책 수렴이 가능해집니다.

![그림 13-2-13: 편향-분산 트레이드오프 저울: 동일한 불편 추정량이면서 분산이 압도적으로 작은 REINFORCE](img/ch13_2_01_bias_variance_tradeoff_scale.png)

*그림 13-2-13: 편향-분산 트레이드오프 저울: 동일한 불편 추정량이면서 분산이 압도적으로 작은 REINFORCE*

---

## 13.2.2 REINFORCE 알고리즘 구현

REINFORCE의 파이썬 구현은 13.1절의 `simple_pg.py`와 구조적으로 거의 동일합니다.

  

단 하나의 결정적인 차이는 에피소드가 끝난 후 호출되는 `Agent` 클래스의 `update()` 메서드에서 수익 $G_t$ 를 계산하는 방식입니다.

![그림 13-2-14: Agent 클래스의 update() 메서드 내 반환값 계산 로직 업그레이드 준비](img/ch13_2_02_python_code_upgrade_prep.png)

*그림 13-2-14: Agent 클래스의 update() 메서드 내 반환값 계산 로직 업그레이드 준비*

---

### 에피소드 역방향 순회(Backward Traversal) 기법

시점 $t=0$ 부터 $T$ 까지 정방향으로 매 시점마다 $G_t = \sum_{k=t}^T \gamma^{k-t} R_k$ 를 일일이 계산하면 $\mathcal{O}(T^2)$ 의 시간 복잡도가 소요됩니다.

![그림 13-2-15: 매 시점 정방향 계산 시 발생하는 O(T^2) 시간 복잡도의 비효율](img/ch13_2_02_forward_quadratic_slowness.png)

*그림 13-2-15: 매 시점 정방향 계산 시 발생하는 O(T^2) 시간 복잡도의 비효율*

---

하지만 에피소드의 마지막 시점 $T$ 부터 시작점 0까지 **역방향(reversed)** 으로 거꾸로 거슬러 올라가면 다음의 벨만 점화 관계식을 활용하여 단 $\mathcal{O}(T)$ 만에 모든 시점의 $G_t$ 를 완벽하게 계산할 수 있습니다:

$$
\begin{aligned}
G_T &= R_T \\
G_t &= R_t + \gamma G_{t+1}
\end{aligned}
$$

![그림 13-2-16: 벨만 점화식 G_t = R_t + γ G_{t+1} 을 활용한 역방향 O(T) 초고속 누적](img/ch13_2_02_backward_bellman_recurrence_fast.png)

*그림 13-2-16: 벨만 점화식 G\_t = R\_t + γ G\_{t+1} 을 활용한 역방향 O(T) 초고속 누적*

---

코드를 살펴 봅니다.

**ch09/reinforce.py**

정책 네트워크

```python
import numpy as np
import gym
from dezero import Model
from dezero import optimizers
import dezero.functions as F
import dezero.layers as L

class PolicyNet(Model):
    def __init__(self, action_size=2):
        super().__init__()
        self.l1 = L.Linear(128)
        self.l2 = L.Linear(action_size)

    def forward(self, x):
        x = F.relu(self.l1(x))
        x = F.softmax(self.l2(x))
        return x
```

---

에이젼트 클래스

```python
class Agent:
    def __init__(self):
        self.gamma = 0.98
        self.lr = 0.0002
        self.pi = PolicyNet()
        self.optimizer = optimizers.Adam(self.lr).setup(self.pi)
        self.memory = []
```

---
행동 파트

```python
    def get_action(self, state):
        state = state[np.newaxis, :]
        probs = self.pi(state)
        probs = probs[0]
        action = np.random.choice(len(probs), p=probs.data)
        return action, probs[action]

    def add(self, reward, prob):
        data = (reward, prob)
        self.memory.append(data)
```

---
갱신 파트

```python
    def update(self):
        self.pi.cleargrads()

        G, loss = 0, 0
        # 에피소드 메모리를 뒤쪽부터 거꾸로 순회하며 미래 수익 G_t를 효율적으로 누적
        for reward, prob in reversed(self.memory):
            G = reward + self.gamma * G             # G_t = R_t + gamma * G_{t+1}
            loss += -F.log(prob) * G                 # 대리 손실(Surrogate Loss) 누적

        loss.backward()                              # 역전파로 정책 신경망 그래디언트 계산
        self.optimizer.update()                      # Adam 옵티마이저로 가중치 갱신
        self.memory = []                             # 다음 에피소드를 위해 메모리 초기화
```

---

### 코드 핵심 라인 분석

코드를 한 줄씩 나누어 내용과 의미를 상세히 살펴보겠습니다.

#### 1) 에피소드 역방향 순회: `for reward, prob in reversed(self.memory):`

-   **코드 내용**: `self.memory`에는 에피소드 동안 각 타임스텝에서 받은 보상(`reward`)과 그 행동을 선택했던 DeZero 변수 형태의 확률(`prob`)이 순서대로 저장되어 있습니다.
-   **강화학습 의미**: `reversed()`로 마지막 시점부터 거꾸로 순회해야 이후의 미래 보상을 한 번의 루프($\mathcal{O}(T)$)만으로 효율적으로 누적할 수 있습니다.

![그림 13-2-17: 파이썬 reversed(self.memory)를 통한 에피소드 역방향 순회 실행 과정](img/ch13_2_02_reversed_memory_backward_loop.png)

*그림 13-2-17: 파이썬 reversed(self.memory)를 통한 에피소드 역방향 순회 실행 과정*

---

#### 2) 한 줄 점화식으로 미래 수익 계산: `G = reward + self.gamma * G`

-   **코드 내용**: 직전(시간상 바로 다음) 스텝의 수익 `G`에 할인율 `self.gamma`를 곱하고, 현재 스텝의 보상 `reward`를 더해 `G`를 덮어씁니다.
-   **강화학습 의미**: 벨만 점화식 $G_t = R_t + \gamma G_{t+1}$ 을 단 한 줄로 구현한 것으로, 과거 보상은 배제하고 오직 현재 시점 이후의 미래 누적 할인 수익 $G_t$ 만을 정확히 계산합니다.

![그림 13-2-18: 단 한 줄의 코드로 우아하게 구현된 점화식 G = reward + self.gamma * G](img/ch13_2_02_one_line_recurrence_magic.png)

*그림 13-2-18: 단 한 줄의 코드로 우아하게 구현된 점화식 G = reward + self.gamma \* G*

---

#### 3) 대리 손실 함수 누적: `loss += -F.log(prob) * G`

-   **코드 내용**: DeZero 함수 `F.log(prob)`로 $\log \pi_\theta(A_t \mid S_t)$ 를 구하고, 방금 계산한 미래 수익 `G`를 곱한 뒤 마이너스(`-`) 부호를 붙여 `loss`에 더합니다.
-   **강화학습 의미**: 이 대리 손실(Surrogate Loss)을 경사 하강법으로 최소화하는 것은 REINFORCE 목적 함수 $J(\theta)$ 를 경사 상승법으로 최대화하는 것과 완벽히 같습니다.

![그림 13-2-19: 미래 수익 G를 가중치로 곱하여 누적하는 대리 손실(Surrogate Loss) 메커니즘](img/ch13_2_02_surrogate_loss_accumulator.png)

*그림 13-2-19: 미래 수익 G를 가중치로 곱하여 누적하는 대리 손실(Surrogate Loss) 메커니즘*

---

#### 4) 일괄 역전파와 정책 가중치 갱신: `loss.backward()` & `self.optimizer.update()`

-   **코드 내용**: 에피소드 전체 시점이 합산된 `loss`에 `backward()`를 실행하고, Adam 옵티마이저의 `update()`를 호출한 뒤 메모리를 초기화합니다.
-   **강화학습 의미**: DeZero 계산 그래프를 따라 모든 시점의 정책 경사($\nabla_\theta J(\theta)$)가 한 번에 역전파되어, 정책 신경망 파라미터 $\theta$ 가 높은 미래 수익을 낸 행동 쪽으로 일괄 갱신됩니다.

![그림 13-2-20: 에피소드 단위 그래디언트 일괄 역전파(loss.backward()) 및 신경망 가중치 갱신](img/ch13_2_02_batch_backprop_weight_update.png)

*그림 13-2-20: 에피소드 단위 그래디언트 일괄 역전파(loss.backward()) 및 신경망 가중치 갱신*

---

## 13.2.3 CartPole 실험 및 성능 비교

REINFORCE 알고리즘을 CartPole 환경에서 1,000 에피소드 동안 학습시킨 결과입니다.

**그림 13-4** 에피소드별 보상 합계 추이(왼쪽은 1회 실행 시, 오른쪽은 100회 실행 평균)  
![그림 13-4](./img/fig_10_4.jpg)

---

### 실험 결과 분석

#### 학습 속도와 수렴성의 비약적 향상:
-   13.1절의 단순 정책 경사법이 1,000 에피소드가 지나도록 목표치 200점에 불안정하게 도달했던 반면, REINFORCE는 약 300~400 에피소드 부근에서 이미 목표 상한치인 **200점(최장 시간 균형 유지)**에 견고하게 도달합니다.

![그림 13-2-21: CartPole 환경에서 350 에피소드 만에 최고 상한 점수 200점에 도달하는 빠른 수렴성](img/ch13_2_03_cartpole_200_rapid_convergence.png)

*그림 13-2-21: CartPole 환경에서 350 에피소드 만에 최고 상한 점수 200점에 도달하는 빠른 수렴성*

---

#### 분산 감소의 시각적 증명:

-   100회 실행 평균 곡선(오른쪽 그래프)을 보면, 과거 보상 노이즈가 제거됨에 따라 학습 곡선이 훨씬 매끄럽고 안정적인 우상향 궤적을 그리는 것을 확인할 수 있습니다.

![그림 13-2-22: 과거 보상 노이즈 제거로 인한 안정적이고 매끄러운 100회 평균 학습 곡선 비교](img/ch13_2_03_smooth_learning_curve_variance_drop.png)

*그림 13-2-22: 과거 보상 노이즈 제거로 인한 안정적이고 매끄러운 100회 평균 학습 곡선 비교*

---

### 한계점

하지만 REINFORCE도 여전히 몬테카를로 방식 특유의 한계(에피소드가 끝날 때까지 기다려야 하는 지연 갱신, 긴 에피소드에서의 누적 분산)를 가지고 있습니다.

![그림 13-2-22-A: REINFORCE의 두 가지 몬테카를로 한계인 지연 갱신(Delayed Update)과 긴 에피소드 누적 분산(High Variance)](img/ch13_2_03_reinforce_mc_two_limits.png)

*그림 13-2-22-A: 에피소드 종료를 모래시계 앞에서 기다리는 지연 갱신(`Delayed Update`, 틴맨)과 길게 쌓여 위태롭게 흔들리는 누적 분산(`High Variance`, 도로시)이라는 REINFORCE의 두 가지 한계를 기록하는 지니 조교*


---
#### 다음 절에서는 
이 분산을 한 번 더 극적으로 깎아내는 **베이스라인(Baseline)** 기법을 도입해 보겠습니다!

![그림 13-2-23: 분산을 한 단계 더 극적으로 줄이기 위한 다음 단계: 13.3절 베이스라인(Baseline) 도약](img/ch13_2_03_next_step_baseline_springboard.png)

*그림 13-2-23: 분산을 한 단계 더 극적으로 줄이기 위한 다음 단계: 13.3절 베이스라인(Baseline) 도약*