## Streamable HTTP

You can use this command to install rimsage in your project:

```sh
code --add-mcp "{\"name\":\"rimsage\", \"type\": \"http\", \"url\": \"https://mcp.rimsage.com/mcp\"}"
```

If you wish to install globally, you can execute the above command in `~/.vscode/`.

You can also edit the configuration file in `./vscode/mcp.json`:

```json
{
  "servers": {
    "rimsage": {
      "type": "http",
      "url": "https://mcp.rimsage.com/mcp"
    }
  }
}
```
