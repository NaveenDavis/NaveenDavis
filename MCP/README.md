# MCP (Model Context Protocol) — Hands-on Learning

A practical Python project demonstrating how an AI application connects to tools through the **Model Context Protocol (MCP)**, and how multiple agents can coordinate using LangGraph.

This project is structured as a learning lab:
1. Build and run your own MCP server.
2. Connect an MCP client/agent to the server.
3. Discover tools dynamically and let an LLM decide when to call them.
4. Coordinate specialist agents with a supervisor.

## Architecture

```text
You
 |
 v
LangGraph Agent (MCP Client)
 |
 | MCP over stdio
 v
Local MCP Server
 |-- get_profile
 |-- calculate
 |-- search_notes
```

The MCP server and client are separate processes. The client launches the server using stdio, discovers its available tools, and exposes them to the agent.

## Project structure

```text
MCP/
├── server/
│   └── main.py              # Local MCP server and example tools
├── client/
│   └── main.py              # LangGraph agent connected to MCP server
├── multi_agent/
│   └── supervisor.py        # Supervisor with specialist agents
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Prerequisites

- Python 3.11+
- An OpenAI API key for the LLM-backed client examples

## 1. Set up the environment

From this directory:

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your API key. Never commit the real `.env` file.

## 2. Run the MCP server

For a quick local server check:

```bash
python server/main.py
```

The server uses stdio transport when launched by the MCP client. It is normally started automatically by the client; running it directly is useful for checking imports and configuration.

## 3. Run the MCP client + agent

```bash
python client/main.py
```

The client starts the local server as a subprocess, discovers its tools, and gives those tools to a LangGraph ReAct agent. Enter a question such as:

- "What tools can you use?"
- "Calculate 125 multiplied by 8."
- "Search my notes for Spring Boot."

## 4. Run the supervisor / multi-agent demo

```bash
python multi_agent/supervisor.py
```

The supervisor delegates a request to specialist agents. This is a demonstration of orchestration: agents have separate responsibilities, while the supervisor decides which agent should handle each step.

## Key concepts

| Concept | Meaning in this project |
|---|---|
| MCP server | Publishes tools and their input schemas |
| MCP client | Connects to an MCP server and discovers tools |
| stdio transport | Communication over the launched process's standard input/output |
| Tool discovery | Client obtains the server's available tool definitions |
| Tool invocation | Agent requests a tool; the MCP client forwards the call |
| ReAct agent | Reasons about a request and chooses tools as needed |
| Supervisor | Routes work among multiple specialist agents |

## Important distinction: MCP host, client and server

- **MCP host:** The AI application that contains the model and manages the interaction (here, the Python LangGraph application).
- **MCP client:** The protocol component inside the host that maintains a connection to an MCP server.
- **MCP server:** The program that exposes tools, resources or prompts (here, `server/main.py`).

A third-party application integration may already provide its own host and client. You generally build or configure the server for the system you want to expose; you do not automatically need to build a separate host/client yourself.

## Security notes

- Keep API keys in environment variables.
- Do not expose sensitive data through tools.
- Validate tool arguments and restrict filesystem or network access in real deployments.
- Treat tool output as untrusted input.
- Use least-privilege credentials and review every external MCP server before connecting.

## Troubleshooting

**The client cannot start the server:** Run the commands from the `MCP` directory and confirm that the virtual environment is active.

**The model reports a missing API key:** Confirm that `.env` exists and contains `OPENAI_API_KEY=...`.

**Package import errors:** Reinstall with `pip install -r requirements.txt` using the same Python interpreter that runs the scripts.

**No tools are discovered:** Check the server command and stdio transport configuration. Avoid printing debug logs to stdout in an stdio MCP server; use stderr for diagnostics.

---

Built as a hands-on MCP, LangGraph and agent-orchestration learning project.
