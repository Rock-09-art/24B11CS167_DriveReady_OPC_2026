# Day 1 — How LLMs work and your first API call

## Learning objectives
- Initialize an LLM through Groq using LangChain.
- Use a system prompt to define an assistant's behavior.
- Send a question and print the response.
- Run a basic Prompt Guard model experiment.

## Setup
From the project root, activate `.venv`, then install:

```powershell
python -m pip install langchain-groq groq python-dotenv
```

Create `.env` in the project root (not in this folder):

```dotenv
GROQ_API_KEY=your_api_key_here
```

Do not commit `.env` or expose API keys.

## Run
From the project root:

```powershell
python Day-1/day1.py
python Day-1/prompt_guard.py
```

The Prompt Guard file is a demonstration only; it does not by itself secure an application.
