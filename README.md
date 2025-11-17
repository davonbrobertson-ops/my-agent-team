# My Agent Team 🤖

A powerful multi-agent system with a digital twin agent that learns from your behavior and preferences.

## Overview

This project provides:
- **Multi-Agent Framework**: Build and orchestrate teams of AI agents
- **Digital Twin Agent**: An AI agent that learns your patterns, preferences, and decision-making style
- **Agent Communication**: Agents can collaborate and share information
- **Training System**: Train your digital twin through interactions and feedback

## Quick Start

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd my-agent-team

# Install dependencies
npm install
# or
pip install -r requirements.txt
```

### Basic Usage

```python
from agents import AgentTeam, DigitalTwin

# Initialize your digital twin
my_twin = DigitalTwin(name="MyTwin")

# Train it with your preferences
my_twin.learn_preference("communication_style", "concise and technical")
my_twin.learn_preference("code_style", "clean code with comments")

# Create an agent team
team = AgentTeam()
team.add_agent(my_twin)

# Let your twin handle tasks
response = my_twin.process("Review this code and suggest improvements")
```

## Project Structure

```
my-agent-team/
├── agents/              # Agent implementations
│   ├── base_agent.py   # Base agent class
│   ├── digital_twin.py # Digital twin agent
│   └── specialist_agents/ # Specialized agents
├── training/           # Training data and models
│   ├── preferences.json # User preferences
│   ├── interactions.json # Interaction history
│   └── patterns.json   # Learned patterns
├── examples/           # Usage examples
├── config/            # Configuration files
└── tests/             # Test files
```

## Features

### Digital Twin Agent

Your digital twin learns:
- **Communication Patterns**: How you like to communicate
- **Decision Making**: Your approach to solving problems
- **Preferences**: Your likes, dislikes, and priorities
- **Work Style**: When and how you work best
- **Domain Knowledge**: Areas of expertise you focus on

### Training Your Twin

```python
# Method 1: Explicit teaching
twin.learn_preference("meeting_time", "mornings, avoid after 4pm")
twin.learn_pattern("code_review", "focus on security and performance first")

# Method 2: Learning from examples
twin.learn_from_interaction(
    context="code review requested",
    your_response="Check for SQL injection vulnerabilities first",
    outcome="positive"
)

# Method 3: Feedback-based learning
response = twin.process("How should I structure this API?")
twin.provide_feedback(response, rating=5, notes="Perfect approach")
```

### Agent Team Collaboration

```python
from agents import CodeReviewerAgent, SecurityAgent, PerformanceAgent

team = AgentTeam()
team.add_agent(CodeReviewerAgent())
team.add_agent(SecurityAgent())
team.add_agent(PerformanceAgent())
team.add_agent(my_twin)  # Your twin coordinates

# Team processes tasks together
result = team.process_task("Analyze this pull request")
```

## Configuration

Edit `config/agent_config.yaml`:

```yaml
digital_twin:
  learning_rate: 0.1
  memory_retention: 1000  # Number of interactions to remember
  confidence_threshold: 0.7

agent_team:
  max_agents: 10
  collaboration_mode: "consensus"  # or "leader", "vote"
```

## Examples

See the `examples/` directory for:
- `basic_twin_usage.py` - Getting started with your digital twin
- `team_collaboration.py` - Multi-agent coordination
- `training_session.py` - Training your twin effectively
- `advanced_patterns.py` - Advanced usage patterns

## API Reference

### DigitalTwin Class

```python
twin = DigitalTwin(name="MyTwin", learning_enabled=True)

# Core methods
twin.learn_preference(key, value)
twin.learn_pattern(category, pattern)
twin.learn_from_interaction(context, response, outcome)
twin.process(task)
twin.get_profile()  # View learned information
twin.export_training_data()  # Export for backup
```

### AgentTeam Class

```python
team = AgentTeam(collaboration_mode="consensus")

# Core methods
team.add_agent(agent)
team.remove_agent(agent_name)
team.process_task(task)
team.get_team_status()
```

## Training Best Practices

1. **Start Small**: Begin with basic preferences
2. **Be Consistent**: Provide consistent feedback
3. **Review Regularly**: Check what your twin has learned
4. **Iterate**: Refine and adjust over time
5. **Backup**: Export training data regularly

## Privacy & Data

- All training data is stored locally
- No data is sent to external servers without your consent
- You have full control over what your twin learns
- Export and delete data anytime

## Roadmap

- [ ] Voice interaction support
- [ ] Multi-modal learning (images, documents)
- [ ] Advanced personality modeling
- [ ] Integration with popular tools (Slack, GitHub, etc.)
- [ ] Cloud sync (optional, encrypted)

## Contributing

Contributions welcome! Please read CONTRIBUTING.md first.

## License

MIT License - see LICENSE file for details

## Support

- Documentation: [docs/](docs/)
- Issues: GitHub Issues
- Discussions: GitHub Discussions
