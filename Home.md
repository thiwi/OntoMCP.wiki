# OntoMCP Wiki

This wiki provides a practical getting-started guide for OntoMCP:

- Start OntoMCP locally
- Use OntoMCP as a CLI ontology linter
- Organize ontology packs
- Integrate OntoMCP with VS Code (MCP)
- Run ontology queries without implementing application code

## Further Reading

- [Why OntoMCP?](Why-OntoMCP)
- [Troubleshooting](Troubleshooting)

## 1) Start OntoMCP

Prerequisites:

- Node.js (recommended: current LTS)
- Local clone of the OntoMCP repository

Start command sequence:

```bash
cd /absolute/path/to/OntoMCP
npm install
npm run build
npm run start
```

The server runs over `stdio` and loads an ontology pack from the configured ontology directory.

CLI usage options:

- From source checkout (always available):
  - `node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack`
- Via npm (`npx`) after package publish:
  - `npx ontomcp lint /absolute/path/to/ontology-pack`

## 2) CLI lint mode (optional CI gate)

You can lint ontology packs from the CLI:

```bash
# report warnings
node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack

# fail on warnings (for CI)
node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack --fail-on-warnings

# explicit boolean forms
node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack --fail-on-warnings=true
node /absolute/path/to/OntoMCP/dist/cli.js lint /absolute/path/to/ontology-pack --fail-on-warnings=false
```

Command behavior:

- Exit code `0`: no lint failure
- Exit code `1`: warnings found with `--fail-on-warnings` (or runtime failure)
- Exit code `2`: invalid CLI usage

Lint UX behavior:

- unknown options fail with a clear message (`Unknown option: ...`)
- fatal lint errors are shown as concise text (`Lint failed: ...`)
- set `ONTOMCP_DEBUG=1` to include stacktraces

## 3) Where to place ontology packs

Recommended structure inside the OntoMCP repository:

- `examples/ontologies/<pack-name>/`
- Example: `examples/ontologies/retail-banking/retail-banking.ttl`

You can also point OntoMCP to any external ontology directory:

```bash
ONTOLOGY_DIR=/absolute/path/to/ontology-pack npm run start
```

## 4) VS Code integration (MCP)

Create `.vscode/mcp.json` in your project and register OntoMCP as a `stdio` MCP server.

Example:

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

After this, an agent in VS Code can call OntoMCP tools such as:

- `list_ontology_packs`
- `list_domain_entities`
- `get_entity_schema`
- `validate_payload_against_ontology`

### Screenshot: `mcp.json` + example prompt

![VS Code MCP config and prompt](images/scrn1.png)

## 5) Simple ontology query (no code implementation)

Example prompt:

- "Query ontoMcp with `list_ontology_packs` and show me which ontology packs are available, including their metadata."

Typical result includes metadata like `pack_id`, `entity_count`, `warning_count`, `loaded_at`, and `active`.

### Screenshot: simple ontology query

![Simple ontology query](images/scrn3.png)

## 6) Schema view in a sample app

A minimal sample app can call `get_entity_schema` and render the returned JSON Schema in the UI.

### Screenshot: schema displayed in sample app

![Schema in sample app](images/scrn2.png)

## 7) Useful prompts

- "Use MCP server `ontoMcp` and list all available ontology entities."
- "Call `get_entity_schema` for `Card` and summarize required vs optional fields."
- "Validate this payload with `validate_payload_against_ontology` for entity `Card`."
