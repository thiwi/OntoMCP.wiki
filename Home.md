# OntoMCP Wiki

Diese Seite zeigt den schnellen Einstieg in OntoMCP:

- OntoMCP lokal starten
- Ontologien ablegen
- Integration in VS Code (MCP)
- Beispielabfragen ohne Code-Implementierung

## Weiterführend

- [Troubleshooting](Troubleshooting)

## 1) OntoMCP starten

Voraussetzungen:

- Node.js (empfohlen: aktuelle LTS)
- Lokales Repo, z. B. `~/Code/OntoMCP`

Start:

```bash
cd ~/Code/OntoMCP
npm install
npm run build
npm run start
```

Der Server läuft dann auf `stdio` und lädt standardmäßig eine Ontologie aus dem Repo (falls vorhanden).

## 2) Wo kommen die Ontologien hin?

Empfohlen:

- Lege Ontologien als Pack unter `examples/ontologies/<pack-name>` ab.
- Beispielstruktur:
  - `examples/ontologies/retail-banking/retail-banking.ttl`

Alternativ kannst du ein beliebiges Verzeichnis nutzen und den Pfad explizit setzen:

```bash
ONTOLOGY_DIR=/absolute/path/to/your-ontology-pack npm run start
```

## 3) VS Code Integration (MCP)

Lege in deinem Projekt eine Datei `.vscode/mcp.json` an und registriere den OntoMCP-Server als `stdio`-Server.

Beispiel:

```json
{
  "servers": {
    "ontoMcp": {
      "type": "stdio",
      "command": "node",
      "args": ["/Users/<you>/Code/OntoMCP/dist/index.js"],
      "env": {
        "ONTOLOGY_DIR": "/Users/<you>/Code/OntoMCP/examples/ontologies/retail-banking"
      }
    }
  }
}
```

Danach kann ein Agent in VS Code direkt MCP-Tools wie `list_ontology_packs`, `list_domain_entities`, `get_entity_schema` und `validate_payload_against_ontology` verwenden.

### Screenshot: `mcp.json` + Beispiel-Prompt

![VS Code MCP config and prompt](images/scrn1.png)

## 4) Einfache Ontologie-Abfrage (ohne Implementierung)

Beispiel-Prompt für eine reine Abfrage:

- "Query ontoMcp with `list_ontology_packs` and show me which ontology packs are available, including their metadata."

Das Ergebnis zeigt z. B. den aktiven Pack und Metadaten (`pack_id`, `entity_count`, `warning_count`, `loaded_at`, `active`).

### Screenshot: reine Ontologie-Abfrage

![Simple ontology query](images/scrn3.png)

## 5) Schema in einer Beispielanwendung anzeigen

Wenn eine einfache Beispiel-Webapp den MCP-Toolcall `get_entity_schema` ausführt, kann das resultierende JSON Schema direkt in der UI angezeigt werden.

### Screenshot: Schema-Ansicht in der Beispielanwendung

![Schema in sample app](images/scrn2.png)

## 6) Nützliche Prompts

- "Use MCP server `ontoMcp` and list all available ontology entities."
- "Call `get_entity_schema` for `Card` and summarize required vs optional fields."
- "Validate this payload with `validate_payload_against_ontology` for entity `Card`."
