# OntoMCP Troubleshooting

This page covers the most common issues when using OntoMCP with VS Code MCP.

## 1) `ontoMcp` is not visible in VS Code

Symptoms:

- OntoMCP tools are not available in Codex/Chat.

Checks:

1. `.vscode/mcp.json` exists in the workspace you opened.
2. The server name is exactly `ontoMcp`.
3. The JSON is valid (no missing commas/braces).

Reference:

```json
{
  "servers": {
    "ontoMcp": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/OntoMCP/dist/index.js"],
      "env": {
        "ONTOLOGY_DIR": "/absolute/path/to/OntoMCP/examples/ontologies/retail-banking"
      }
    }
  }
}
```

## 2) Server fails to start (`dist/index.js` missing)

Symptoms:

- Errors like `Cannot find module .../dist/index.js`.

Fix:

```bash
cd /absolute/path/to/OntoMCP
npm install
npm run build
```

Then verify that `dist/index.js` exists.

## 3) Wrong or empty ontology directory

Symptoms:

- `list_ontology_packs` returns empty or unexpected results.
- `Unknown entity: <Name>` for entities you expected.

Fix:

1. Check `ONTOLOGY_DIR` in `.vscode/mcp.json`.
2. Make sure `.ttl` files exist in that directory.
3. Verify with `list_ontology_packs` and `list_domain_entities`.

## 4) `Unknown entity` from `get_entity_schema`

Symptoms:

- Tool error: `Unknown entity: ...`

Fix:

1. Call `list_domain_entities` first.
2. Copy the entity name exactly from that list (case-sensitive).
3. Call `get_entity_schema` again.

## 5) Node.js version is too old

Symptoms:

- Runtime errors when starting OntoMCP or a sample app.

Fix:

- Use Node.js LTS (or newer).
- Check version:

```bash
node -v
```

## 6) Changes to `mcp.json` do not apply

Symptoms:

- VS Code keeps using old paths/values after edits.

Fix:

1. Reload VS Code window (`Developer: Reload Window`).
2. Restart the MCP server in VS Code.
3. Check terminal output for startup logs.

## 7) Quick verification flow

1. `list_ontology_packs`
2. `list_domain_entities`
3. `get_entity_schema` for one entity from step 2
4. Optional: `validate_payload_against_ontology`

If steps 1 and 2 work, server connectivity and ontology path are usually correct.
