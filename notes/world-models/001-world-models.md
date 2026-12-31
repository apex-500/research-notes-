# 001 · World Models

David Ha & Jürgen Schmidhuber · NeurIPS 2018 · [Paper](https://papers.nips.cc/paper/7512-recurrent-world-models-facilitate-policy-evolution.pdf) · [Interactive demo](https://worldmodels.github.io/)

## Problem

A single frame can show where a car is, but how fast is it approaching the next turn? Can an agent learn what to remember by trying to predict what it will see next?

## Idea

The agent splits the work into three parts (§2, Figure 2).

| Part | What it does |
| --- | --- |
| Vision (VAE) | Compresses the current image into a short vector `z_t`. |
| Memory (MDN-RNN) | Tracks past observations and actions to predict possible next vectors. |
| Controller | Uses `z_t` and the memory `h_t` to choose an action. |

## Mathematics

`p(z_next | z_t, a_t, h_t)` asks what the agent might see next, given what it sees now, what it does, and what it remembers. A Gaussian mixture can represent distinct possibilities, such as a monster firing a fireball or staying still.

## Implementation

The authors collected 10,000 episodes with random actions, trained Vision and Memory in sequence, then used CMA-ES to search for a controller with a high total reward.

In Car Racing, the controller acts **before** Memory processes the current action. One step in pseudocode looks like this.

```python
z = vision(frame)
action = controller(z, memory)
memory = update_memory(memory, z, action)
```

## My Thoughts

**What changes between the two experiments?**

- **Car Racing (§3, Table 1).** The original game supplies the next frame. Adding memory raised the average score from 632 to 906. The controller could use motion cues without simulating turns in advance.
- **Doom (§4, Table 2).** The model generates the next observation and predicts when the episode ends. At low temperature (0.10), monsters failed to fire. The policy survived 2,086 steps on average in simulation but only 193 in the original game.

**Question for PlaNet:** What changes if the agent simulates several possible actions before choosing one?

[Reading list](../../README.md) · [Compare with PlaNet](../world-models/003-planet.md) · [PIMIM](../../templates/paper.md)
