# 001 · World Models

Ha & Schmidhuber · 2018 · [NeurIPS paper](https://papers.nips.cc/paper/7512-recurrent-world-models-facilitate-policy-evolution.pdf) · [arXiv Appendix A.2](https://arxiv.org/pdf/1803.10122#page=14)

## Problem

Two position histories, $3 \to 5$ and $7 \to 5$, end at the same position. Under constant velocity the next positions are 7 and 3. A deterministic controller that sees only the current position must choose the same action in both cases.

## Idea

Train an LSTM to predict the next visual code. Its memory can retain motion cues. In Car Racing the controller reads $[z_t,h_t]$ before the LSTM consumes $(z_t,a_t)$. It can react without simulating candidate actions. In Doom the same prediction mechanism generates the training environment, with a separate termination head (§§2–4).

## Mathematics

Let $c_t=(z_t,a_t,h_t)$ and $y=z_{t+1}$. The factored MDN uses five Gaussian components **per coordinate**. For coordinate $d$, set $\pi_d=\mathrm{softmax}(\alpha_d)$ and $\sigma_{dk}=\exp(s_{dk})$. Marginalizing the component index gives

$$
p(y\mid c_t)=\prod_{d=1}^{D}\sum_{k=1}^{5}
\pi_{dk}\,\mathcal N(y_d;\mu_{dk},\sigma_{dk}^2).
$$

Write $u_{dk}=\log\pi_{dk}+\log\mathcal N(y_d;\mu_{dk},\sigma_{dk}^2)$. Taking the negative log gives the loss per transition

$$
-\log p(y\mid c_t)=-\sum_d\operatorname{logsumexp}_k(u_{dk}).
$$

Reduce over components first. Summing log densities over coordinates first would instead imply a shared component index if paired with one weight vector. For Car Racing, the head emits $32 \times 5 \times 3=480$ numbers per step.

## Implementation

One PyTorch update on synthetic, equal-length sequences. Teacher forcing feeds the supplied code at each step. The target is shifted forward by one frame.

```python
import torch
from torch import nn
from torch.distributions import Normal

B, T, D, A, K = 2, 8, 32, 3, 5
z = torch.randn(B, T + 1, D)
a = torch.randn(B, T, A)
rnn = nn.LSTM(D + A, 256, batch_first=True)
head = nn.Linear(256, D * K * 3)
opt = torch.optim.Adam([*rnn.parameters(), *head.parameters()])

x = torch.cat([z[:, :-1], a], dim=-1)  # [2, 8, 35]
out, _ = rnn(x)                       # [2, 8, 256]
raw = head(out).reshape(B, T, D, K, 3)
alpha, mu, s = raw.unbind(-1)         # each [2, 8, 32, 5]
y = z[:, 1:].unsqueeze(-1)            # [2, 8, 32, 1]
logp = Normal(mu, s.exp()).log_prob(y)
u = alpha.log_softmax(-1) + logp
loss = -u.logsumexp(-1).sum(-1).mean()
opt.zero_grad()
loss.backward()
opt.step()
```

The loss sums over coordinates and averages over batch and time. On synthetic data, the loss matched PyTorch’s `MixtureSameFamily` and one optimizer step changed the head weights. Game scores below are from the paper. The paper optimizes the controller separately with CMA-ES.

## My Thoughts

**Does memory explain the gain?** Car Racing scores rose from 632 ± 251 with vision alone to 906 ± 21 with memory (Table 1). A useful control would compare the LSTM with a stack of recent codes at matched policy capacity.

**Which score matters?** In Doom, increasing $\tau$ from 0.10 to 1.15 lowered simulated survival from 2,086 to 918 steps but raised original-game survival from 193 to 1,092 (Table 2). At low temperature, monsters failed to fire. Compare policies in the same original environment before ranking them.

[Reading list](../../README.md) · [Compare with PlaNet](../world-models/003-planet.md) · [PIMIM](../../templates/paper.md)
