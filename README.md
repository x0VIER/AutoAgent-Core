# AutoAgent-Core

Framework for autonomous multi-agent AI collaboration with memory and goals.

![AutoAgent-Core Cover](images/cover.png)

## 🚀 Features

- **Multi-Agent Collaboration**: Design and run teams of AI agents that work together to solve complex problems.
- **Long-Term Memory**: Agents maintain memory of past interactions and can learn from experience.
- **Goal-Oriented**: Define high-level goals and let the agents figure out the steps to achieve them.
- **Extensible**: Easily create new agent roles and capabilities.

## 🛠️ Tech Stack

- **Python**: Core programming language.
- **LangGraph**: For creating and managing agent graphs.
- **CrewAI**: For multi-agent collaboration and role-playing.
- **AutoGen**: For automated agent generation and conversation.
- **Redis**: For managing agent memory and state.

## 📦 Installation

```bash
pip install -r requirements.txt
python src/main.py
```

## Usage

1.  **Define Agent Roles**: Create Python classes for each agent role, defining their capabilities and goals.
2.  **Create a Team**: Assemble a team of agents in the `main.py` script.
3.  **Set a Goal**: Provide the team with a high-level goal.
4.  **Run the Simulation**: Execute the script to start the agent collaboration.

