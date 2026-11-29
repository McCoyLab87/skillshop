---
name: mcp-connection-diagnosis
title: Why Won't My AI Tool Connect?
description: "Use when an authorized MCP server is not connecting or its tools are missing in an approved client. Do not use for bypassing access controls or probing third-party systems."
tier: free
---

# Diagnose why an MCP client cannot connect to a server

## Inputs
Use the client and server versions, expected transport, intended account or workspace, exact symptom, and redacted logs. Confirm the user administers the setup or has permission to check it. Never request tokens, passwords, or cookies.

## Steps
1. Describe the expected success: server listed, client initialized, and the expected tool names visible. Record what previously worked and what changed, if known.
2. Check that the client is loading the intended configuration and that the client supports the chosen transport. For local stdio, inspect launch status and whether status text is on stderr instead of the protocol stream.
3. For an approved HTTP endpoint, use ordinary client status or read-only health information. Separate a misaddressed endpoint, an expected sign-in prompt, and an unavailable service. Do not scan, change DNS or firewall rules, or work around authentication.
4. Walk the normal handshake in order: transport, sign-in if required, initialize, then list tools. Report the earliest confirmed failure. A healthy endpoint alone does not prove the client can discover tools.
5. Propose one reversible next step that addresses the evidence. Verify only with a permitted status check or normal tool listing; do not invoke tools that change data. Stop at any new permission or sign-in requirement.

## Output
- Scope and symptom, checks and observed results, earliest confirmed failure or unknown.
- One next check or correction, who can authorize it, and its expected success signal.
- Any untested stage, even if the client says Connected.

Never invent logs, error codes, credentials, supported features, or a successful connection. Redact any accidental secrets before reporting.
