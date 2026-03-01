# Reinforcement Learning Project -- Chef's Hat Gym

## Project Overview

This project investigates reinforcement learning using Proximal Policy
Optimization (PPO) in the Chef's Hat Gym environment. The main objective
is to analyze the effect of sparse (terminal-only) rewards versus
reward-shaped learning.

Two agent variants are implemented and compared:

1.  Baseline PPO Agent (Sparse / Terminal Rewards)
2.  Reward-Shaped PPO Agent (Intermediate Survival Rewards + Bonus)

The performance of both agents is evaluated using average episodic
reward and win rate.

------------------------------------------------------------------------

## Project Structure

-   train_agent.py -- PPO training on Chef's Hat Gym (baseline)
-   train_reward_variant.py -- PPO with reward shaping (Chef's Hat)
-   train_baseline.py -- PPO baseline on LunarLander
-   train_shaped.py -- PPO with reward shaping on LunarLander
-   evaluate.py -- Model evaluation (average reward + win rate)
-   plot_learning_curve.py -- Plots training learning curve from logs
-   requirements.txt -- Required Python dependencies

------------------------------------------------------------------------

## Environment

Chef's Hat Gym Environment\
External Repository: https://github.com/pablovin/ChefsHatGYM

The environment simulates a competitive card-based strategy game. The
agent learns through interaction by maximizing episodic reward.

------------------------------------------------------------------------

## Installation

### Step 1: Clone Chef's Hat Gym

git clone https://github.com/pablovin/ChefsHatGYM.git\
cd ChefsHatGYM\
pip install -e .

### Step 2: Install Dependencies

pip install -r requirements.txt

Or manually:

pip install numpy gymnasium stable-baselines3 torch matplotlib

------------------------------------------------------------------------

## Training Instructions

### Baseline Agent (Sparse Rewards)

python train_agent.py

or

python train_baseline.py

This trains PPO with default reward settings.

------------------------------------------------------------------------

### Reward-Shaped Agent

python train_reward_variant.py

or

python train_shaped.py

Reward shaping adds: - Small survival bonus per step - Additional win
bonus

This encourages longer survival and strategic behavior.

------------------------------------------------------------------------

## Evaluation

After training, evaluate performance:

python evaluate.py

Evaluation metrics: - Average Episodic Reward - Win Rate over 100
episodes

------------------------------------------------------------------------

## Learning Curve Visualization

To visualize training progress:

python plot_learning_curve.py

This script: - Reads monitor CSV logs - Automatically detects reward
column - Plots reward per episode

------------------------------------------------------------------------

## Key Hyperparameters (PPO)

-   Learning Rate: 3e-4
-   Batch Size: 64
-   n_steps: 2048
-   Gamma: 0.99
-   Total Timesteps: 200,000 -- 400,000

------------------------------------------------------------------------

## Experimental Comparison

  Variant    Reward Type   Expected Behavior
  ---------- ------------- ------------------------------------------
  Baseline   Sparse        Slower learning, delayed feedback
  Shaped     Dense         Faster convergence, more stable training

------------------------------------------------------------------------

## Observations

-   Sparse reward agents struggle early due to delayed feedback.
-   Reward shaping accelerates convergence.
-   Proper reward design significantly affects learning stability.

------------------------------------------------------------------------

## Requirements

Python 3.10

Dependencies: - numpy - gymnasium - stable-baselines3 - torch -
matplotlib

------------------------------------------------------------------------

## Author

Reinforcement Learning Assignment -- Chef's Hat Gym\
PPO-based Agent Comparison (Sparse vs Reward Shaping)

------------------------------------------------------------------------
# 7043SCN
