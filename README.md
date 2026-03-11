# Assignment 2: Reinforcement Learning - Q-Learning Taxi Problem

## Project Setup

1. **Clone or Download the Repository**
   - Place all files in your working directory.

2. **Install Python (if not already installed)**
   - Recommended: Python 3.8 or higher

3. **Install Required Packages**
   - Open a terminal in the project directory.
   - Run:
     ```bash
     pip install -r requirements.txt
     ```

4. **Run the Notebooks**
   - Open `assignment2_final.ipynb` in Jupyter Notebook or VS Code.
   - Execute cells sequentially to see results and visualizations.

## Problem Statement

The project addresses the classic Taxi Reinforcement Learning problem. The objective is to train an agent to navigate a grid world, pick up passengers, and drop them off at designated locations efficiently. The environment is discrete, with defined states and actions, and rewards are given based on the agent's performance.

## Solution Overview

The solution uses the Q-Learning algorithm, a model-free reinforcement learning technique. The agent learns optimal actions by updating a Q-table based on experiences in the environment. The process involves:

- Initializing the Q-table
- Iteratively exploring the environment
- Updating Q-values using the Bellman equation
- Balancing exploration and exploitation

The notebooks provide step-by-step implementation, training, and evaluation of the agent, including visualizations of learning progress and performance metrics.

---

For further details, refer to the code and markdown explanations in the provided notebooks.
