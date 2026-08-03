# ReAct-Loop-OpenRouter

An exploratory notebook that shows how to build a simple ReAct-style agent on top of [OpenRouter](https://openrouter.ai/) using the OpenAI Python SDK.

The notebook walks through:

- making direct API calls to OpenRouter
- keeping conversational state by re-sending message history
- defining function-calling tools
- letting the model choose a tool
- executing the tool call loop end to end
- building a lightweight ReAct agent from scratch

## What This Repo Is

This is a learning project, not a packaged library.

The goal is to show the moving parts behind an agent loop in a way that is easy to read, run, and modify in Google Colab or a similar Python notebook environment.

## Notebook Contents

The notebook, `ReAct_Loop_|_OpenRouter.ipynb`, is organized into a few small demos:

1. Basic OpenRouter API calls
1. Conversation memory by appending previous turns
1. OpenAI-style tool definitions for function calling
1. Tool execution examples for weather queries
1. A ReAct loop that alternates between model output, tool use, and observations

### Tools Demonstrated

The notebook includes examples for:

- `search_wikipedia(query)`
- `calculate(expression)`
- `get_current_date()`

It also shows sample tool schemas for:

- near-Earth object tracking
- code complexity analysis
- weather lookup

## Requirements

- Python 3.10+ recommended
- An OpenRouter API key
- `openai`
- `requests`

The notebook is written for Google Colab and uses `google.colab.userdata` to load the API key securely.

## Setup

Install the dependencies:

```bash
pip install openai requests
```

Set your OpenRouter key before running the notebook:

```python
import os
os.environ["OPENROUTER"] = "your_openrouter_api_key"
```

If you are using Colab, store the key in Colab secrets and read it with `google.colab.userdata`, as shown in the notebook.

## Running The Notebook

1. Open `ReAct_Loop_|_OpenRouter.ipynb`
1. Run the setup cell that installs dependencies
1. Add your OpenRouter key
1. Execute the demo cells in order

The notebook first demonstrates direct model calls, then gradually adds memory, tool calling, and finally a full ReAct loop.

## ReAct Loop Overview

The final section implements a simple loop:

1. Send the user request and tool descriptions to the model
1. Parse the model response for `THOUGHT`, `ACTION`, and `ACTION_INPUT`
1. Execute the requested tool
1. Feed the observation back to the model
1. Repeat until the model returns `FINAL_ANSWER`

This keeps the implementation small while still showing the core agent pattern clearly.

## Example Use Cases

This notebook is useful if you want to:

- understand how OpenRouter fits into an agent workflow
- experiment with free or low-cost models
- prototype tool calling without a framework
- learn the ReAct pattern step by step

## Windows Note

The notebook filename contains `|`, which is valid on GitHub but not on Windows filesystems.

If you clone this repo on Windows, you may need to rename the notebook locally before checkout or work with it directly on GitHub/Colab.

## License

No license file is included in the repository yet.

