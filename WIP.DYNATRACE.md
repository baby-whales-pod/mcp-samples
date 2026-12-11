# Dynatrace MCP server with `sbx`

The Dynatrace MCP server is remote (HTTP) and needs a **Platform token** sent as a `Bearer` header.
`sbx` stores the token as a secret on the host: it never enters the sandbox.

## 1. Create a Platform token (in Dynatrace)

**Access Tokens** > **Generate new token** > pick the scopes > **Generate token** > copy it (`dt0s16.…`).

Minimum scopes (the user must have them too):

- `mcp-gateway:servers:invoke`
- `mcp-gateway:servers:read`

Plus the scopes of the tools you want, for example:

- `storage:buckets:read` (run a DQL query)
- `storage:logs:read` (read logs)
- `davis-copilot:nl2dql:execute` (generate a DQL query from text)

## 2. Register the server (on the host)

Replace `<environment-name>` with your environment id (the `xxxx` in `https://xxxx.apps.dynatrace.com`).

```bash
sbx mcp add dynatrace \
  --url https://<environment-name>.apps.dynatrace.com/platform-reserved/mcp-gateway/v0.1/servers/dynatrace-mcp/mcp \
  --header 'Authorization: Bearer ${api-key}'
```

> Keep the **single quotes**: `${api-key}` is a placeholder, not a shell variable.

## 3. Store the token (on the host)

```bash
sbx secret set mcp:dynatrace:api-key
```

Paste the token when prompted. Then restart the daemon so it is picked up:

```bash
sbx daemon restart
```

## 4. Check

```bash
sbx mcp ls
sbx mcp inspect dynatrace
```

`inspect` shows the header template and whether the secret is set (never its value).

## 5. Use it in a sandbox

```bash
sbx create copilot --name demo-dynatrace --static-mcp dynatrace
sbx run --name demo-dynatrace
```

Then `list the mcp tools you have`

Already have a running sandbox?

```bash
sbx mcp load dynatrace --sandbox demo-dynatrace
```

## Rotate / remove the token

```bash
sbx secret set mcp:dynatrace:api-key   # new token
sbx daemon restart                      # existing connections keep the old value

sbx mcp rm dynatrace                    # removes the server, keeps the secret
sbx secret rm mcp:dynatrace:api-key     # removes the secret
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `401` | Token invalid or expired: rotate it (see above) |
| `403` | Missing scopes on the token **or** on your user |
| Could not connect | Wrong `<environment-name>` in the URL |
| Server skipped, no tools | Secret not set (not retried automatically): `sbx secret set …` then `sbx daemon restart` |
| Token change ignored | You forgot `sbx daemon restart` |

## Notes

- A custom `--header` only works with a remote HTTP endpoint (not with `--command` / `--local`).
- `Authorization` must always use a `${placeholder}`, never the token in clear text.
- Header secrets are **global** (shared by all your sandboxes using this server).
- Cloud sandboxes don't use this gateway: MCP servers are configured in Docker Agentic Platform instead.

## References

- [Dynatrace MCP server](https://docs.dynatrace.com/docs/dynatrace-intelligence/dynatrace-mcp)
- [sbx MCP gateway](https://docs.docker.com/ai/sandboxes/mcp-gateway/)
