# Völker Consulting – Technische Dokumentation

## Was ist das hier?
Diese Dokumentation beschreibt die komplette technische Infrastruktur von Völker Consulting.

## Wer ist verantwortlich?
- Inhaberin: Svetlana Völker
- E-Mail: consulting@svetlana-voelker.de
- Telegram: @svetatelegramm

## Seiten dieser Dokumentation
- [Server Setup](Server-Setup)
- [Weaviate](Weaviate)
- [n8n Workflows](n8n-Workflows)
- [EU AI Act Agent](EU-AI-Act-Agent)
- [Microsoft Azure]([Microsoft Azure](Microsoft-Azure--App-Registration))
- [Infrastruktur-Übersicht](Infrastruktur)
- [Entscheidungslog](Entscheidungslog)
- [Roadmap](Roadmap)

## Was habe ich gebaut?
Einen automatischen EU AI Act Compliance-Agenten:
1. Kunde schickt E-Mail mit Betreff "AI-Compliance" an consulting@svetlana-voelker.de
2. n8n erkennt die E-Mail automatisch
3. Weaviate durchsucht den EU AI Act nach relevanten Artikeln
4. Claude (Anthropic KI) analysiert das KI-System und erstellt einen Bericht
5. Kunde bekommt automatisch eine fertige Analyse zurück
6. Ich bekomme eine Telegram-Benachrichtigung
7. Anfrage wird in einer Tabelle gespeichert

## Alle wichtigen URLs
| Service | URL |
|---|---|
| Landing Page | https://voelker-consulting.github.io |
| n8n (Workflow-Tool) | https://n8n.svetlana-voelker.de |
| Booking-Link | https://outlook.office365.com/owa/calendar/VlkerAIComplianceBeratung@svetlana-voelker.de/bookings/ |
| GitHub Repository | https://github.com/voelker-consulting/voelker-consulting.github.io |
| Hetzner Server | https://console.hetzner.cloud |
| Azure Portal | https://portal.azure.com |

## Monatliche Kosten
| Service | Kosten |
|---|---|
| Hetzner Server (CPX22) | 5,99€/Monat |
| Claude API (Anthropic) | ~2-5€/Monat (nutzungsabhängig) |
| Gesamt | ~8-11€/Monat |

## Wichtige Ablaufdaten
| Was | Wann |
|---|---|
| Microsoft 365 Business Basic | 01.04.2026 → dann Ionos IMAP/SMTP |
| Azure Client Secret | 10.03.2028 |
| SSL Zertifikat (Let's Encrypt) | 09.06.2026 (erneuert sich automatisch) |

## Aktuelle Infrastruktur
- Server: Hetzner CPX22, Nürnberg
- IP: 178.104.31.25
- OS: Ubuntu 24.04
- Stack: Docker, Weaviate, n8n

