# Claribill für Claude Code und Claude

Offizieller Marketplace der AdSimple GmbH für das [Claribill](https://www.claribill.com/)-Plugin.

## Installation in Claude Code

```bash
claude plugin marketplace add AdSimple-GmbH/claribill-claude-plugin
claude plugin install claribill@claribill
claude mcp login plugin:claribill:claribill
```

Die Anmeldung öffnet Claribill im Browser. Dort wählen Sie genau eine Firma und
bestätigen die Berechtigungen (alternativ in Claude Code über `/mcp`). Abmelden in Claude Code:
`claude mcp logout plugin:claribill:claribill`.

## Claude (claude.ai, Desktop, Mobile)

Fügen Sie in Claude unter **Anpassen → Connectors → Hinzufügen → Benutzerdefinierten Connector
hinzufügen** die URL `https://www.claribill.com/api/mcp` hinzu und wählen Sie **Verbinden**.

## Funktionsumfang

Kunden und Produkte suchen und anzeigen, sichtbare Rechnungen und Gutschriften lesen,
Rechnungsentwürfe berechnen und nach ausdrücklicher Bestätigung als Entwurf speichern.
Keine Finalisierung, kein Versand, keine Zahlungen, keine Stammdatenänderung.

Anleitung: https://www.claribill.com/docs/claude-plugin · Support: https://www.claribill.com/support ·
[Datenschutz](https://www.claribill.com/datenschutz) · [AGB](https://www.claribill.com/agb)

---

**English:** Claude Code marketplace for the Claribill plugin. Install and sign in with
the three commands above, or add `https://www.claribill.com/api/mcp` as a custom connector in
Claude. The plugin finds existing customers and products, reads visible invoices and
credit notes and saves invoice drafts only after explicit confirmation. Guide:
https://www.claribill.com/en/docs/claude-plugin

Dieses Repository wird automatisch aus dem Claribill-Quellcode erzeugt; Änderungen
bitte nicht hier vornehmen.
