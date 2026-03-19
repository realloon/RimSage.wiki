This page guides you through integrating rimsage across different Agent clients.

## [Codex](./Codex)

```sh
codex mcp add rimsage --url https://mcp.rimsage.com/mcp
```

## [Claude Code](./Claude-Code)

```sh
claude mcp add rimsage --transport http https://mcp.rimsage.com/mcp
```

## [Gemini CLI](./Gemini-CLI)

```sh
gemini mcp add rimsage --transport http https://mcp.rimsage.com/mcp
```

## [TRAE](./TRAE)

<a href="trae://trae.ai-ide/mcp-import?type=http&name=rimsage&config=eyJ1cmwiOiJodHRwczovL21jcC5yaW1zYWdlLmNvbS9tY3AifQ%3D%3D">One-click setup</a>

## [VS Code](./VS-Code)

```sh
code --add-mcp "{\"name\":\"rimsage\", \"type\": \"http\", \"url\": \"https://mcp.rimsage.com/mcp\"}"
```
