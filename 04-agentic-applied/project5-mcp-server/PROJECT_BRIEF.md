# Project 5 — MCP Server (Custom Tools, Secure by Design)

## Objective
Build an MCP server that exposes a safe subset of:
- filesystem ops (read-only or sandboxed)
- database queries (read-only)
- one custom tool (e.g., report generator)

## Security requirements
- allowlist paths + path traversal defense
- read-only DB user
- request logging (who called what)
- tool input validation (schema)
- timeouts + rate limits
- explicit permissions model

## Deliverables
- server code
- example client config
- threat model + mitigations (short writeup)
- demo script
