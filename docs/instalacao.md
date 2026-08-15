# Instalação detalhada

Sintegra CCC Completa é um servidor MCP remoto. Aponte seu cliente pra `https://api.mcp.ai/p_sintegra_ccc_completa`. Snippets rápidos: [INSTALL.md](../INSTALL.md).

| Cliente | URL | Auth |
|---|---|---|
| Claude Desktop | `https://api.mcp.ai/p_sintegra_ccc_completa` | OAuth 2.1 ou agent-auth |
| Cursor | `https://api.mcp.ai/p_sintegra_ccc_completa` | OAuth 2.1 ou agent-auth |
| VS Code (Copilot) | `https://api.mcp.ai/p_sintegra_ccc_completa` | OAuth 2.1 ou agent-auth |

A config JSON é a mesma em todos: só a URL, sem headers.

## Desinstalar

Remova o bloco `mcpServers.sintegra_ccc_completa` (ou `servers.sintegra_ccc_completa` no VS Code) do config do cliente e reinicie.
