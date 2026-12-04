---
title: "About VLA"
date: 2026-12-03 17:00:00 +0900
categories: [Robot Learning, VLA]
tags: [vla, robot-learning, physical-ai, world-action-model, frontier-llm]
description: "My view of how Vision-Language-Action models evolved, why World Action Models matter, and where frontier models might fit into robot control."
math: true
image:
  path: /assets/img/posts/about-vla/wam_motivation.png
  alt: "The relationship between world models and World Action Models in robotics"
---

Every time I think I have a clean picture of Vision-Language-Action models, the field shifts again. A few years ago, the recipe looked relatively simple: take a vision-language model, connect it to robot actions, and scale the data. That picture no longer feels complete. Today, the conversation includes continuous action generation, reinforcement learning, human video, world models, persistent agents, and frontier multimodal models acting as robot policies.

This post is my attempt to organize that progression. I loosely divide it into five generations, but I do not see this as an official taxonomy. The boundaries overlap, and I will probably revise them as the field changes. It is simply the map that currently helps me think.

## When the VLA idea became real

The first generation was about turning broad vision-language knowledge into robot behavior. Models such as RT-1, RT-2, RT-X, Octo, and OpenVLA made the idea of a generalist robot policy feel concrete rather than speculative.

[RT-1](https://research.google/blog/rt-1-robotics-transformer-for-real-world-control-at-scale/) showed that one transformer could absorb a large and varied collection of real robot trajectories. [RT-2](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/) pushed the idea further by transferring web-scale visual and semantic knowledge into robotic control. [Octo](https://arxiv.org/abs/2405.12213) and [OpenVLA](https://arxiv.org/abs/2406.09246) then made generalist policies much more accessible to researchers who wanted to reproduce, fine-tune, and extend them.

What I find important about this period is not that these policies solved general-purpose robotics. They clearly did not. The real achievement was establishing a useful recipe: diverse robot data and pretrained vision-language representations could live inside a single policy. Once that recipe worked, the bottleneck moved from *whether* a generalist policy was possible to how well it could actually move a robot.

## When action stopped being an afterthought

The next wave made the action side of VLA much more interesting. Predicting robot commands is not the same as predicting words. Actions are continuous, time-sensitive, embodiment-dependent, and unforgiving when a small error compounds over a long horizon.

This is why continuous action generation, action experts, and action chunking became central. Physical Intelligence's [π₀](https://www.pi.website/blog/pi0) used a flow-based action model inside a generalist policy, while [π₀.₅](https://www.pi.website/blog/pi05) focused more directly on open-world generalization in unseen homes. [SmolVLA](https://huggingface.co/blog/smolvla) showed a similar direction at a much smaller scale, combining a compact VLM, a flow-matching action expert, and asynchronous inference.

I see this generation as the point where VLA research stopped treating the action decoder as a small attachment to a large VLM. The policy had to produce smooth and precise motion, recover from fresh observations, and still run quickly enough to be useful. Those constraints began shaping the entire architecture.

## Learning from more than robot demonstrations

By late 2025, imitation learning from robot demonstrations no longer looked like the only path forward. The field started pulling useful supervision from reinforcement learning, execution history, reasoning traces, and human video.

The examples that stand out to me are [π\*₀.₆](https://www.pi.website/blog/pistar06), which improves a generalist policy through reinforcement learning, and Physical Intelligence's work on [human-to-robot transfer](https://www.pi.website/research/human_to_robot). The latter is especially interesting because human video is abundant while robot trajectories are expensive. If larger robotic foundation models become better at absorbing human demonstrations without elaborate alignment pipelines, the data story for robot learning changes significantly.

[MolmoAct](https://docs.allenai.org/models/molmoact) and the evolving [Gemini Robotics family](https://deepmind.google/models/gemini-robotics/) also reflect a broader shift toward embodied reasoning. A policy is no longer expected to look at one frame and blindly emit motion. It increasingly needs to understand task progress, remember what it already tried, and choose the next useful subtask.

This is where the boundary between a robot policy and an embodied agent starts to blur. I think that boundary will become even less useful over time.

## Why World Action Models caught my attention

World Action Models are the part of the current landscape that I find most compelling. A conventional VLA can map the current observation, robot state, and instruction directly to an action chunk:

$$
a_{t:t+H-1} \sim \pi_\theta(\cdot \mid o_t, s_t, l)
$$

A representative WAM instead learns to connect an action with how the world may change:

$$
(\hat{o}_{t+1:t+H}, a_{t:t+H-1})
\sim p_\theta(\cdot \mid o_t, s_t, l)
$$

<iframe src="{{ '/assets/img/posts/about-vla/wam_architecture.html' | relative_url }}" title="A comparison of VLA, action-conditioned world models, and World Action Models" width="100%" height="620" loading="lazy" scrolling="no" style="display: block; width: 100%; max-width: 100%; border: 0; background: white; overflow: hidden;"></iframe>

_A simple way to distinguish direct action prediction, action-conditioned world models, and joint-prediction WAMs._

I do not think the important distinction is whether a model literally renders an RGB video during inference. Some models predict future latent states, and others use future prediction only as an auxiliary training signal. What matters to me is that the policy learns a representation of consequences: contact, object motion, spatial relationships, and the likely result of an action.

![The relationship between world models and WAMs](/assets/img/posts/about-vla/wam_motivation.png){: width="1781" height="883" }
_How I place WAMs within the broader world-model landscape. Source: [NVIDIA, The Rise of World-Action Models](https://developer.nvidia.com/blog/?p=117282)._

[DreamZero](https://dreamzero0.github.io/), [Cosmos Policy](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/), and [Cosmos 3](https://research.nvidia.com/labs/cosmos-lab/cosmos3/) explore different ways to connect video or world-model priors with robot action. I am drawn to this direction because action-free video is far easier to scale than labeled robot trajectories. At the same time, I do not want to overstate the promise. A plausible future prediction is not necessarily a physically correct one, and adding a generative model can make an already expensive control stack even slower.

## Astra made the taxonomy messy

The arrival of frontier multimodal models has made the taxonomy much messier. [Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/) is a striking example because it tests a frontier model as a native robot policy without conventional robot-policy fine-tuning.

It compares three setups:

- In the **Direct Policy**, Astra receives images and robot state and produces actions itself.
- In the **Agentic Policy**, a persistent context retains observations, plans, actions, and execution feedback.
- In the **Orchestrated Policy**, a specialized Cosmos policy proposes actions and Astra reviews, edits, or replaces them.

<iframe src="{{ '/assets/img/posts/about-vla/astranomy_architectures.html' | relative_url }}" title="Direct, Agentic, and Orchestrated policy architectures in Astranomy" width="100%" height="690" loading="lazy" scrolling="no" style="display: block; width: 100%; max-width: 100%; border: 0; background: white; overflow: hidden;"></iframe>

_The three policy configurations studied in [Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/)._

The results are impressive, but they do not convince me that a frontier model should replace a real-time robot policy. The simulator pauses during inference, the latency is far from a normal control loop, and precise grasping and placement remain difficult. To me, the most valuable result is more subtle: a general multimodal model already understands enough geometry, task semantics, and execution history to participate meaningfully in robot control.

That changes the role I want to give the model. I am less interested in using a frontier LLM as a giant action decoder. I am much more interested in using it as an orchestrator.

## My current bet: orchestrate specialists instead of replacing them

A frontier model is good at interpreting an unfamiliar task, decomposing it, tracking progress, and adapting a plan. A specialized robot policy is good at producing fast, stable motion on a particular embodiment. Trying to force one model to be best at both feels unnecessarily expensive.

The architecture I have in mind looks roughly like this:

```text
Observation + Task
        │
        ▼
Frontier Model Orchestrator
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

The experts do not have to differ only by architecture. One might be optimized for speed, another for precision, and another for contact-rich manipulation. The orchestrator can select an expert for each subtask, combine their outputs, or intervene only when the current policy stops making progress.

This direction also fits the reality of doing research without frontier-lab resources. Training a new foundation model from scratch is usually out of reach. Studying how existing policies can be selected, composed, monitored, and improved is far more practical, and it still opens up genuinely interesting research problems. It is also a natural extension of the dynamic policy composition work I am already interested in.

## What still makes me cautious

### Latency is part of the policy

For a language model, waiting several seconds is annoying. For a robot, it can make closed-loop control impossible. Longer action chunks reduce the number of model calls, but they also reduce the number of opportunities to react to new observations. Work such as [FAST action tokenization](https://www.pi.website/research/fast) and [Real-Time Action Chunking](https://www.pi.website/research/real_time_chunking) matters because latency cannot be treated as a deployment detail. It changes the behavior of the policy itself.

### Safety is harder than benchmark success

Robot actions leave the simulator. A model that occasionally invents a bad motion can damage hardware or hurt someone nearby. I expect useful systems to need explicit safety layers, constrained action spaces, recovery policies, and clear responsibility when something goes wrong. A high average success rate does not answer any of those questions.

### Dexterity will not appear from scale alone

Many current benchmarks are dominated by pick-and-place tasks. They are useful, but success on them does not imply that a model can handle precise assembly, deformable objects, or long contact-rich interactions. Better hands, richer data, and more demanding benchmarks are still necessary. A frontier model cannot learn a manipulation concept that is absent from both its embodiment and its experience.

### The evaluation gap is getting wider

As policies become more agentic, success rate alone tells us less. I want evaluations that separate semantic understanding, motion quality, recovery, latency, intervention frequency, and safety. Otherwise, a slow system that pauses the world during inference can look better than a policy that must operate continuously on real hardware.

## Where I think this is going

I expect VLA research to keep moving along two axes. Frontier labs will continue scaling data, models, and generality. In parallel, a lot of valuable work will focus on making these systems fast, composable, and reliable enough for real robots.

My own interest sits between those axes. I want to use the generality of frontier models without asking them to generate every motor command. The version of a generalist robot that feels most plausible to me is not one enormous policy. It is a system that understands the task broadly, delegates control intelligently, and relies on specialists when precision and speed matter.

That is why I do not see Astra or WAMs as the end of VLA research. I see them as an inflection point. They lower the barrier to semantic robot control while raising the ceiling on what a complete robot system might look like. The interesting work now is deciding how these pieces should fit together.

## References

- [RT-1: Robotics Transformer for Real-World Control at Scale](https://research.google/blog/rt-1-robotics-transformer-for-real-world-control-at-scale/)
- [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/)
- [π₀: Our First Generalist Policy](https://www.pi.website/blog/pi0)
- [π₀.₅: A VLA with Open-World Generalization](https://www.pi.website/blog/pi05)
- [Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)
- [DreamZero: World Action Models are Zero-shot Policies](https://dreamzero0.github.io/)
- [Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://research.nvidia.com/labs/cosmos-lab/cosmos-policy/)
- [Cosmos 3: Omnimodal World Models for Physical AI](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)
- [Pretrained to Imagine, Fine-Tuned to Act: The Rise of World-Action Models](https://developer.nvidia.com/blog/?p=117282)
