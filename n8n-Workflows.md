# n8n Workflows – Übersicht

## Was ist n8n?
n8n ist ein Automatisierungstool – es verbindet verschiedene
Dienste miteinander ohne dass man programmieren muss.
Jeder "Node" (Knoten) ist ein Schritt im Prozess.

## Zugang
- URL: https://n8n.svetlana-voelker.de
- Benutzer: consulting@svetlana-voelker.de
- Passwort: Bitwarden

## Aktive Workflows
| Name | Status | Beschreibung | Seite |
|---|---|---|---|
| Compliance v4 | ✓ Aktiv | EU AI Act Analyse per E-Mail | [Compliance-Agent](Workflow-Compliance) |

## Geplante Workflows
| Name | Status | Beschreibung |
|---|---|---|
| EU AI Act Update-Check | Geplant | Prüft automatisch ob neue Version vorhanden |
| LinkedIn Post Automation | Geplant | Postet automatisch auf LinkedIn |

## Credentials in n8n
Folgende Zugänge sind in n8n gespeichert:
| Name | Typ | Zweck |
|---|---|---|
| Microsoft Outlook account | OAuth2 | E-Mails lesen und senden |
| Telegram account | API Token | Benachrichtigungen |

## Workflow exportieren/importieren
### Exportieren:
Workflow öffnen → drei Punkte oben rechts → "Download"
→ JSON-Datei wird gespeichert

### Importieren:
Workflows → Pfeil neben "Add Workflow" → "Import from file"
→ JSON-Datei auswählen

### Wichtig nach Import:
- Alle Credentials neu verbinden (rote Ausrufezeichen)
- Data Table ID prüfen (Insert row Node)
- Workflow aktivieren (Schalter oben rechts)