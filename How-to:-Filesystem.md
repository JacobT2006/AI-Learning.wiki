In this section I will provide the how to for adding the FileSystem MCP server to Claude desktop

The Filesystem MCP server provides limited and controlled access to your local file system. It allows the model to read or write files only within explicitly defined directories. You can configure its permissions and root paths in the provided MCP.json file, or alternatively, you can manage it using Docker for containerized isolation and security.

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
