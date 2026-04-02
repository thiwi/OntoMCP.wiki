# OntoMCP Troubleshooting

Diese Seite sammelt die häufigsten Probleme bei OntoMCP + VS Code MCP.

## 1) `ontoMcp` wird in VS Code nicht gefunden

Symptome:

- In Codex/Chat sind keine OntoMCP-Tools sichtbar.

Checks:

1. Datei `.vscode/mcp.json` existiert im geöffneten Workspace.
2. Der Servername ist korrekt (`ontoMcp`).
3. JSON ist gültig (keine fehlenden Kommas/Klammern).

Referenz:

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

## 2) Server startet nicht (`dist/index.js` fehlt)

Symptome:

- Fehler wie `Cannot find module .../dist/index.js`.

Fix:

```bash
cd /Users/<you>/Code/OntoMCP
npm install
npm run build
```

Danach prüfen, ob `dist/index.js` vorhanden ist.

## 3) Falsches oder leeres Ontologie-Verzeichnis

Symptome:

- `list_ontology_packs` zeigt nichts oder unerwartete Inhalte.
- `Unknown entity: <Name>` trotz erwarteter Entity.

Fix:

1. `ONTOLOGY_DIR` in `.vscode/mcp.json` prüfen.
2. Sicherstellen, dass dort `.ttl`-Dateien liegen.
3. Mit `list_ontology_packs` und `list_domain_entities` gegenprüfen.

## 4) `Unknown entity` bei `get_entity_schema`

Symptome:

- Tool-Fehler: `Unknown entity: ...`

Fix:

1. Erst `list_domain_entities` aufrufen.
2. Entity-Name exakt aus der Liste übernehmen (Groß-/Kleinschreibung beachten).
3. Dann `get_entity_schema` erneut aufrufen.

## 5) Node-Version zu alt

Symptome:

- Startfehler beim OntoMCP-Server oder im Beispielprojekt.

Fix:

- Node.js LTS (oder neuer) verwenden.
- Version prüfen:

```bash
node -v
```

## 6) Änderungen in `mcp.json` greifen nicht

Symptome:

- Trotz Anpassungen nutzt VS Code alte Pfade/Werte.

Fix:

1. VS Code Fenster neu laden (`Developer: Reload Window`).
2. MCP-Server in VS Code stoppen/starten.
3. Terminal-Output auf Start-Logs prüfen.

## 7) Schnelltest in der richtigen Reihenfolge

1. `list_ontology_packs`
2. `list_domain_entities`
3. `get_entity_schema` für eine Entity aus Schritt 2
4. Optional: `validate_payload_against_ontology`

Wenn Schritt 1 und 2 funktionieren, sind Serververbindung und Ontologiepfad in der Regel korrekt.
