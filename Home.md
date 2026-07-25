This page will guide you to integrate RimSage in the Agent client.

## Codex

If you are using the _Codex CLI_, you can use this command to install RimSage in your project:

```sh
codex mcp add rimsage --url https://mcp.rimsage.com/mcp
```

If you wish to install globally, you can execute the above command in `~/.codex/`.

Whether you are using _Codex CLI_ or _Codex Desktop_, you can configure it in `~/.codex/config.toml`:

```toml
[mcp_servers.rimsage]
enabled = true
url = "https://mcp.rimsage.com/mcp"
default_tools_approval_mode = "approve"
```

## Claude Code

You can use this command to install RimSage in your project:

```sh
claude mcp add rimsage --transport http https://mcp.rimsage.com/mcp
```

If you wish to install globally, you can execute the above command in `~/.claude/`.

## opencode

If you wish to install globally, you can configure it in `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "rimsage": {
      "type": "remote",
      "url": "https://mcp.rimsage.com/mcp",
      "enabled": true
    }
  }
}
```

## TRAE

[One-click setup](trae://trae.ai-ide/mcp-import?type=http&name=rimsage&config=eyJ1cmwiOiJodHRwczovL21jcC5yaW1zYWdlLmNvbS9tY3AifQ%3D%3D)

## VS Code

You can use this command to install rimsage in your project:

```sh
code --add-mcp "{\"name\":\"rimsage\", \"type\": \"http\", \"url\": \"https://mcp.rimsage.com/mcp\"}"
```

If you wish to install globally, you can execute the above command in `~/.vscode/`.
