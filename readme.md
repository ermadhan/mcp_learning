# MCP: Build Rich-Context AI Apps with Anthropic

This repository contains Python examples from the DeepLearning.AI course
[MCP: Build Rich-Context AI Apps with Anthropic](https://learn.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic).

The examples show how to build MCP servers and clients, expose tools, prompts,
and resources, connect to reference servers, and run a research server over
stdio or SSE.

## Project structure

| File | Example |
| --- | --- |
| `lesson3.py` | Anthropic chatbot with local arXiv tool definitions |
| `lesson4.py` | FastMCP server that searches and extracts arXiv paper information |
| `lesson5.py` | MCP chatbot connected to one local server |
| `lesson6.py` | MCP chatbot connected to multiple servers configured in JSON |
| `lesson7.py` | Tools, prompts, and resources in one MCP chatbot |
| `lesson9.py` | Research server with an SSE transport |
| `research_server.py` | Research server with the stdio transport |
| `server_config.json` | Filesystem, research, and fetch MCP server configuration |
| `papers/` | Cached arXiv search results grouped by topic |

## Requirements

- Python 3.10 or newer
- [uv](https://docs.astral.sh/uv/)
- Node.js and npm for MCP Inspector
- An Anthropic API key or compatible proxy credentials

Install the Python dependencies listed in `requirements.tx`:

```powershell
uv pip install -r requirements.tx
```

## Environment variables

Create a `.env` file in the repository root.

Use one of these credential options:

```dotenv
# Direct Anthropic API
ANTHROPIC_API_KEY=your_api_key
ANTHROPIC_BASE_URL=https://api.anthropic.com
```

or:

```dotenv
# Anthropic-compatible API proxy
AI_CREDIT_KEY=your_api_key
AI_CREDIT_URL=https://your-provider.example/v1
```

Keep the `.env` file out of source control.

## Run the examples

### Lesson 3: local tool-calling chatbot

```powershell
uv run lesson3.py
```

This example defines `search_papers` and `extract_info`, sends them to Claude,
and executes tool calls locally.

### Lesson 4: create a local MCP server

```powershell
uv run lesson4.py
```

Open MCP Inspector for the server:

```powershell
npx @modelcontextprotocol/inspector uv run lesson4.py
```

### Lesson 5: connect a chatbot to one server

```powershell
uv run lesson5.py
```

The chatbot starts `lesson4.py`, initializes an MCP session, lists its tools,
and forwards Claude tool calls to the session.

### Lesson 6: connect to multiple servers

```powershell
uv run lesson6.py
```

Server processes are loaded from `server_config.json`. The default configuration
includes:

- `filesystem`: Node-based filesystem tools
- `research`: the local `research_server.py` server
- `fetch`: a fetch server for web content

### Lesson 7: prompts and resources

```powershell
uv run lesson7.py
```

Chat commands include:

```text
@folders
@computer_vision
/prompts
/prompt generate_search_prompt topic=machine_learning num_papers=5
quit
```

These commands list paper topics, read topic resources, list MCP prompts, and
execute a prompt.

### Lesson 9: run the research server over SSE

```powershell
uv run lesson9.py
```

The server starts in SSE mode on port `8001`.

To run the research server over stdio instead:

```powershell
uv run research_server.py
```

## MCP tools

Both research server implementations expose:

- `search_papers(topic, max_results=5)` - searches arXiv and caches paper details
  under `papers/<topic>/papers_info.json`
- `extract_info(paper_id)` - retrieves a cached paper by its arXiv paper ID

The lesson 7 server also exposes resources and a prompt:

- `papers://folders` - lists cached topic folders
- `papers://{topic}` - returns papers stored for a topic
- `generate_search_prompt(topic, num_papers=5)` - creates an arXiv research prompt

## Data cache

Paper searches write JSON files in the `papers` directory. The repository includes
examples for computer vision, computers, deep learning, machine learning,
natural language processing, physics, and reinforcement learning.