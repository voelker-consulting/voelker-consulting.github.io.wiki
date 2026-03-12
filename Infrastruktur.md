# Infrastruktur-Übersicht

## Alle Services auf einen Blick

| Service | URL / Adresse | Zugangsdaten | Zweck |
|---|---|---|---|
| Hetzner Server | 178.104.31.25 | SSH: root + Passwort | Server |
| n8n | https://n8n.svetlana-voelker.de | consulting@svetlana-voelker.de / P: Bitwarden | Automatisierung |
| Weaviate | http://178.104.31.25:8080 | kein Login nötig | Vektordatenbank |
| Landing Page | https://voelker-consulting.github.io | GitHub Login | Website |
| GitHub | github.com/voelker-consulting | GitHub Account | Code + Wiki |
| Azure Portal | portal.azure.com | consulting@svetlana-voelker.de | OAuth App |
| Hetzner Console | console.hetzner.cloud | Hetzner Account | Server-Verwaltung |
| Ionos | ionos.de | Ionos Account | Domain + E-Mail |
| Anthropic | console.anthropic.com | Anthropic Account | Claude API |
| Telegram Bot | @VölkerComplianceBot | BotFather Token | Benachrichtigungen |
| Microsoft Bookings | outlook.office365.com/owa/calendar/... | Microsoft Account | Termine |

## Architektur

Kunde
  ↓ E-Mail (Betreff: AI-Compliance)
Microsoft Outlook
  ↓ Trigger (jede Minute)
n8n (https://n8n.svetlana-voelker.de)
  ↓ GraphQL Anfrage
Weaviate (http://178.104.31.25:8080)
  ↓ Relevante EU AI Act Artikel
n8n
  ↓ API Anfrage
Claude API (api.anthropic.com)
  ↓ HTML Analyse
n8n
  ↓ Antwort-Mail
Kunde bekommt Bericht
  +
Data Table (processed_emails_aiact)
  +
Telegram Benachrichtigung → Svetlana

## Docker Stack

Alle Services laufen in Docker auf dem Hetzner Server.
Konfiguration: /root/stack/docker-compose.yml

| Container | Image | Port | Zweck |
|---|---|---|---|
| stack-n8n-1 | n8nio/n8n | 5678 | Automatisierung |
| stack-weaviate-1 | weaviate:1.27.0 | 8080, 50051 | Vektordatenbank |
| stack-t2v-transformers-1 | transformers-inference | intern | Embeddings |

## Monatliche Kosten

| Service | Kosten | Anmerkung |
|---|---|---|
| Hetzner CPX22 | 5,99€ | Server + alle Docker Services |
| Claude API | ~2-5€ | Nutzungsabhängig |
| Microsoft 365 | läuft ab 01.04.2026 aus | dann Ionos ~1€/Monat |
| Alle anderen | 0€ | Open Source oder kostenlose Pläne |
| **Gesamt** | **~8-11€/Monat** | |

## Wichtige Dateien auf dem Server

| Datei | Pfad | Beschreibung |
|---|---|---|
| Docker Compose | /root/stack/docker-compose.yml | Stack-Konfiguration |
| Import Script | /root/stack/import_chunk.py | EU AI Act Import |
| EU AI Act JSON | /root/stack/eu_ai_act.json | Quelldaten |
| nginx Config | /etc/nginx/sites-available/n8n | Reverse Proxy |
| SSL Zertifikat | /etc/letsencrypt/live/n8n.svetlana-voelker.de/ | HTTPS |

## Wichtige Ablaufdaten

| Was | Wann | Aktion |
|---|---|---|
| Microsoft 365 | 01.04.2026 | Ionos IMAP/SMTP einrichten |
| SSL Zertifikat | 09.06.2026 | Automatisch erneuert |
| Azure Client Secret | 10.03.2028 | Neuen Secret anlegen |
| Weaviate Cloud Trial | abgelaufen | Self-Hosted auf Hetzner ✅ |