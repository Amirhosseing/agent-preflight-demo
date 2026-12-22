# Agent Preflight demo

Intentionally risky AI-agent and MCP configuration for testing [Agent Preflight](https://github.com/Amirhosseing/agent-preflight).

The workflow runs Agent Preflight with `fail-on: none` so the demo stays green while publishing findings to GitHub code scanning and the step summary.

```sh
go install github.com/Amirhosseing/agent-preflight/cmd/agent-preflight@v1.0.1
agent-preflight check -path . -fail-on none
```
## Unified AgentSec scan

The `AgentSec scan` workflow runs [AgentSec](https://github.com/Amirhosseing/agentsec) v0.7.0 (`Amirhosseing/agentsec@v0.7.0`) over the whole repository. It merges the offline agent-preflight, preflight, trustgate, preflight-detect and AIG scanners into one `agentsec.report/v1` JSON report and SARIF 2.1.0, verifies the release bundle's checksums and GitHub build-provenance attestation before running, uploads the SARIF to code scanning, and posts/updates a sticky findings comment on pull requests. `fail-on: none` keeps the demo green because the repository is intentionally misconfigured.
