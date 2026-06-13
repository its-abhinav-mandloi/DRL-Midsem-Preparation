# DRL Formula Sheet

Living summary of the formulas used in the revised mid-semester scope.

## Bandits

```text
q_*(a) = E[R_t | A_t = a]

Q_{n+1} = Q_n + (1/n)(R_n - Q_n)

Q_{t+1} = Q_t + alpha(R_t - Q_t)

A_t = argmax_a [Q_t(a) + c sqrt(ln(t) / N_t(a))]
```

## Finite MDP

```text
G_t = R_{t+1} + gamma R_{t+2} + gamma^2 R_{t+3} + ...

v_pi(s) = E_pi[G_t | S_t = s]

q_pi(s,a) = E_pi[G_t | S_t = s, A_t = a]
```

## Dynamic Programming

```text
v_{k+1}(s) = sum_a pi(a|s) sum_{s',r} p(s',r|s,a)[r + gamma v_k(s')]

v_{k+1}(s) = max_a sum_{s',r} p(s',r|s,a)[r + gamma v_k(s')]
```

## Monte Carlo

```text
Q(S_t,A_t) <- Q(S_t,A_t) + (1/N(S_t,A_t))[G_t - Q(S_t,A_t)]

pi(greedy|s) = 1 - epsilon + epsilon/m
pi(other|s) = epsilon/m
```
