## Streamable HTTP

When using remote MCP in *Codex*, you may need to write the following configuration in `~/.codex/config.toml`:

```toml
[features]
rmcp_client = true
```

If you are using the *Codex CLI*, you can use this command to install rimsage in your project:

```sh
codex mcp add rimsage --url https://mcp.rimsage.com/mcp
```

If you wish to install globally, you can execute the above command in `~/.codex/`.

Whether you are using *Codex CLI* or *Codex Desktop*, you can configure it in `~/.codex/config.toml`:

```toml
[features]
rmcp_client = true

[mcp_servers.rimsage]
url = "https://mcp.rimsage.com/mcp"
```