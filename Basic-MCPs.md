
Here is some basic MCP servers you can add to any program that utilizes a Language model of any type

## Git

Another common one to do is git which adds access for llm to push, pull, etc. from Github. 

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
