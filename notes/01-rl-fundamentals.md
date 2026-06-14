# RL Fundamentals

## Learning Objectives

By the end of this lesson, you should be able to:

- define reinforcement learning in plain language and in exam language
- explain why trial-and-error interaction matters
- draw and explain the agent-environment loop
- identify agent, environment, action, state, reward, and policy in a scenario
- distinguish reinforcement learning from supervised and unsupervised learning
- justify whether a practical problem is an RL problem or not

Prerequisite:
Basic comfort with the idea of a learning system making decisions. No advanced
math is required for this lesson.

## Intuition

Reinforcement learning is about learning **what to do** by **interacting** with
an environment and receiving **feedback in the form of rewards**.

The key idea is:

- the learner is not told the correct action directly
- it must try actions
- some actions lead to good long-term outcomes
- some actions look good immediately but are bad later

So RL is not just "predict a label." It is "act, observe consequence, improve
future decisions."

## Continuous Example: Food-Delivery Rider

We will use one story throughout the course.

A food-delivery rider must repeatedly decide:

- accept this order or wait for a better one
- take the short route or the safer route
- continue riding or recharge the battery

The rider does not know in advance which sequence of choices gives the highest
long-term earning. He learns by interacting with the city.

### Identify the RL ingredients

| Term | Meaning in the rider example |
|---|---|
| Agent | the decision-maker, here the rider or the app policy controlling choices |
| Environment | roads, restaurants, customers, traffic, weather, battery usage |
| State | current location, time, battery, traffic, active order status |
| Action | accept, reject, wait, recharge, choose route |
| Reward | money earned minus fuel, delay, penalty, and battery cost |
| Policy | rule used to choose actions in each situation |

## Why RL Is Different

Three features make RL special.

### 1. Trial-and-error learning

The agent does not start with a perfect answer key.
It has to try actions and observe outcomes.

Example:
If the rider always rejects far-away orders, he may miss highly profitable
orders. Only interaction reveals whether that action was actually bad.

### 2. Evaluative feedback, not instructive feedback

In supervised learning, the system is told the correct answer.
In RL, the system only gets a score-like signal telling how good the result was.

Example:

- supervised: "This image is a cat."
- RL: "Your decision produced reward +8."

The reward does **not** explicitly say:
"Accepting order A at 7:10 PM was the correct action."

### 3. Delayed consequences

An action can affect future opportunities.
This is one of the most important ideas in RL.

Example:

- accepting a small nearby order gives immediate reward
- but it may move the rider away from a busy area
- so future rewards may become worse

Therefore, RL cares about **long-term return**, not only immediate reward.

## Agent-Environment Loop

RL is usually described as a loop repeated over time.

1. At time step `t`, the agent is in state `S_t`.
2. The agent chooses action `A_t`.
3. The environment responds with reward `R_(t+1)`.
4. The environment moves to next state `S_(t+1)`.
5. The process repeats.

Simple text diagram:

```text
State S_t -> Agent chooses action A_t -> Environment responds
          <- Next state S_(t+1), Reward R_(t+1) <-
```

Visual meaning:

- the agent affects the future by its action
- the environment is not static
- each action changes the next decision situation

## Notation

These symbols are enough for Lesson 1.

| Symbol | Read as | Meaning |
|---|---|---|
| `t` | time step | current decision moment |
| `S_t` | state at time `t` | current situation |
| `A_t` | action at time `t` | decision taken now |
| `R_(t+1)` | reward after action | immediate feedback after acting |
| `S_(t+1)` | next state | new situation created by action and environment |
| `pi` | policy | action-selection rule |

Important distinction:

- `R_(t+1)` is the **immediate reward**
- later in MDPs we will study `G_t`, the **return**, meaning accumulated future
  reward

## From Plain Language To RL Definition

Start from the intuition:

"An agent learns by trying actions and seeing what consequences happen."

Now make it more precise:

Reinforcement learning is a computational approach in which an agent learns a
policy for choosing actions by interacting with an environment and receiving
evaluative reward signals, with the objective of maximizing long-term reward.

### Meaning of each part

- "agent" -> the decision-maker
- "policy" -> the behavior rule it is learning
- "interacting with an environment" -> learning by acting, not from a fixed
  labeled dataset alone
- "evaluative reward signals" -> feedback says how good the outcome was
- "maximizing long-term reward" -> future matters, not just current reward

## RL vs Supervised vs Unsupervised Learning

| Aspect | Reinforcement learning | Supervised learning | Unsupervised learning |
|---|---|---|---|
| Main goal | learn decisions | learn mapping from input to label | discover structure |
| Feedback | reward/evaluation | correct answer/label | no explicit label |
| Interaction | yes, sequential | usually fixed dataset | usually fixed dataset |
| Delayed effects | central | usually not central | not central |
| Example | robot navigation | spam classification | customer clustering |

### Quick comparison

#### Supervised learning

You have input-output pairs.
The teacher effectively says: "For this input, this is the correct answer."

#### Unsupervised learning

You only have data.
The system tries to find patterns such as groups, lower-dimensional structure,
or associations.

#### Reinforcement learning

The system must decide actions, live with consequences, and improve from reward.

## What Makes A Problem Suitable For RL?

A problem is likely an RL problem if most of the following are true:

1. A decision-maker repeatedly chooses actions.
2. The action affects future situations.
3. Feedback is evaluative rather than a direct correct answer.
4. The goal is long-term performance.
5. Exploration matters because the best action is not known in advance.

If the task is just "predict the correct output from examples," it is usually
not RL.

## Applications Of RL

### 1. Games

Examples: chess, Go, video games.

Why RL fits:

- actions influence future board positions
- reward may come much later, such as win or loss
- good play requires long-term planning

### 2. Robotics

Examples: navigation, grasping, balancing.

Why RL fits:

- every movement changes the next state
- trial-and-error can improve behavior
- reward can encode task success, energy usage, or safety

### 3. Recommendation Systems

Examples: video or product recommendation.

Why RL fits:

- current recommendation affects future user behavior
- reward may include clicks, watch time, or retention
- the system must balance known favorites and exploration

### 4. Traffic Signal Control

Why RL fits:

- signal timing affects future congestion
- reward may combine waiting time and throughput
- one local choice changes later vehicle flow

### 5. Healthcare Treatment Planning

Why RL fits:

- treatment choices affect future patient state
- rewards can reflect improvement, side effects, and survival
- long-term outcome matters more than one-step gain

Important:
In real healthcare, safety, ethics, and data limitations matter a lot. So this
is a conceptual example, not a claim that naive RL should be deployed directly.

## A Small Worked Scenario

### Scenario

A delivery rider is at Downtown at 7:00 PM with 40% battery.

Available actions:

- `a1`: accept a short low-paying order
- `a2`: wait for a potentially better order
- `a3`: go recharge now

Suppose the immediate outcomes are:

- `a1` gives reward `+3` now
- `a2` gives reward `0` now
- `a3` gives reward `-2` now

At first glance, `a1` looks best because `+3` is the largest immediate reward.

But RL asks a deeper question:

What happens next?

Possible long-term story:

- `a1` moves the rider to a low-demand area, reducing later earnings
- `a2` may lead to a premium order two minutes later
- `a3` may reduce immediate reward but prevent battery-related losses later

So RL does not judge actions only by immediate reward.
It judges them by their effect on future reward too.

### Lesson from the scenario

An action with the largest immediate reward is not always the best RL action.

This is the core reason sequential decision-making matters.

## Mini Derivation: Why Long-Term Thinking Appears

We are not yet doing full Chapter 3 mathematics, but the logic already starts
here.

Suppose we want to evaluate an action.

Step 1:
Immediate reward matters.

Step 2:
The next state also matters, because after reaching the next state the agent
will continue making decisions.

Therefore, "goodness" cannot depend only on the current reward.
It must include future consequences.

That is why later we define value functions and returns.
Lesson 1 is the conceptual foundation for those formulas.

## Exam-Ready Answers

### Concise 2-mark answer

Reinforcement learning is a learning framework in which an agent interacts with
an environment, chooses actions, receives rewards, and learns a policy that
maximizes long-term reward. It is characterized by trial-and-error learning and
delayed consequences.

### Structured 5-mark answer

Reinforcement learning is a computational approach where an agent learns what
action to take in an environment by receiving reward-based feedback. The agent
observes a state, selects an action, receives reward and the next state, and
repeats this interaction. RL differs from supervised learning because it does
not receive the correct action as a label; instead it gets evaluative feedback.
Its major characteristics are trial-and-error exploration, sequential
decision-making, and delayed consequences. Applications include robotics,
games, recommendation systems, and traffic control.

### Extended 10-mark answer

Reinforcement learning is a framework for sequential decision-making in which
an agent learns a policy through interaction with an environment. At each time
step `t`, the agent observes state `S_t`, selects action `A_t`, and the
environment returns reward `R_(t+1)` and next state `S_(t+1)`. The objective
is to learn behavior that maximizes long-term cumulative reward. RL is
distinguished by trial-and-error learning, evaluative rather than instructive
feedback, and delayed consequences of actions. It differs from supervised
learning, where correct labels are provided, and from unsupervised learning,
where the task is to discover structure in data without labeled outputs. RL is
widely applied in game playing, robotics, recommendation systems, traffic
signal control, and decision support. A key challenge is balancing immediate
reward with future consequences.

## Common Mistakes

1. Thinking RL means "any AI that gets reward."
   RL specifically involves sequential interaction and learning a decision
   policy.
2. Confusing reward with a direct correct label.
   Reward evaluates outcome quality; it usually does not tell the exact correct
   action.
3. Ignoring delayed consequences.
   This causes wrong action selection in sequential problems.
4. Treating one-step prediction tasks as RL.
   If there is no interaction and no action affecting future states, it is
   usually not RL.
5. Mixing up state and action.
   State is the situation; action is the decision taken in that situation.

## Mastery Questions

1. Define reinforcement learning in your own words.
2. Draw the agent-environment loop and explain each symbol.
3. Why is evaluative feedback different from instructive feedback?
4. Why can the highest immediate reward action still be a bad RL action?
5. Classify these as RL or non-RL and justify:
   - spam email classification
   - chess playing
   - customer clustering
   - traffic signal timing
6. In the food-delivery example, identify the agent, environment, state,
   action, reward, and one possible policy.

## Similar Problem For Learner Attempt

A warehouse robot at a junction can:

- `a1`: take the short path with collision risk
- `a2`: take the longer safe path
- `a3`: stop and recharge

Immediate rewards are:

- `a1 = +5`
- `a2 = +2`
- `a3 = -1`

Question:
Why might `a1` still fail to be the best RL action?

Expected reasoning:
Because the action may create a bad future state such as congestion, low
battery, or penalty risk. RL evaluates long-term consequence, not just
immediate reward.

## One Recommended Next Action

After reading this note, do a closed-book check:

- define RL
- draw the loop
- classify three scenarios as RL or non-RL
- explain the food-delivery example without looking
