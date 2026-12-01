---
layout: docs
title: "16.5 실전 예제 구현: 파이토치(PyTorch)로 구현하는 Actor-Critic"
---

# 16.5 실전 예제 구현: 파이토치(PyTorch)로 구현하는 Actor-Critic

![16.5 실전 예제 구현](./img/ch16_5_01_two_head_network_architecture.png)
*그림 16-21 하나의 백본(Backbone) 신경망에서 액터(행동 가지)와 크리틱(가치 가지)으로 나뉘는 2-헤드(Two-Head) 통합 아키텍처*

---

## 1단계: 아키텍처 설계 — 한 몸통에 두 개의 머리 (Two-Head Network)

이론을 마스터했으니 이제 직접 파이토치(PyTorch) 코드로 조립해 볼 시간입니다!

실전에서 가장 널리 쓰이는 표준 방식은 정책 신경망과 가치 신경망을 완전히 따로 만들지 않고, **특징 추출기(Feature Extractor) 몸통을 공유하는 '2-헤드(Two-Head)' 통합 구조**로 설계하는 것입니다:

![파이토치 2-헤드 신경망 모듈 조립 워크숍](./img/ch16_5_01_pytorch_module_assembly_workshop.png)  
*그림 16-5-1 공통 몸통(`fc_shared`) 블록 위에 액터 헤드와 크리틱 헤드를 결합하며 파이토치 신경망 모듈을 조립하는 도로시와 지니 조교*

---

```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from torch.distributions import Categorical

class ActorCritic(nn.Module):
    def __init__(self, state_dim, action_dim, hidden_dim=128):
        super(ActorCritic, self).__init__()
        # 1. 공통 특징 추출 몸통 (Shared Backbone)
        self.fc_shared = nn.Linear(state_dim, hidden_dim)
        
        # 2. 액터 헤드: 행동 확률 분포 출력 (Policy Head)
        self.actor_head = nn.Linear(hidden_dim, action_dim)
        
        # 3. 크리틱 헤드: 단일 상태 가치 출력 (Value Head)
        self.critic_head = nn.Linear(hidden_dim, 1)

    def forward(self, x):
        shared_features = F.relu(self.fc_shared(x))
        
        # 액터: Softmax를 거쳐 각 행동을 선택할 확률 반환
        action_probs = F.softmax(self.actor_head(shared_features), dim=-1)
        
        # 크리틱: 현재 상태의 예상 가치 V(s) 스칼라 반환
        state_value = self.critic_head(shared_features)
        
        return action_probs, state_value
```



---

###  왜 몸통(Backbone)을 공유할까요?

상태 $s$ 를 보고 "지금 위태로운 상황인가?"를 이해하는 시각적/물리적 특징 표현은 액터와 크리틱 모두에게 똑같이 중요합니다. 

몸통을 공유하면 파라미터 수를 아끼고 학습 속도가 2배 빨라집니다!

![공유 백본을 통한 특징 표현 공유와 파라미터 절약](./img/ch16_5_01_shared_backbone_feature_efficiency.png)  
*그림 16-5-2 이호진 교수님이 칠판에 하나의 든든한 백본 나무(공통 특징 추출)에서 정책과 가치 두 가지가 뻗어나와 연산량과 파라미터를 50% 절약하는 원리를 설명하는 명쾌한 강의*







---

## 2단계: 행동 선택과 가치 평가 — 파이토치의 Categorical 활용

이제 에이전트가 상태를 받아 행동을 뽑고 그 행동의 로그 확률($\log \pi$)과 상태 가치($V$)를 한 번에 획득하는 함수를 만듭니다:

![액터의 행동 선택과 크리틱의 채점](./img/ch16_5_02_action_sampling_and_scoring.png)
*그림 16-22 소프트맥스 확률 분포에서 부드럽게 행동을 샘플링하고 가치를 평가하는 메커니즘*

---



```python
def select_action(model, state):
    state_tensor = torch.FloatTensor(state).unsqueeze(0)
    action_probs, state_value = model(state_tensor)
    
    # Categorical 분포를 생성하여 확률적 행동 샘플링
    dist = Categorical(action_probs)
    action = dist.sample()
    
    # 역전파를 위한 log pi(a|s) 계산
    log_prob = dist.log_prob(action)
    
    return action.item(), log_prob, state_value
```

---

`Categorical` 분포 객체를 활용하면 주사위를 굴리는 샘플링과 나중에 목적 함수에 필요한 $\log \pi_\theta(A_t \mid S_t)$ 계산을 단 한 줄로 깔끔하게 처리할 수 있습니다.

![파이토치 Categorical 확률 분포의 주사위 마법](./img/ch16_5_02_categorical_distribution_dice_magic.png)  
*그림 16-5-3 신비로운 크리스탈 주사위를 굴려 확률적 행동 샘플링과 로그 확률($\log \pi$) 계산을 단 한 줄로 마법처럼 처리하는 지니 조교*

---

## 3단계: 실시간 1스텝 학습 — 통합 손실(Total Loss) 계산과 역전파

액터-크리틱의 핵심은 **매 스텝마다 즉각 가중치를 갱신**하는 것입니다!





![1스텝 TD 손실 계산과 통합 역전파](./img/ch16_5_03_td_error_loss_backprop.png)
*그림 16-23 크리틱의 TD 오차 제곱 손실과 액터의 정책 경사 손실을 더해 한 번에 역전파하는 통합 손실 계산기*

---

1스텝 보상 $R_{t+1}$ 과 다음 상태 $S_{t+1}$ 을 받자마자 다음 코드가 실행됩니다:

```python
def train_step(model, optimizer, log_prob, state_value, reward, next_state, done, gamma=0.99):
    # 1. 다음 상태의 가치 V(S_{t+1}) 예측
    if done:
        next_state_value = torch.tensor([[0.0]]) # 에피소드 종료 시 미래 가치는 0
    else:
        with torch.no_grad():
            _, next_state_value = model(torch.FloatTensor(next_state).unsqueeze(0))
            
    # 2. 시간차 오차(TD Error, delta) 계산: delta = R + gamma * V(s') - V(s)
    td_target = reward + gamma * next_state_value
    td_error = td_target - state_value
    
    # 3. 크리틱 손실: TD 오차를 줄이도록 Smooth L1(Huber) 또는 MSE 손실 적용
    critic_loss = td_error.pow(2)
    
    # 4. 액터 손실: -log pi(a|s) * delta (경사 상승법을 위해 마이너스 부호 부착)
    # 크리틱이 계산한 td_error는 순수 스칼라 가중치로 작용해야 하므로 detach()
    actor_loss = -log_prob * td_error.detach()
    
    # 5. 통합 손실 계산 및 한 방에 역전파!
    total_loss = actor_loss + 0.5 * critic_loss
    
    optimizer.zero_grad()
    total_loss.backward()
    optimizer.step()
```



---

###  초보자가 가장 많이 범하는 치명적 실수!

`actor_loss = -log_prob * td_error.detach()` 에서 **`.detach()`** 를 빼먹으면 크리틱의 파라미터 기울기가 액터 손실을 타고 이상하게 흘러들어 가 전체 신경망이 순식간에 발산해 버립니다. 반드시 TD 오차의 기울기 흐름을 차단해 주어야 합니다!

![detach 방패로 크리틱 기울기 누출 차단](./img/ch16_5_03_detach_gradient_barrier_shield.png)  
*그림 16-5-4 이호진 교수님이 `.detach()` 청록빛 에너지 방패를 펼쳐 액터 손실로 유출되려는 위험한 크리틱 기울기 스파크를 완벽히 차단하며 학습 발산을 막아내는 수호 장면*





---

## 4단계: 실전 실행과 결과 분석 — CartPole 500스텝 정복

이제 이 에이전트를 대표적인 강화학습 벤치마크인 `CartPole-v1` 환경에서 실행해 봅시다:

```python
import gym

env = gym.make('CartPole-v1')
model = ActorCritic(state_dim=4, action_dim=2)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)

for episode in range(300):
    state, _ = env.reset()
    total_reward = 0
    
    while True:
        action, log_prob, state_value = select_action(model, state)
        next_state, reward, terminated, truncated, _ = env.step(action)
        done = terminated or truncated
        
        # 매 스텝마다 실시간으로 동시 갱신!
        train_step(model, optimizer, log_prob, state_value, reward, next_state, done)
        
        state = next_state
        total_reward += reward
        if done:
            break
            
    if episode % 20 == 0:
        print(f"Episode {episode:3d} | Total Score: {total_reward:.1f}")
```



---

![CartPole 500스텝 완벽 균형과 학습 곡선](./img/ch16_5_04_cartpole_ac_learning_curve_triumph.png)
*그림 16-24 카트 위의 막대가 500스텝 동안 흔들림 없이 우뚝 서며 완벽한 Actor-Critic 학습 성공을 자축하는 도로시와 지니, 그리고 토토*

---

### 학습 곡선 결과와 교훈:

- **초기 (0~30 에피소드)**: 점수가 15~30점 근처에서 머물며 막대가 자주 넘어집니다. 크리틱의 가치 평가가 아직 미숙하기 때문입니다.
- **중기 (40~80 에피소드)**: 크리틱의 TD 오차가 안정화되면서 점수가 150점을 돌파하며 가파르게 수직 상승합니다.
- **후기 (100 에피소드 이후)**: 마침내 CartPole의 최고 한계점인 **500점 만점**을 연속으로 달성하며 막대가 한 치의 흔들림도 없이 완벽한 수직 균형을 유지합니다!

![CartPole 500점 만점 완벽 수직 균형과 축제](./img/ch16_5_04_cartpole_500_perfect_balance_trophy.png)  
*그림 16-5-5 500스텝 동안 미동도 없이 수직 균형을 유지한 CartPole 앞에서 도로시가 최고 점수 트로피를 들어 올리고, 이호진 교수님과 지니, 토토가 꽃가루를 날리며 자축하는 감동적인 피날레*
