In this section I will provide the how to for adding the Git MCP server to any LLM.

This Git MCP server enables controlled interaction with Git repositories. It allows the model to perform limited Git operations—such as cloning repositories, committing changes, creating branches, and viewing logs—within a secure environment. Repository access, authentication, and allowed operations are configured through the MCP.json file. Alternatively, you can manage the Git MCP server using Docker for better isolation and version control consistency which is shown before.

![lmstudiojson](https://github.com/JacobT2006/MCP-setup/blob/main/Assets/lmstudiojson.png)

#### MacOS and Windows

```
{
  "mcp": {
    "servers": {
      "git": {
        "command": "uvx",
        "args": ["mcp-server-git"]
      }
    }
  }
}
```
