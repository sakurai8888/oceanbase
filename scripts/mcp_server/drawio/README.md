# Draw.io MCP — Portable Configuration Bundle

Official Draw.io MCP configs for plugging Draw.io into MCP-compatible AI agents.

## Two Ways to Connect

1. **Hosted MCP App Server (Recommended, no install)**
   - Endpoint: `https://mcp.draw.io/mcp`
   - Authentication: None required
   - Tools: `create_diagram`, `create_semantic_diagram`, `get_drawio_reference`, `search_shapes`
   - Renders interactive diagrams inline in hosts that support MCP Apps (Claude, ChatGPT, VS Code, Cursor).

2. **Local MCP Tool Server (Requires Node.js)**
   - Package: `npx -y @drawio/mcp`
   - Opens generated diagrams in the draw.io editor in your browser (supports XML, CSV, and Mermaid).
   - Set `DRAWIO_BASE_URL` to point to a self-hosted draw.io instance (default: `https://app.diagrams.net/`).

3. **Self-Hosted MCP App Server (Optional, Docker)**
   ```bash
   docker run --rm -p 127.0.0.1:3001:3001 jgraph/drawio-mcp
   ```
   Then point your client to `http://localhost:3001/mcp`.

---

## Where to Place Each Config

| Client | File Path | Bundle File |
|---|---|---|
| **VS Code (GitHub Copilot)** | `.vscode/mcp.json` | `vscode/mcp.json` (HTTP) or `vscode/mcp.stdio.json` (local) |
| **Cursor** | `~/.cursor/mcp.json` or `.cursor/mcp.json` | `cursor/mcp.json` |
| **Google Antigravity (VS Code)** | `%USERPROFILE%\.gemini\config\mcp_config.json` | `antigravity/mcp_config.json` |
| **Claude Desktop (macOS)** | `~/Library/Application Support/Claude/claude_desktop_config.json` | `claude-desktop/claude_desktop_config.json` |
| **Claude Desktop (Windows)** | `%APPDATA%\Claude\claude_desktop_config.json` | `claude-desktop/claude_desktop_config.json` |
| **Other MCP Clients** | Client-specific config path | `generic-http/mcp.json` or `generic-stdio/mcp.json` |

For **Claude Desktop / claude.ai remote connector**, go to `Settings -> Connectors -> Add custom connector`, enter Name `draw.io`, and Remote MCP server URL `https://mcp.draw.io/mcp`.

---

## Quick CLI Installs

- **Claude Code (HTTP):**
  ```bash
  claude mcp add --transport http draw-io https://mcp.draw.io/mcp
  ```
- **Claude Code (local stdio):**
  ```bash
  claude mcp add drawio -- npx -y @drawio/mcp
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/jgraph/drawio-mcp
  ```
- **Google Antigravity Plugin:**
  ```bash
  agy plugin install https://github.com/jgraph/drawio-mcp/tree/main/plugins/antigravity
  ```

## Sources
- Official Docs: https://www.drawio.com/mcp/
- GitHub Repo: https://github.com/jgraph/drawio-mcp
- npm Package: https://www.npmjs.com/package/@drawio/mcp
