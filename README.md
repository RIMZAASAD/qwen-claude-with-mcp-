Got it 👍 Rimza. Since you are using **`qwen mcp add` commands**, the README should show the **correct CLI commands instead of manual JSON editing**. Here is a **clean, detailed README.md** that matches exactly what you did.

---

````markdown
# MCP Setup Guide (Claude CLI & Qwen CLI)

This guide explains how to add and manage **MCP (Model Context Protocol) servers** using:

- **Claude CLI**
- **Qwen CLI**

It also shows how to add **Playwright MCP** and **Context7 MCP**, check connections, and troubleshoot issues.

---

# 1. Requirements

Before starting, install:

### Node.js
Check installation:

```bash
node --version
npm --version
npx --version
````

If not installed:

[https://nodejs.org](https://nodejs.org)

---

# 2. What is MCP?

MCP (Model Context Protocol) allows AI coding assistants to use external tools.

Examples:

* **Playwright MCP** → Browser automation
* **Context7 MCP** → Documentation and code knowledge

These tools allow AI to interact with your project.

---

# 3. Adding MCP Servers in Qwen CLI

Qwen CLI provides a built-in command to add MCP servers.

### Add Playwright MCP

```bash
qwen mcp add playwright npx @playwright/mcp@latest
```

### Add Context7 MCP

```bash
qwen mcp add context7 https://mcp.context7.com/mcp
```

This automatically stores the configuration inside your **Qwen user settings**.

---

# 4. Check Configured MCP Servers

Run:

```bash
qwen mcp list
```

Example output:

```
Configured MCP servers:

✓ playwright: npx @playwright/mcp@latest (stdio) - Connected
✗ context7: https://mcp.context7.com/mcp - Disconnected
```

Meaning:

| Symbol | Meaning      |
| ------ | ------------ |
| ✓      | Connected    |
| ✗      | Disconnected |

---

# 5. View MCP Servers in Qwen Interface

Inside Qwen CLI run:

```
/mcp
```

This opens the MCP manager.

Example:

```
Status: ✔ connected
Source: User Settings
Command: npx @playwright/mcp@latest
Tools: detected tools
```

---

# 6. MCP Storage Location

When using `qwen mcp add`, the configuration is stored in:

```
C:\Users\<username>\.qwen.json
```

Example configuration:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "context7": {
      "type": "streamableHttp",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

---

# 7. Project-Level MCP (Optional)

You can also define MCP servers inside a project.

Create file:

```
mcp.json
```

Example:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

Project-level MCP overrides global MCP.

---

# 8. Claude CLI MCP Setup

Claude CLI also supports MCP.

### Add Playwright MCP

```bash
claude mcp add playwright npx @playwright/mcp@latest
```

### Add Context7 MCP

```bash
claude mcp add context7 https://mcp.context7.com/mcp
```

---

### List Claude MCP Servers

```bash
claude mcp list
```

Example:

```
playwright ✓ connected
context7 ✗ disconnected
```

---

# 9. Troubleshooting

## MCP Shows "Disconnected"

Possible reasons:

* Node.js not installed
* npx cannot run packages
* MCP server not started

Fix:

```bash
npx @playwright/mcp@latest
```

---

## MCP Shows "0 tools"

This means the server started but tools were not detected.

Restart Qwen CLI.

---

## Duplicate MCP Entries

Run:

```
qwen mcp list
```

Then remove incorrect entries from `.qwen.json`.

---

# 10. Useful Commands

### Add MCP

```
qwen mcp add <name> <command>
```

### List MCP

```
qwen mcp list
```

### Open MCP Manager

```
/mcp
```

---

# 11. Example Setup

Typical setup used in this project:

```
qwen mcp add playwright npx @playwright/mcp@latest
qwen mcp add context7 https://mcp.context7.com/mcp
```

Then verify:

```
qwen mcp list
```

---

# Conclusion

By using MCP servers, AI assistants like **Claude CLI and Qwen CLI** can access powerful tools such as:

* Browser automation
* Documentation retrieval
* Code analysis
* External integrations

This makes AI development workflows significantly more powerful.

