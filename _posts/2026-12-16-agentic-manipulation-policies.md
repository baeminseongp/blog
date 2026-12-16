---
title: "How Far Can Generalist AI Go in Robotics?"
date: 2026-12-16 17:00:00 +0900
categories: [Robot Learning, VLA]
tags: [vla, robot-learning, agentic-manipulation, frontier-llm]
description: "Apple's AMP1 writes and revises robot motion code during execution. Its results show what generalist reasoning can do and how much time it costs."
---

Apple's AMP1 completed 104 of 108 physical robot trials without task-specific training or demonstrations. It did so by putting a generalist AI model in the control loop, where it could inspect the scene, write Python to move the robot, and revise its strategy based on what happened. The trade-off was time. Successful trials took 280 seconds on average, including 211 seconds of model reasoning. [*On Agentic Manipulation Policies*, arXiv v4](https://arxiv.org/html/2611.09892v4) · [Apple's project page and demos](https://apple-aiml-research.github.io/ml-amp/)

## From reasoning to motion

Vision-language-action (VLA) models typically learn to map instructions and observations to robot actions. AMP1 uses a pretrained multimodal model to write programs that compute those actions during an episode. The basic harness gives the model access to observations and motion commands, leaving it to construct its own grasping, pushing, and placing strategies. The system still relies on the model's pretraining, the robot's sensors, and its existing controllers. [Paper introduction and methods](https://arxiv.org/html/2611.09892v4)

The model writes Python in a persistent interpreter, so it can reuse variables and functions from earlier in the episode. The harness exposes RGB-D observations, camera calibration, perception tools, and timed end-effector waypoints. The model can specify position, orientation, timing, and gripper state. The motion stack handles interpolation, inverse kinematics, and low-level control. New observations and execution errors go back to the model, which can inspect the result and generate the next program. [Paper methods](https://arxiv.org/html/2611.09892v4)

## What the robot does when a grasp fails

In one trial, AMP1 slid a wide bowl until its edge overhung a bin, creating enough clearance for a side grasp. Other episodes show the robot moving objects to search for a hidden target and using a spatula to line up blocks. These examples show how the model can construct an intermediate action when the scene makes the obvious move impractical. [Paper results and supplementary examples](https://arxiv.org/html/2611.09892v4)

![Sequences of AMP1 searching for hidden objects, using a balance scale, playing chess, and manipulating objects](https://arxiv.org/html/2611.09892v4/fig1_hero.png)
_Real-world manipulation examples from [Figure 1 of the Apple paper](https://arxiv.org/html/2611.09892v4)._

## The numbers behind AMP1

On RoboLab-120, AMP1 with Gemini 4 Argon reached **85.6%** zero-shot under the default instructions. The paper lists **49.2%** and **42.9%** for the strongest VLA and world-action model (WAM) entries, respectively, at the time of writing. The physical robot evaluation used Claude Opus 5.5 across 12 tasks and three robot instances. [Paper results](https://arxiv.org/html/2611.09892v4)

| Evaluation                        | Policy or model           | Reported success |
| --------------------------------- | ------------------------- | ---------------: |
| RoboLab-120, default instructions | AMP1 with Gemini 4 Argon  |            85.6% |
| RoboLab-120, default instructions | AMP1 with Claude Opus 5.5 |            82.8% |
| LIBERO-PRO in CaP-Gym             | AMP1                      |            95.2% |
| Physical robot                    | AMP1 with Claude Opus 5.5 |            96.3% |
| Physical robot                    | FLUX 3 Action             |            45.4% |
| Physical robot                    | π₀.₅                      |            27.8% |

![AMP1 simulation benchmark results across RoboLab-120 and three CaP-Gym suites](https://arxiv.org/html/2611.09892v4/fig2_sim_bench.png)
_Simulation results from [Figure 2 of the Apple paper](https://arxiv.org/html/2611.09892v4)._

## Learning from experience without changing weights

AMP1+ adds a memory bank that persists across episodes. After a trial, the model reflects on the outcome and can store Markdown notes and reusable Python. On RoboDojo's 42 bimanual tasks, those records included robot-specific details such as coordinate frames as well as reusable grasping and placing code. [Paper results on learning from experience](https://arxiv.org/html/2611.09892v4)

| RoboDojo setting                                               | Reported success |
| -------------------------------------------------------------- | ---------------: |
| AMP1 zero-shot                                                 |            26.4% |
| AMP1+ after one continual pass through the task set            |            57.6% |
| AMP1+ after practice on each task, evaluated on unseen layouts |            84.1% |

The continual setting gives the agent one attempt per task to build a shared memory before reevaluation. The few-shot setting allows up to 48 practice episodes per task. Both improve performance with fixed model weights, under different experience budgets. [Paper evaluation protocol](https://arxiv.org/html/2611.09892v4)

## When built-in skills help

On RoboLab-120, Apple compared the basic waypoint interface with an assistive harness that adds pick-and-place routines. The routines helped weaker models, while stronger models performed better with the basic harness in this ablation. One possible explanation is that a routine commits the robot to a motion sequence at precisely the point where a capable model could use new observations to change course. The interface determines which decisions the model can make during execution. [Paper harness ablation](https://arxiv.org/html/2611.09892v4)

## The price of reasoning

| Physical robot policy | Mean completion time, successful trials |
| --------------------- | --------------------------------------: |
| FLUX 3 Action         |                                    44 s |
| π₀.₅                  |                                    62 s |
| AMP1                  |                                   280 s |

Reasoning accounted for about 75% of AMP1's completion time. The trial protocol also gave AMP1 controller-error recovery, while the baselines stopped when a controller error interrupted motion. Disabling that recovery lowered AMP1's success rate from 96.3% to 87.0%. The comparison shows a success–latency trade-off under the reported conditions. An evaluation with matched sensing, time budgets, and recovery rules would help isolate how much of the gain comes from model reasoning. [Paper Table 1 and supplementary Table S1](https://arxiv.org/html/2611.09892v4)

## What comes next for robot foundation models?

AMP1 and [Astranomy](https://research.nvidia.com/labs/srl/projects/astranomy/) test whether generalist models can take on more of the work of robot control. The timing results suggest a practical question for systems that combine agentic and learned policies. When a robot encounters an unfamiliar scene or stops making progress, can a reasoning model recover enough failed trials to justify the delay? For contact-rich tasks or rapid disturbances, the same system may depend on a faster feedback loop.

## My Take

I initially expected generalist models in robotics to evolve toward a hierarchical architecture, combining a high-level orchestrator with specialized low-level control policies. However, recent developments such as Astranomy and AMP1 suggest an emerging direction toward generalist-centric policy architectures, in which generalist models extend beyond task planning to actively participate in motion generation and execution.

Despite their promising capabilities, these approaches face two fundamental challenges. The first is the limitation of real-time control due to the latency introduced by iterative reasoning and model inference. The second is the substantial token consumption and computational cost associated with environmental observation, reasoning, code generation, and replanning. Indeed, the high task success rates demonstrated by AMP1 come at the expense of considerable test-time computation.

I believe that the future competitiveness of robot foundation models will depend not only on improving generality but also on how efficiently their reasoning capabilities can be translated into physical actions. In particular, determining when to invoke generalist reasoning and when to delegate control to learned policies could emerge as a central research question in robotics.
