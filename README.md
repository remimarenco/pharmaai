# PharmaAI Crew

## Project Status

This project is no longer in active development. It was a great learning experience, but it is not being maintained.

## About the Project

PharmaAI Crew is an AI agent system designed to assist community pharmacists, especially beginners, in their daily tasks. The project uses the [crewAI](https://crewai.com) framework to orchestrate a team of specialized agents who collaborate to research information, analyze documents, and provide accurate answers to complex pharmaceutical questions.

The goal is to provide a reliable and efficient tool to aid in decision-making and lighten the workload by automating information retrieval tasks.

## Quick Start

Follow these steps to install and run the project on your machine.

### Prerequisites

Make sure you have Python (version >= 3.10 and < 3.13) installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management.

### Installation

1.  **Install UV** (if not already installed):
    ```bash
    pip install uv
    ```

2.  **Install project dependencies**:
    From the project root, run the following command to create a virtual environment and install the necessary packages:
    ```bash
    crewai install
    ```

### Configuration

Before launching the project, you need to configure your EXASearch, OpenRouter, and LangTrace API keys.

1.  Open the `.env` file and add your API keys:
    ```
    EXA_API_KEY="your_api_key_here"
    OPENROUTER_API_KEY="your_api_key_here"
    LANGTRACE_API_KEY="your_api_key_here"
    ```

## Usage

To launch your agent crew's mission, run the following command from the project's root folder:

```bash
uvicorn src.pharmaai.gradio_app:app
```

This command will launch a Gradio page that allows you to:
1. Have a chat window to ask your pharmaceutical question
2. Launch multiple chats in parallel

## Customization

You can adapt your team's behavior by modifying the configuration files:

-   `src/pharmaai/config/agents.yaml`: Define the roles, goals, and tools of your agents.
-   `src/pharmaai/config/tasks.yaml`: Describe the tasks that the agents must accomplish.
-   `src/pharmaai/crew.py`: Add your own logic, custom tools, or specific arguments.
-   `src/pharmaai/main.py`: Modify the inputs for your agents and tasks.

## Support

For any questions or suggestions regarding PharmaAI Crew or the `crewAI` framework:

-   Consult the [official documentation](https://docs.crewai.com)
-   Visit the [crewAI GitHub repository](https://github.com/joaomdmoura/crewai)
-   Join the community on [Discord](https://discord.com/invite/X4JWnZnxPb)

---
Let's create wonders together with the power and simplicity of crewAI.