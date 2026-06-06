# Technoarcanum — Odysseus fork notes

This branch (`technoarcanum`) holds Technoarcanum-specific config on top of upstream Odysseus.

## Our files (do not overwrite on merge)

| File | Purpose |
|------|---------|
| `compose.yaml` | Podman compose for Technoarcanum — Ollama backend via ai-internal network, nomic-embed-text embeddings, Doppler password injection |
| `.gitignore` additions | `.env`, `data/`, `logs/` — prevent secrets/state from being committed |
| `TECHNOARCANUM.md` | This file |

## Pulling a new upstream release

```bash
cd ~/AI/odysseus
git fetch upstream
git merge upstream/master
# Resolve conflicts — keep our compose.yaml and .gitignore additions
git push origin technoarcanum

# Bump the submodule pointer in the parent repo
cd ~/AI
git add odysseus
git commit -m "chore(submodule): bump odysseus to upstream vX.Y.Z"
git push
```

## Remotes

| Remote | URL |
|--------|-----|
| `origin` | `https://github.com/dluxcru/odysseus.git` |
| `upstream` | `https://github.com/pewdiepie-archdaemon/odysseus.git` |

## Starting Odysseus

```bash
cd ~/AI/odysseus
doppler run --project mcp-servers --config prd -- docker compose -f compose.yaml up -d
```

Always use `-f compose.yaml` — the repo also ships `docker-compose.yml` which adds SearXNG on `:8080`, conflicting with Homer.

## MCP connections

- playwright-mcp: SSE at `http://host.docker.internal:8931/sse` — add via Odysseus UI Settings → MCP
- stdio MCPs (Linear, Todoist, etc.): pending Podman socket decision (DLU-187)
