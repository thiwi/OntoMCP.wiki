# OntoMCP Troubleshooting

This page covers the most common issues when using OntoMCP with VS Code MCP.

## 0) `ontomcp lint` command not found

Symptoms:

- `ontomcp: command not found`

Fix:

1. Build OntoMCP first:
   - `cd /absolute/path/to/OntoMCP && npm install && npm run build`
2. Run the built CLI directly if global linking is not configured:
   - `node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack`
3. If using npm package execution, verify that the package is published and `bin` resolution works in your environment.

## 0a) `npx ontomcp ...` fails (`404` or package not found)

Symptoms:

- `npx` cannot resolve `ontomcp`.

Fix:

1. Run from source checkout instead:
   - `node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack`
2. Or publish/install the package first, then retry `npx ontomcp ...`.

## 0b) `Unknown option: ...` from lint command

Symptoms:

- Lint exits with code `2` and prints `Unknown option: --...`.

Fix:

1. Use only supported options:
   - `--fail-on-warnings`
   - `--fail-on-warnings=true`
   - `--fail-on-warnings=false`
2. Remove unsupported flags such as `-v` or custom options.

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

## 7) Lint fails in CI with `--fail-on-warnings`

Symptoms:

- CI step exits with code `1` after lint report shows warnings.

Fix:

1. Keep `--fail-on-warnings` if you want strict quality gates.
2. Address ontology warnings first (for example unsupported semantics).
3. If your pipeline is advisory-only, run lint without `--fail-on-warnings`.

## 7b) Need stacktrace for lint failures

Symptoms:

- Lint shows only concise fatal message (`Lint failed: ...`), but you need full stack details.

Fix:

```bash
ONTOMCP_DEBUG=1 node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack --fail-on-warnings
```

## 8) Quick verification flow

1. `list_ontology_packs`
2. `list_domain_entities`
3. `get_entity_schema` for one entity from step 2
4. Optional: `validate_payload_against_ontology`
5. Optional: `node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack --fail-on-warnings`

If steps 1 and 2 work, server connectivity and ontology path are usually correct.
