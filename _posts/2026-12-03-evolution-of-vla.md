---
title: "About VLA"
date: 2026-12-03 17:00:00 +0900
categories: [Robot Learning, VLA]
tags: [vla, robot-learning, physical-ai, world-action-model, frontier-llm]
description: "VLA의 발전을 다섯 세대로 나누어 살펴보고, World Action Model과 Frontier LLM 이후의 로봇 정책 연구 방향을 정리한다."
math: true
image:
  path: /assets/img/posts/about-vla/wam_motivation.png
  alt: "World Models in Robotics와 World Action Model의 관계"
---

Vision-Language-Action(VLA) 모델은 시각과 언어를 이해하는 모델에서 출발해, 이제는 환경의 미래를 예측하고 여러 정책을 조율하는 방향으로 확장되고 있다. 이 글에서는 VLA의 발전을 다섯 세대로 나누어 살펴보고, World Action Model(WAM)과 Frontier LLM의 등장이 로봇 정책 연구에 어떤 질문을 던지는지 정리한다.

> 이 글의 세대 구분은 공식적인 taxonomy가 아니라 기술적 변곡점을 이해하기 위한 작업 가설이다. 특히 4세대와 5세대의 경계는 아직 형성 중이며 서로 겹칠 수 있다.
{: .prompt-info }

## 한눈에 보는 VLA의 세대 변화

| 세대 | 시기 | 핵심 변화 | 대표 모델 |
| --- | --- | --- | --- |
| 1세대 | 2022–2024 상반기 | Vision-Language 지식을 Robot Action으로 연결 | RT-1, RT-2, RT-X, Octo, OpenVLA |
| 2세대 | 2024 하반기–2025 상반기 | Continuous Action과 Open-World Generalization 강화 | π₀, π₀.₅, GR00T N1/N1.5, Gemini Robotics, SmolVLA, CogACT, RDT-1B, OpenVLA-OFT |
| 3세대 | 2025 하반기–2026 | RL, Embodied Reasoning, Human Video Learning의 결합 | π₀.₆, π\*₀.₆, π₀.₇, Gemini Robotics 1.5/2/2.5, GR00T N1.6/N1.7, MolmoAct |
| 4세대 | 2026– | World Model과 Action Generation의 결합 | DreamZero, Cosmos Policy, Cosmos 3, GE-Act 2.0, GR00T 2 |
| 5세대 | 형성 중 | Frontier Model을 Policy 또는 Orchestrator로 활용 | Astra 기반 Direct, Agentic, Orchestrated Policy |

## 1세대: Generalist Robot Policy

1세대의 목표는 다양한 로봇 작업을 하나의 **generalist policy**로 수행하는 것이었다. RT-1, RT-2, RT-X, Octo, OpenVLA와 같은 모델은 대규모 vision-language knowledge를 실제 robot action과 연결할 수 있음을 보여주었다.

이 시기의 핵심 질문은 비교적 명확했다.

> 서로 다른 작업과 환경에서 수집한 데이터를 하나의 모델에 학습시켜, 새로운 지시와 물체에도 대응할 수 있는가?

VLA라는 연구 영역의 출발점은 바로 이 질문이었다. 다만 action representation과 제어 주기, 정밀 조작 성능은 여전히 개선해야 할 문제로 남았다.

이 흐름은 [RT-1의 multi-task real-world control](https://research.google/blog/rt-1-robotics-transformer-for-real-world-control-at-scale/)에서 시작해, web-scale vision-language knowledge를 action으로 전이한 [RT-2](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)로 확장되었다. 이후 [Octo](https://arxiv.org/abs/2405.12213)와 [OpenVLA](https://arxiv.org/abs/2406.09246)는 generalist robot policy를 공개적으로 재현하고 fine-tuning할 수 있는 기반을 넓혔다.

## 2세대: Continuous Action과 Open-World Generalization

2세대에서는 단순한 action token 예측을 넘어 **continuous action generation**, **action expert**, **action chunking**이 중요해졌다. π₀ 계열을 비롯한 여러 모델은 diffusion 또는 flow matching을 활용해 연속적인 행동 분포를 모델링하고, 긴 horizon의 action chunk를 생성했다.

이 변화는 두 가지 목적을 가진다.

- 로봇의 미세하고 연속적인 움직임을 더 정확하게 생성한다.
- 학습에서 보지 못한 물체, 장면, 지시로 generalization 범위를 넓힌다.

즉 1세대가 “여러 작업을 하나의 정책으로 수행할 수 있는가”를 물었다면, 2세대는 “그 정책이 실제 로봇을 얼마나 정밀하고 안정적으로 움직일 수 있는가”에 더 가까이 다가갔다.

대표적으로 Physical Intelligence의 [π₀](https://www.pi.website/blog/pi0)는 flow 기반 action generation을 generalist policy에 적용했고, [π₀.₅](https://www.pi.website/blog/pi05)는 unseen home에서의 open-world generalization을 주요 과제로 다뤘다. [SmolVLA](https://huggingface.co/blog/smolvla)는 flow-matching action expert와 asynchronous inference를 소형 open-source 모델에 적용한 사례다.

## 3세대: VLA의 탐색 영역 확장

3세대에서는 VLA의 학습 신호와 추론 능력이 확장되었다. 주요 방향은 다음 세 가지다.

- **Reinforcement Learning:** demonstration imitation을 넘어 성공과 실패의 피드백으로 행동을 개선한다.
- **Embodied Reasoning:** 현재 장면을 인식하는 데서 그치지 않고, 작업의 진행 상태와 다음 subtask를 추론한다.
- **Human Video Learning:** robot trajectory만이 아니라 대규모 human video에서 행동과 환경 변화의 구조를 학습한다.

이 시기부터 VLA는 하나의 end-to-end policy를 개선하는 문제를 넘어, reasoning·video understanding·policy learning이 만나는 연구 영역으로 발전하기 시작했다.

이 구분의 근거가 되는 사례로는 RL을 통해 경험에서 학습하도록 확장한 [π\*₀.₆](https://www.pi.website/blog/pistar06), [human video에서 robot task로의 transfer](https://www.pi.website/research/human_to_robot)를 탐색한 Physical Intelligence의 연구, 3D action reasoning을 강조한 [MolmoAct](https://docs.allenai.org/models/molmoact)가 있다. Gemini Robotics 계열의 최신 공식 목록과 역할 구분은 [Google DeepMind의 Robotics 모델 페이지](https://deepmind.google/models/gemini-robotics/)에서 확인할 수 있다.

## 4세대: World Action Model

World Action Model은 환경의 미래 변화에 대한 모델링과 robot action generation을 결합한다. 기존 VLA가 현재 관측에서 적절한 행동을 직접 생성한다면, WAM은 object motion, contact, spatial relationship, physical dynamics와 같은 시간적 정보를 함께 학습하려 한다.

<iframe src="{{ '/assets/img/posts/about-vla/wam_architecture.html' | relative_url }}" title="VLA, Action-conditioned World Model, World Action Model 구조 비교" width="100%" height="620" loading="lazy" scrolling="no" style="border: 0; background: white;"></iframe>

_VLA, action-conditioned world model, joint-prediction WAM의 개념적 차이._

개념적으로 기존 VLA는 다음과 같이 표현할 수 있다.

$$
a_{t:t+H-1} \sim \pi_\theta(\cdot \mid o_t, s_t, l)
$$

현재 observation $o_t$, robot state $s_t$, language instruction $l$을 조건으로 action chunk를 생성한다. 반면 joint-prediction 형태의 WAM은 action과 미래 observation을 함께 모델링한다.

$$
(\hat{o}_{t+1:t+H}, a_{t:t+H-1})
\sim p_\theta(\cdot \mid o_t, s_t, l)
$$

모든 WAM이 추론 시점에 RGB video를 직접 생성하는 것은 아니다. 미래 latent를 예측하거나, future prediction을 학습 단계의 auxiliary objective로만 사용하는 설계도 가능하다. 중요한 차이는 **행동 이후 세계가 어떻게 변할지에 대한 표현을 action generation에 활용한다는 점**이다.

WAM이 주목받는 이유는 다음과 같다.

- **Physical dynamics:** 정적 이미지보다 video가 접촉과 물체 이동의 시간적 구조를 더 풍부하게 제공할 수 있다.
- **Data scalability:** action label이 없는 대규모 video를 robot learning에 활용할 가능성이 있다.
- **Generalization:** 새로운 물체, 환경, embodiment에서 미래 변화에 대한 지식이 정책에 도움을 줄 수 있다.
- **Planning:** 후보 행동의 결과를 예측해 실패를 회피하거나 더 나은 행동을 선택할 수 있다.

![World Models in Robotics와 WAM의 관계]({{ '/assets/img/posts/about-vla/wam_motivation.png' | relative_url }}){: width="1781" height="883" }
_World model 연구 안에서 action-conditioned model, video world model, WAM이 차지하는 관계. 출처: [NVIDIA, The Rise of World-Action Models](https://developer.nvidia.com/blog/?p=117282)._

[DreamZero](https://dreamzero0.github.io/), [Cosmos Policy](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/), [Cosmos 3](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) 등은 video foundation model의 spatiotemporal knowledge를 robot control에 연결하는 서로 다른 접근을 보여준다. 다만 future prediction은 계산량을 늘리고, 잘못된 예측이 행동 오류로 이어질 수 있다는 새로운 위험도 만든다.

## 5세대: Frontier Model은 로봇 정책에서 어떤 역할을 맡아야 하는가

다음 변곡점은 높은 generality를 가진 Frontier Multimodal Model의 등장이다. [Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/)는 별도의 robot policy fine-tuning 없이 범용 모델을 로봇 정책으로 활용하는 세 가지 방식을 비교한다.

- **Direct Policy:** 이미지와 robot state를 입력받아 action을 직접 생성한다.
- **Agentic Policy:** 지속적인 context 안에서 관측, 행동, 계획, 실패 이력을 유지하며 다음 행동을 수정한다.
- **Orchestrated Policy:** 전문 robot policy가 만든 action을 범용 모델이 검토하고 승인·수정·대체한다.

<iframe src="{{ '/assets/img/posts/about-vla/astranomy_architectures.html' | relative_url }}" title="Astranomy의 Direct, Agentic, Orchestrated Policy 구조" width="100%" height="690" loading="lazy" scrolling="no" style="border: 0; background: white;"></iframe>

_Astranomy가 비교한 세 가지 policy 구성. 출처: [NVIDIA Seattle Robotics Lab, Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/)._

이 결과가 곧바로 Frontier Model이 기존 VLA를 대체한다는 뜻은 아니다. Astranomy의 평가는 추론 중 simulation이 정지하는 조건에서 이루어졌으며, 보고된 평균 추론 지연은 real-time control과 거리가 있다. 정밀한 grasping과 placement에서도 여전히 실패한다.

따라서 더 중요한 연구 질문은 “Frontier LLM을 로봇 제어에 사용할 수 있는가?”가 아니라 다음과 같다고 본다.

> **Frontier LLM에 어떤 역할을 부여해야 하는가?**

## 제안: Frontier LLM을 Policy Orchestrator로 사용하기

Frontier LLM이 action을 직접 생성하면 높은 generality를 활용할 수 있지만, 추론 지연과 정밀 제어가 병목이 된다. 대신 고수준 의사결정 계층에는 Frontier LLM을, 하위 action generation 계층에는 서로 다른 특성을 가진 specialist policy들을 배치할 수 있다.

```text
Observation + Task
        │
        ▼
Frontier LLM Orchestrator
  ├─ task decomposition
  ├─ progress monitoring
  └─ expert selection / composition
        │
        ▼
Specialist Policy Mixture
  ├─ fast behavior-cloning policy
  ├─ precise diffusion policy
  ├─ flow-matching policy
  └─ dexterous manipulation policy
        │
        ▼
Robot Action
```

각 expert는 Behavior Cloning, Diffusion, Flow Matching처럼 서로 다른 생성 방식을 사용하거나 speed, accuracy, dexterity 같은 행동 특성에 전문화될 수 있다. Orchestrator는 환경과 작업 진행 상황을 이해하고 각 subtask에 맞는 expert를 선택하거나 여러 expert의 출력을 조합한다.

이 구조가 지향하는 연구 질문은 다음과 같다.

> 하나의 거대한 generalist policy를 직접 학습하는 대신, Frontier LLM의 generality로 기존 specialist의 행동 능력을 동적으로 조합해 generalist robot policy를 만들 수 있는가?

이 접근은 대규모 foundation model을 처음부터 학습하지 않고도 기존 모델의 능력을 활용할 수 있다는 점에서 현실적인 연구 방향이다. 동시에 현재의 dynamic policy composition 연구를 더 높은 수준의 task reasoning과 연결할 수 있다.

## 앞으로의 두 연구 축

2027년의 주요 VLA 연구는 크게 두 방향으로 전개될 가능성이 있다.

### 1. Generality 향상

Orchestrator, 대규모 학습 데이터, 복잡한 motion, skill composition을 통해 더 많은 작업과 환경에 대응하는 방향이다. 이 영역은 데이터와 컴퓨팅 자원이 풍부한 frontier lab이 주도할 가능성이 높다. 제한된 자원으로 연구한다면 새로운 foundation model 자체보다 **기존 모델의 조합, 평가, adaptation**에서 차별점을 찾을 필요가 있다.

### 2. Real-time performance 향상

Action downsampling, inference optimization, action tokenization, model compression을 통해 실제 로봇에 필요한 제어 속도를 확보하는 방향이다. 다만 단순히 inference time을 줄이는 것만으로는 충분한 연구적 novelty를 만들기 어렵다. 속도 향상이 closed-loop 성능, 안전성, task success와 어떻게 연결되는지 함께 보여주어야 한다.

이 축의 구체적인 예로는 [FAST action tokenization](https://www.pi.website/research/fast)과, 높은 모델 지연 아래에서도 연속적인 제어를 유지하려는 [Real-Time Action Chunking](https://www.pi.website/research/real_time_chunking)이 있다.

## Frontier Model을 action model로 사용할 때의 한계

### Real-time control

새로운 action을 생성할 때마다 긴 inference request가 필요하다면 빠른 feedback control을 구현하기 어렵다. 호출 횟수를 줄이기 위해 긴 action horizon을 사용하면, 새로운 관측으로 행동을 수정할 기회가 줄어드는 trade-off가 생긴다.

### Safety와 책임

Robot action은 simulation 안에서 끝나지 않는다. 예측 불가능한 행동이 사람이나 환경에 피해를 주었을 때의 책임, 검증, fail-safe mechanism이 필요하다. 높은 benchmark success rate만으로 실제 환경에서의 상품화 가능성을 판단할 수 없다.

### Dexterous manipulation

정교한 hand, 충분한 dataset, 적절한 benchmark가 부족한 상황에서는 모델 규모만 키워도 새로운 manipulation capability가 자동으로 생기지 않는다. 특히 현재 데이터에 거의 존재하지 않는 복잡한 접촉 작업은 별도의 embodiment와 학습 체계를 요구한다.

### Benchmark의 범위

현재 benchmark가 pick-and-place 중심의 비교적 단순한 작업으로 구성되어 있다면, 높은 성능이 곧 실제 세계의 폭넓은 manipulation 능력을 의미하지는 않는다. Generality를 평가하려면 작업 다양성뿐 아니라 동적 환경, 장기 계획, 정밀 접촉, 실제 하드웨어에서의 robustness를 함께 측정해야 한다.

## 맺음말

VLA의 발전은 단순히 더 큰 end-to-end policy를 만드는 방향으로만 진행되지 않고 있다. World Action Model은 미래 환경에 대한 지식을 action generation에 결합하고, Frontier LLM은 정책 자체 또는 여러 정책을 조율하는 상위 계층으로 등장했다.

내가 특히 주목하는 방향은 **Frontier LLM의 generality와 specialist robot policy의 real-time control 능력을 결합하는 것**이다. Frontier Model의 등장은 기존 VLA 연구의 종말이라기보다 robot control의 진입 장벽을 낮추고, 연구자가 탐색할 수 있는 설계 공간의 상한을 높인 변곡점에 가깝다.

이제 필요한 것은 “더 큰 VLA를 만들 것인가”라는 질문만이 아니다. Frontier Model, World Model, specialist policy를 어떤 계층과 인터페이스로 연결할지, 그리고 그 구조를 어떤 taxonomy와 benchmark로 평가할지를 정의해야 한다.

## 참고 자료

- [Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)
- [DreamZero: World Action Models are Zero-shot Policies](https://dreamzero0.github.io/)
- [Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/)
- [Cosmos 3: Omnimodal World Models for Physical AI](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)
- [Pretrained to Imagine, Fine-Tuned to Act: The Rise of World-Action Models](https://developer.nvidia.com/blog/?p=117282)
- [Beyond VLAs: How World Action Models Reshape Robot Manipulation](https://developer.nvidia.com/blog/beyond-vlas-how-world-action-models-reshape-robot-manipulation/)
