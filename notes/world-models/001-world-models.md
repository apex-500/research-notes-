# 001 · World Models

David Ha & Jürgen Schmidhuber · NeurIPS 2018 · [Two-page PDF](001-world-models.pdf) · [Paper](https://papers.nips.cc/paper/7512-recurrent-world-models-facilitate-policy-evolution.pdf) · [Demo](https://worldmodels.github.io/)

**One model, two uses.** In Car Racing, prediction teaches the agent what to remember. In Doom, the predictions themselves become the environment where the agent learns to act.

## 1. Problem

A car is five metres from a turn. One second ago it was either six or fifteen metres away. The same distance now calls for different braking decisions. Can the agent learn to keep track of motion without receiving speed labels?

## 2. Idea

The agent separates seeing, remembering and acting (§2, Figure 2).

| Module | What it learns |
| --- | --- |
| Vision · VAE | Compress a frame into a visual code. |
| Memory · MDN-RNN | Use past observations and actions to predict the next code. |
| Controller · C | Turn the current code and memory into an action. |

## 3. Mathematics

**What will the agent see next?** Let $z_t$ be the current code, $h_t$ the memory of earlier steps and $a_t$ the action. The model predicts a distribution over the next code.

$$
p_\theta(z_{t+1} \mid z_t, a_t, h_t)
$$

A monster may fire or stay still. An average of those outcomes could look like neither. The model uses five Gaussian components per coordinate, so it can put probability on several outcomes (arXiv, Appendix A.2).

**How does Memory learn?** Training rewards predictions that assign high density to the recorded next code. Adding the negative log densities gives the sequence loss.

$$
L = -\sum_{t=1}^{T-1} \log p_\theta(z_{t+1} \mid z_t, a_t, h_t)
$$

**How does the agent act?** In Car Racing the controller combines the current code and memory in one linear layer before bounding the controls.

$$
a_t = W_c [z_t, h_t] + b_c
$$

There are 32 visual features, 256 memory features and three outputs. Including one bias per output gives $3(32+256)+3=867$ parameters. The controller can use motion cues without testing several steering choices at each turn.

## 4. Implementation

The authors collected 10,000 episodes with random actions. They trained Vision on frames, then Memory on sequences of codes and actions. With both frozen, CMA-ES searched for controller parameters that earned high returns (Algorithm 1).

**One training example.** To learn from nine frames, pair the first eight codes with eight actions. The targets are the last eight codes. Each target is one step ahead.

```python
# z has shape [batch, 9, 32], actions [batch, 8, 3]
inputs = torch.cat([z[:, :-1], actions], dim=-1)
targets = z[:, 1:]
```

The input has 35 features per step. Training feeds in recorded codes. In a dream rollout, the model samples a new code and feeds it back into the next step.

## 5. My Thoughts

**What did the experiments establish?** The scores below come from the paper (Tables 1–2). Car Racing measures reward. Doom counts survival steps.

| Experiment | Comparison | Mean score |
| --- | --- | --- |
| Car Racing | Vision only / with memory | 632 / 906 |
| Doom at 0.10 | Simulated / original game | 2,086 / 193 |
| Doom at 1.15 | Simulated / original game | 918 / 1,092 |

**Car Racing.** Memory helped. Would stacking a few recent frames give a similar gain? That comparison would help isolate the contribution of predictive training.

**Doom.** At low sampling temperature, monsters failed to fire. A policy could survive without learning to dodge. Raising the temperature made practice harder and improved transfer here. At 1.30, the original-game score fell to 753 again.

**A limit of reconstruction (§6).** The VAE could reproduce wall textures in Doom yet miss road tiles in Car Racing. A small detail can matter more for steering than a large patch of background. Would predicting reward help the encoder keep that detail?

**Next question for PlaNet.** What changes if the agent simulates several action sequences before deciding which action to take?

[Reading list](../../README.md) · [Topics](../README.md) · [PlaNet reading question](003-planet.md)
