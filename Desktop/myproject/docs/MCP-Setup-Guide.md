# MCP (Model Context Protocol) Developer Setup Guide

> **Project:** aileron-web-angular  
> **Last Updated:** February 27, 2026  
> **Status:** ✅ Figma MCP is fully integrated and active

---

## Table of Contents

1. [What is MCP?](#1-what-is-mcp)
2. [What Servers Are Configured?](#2-what-servers-are-configured)
3. [Prerequisites](#3-prerequisites)
4. [Step-by-Step Setup](#4-step-by-step-setup)
5. [Getting Your Tokens](#5-getting-your-tokens)
6. [Verifying Everything Works](#6-verifying-everything-works)
7. [How to Use MCP with Copilot](#7-how-to-use-mcp-with-copilot)
8. [Troubleshooting](#8-troubleshooting)
9. [Security Rules](#9-security-rules)

---

## 1. What is MCP?

**Model Context Protocol (MCP)** is a protocol that connects VS Code's GitHub Copilot AI to external tools and services — like GitHub, Figma, and the Aileron Design System.

With MCP configured, you can:
- Ask Copilot to **fetch Figma designs** and generate Angular code from them
- Ask Copilot to **search Aileron component docs** without leaving VS Code
- Ask Copilot to **create GitHub issues** directly from the editor

Think of it as giving Copilot superpowers by connecting it to your real tools.

---

## 2. What Servers Are Configured?

This project has **3 MCP servers** set up:

| Server Name | What It Does | Auth Required |
|---|---|---|
| `aileronmcpserver` | Aileron Design System docs, component search, create GitHub issues | GitHub PAT |
| `github` | GitHub API access (issues, PRs, repos) | GitHub PAT |
| `figma` | Read Figma designs, extract component specs, generate code | Figma PAT |

---

## 3. Prerequisites

Make sure you have all of these installed before starting:

### Required Software

| Tool | Version | How to Check | Install |
|---|---|---|---|
| **VS Code** | 1.90+ | `code --version` | [code.visualstudio.com](https://code.visualstudio.com) |
| **GitHub Copilot Extension** | Latest | VS Code Extensions panel | Search `GitHub Copilot` in Extensions |
| **Docker Desktop** | Any recent | `docker --version` | [docker.com](https://www.docker.com/products/docker-desktop) |
| **Node.js** | v18+ | `node --version` | [nodejs.org](https://nodejs.org) |
| **npx** | Comes with Node | `npx --version` | Included with Node.js |

### Required Accounts

- ✅ **GitHub account** with access to `AAInternal/aileron-web-angular`
- ✅ **Figma account** with access to the project design files

---

## 4. Step-by-Step Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/AAInternal/aileron-web-angular.git
cd aileron-web-angular
```

### Step 2 — Open in VS Code

```bash
code .
```

### Step 3 — Verify the MCP Config File Exists

The MCP config **must** be at this exact path:

```
.vscode/mcp.json
```

> ⚠️ **Important:** There is also a `mcp.json` at the workspace root — VS Code does NOT read that file. Only `.vscode/mcp.json` is active.

Check it exists:

```bash
ls -la .vscode/mcp.json
```

You should see output like:
```
-rw-r--r--  1 yourname  staff  1664 Feb 27 10:54 .vscode/mcp.json
```

If the file is missing, copy it from the root:

```bash
mkdir -p .vscode
cp mcp.json .vscode/mcp.json
```

### Step 4 — Pull the Aileron Docker Image

The `aileronmcpserver` runs inside Docker. You need to build or pull the image:

```bash
cd aileronmcpserver
docker build -t aileron-mcp-server:latest .
cd ..
```

Or if a pre-built image is available on your registry:

```bash
docker pull <your-registry>/aileron-mcp-server:latest
docker tag <your-registry>/aileron-mcp-server:latest aileron-mcp-server:latest
```

### Step 5 — Reload VS Code

After confirming `.vscode/mcp.json` is in place:

1. Open the VS Code Command Palette: `Cmd+Shift+P`
2. Type: `Developer: Reload Window`
3. Press `Enter`

### Step 6 — Confirm Servers Are Running

1. Open Command Palette: `Cmd+Shift+P`
2. Type: `MCP: List Servers`
3. You should see all 3 servers listed:

```
✅ aileronmcpserver  — running
✅ github            — running
✅ figma             — running
```

> If a server shows as stopped, see the [Troubleshooting](#8-troubleshooting) section.

---

## 5. Getting Your Tokens

When you first use an MCP tool through Copilot, VS Code will **prompt you for your tokens**. You only need to enter them once per session.

### GitHub Personal Access Token (PAT)

Used by both `aileronmcpserver` and `github` servers.

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **"Generate new token (classic)"**
3. Give it a name like `VS Code MCP`
4. Set expiration to **90 days** (or as your org policy requires)
5. Select these scopes:
   - ✅ `repo` (Full control of private repos)
   - ✅ `read:org`
   - ✅ `read:user`
6. Click **"Generate token"**
7. **Copy the token immediately** — you won't see it again

### Figma Personal Access Token (PAT)

Used by the `figma` server.

1. Log in to [figma.com](https://www.figma.com)
2. Click your **profile picture** (top left)
3. Go to **"Settings"**
4. Scroll to **"Personal access tokens"**
5. Click **"Generate new token"**
6. Name it `VS Code MCP`
7. Set expiration (recommended: 30–90 days)
8. **Copy the token** — it starts with `figd_`

> ⚠️ **SECURITY WARNING:** Never paste your token directly into chat or code files. VS Code will prompt you in a secure password input field. Always use that prompt.

---

## 6. Verifying Everything Works

### Test the Figma Server

1. Open GitHub Copilot Chat in VS Code (`Ctrl+Shift+I` or click the chat icon)
2. Type:
   ```
   Use the figma MCP to get a screenshot of this design:
   https://www.figma.com/design/JybyVKEZh6fBpelEb3py3g/Homepage-Redesign-MVP-2-2023?node-id=9173-36419
   ```
3. VS Code will prompt: **"Enter Figma Personal Access Token (starts with figd_)"**
4. Paste your `figd_...` token into the **password prompt** (not in the chat)
5. Copilot will return a screenshot and design breakdown ✅

### Test the Aileron Server

1. In Copilot Chat, type:
   ```
   Use the aileronmcpserver to list all available Aileron components
   ```
2. VS Code will prompt for your GitHub token
3. Copilot will return a list of Aileron Design System components ✅

### Test the GitHub Server

1. In Copilot Chat, type:
   ```
   Use the github MCP to list open issues in AAInternal/aileron-web-angular
   ```
2. Copilot will return the current open issues list ✅

---

## 7. How to Use MCP with Copilot

### Figma → Angular Code Generation

You can paste any Figma design URL and ask Copilot to generate Angular code:

```
Take this Figma design and generate an Angular component using the Aileron Design System:
https://www.figma.com/design/JybyVKEZh6fBpelEb3py3g/Homepage-Redesign-MVP-2-2023?node-id=9173-36419
```

Copilot will:
1. Fetch the Figma design context (layout, colors, fonts, spacing)
2. Map components to Aileron Design System equivalents
3. Generate `.ts`, `.html`, and `.scss` files in Angular style

### Aileron Component Lookup

```
Use aileronmcpserver to get docs for the agc-button component
```

### Create a GitHub Issue from Design Notes

```
Use the github MCP to create an issue in AAInternal/aileron-web-angular 
titled "Homepage Search Widget - Mobile Layout" with details about the 
flight booking form from the Figma design
```

---

## 8. Troubleshooting

### ❌ "Figma server not showing in MCP: List Servers"

**Cause:** `mcp.json` is in the wrong location.

**Fix:**
```bash
mkdir -p .vscode
cp mcp.json .vscode/mcp.json
```
Then reload VS Code: `Cmd+Shift+P` → `Developer: Reload Window`

---

### ❌ "aileronmcpserver fails to start"

**Cause:** Docker image not built or Docker not running.

**Fix:**
```bash
# Check Docker is running
docker info

# Rebuild the image
cd aileronmcpserver
docker build -t aileron-mcp-server:latest .
```

---

### ❌ "github server fails — npx not found"

**Cause:** The `npx` path in `mcp.json` is hardcoded to another user's machine.

**Fix:** Find your own `npx` path:
```bash
which npx
```

Then update `.vscode/mcp.json`:
```json
"command": "/path/to/your/npx"
```

Replace `/Users/aa278294/.nvm/versions/node/v22.22.0/bin/npx` with the output of `which npx`.

---

### ❌ "Token is invalid or expired"

**Fix:** Generate a new token (see [Step 5](#5-getting-your-tokens)) and re-enter it when VS Code prompts.

---

### ❌ "Copilot doesn't seem to be using MCP tools"

**Fix:** Make sure you're using the **Copilot Chat panel** (not inline completions). Type `@` in the chat to see available agents, or explicitly mention the tool:

```
Use the figma MCP to...
Use the aileronmcpserver to...
```

---

## 9. Security Rules

These are **mandatory** for all developers on this project:

| Rule | Details |
|---|---|
| ✅ Never paste tokens in chat | Always enter tokens in VS Code's secure password prompt |
| ✅ Never commit tokens to git | `.vscode/mcp.json` should NOT be in `.gitignore` (it has no tokens in it — tokens are entered at runtime) |
| ✅ Rotate tokens regularly | Set expiration dates of 30–90 days on all PATs |
| ✅ Revoke compromised tokens immediately | Go to GitHub/Figma settings and delete the token |
| ✅ Use `"password": true` | The `figma_token` input already has this — don't remove it |
| ❌ Never share tokens in Slack, email, or docs | Even in "private" messages |

### Why `.vscode/mcp.json` Is Safe to Commit

The config file uses **input references** like `${input:figma_token}` — these are placeholders, NOT real tokens. VS Code replaces them at runtime by prompting you. The actual token is stored in VS Code's secure credential store, not in any file.

```json
// ✅ Safe — this is what's in the file (a placeholder)
"X-Figma-Token": "${input:figma_token}"

// ❌ Unsafe — NEVER do this
"X-Figma-Token": "figd_yourActualTokenHere"
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────┐
│              MCP Quick Reference                        │
├─────────────────┬───────────────────────────────────────┤
│ Config file     │ .vscode/mcp.json  (NOT mcp.json)      │
│ List servers    │ Cmd+Shift+P → MCP: List Servers        │
│ Reload window   │ Cmd+Shift+P → Developer: Reload Window │
│ GitHub token    │ github.com/settings/tokens             │
│ Figma token     │ figma.com → Settings → Access Tokens  │
│ Docker image    │ aileron-mcp-server:latest              │
├─────────────────┴───────────────────────────────────────┤
│ 3 Servers: aileronmcpserver | github | figma            │
└─────────────────────────────────────────────────────────┘
```

---

*For questions, contact the platform team or open an issue in `AAInternal/aileron-web-angular`.*
