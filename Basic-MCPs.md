
Here is some basic MCP servers you can add to any program that utilizes a Language model of any type

## FIlesystem

This basic MCP server will allow limited access to your local files based on given you will add this to the MCP.json file that is provided unless you use docker to manage your MCP servers. 

![lmstudiojson](https://github.com/JacobT2006/MCP-setup/blob/main/Assets/lmstudiojson.png)

#### MacOS

```
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Desktop",
        "/Users/username/Downloads"
      ]
    }
  }
}
```

#### Windows

```
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\username\\Desktop",
        "C:\\Users\\username\\Downloads"
      ]
    }
  }
}
```

## Git

Another common one to do is git which adds access for llm to push, pull, etc. from Github. 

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
