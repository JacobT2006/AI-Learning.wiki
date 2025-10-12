# Setting Up a Local MCP Environment with Claude Desktop and Docker Desktop on Mac

This guide explains how to set up a local environment on your Mac for working with the **Model Context Protocol (MCP)** using **Claude Desktop** and **Docker Desktop**. The goal is to create a simple yet flexible setup where you can test and build projects that use MCP — a protocol that enables different AI tools and services to communicate by sharing context.

By the end of this guide, you’ll have Claude Desktop running alongside Docker containers that can send and receive context using MCP. We will walk through installing the necessary tools, configuring connections between them, and ensuring everything works smoothly together.

> **Note:** All scripts and commands provided in this guide are based on my personal use case. Alternative options or variations will be noted in footnotes where applicable.

## Setup Instructions

### 1. Install Docker Desktop

First, install [Docker Desktop App](https://docs.docker.com/desktop/setup/install/mac-install).

Alternatively, install through Homebrew: 

```bash
  brew install --cask docker
```

### 2. Install a Large Language Model (LLM) Application

Next, install your choice Application links listed below.<br>

-[Claude Desktop](https://claude.ai/download)<br>
-[LM Studio](https://lmstudio.ai)<br>
-[GPT4All](https://www.nomic.ai/gpt4all)<br>
-[Ollama](https://ollama.com/download)<br>

What I used through homebrew:

```bash
  brew install --cask claude 
```

### 3. Enable MCP in Docker

Open Docker and enable MCP. If it is not enabled by default, activate it in settings.

![Docker Reference MCP](https://github.com/JacobT2006/MCP-setup/blob/main/Assets/dockerReferenceMCP.png)

### 4. Connect LLM Application to Docker

Go to **Clients** under **MCP Toolkits** and connect the desired application to docker.

![Docker Reference Clients](https://github.com/JacobT2006/MCP-setup/blob/main/Assets/dockerReferenceClients.png)

### 5. Run MCP Servers from catalog

Next within Docker go to catalog an choose MCP servers to run.
> **Important:** If your LLM application is open when adding new MCP server quit and reopen app.

![Docker Reference Servers](https://github.com/JacobT2006/MCP-setup/blob/main/Assets/dockerReferenceServers.png)

### Tips
#### - Keep Docker running in the background.
#### - Keep both the applications up to date.
#### - This for sure works on macOS Tahoe on sillicon
#### - Ensure your computer has the right hardware to run these applications.

### Summary
This guide helps you set up a local AI tool using MCP on your Mac. You install Docker and an app like Claude Desktop, turn on MCP in Docker, and connect them so they can work together. Once it’s set up, the AI runs on your computer instead of the cloud, which can be faster, more private, or just more fun to mess around with. It’s a pretty straightforward setup once you have everything installed.

***

# Setting Up a Local MCP Environment with Gemini CLI and Docker Desktop on Mac

This section is to utilize docker and the MCP tool kit along with Gemini CLI. (Assumes you have docker already if not follow steps above)

## Setup Instructions

### 1. Quick Install of Gemini CLI

#### Run instantly with npx

Using npx (no installation required)

```bash
  npx https://github.com/google-gemini/gemini-cli
```

#### Install globally with npm

```bash
  npm install -g @google/gemini-cli
```

#### Install globally with Homebrew (macOS/Linux)

```bash
  brew install gemini-cli
```

#### System Requirements

- Node.js version 20 or higher
- macOS, Linux, or Windows

### 2. Quick run 

Complete a quick run to ensure everything is running properly with no issues.

```bash
  gemini
```

### 3. Enable Docker MCP Toolkit

```bash
  nano ~/.gemini/settings.json
```

Input what is listed below.

```
{
  "theme": "Default",
  "selectedAuthType": "oauth-personal",
  "mcpServers": {
    "MCP_DOCKER": {
      "command": "docker",
      "args": ["mcp", "gateway", "run"],
      "env": {}
    }
  }
}
```

### 4. Check everything is running

Once again call gemini

```bash
  gemini
```

Then check that with docker running the MCP servers are working.

```
/mcp
```

Lastly ask the model to check the connection by saying ```"List of all running containers on my system"```.

### Summary
This guide helps you set up a local AI environment using MCP (Model Context Protocol) and Gemini CLI on your Mac. You’ll install Docker and Gemini CLI, enable MCP inside Docker, and connect the two so they can communicate.Once everything is configured, Gemini runs locally through the MCP servers instead of relying on the cloud. This setup can be faster, more private, and a lot of fun if you like experimenting with local AI tools.