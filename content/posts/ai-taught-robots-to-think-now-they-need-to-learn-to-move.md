---
title: "RL Simulators Bridge Planning and Fast Robot Control"
date: 2026-12-18T15:30:21.286729+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/ai-taught-robots-to-think-now-they-need-to-learn-to-move.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/ai-taught-robots-to-think-now-they-need-to-learn-to-move.webp"
description: "Pulkit Agrawal says reinforcement‑learning simulation, not imitation, is the key to giving robots fast, reliable contact handling and robustness."
categories: ["Robotics"]
tags: ["reinforcement learning", "simulation", "robot control"]
---

## The System 1 / System 2 Lens on Modern Robotics

Daniel Kahneman’s *Thinking, Fast and Slow* introduced a powerful metaphor for human cognition: **System 2** handles deliberate, slow planning, while **System 1** governs rapid, reflexive reactions. Pulkit Agrawal, an MIT professor and founder of Eka Robotics, argues that the same dichotomy now defines the state of robotics.

- **System 2 in robots** – Large language models and high‑level planners (e.g., Google’s Gemini 4 Argon) excel at sequencing tasks, reasoning about goals, and generating abstract plans.
- **System 1 in robots** – The low‑level controller that must close the loop in milliseconds, reacting to contact, slippage, or unexpected obstacles.

Current research has pushed System 2 forward dramatically, but the “fast, reliable execution” side remains brittle. The gap is why a robot can plan to insert a plug but still fumble when the plug is slightly misaligned. Closing this gap is the next frontier.

## Why Imitation Learning Has Hit Its Ceiling

Imitation learning (IL) has been the workhorse for teaching robots to mimic human demonstrations. Techniques range from tele‑operation rigs that record joint trajectories, to video‑based learning that extracts pose information, to glove‑sensor data that captures finger forces. While IL can produce smooth motions, it suffers from three fundamental limitations:

1. **Speed‑bias** – Demonstrations are typically performed at a cautious pace. The robot inherits this conservatism, making it too slow for real‑world production lines.
2. **Failure‑blindness** – IL never experiences the “what‑if” scenarios that arise when a part is jammed or a surface is slick. The controller has no practice recovering from errors.
3. **Domain‑gap** – The robot learns the quirks of the demonstration environment (camera angles, lighting, exact object geometry) and struggles when those conditions shift.

Agrawal captures the sentiment succinctly:

> **“We are past the point where imitation alone can bring improvement.”**

The industry’s next leap, therefore, must move beyond copying human behavior toward **learning by doing**—a paradigm that only reinforcement learning (RL) in simulation can deliver at scale.

## Reinforcement Learning in Physics‑Based Simulators

RL treats the robot as an agent that interacts with an environment, receives a reward signal, and updates its policy through trial‑and‑error. When the environment is a high‑fidelity physics simulator, the cost of failure drops to zero, and the number of trials can explode into the millions.

### Core Advantages

- **Massive data generation** – Agraw

Agrawal’s team reports that **three hours of simulation** can yield “about a hundred days’ worth of experience” for a legged or humanoid platform. By randomising friction coefficients, object masses, and surface compliance across millions of roll‑outs, the learned policy becomes indifferent to the exact hardware tolerances it will encounter later on a factory floor.

### Contact‑rich learning in the loop

The key to bridging the System 1 gap is to **force the robot to fail** during training. In practice this means:

* **Injecting disturbances** – random pushes, sudden torque spikes, or deliberate mis‑alignments of parts (e.g., a plug that is tilted by 5°).
* **Varying object properties** – swapping a metal screw for a plastic one, changing the spring stiffness of a latch, or altering the coefficient of static friction on a tabletop.
* **Adding sensor noise** – perturbing force‑torque readings and joint encoders so the policy learns to rely on robust tactile cues rather than perfect state estimation.

Because the simulator can generate **millions of arm attempts** in parallel, the policy sees a breadth of failure modes that would be impossible to reproduce safely on a physical robot.

## Quantitative breakthroughs

| Training regime | Demonstrations used | Success (sim → real) |
|-----------------|---------------------|----------------------|
| Pure imitation (100 k perfect demos) | 100 000 | ~80 % |
| Imitation + self‑correction (same demos) | 100 k + on‑policy retries | ~90 % |
| RL from 50 demos + massive simulated practice | 50 | ~98 % |
| Gemini 4 Argon‑generated tabletop sim (single photo) | 1 photo → 4 500 episodes | 56 % → 75 % |

These numbers illustrate a clear trend: **the fewer human demonstrations required, the higher the eventual real‑world success**, provided the simulation pipeline is rich enough to cover contact dynamics.

## The Gemini 4 Argon pipeline

Google’s Gemini 4 Argon model acts as a *simulation‑builder*. Given a single RGB image of a work‑cell, it:

1. Reconstructs a coarse 3D mesh of the scene.
2. Infers physical properties (mass, friction, compliance) for each object.
3. Instantiates a physics‑based environment where an RL agent can train.

The result is a **self‑contained training ground** that can be regenerated for every new product line with minimal human effort. In Agrawal’s experiments, the robot’s success on a plug‑insertion task rose from **56 % to 75 %** after training inside the Argon‑generated simulator.

> “**The usual objection is that because a simulator is just a model, the robot learns the simulator’s quirks, and these don’t hold in the real world.**”
> — Pulkit Agrawal

The answer, as the data shows, is *randomisation*: by exposing the policy to a distribution of simulated worlds, the learned controller learns to ignore the quirks and focus on invariant tactile signals.

## Roadmap: From fast reflexes to seamless production

1. **Mastery of core manual skills** – Grasp, insert, screw, and release at production line speeds, with > 95 % reliability across hardware tolerances.
2. **Integration with high‑level planners** – Couple the fast reflex layer to LLM‑driven planners (Gemini, OpenAI, Anthropic) that supply the *what* and *when* of a task.
3. **Closed‑loop perception‑action loops** – Enable the robot to detect a misaligned plug via force‑torque spikes, back‑off, re‑orient, and retry—all within a sub‑second window, invisible to a human observer.
4. **Continuous on‑policy fine‑tuning** – Deploy a lightweight RL loop on the robot itself, allowing it to adapt to wear‑and‑tear or new part variations without returning to the lab.

If these steps succeed, the industry could finally field robots that **plan like a chess grandmaster but react like a seasoned craftsman**.

## Remaining challenges

* **Sim‑to‑real fidelity trade‑offs** – While randomisation mitigates many gaps, extreme edge cases (e.g., sticky adhesives, electrostatic discharge) still require careful domain‑specific modelling.
* **Compute cost** – Generating billions of simulation steps demands GPU clusters; cost‑effective cloud solutions are still emerging.
* **Safety during on‑robot fine‑tuning** – Even with force limits, a learning robot can damage delicate components if the reward function is poorly shaped.

Researchers are exploring *hybrid simulators* that blend analytic contact models with learned residuals, and *curriculum‑aware RL* that gradually introduces harder disturbances, to address these issues.

## Conclusion

The robotics community has spent the last decade perfecting the *thinking* part of the problem—large language models, symbolic planners, and vision‑based perception have reached impressive levels of competence. Pulkit Agrawal’s work makes it clear that the next decisive leap lies in **teaching robots to feel**. By leveraging massive, randomised simulation, injecting failure, and letting reinforcement learning close the loop, we can finally give robots a robust System 1 that matches their sophisticated System 2 planners. The result will be machines that not only know *what* to do, but can *do it* at industrial speed, without a human having to intervene when the inevitable hiccup occurs.

---

## FAQ

**Q: Why not just collect more human demonstrations?**
A: Demonstrations are expensive, slow, and inherently bias the robot toward the demonstrated speed and error‑free conditions. RL in simulation provides orders of magnitude more varied experience at negligible marginal cost.

**Q: Does the robot need force‑torque sensors on every joint?**
A: High‑resolution tactile feedback dramatically improves recovery, but the policy can also rely on proprioceptive cues (joint torques, motor currents). The key is to expose the controller to realistic sensor noise during training.

**Q: How long does it take to train a new skill?**
A: With the current pipeline, a full‑day GPU cluster run (≈ 72 h wall‑clock) can produce a policy that reaches > 95 % real‑world success on a new insertion task.

**Q: Can this approach be applied to soft‑robotics or deformable objects?**
A: Yes. By randomising material stiffness and using differentiable simulators that model deformation, the same RL loop can learn to manipulate soft items such as cables or fabrics.

**Q: What role will large language models play after the low‑level controller is trained?**
A: LLMs will remain the high‑level planner (System 2), generating task sequences, interpreting natural‑language commands, and adapting goals. The RL‑trained controller will execute each primitive reliably, handling the fast, contact‑rich dynamics.

---
**Source:** [*Original Article*](https://www.technologyreview.com/2026/12/15/1152972/robots-learn-to-move/)


{{< comments >}}
