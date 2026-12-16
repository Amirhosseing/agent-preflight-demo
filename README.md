# Agent Preflight demo

Intentionally risky AI-agent and MCP configuration for testing [Agent Preflight](https://github.com/Amirhosseing/agent-preflight).

The workflow runs Agent Preflight with `fail-on: none` so the demo stays green while publishing findings to GitHub code scanning and the step summary.

```sh
go install github.com/Amirhosseing/agent-preflight/cmd/agent-preflight@v0.1.0
agent-preflight check -path . -fail-on none
```