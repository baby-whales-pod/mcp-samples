# mcp-samples

## Context 7 and Wikipedia

```bash
sbx mcp add context7 --url https://mcp.context7.com/mcp
sbx mcp ls
sbx mcp inspect context7

sbx mcp add wikipedia --url https://wikipedia-mcp.vercel.app/mcp
sbx mcp ls
sbx mcp inspect wikipedia

sbx create copilot --name demo-mcp --static-mcp context7,wikipedia
sbx run --name demo-mcp
```

Then `list the mcp tools you have`
