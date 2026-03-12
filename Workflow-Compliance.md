# Workflow: Compliance-Agent (v4)

## Was macht dieser Workflow?
Analysiert KI-Systeme automatisch auf EU AI Act Compliance.
Kunde schickt E-Mail → Agent antwortet mit fertigem Bericht.

## Ablauf
1. Kunde schickt E-Mail an consulting@svetlana-voelker.de
   mit Betreff "AI-Compliance" und Beschreibung des KI-Systems
2. n8n erkennt die E-Mail (jede Minute wird geprüft)
3. E-Mail wird als gelesen markiert
4. E-Mail wird in Ordner "AI-Compliance_auto" verschoben
5. Weaviate sucht relevante EU AI Act Artikel
6. Claude analysiert das KI-System und erstellt HTML-Bericht
7. Kunde bekommt Antwort-Mail mit Analyse
8. Anfrage wird in Data Table gespeichert
9. Svetlana bekommt Telegram-Benachrichtigung

## Nodes (Schritte) im Detail

### 1. Maileingang (Microsoft Outlook Trigger)
- Prüft jede Minute auf neue E-Mails
- Filter: Betreff = "AI-Compliance" UND ungelesen
- Credential: Microsoft Outlook account

### 2. gelesen (Microsoft Outlook)
- Markiert die E-Mail als gelesen
- Damit sie nicht doppelt verarbeitet wird

### 3. verschieben (Microsoft Outlook)
- Verschiebt E-Mail in Ordner "AI-Compliance_auto"
- Für Übersicht im Postfach

### 4. Weaviate Node (HTTP Request)
- URL: http://178.104.31.25:8080/v1/graphql
- Sucht 5 relevanteste EU AI Act Artikel
- Grundlage für Claude-Analyse

### 5. Claude Node (HTTP Request)
- URL: https://api.anthropic.com/v1/messages
- Modell: claude-sonnet-4-6
- Max Tokens: 800
- Erstellt HTML-Analyse auf Deutsch
- Struktur: Risikokategorie, Top 3 Artikel, Pflichten, Nächste Schritte
- Artikel 4 (KI-Kompetenz) ist immer dabei

### 6. Send a message (Microsoft Outlook)
- Schickt Antwort-Mail an Absender
- Enthält Claude-Analyse als HTML
- Enthält Booking-Link für Beratungsgespräch
- Enthält Sveltana Völker Signatur

### 7. Insert row (Data Table)
- Tabelle: processed_emails_aiact
- Speichert: mail_id, absender, system_beschreibung
- Für Dokumentation und Nachverfolgung

### 8. Send a text message (Telegram)
- Bot: Völker Compliance Bot
- Chat ID: 949234419
- Nachricht: Absender + Systembeschreibung

## Credentials die benötigt werden
| Credential | Typ | Wo erstellen |
|---|---|---|
| Microsoft Outlook account | OAuth2 | Siehe Microsoft Azure Seite |
| Telegram account | API Token | @BotFather in Telegram |

## Workflow-Datei
- Dateiname: Compliance_v4.json
- Im GitHub Repository gespeichert

## Testen
1. E-Mail an consulting@svetlana-voelker.de schicken
2. Betreff: "AI-Compliance"
3. Text: Beschreibung eines KI-Systems (z.B. "KI zur Personalauswahl")
4. Warten ca. 1-2 Minuten
5. Antwort-Mail prüfen
6. Telegram-Benachrichtigung prüfen

## Troubleshooting
### "No Microsoft Outlook data found"
→ Normal beim Testen ohne echte E-Mail
→ Echte Test-Mail schicken und "Fetch Test Event" klicken

### "Could not find data table"
→ Data Table ID hat sich geändert
→ Insert row Node → Data Table neu auswählen

### Weaviate Fehler
→ Siehe Weaviate Troubleshooting Seite

### Workflow läuft nicht automatisch
→ Prüfen ob Workflow aktiviert ist (Schalter oben rechts in n8n)

## Status (12.03.2026)
- Workflow: ✓ aktiv
- Microsoft Outlook: ✓ verbunden
- Weaviate: ✓ verbunden
- Claude API: ✓ verbunden
- Telegram: ✓ verbunden
- Data Table: ✓ verbunden