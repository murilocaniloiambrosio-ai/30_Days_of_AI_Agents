# 30 Days of AI Agents, Chatbots & MCP

![Progress](https://img.shields.io/badge/progress-day%201%20%2F%2030-00CFFF)
![Focus](https://img.shields.io/badge/focus-AI%20Agents%20%7C%20Chatbots%20%7C%20MCP%20%7C%20n8n-00CFFF)
![Made by](https://img.shields.io/badge/made%20by-DEVFORGE-00CFFF)

A daily build log: one small, complete, working project per day, exploring how AI agents, chatbots, the Model Context Protocol (MCP), and workflow automation (n8n) actually work under the hood — no black boxes, no frameworks hiding the moving parts until the fundamentals are clear.

## Why this repo exists

Understanding a system by building a minimal version of it from scratch is the fastest way to actually reason about it later — including debugging it in production. This series is a structured, public record of that process: 30 days, 30 topics, each one runnable and documented.

## Structure

Each day lives in its own folder:

```
day-01-react-agent-from-scratch/
  agent.py            # the implementation
  README.md           # what/why/how to run/concepts learned
  demo_output.txt      # a real run, captured as a transcript
```

## Roadmap

| Day | Topic |
|---|---|
| 01 | ReAct agent from scratch (mocked LLM, tool dispatch) |
| 02 | Swapping the mock for a real Anthropic API call |
| 03 | Native tool use / function calling, multi-tool agent |
| 04 | Conversation memory & context window management |
| 05 | A "planner" agent that breaks a task into sub-steps |
| 06 | Chatbot architecture basics (FastAPI/Flask + webhook) |
| 07 | Chatbot with persistent session storage |
| 08 | Mini-project: agent + chatbot combined |
| 09 | What is MCP (Model Context Protocol): concepts, JSON-RPC |
| 10 | Building an MCP server in Python (FastMCP) |
| 11 | Building an MCP server in Node/TypeScript |
| 12 | Connecting an MCP server to a real client |
| 13 | MCP resources & prompts |
| 14 | MCP authentication & permissions |
| 15 | Mini-project: MCP server backed by a real database |
| 16 | n8n fundamentals: workflows, nodes, triggers |
| 17 | First n8n workflow: webhook → process → respond |
| 18 | n8n + external API (HTTP Request node, error handling) |
| 19 | n8n custom logic with the Function node |
| 20 | n8n's AI Agent node connected to an LLM |
| 21 | n8n as an orchestrator calling a custom MCP tool |
| 22 | Mini-project: full n8n workflow (trigger → agent → tool → response) |
| 23 | RAG basics: embeddings & semantic search from scratch |
| 24 | RAG with a real vector store |
| 25 | Multi-agent orchestration |
| 26 | Evaluating agents: automated behavior tests |
| 27 | Deploying with Docker |
| 28 | Securing endpoints with JWT |
| 29 | Capstone: chatbot + agent + MCP tool + n8n workflow, integrated |
| 30 | Monthly review & documentation |

## About

Built by Caniloi ([@murilocaniloiambrosio-ai](https://github.com/murilocaniloiambrosio-ai)) — Systems Analysis & Development student, freelance developer, and creator of **DEVFORGE**.
