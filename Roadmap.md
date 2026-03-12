# Roadmap – Offene Aufgaben und Pläne

## Legende
- ✅ Erledigt
- 🔄 In Arbeit
- 📅 Geplant (mit Datum)
- 💡 Idee (noch nicht geplant)

---

## Infrastruktur

✅ Hetzner Server aufgesetzt (CPX22, Nürnberg)
✅ Docker + Docker Compose installiert
✅ Weaviate Self-Hosted (v1.27.0)
✅ n8n Self-Hosted
✅ nginx + SSL (n8n.svetlana-voelker.de)
✅ EU AI Act Daten importiert (113 Artikel, 312 Chunks)
✅ GitHub Wiki angelegt

📅 01.04.2026 – Ionos IMAP/SMTP einrichten
   → Microsoft 365 läuft aus
   → consulting@svetlana-voelker.de zu Ionos Mail Basic migrieren
   → n8n Workflow anpassen (IMAP Trigger + SMTP Node)

📅 10.03.2028 – Azure Client Secret erneuern
   → Neuen Secret in Azure anlegen
   → In n8n Credentials aktualisieren

📅 09.06.2026 – SSL Zertifikat (erneuert sich automatisch)
   → Falls nicht automatisch: certbot renew ausführen

---

## Compliance Agent

✅ E-Mail Trigger (Microsoft Outlook)
✅ Weaviate Suche (EU AI Act)
✅ Claude Analyse (claude-sonnet-4-6)
✅ Antwort-Mail mit HTML-Bericht
✅ Data Table (processed_emails_aiact)
✅ Telegram-Benachrichtigung
✅ Microsoft Bookings (Kennenlerngespräch)

💡 Typeform statt E-Mail
   → Strukturiertere Eingabe vom Kunden
   → Name, E-Mail, KI-System-Beschreibung als Felder
   → Dann personalisierte Anrede möglich

💡 Kundenname automatisch erkennen
   → Claude soll Namen aus E-Mail-Text extrahieren
   → Personalisierte Anrede in Antwort-Mail

💡 Mehrsprachigkeit
   → Wenn E-Mail auf Englisch → Antwort auf Englisch
   → Claude erkennt Sprache automatisch

💡 PDF-Bericht als Anhang
   → Statt HTML in der Mail
   → Professioneller, kann gespeichert werden

💡 Dashboard für alle Anfragen
   → Übersicht über alle analysierten KI-Systeme
   → Statistiken: wie viele, welche Risikokategorien

---

## EU AI Act Auto-Update

📅 Geplant (Q2 2026)
Workflow der automatisch prüft ob neue Version des EU AI Act
veröffentlicht wurde und die Daten in Weaviate aktualisiert.

Geplanter Ablauf:
1. Scheduled Trigger (monatlich)
2. HTTP Request → EUR-Lex API oder Official Journal EU
3. Vergleich mit aktueller Version
4. Falls neue Version → JSON herunterladen
5. Chunking und Import in Weaviate
6. Telegram-Benachrichtigung: "EU AI Act wurde aktualisiert!"

---

## LinkedIn Automation

💡 Idee: n8n postet automatisch auf LinkedIn
- Switch-Node: Thema auswählen
- Claude schreibt Post
- Telegram: Post zur Freigabe schicken
- Nach Freigabe: LinkedIn API Post
- Frequenz: Mo/Mi/Fr

---

## Master-Studium Integration

💡 Obsidian als Wissensbasis
- Notizen aus Vorlesungen strukturiert speichern
- Verbindung zu n8n: automatisch dokumentieren
- RAG über eigene Notizen

---

## Geschäftsentwicklung

🔄 NRW.Mikrodarlehen Antrag (10.000€)
   → In Bearbeitung
   → Ansprechpartner: Eva Maria Wobbe (WirtschaftsSTARTERCENTER)

🔄 TÜV Rheinland AI Agent Builder Training
   → Start: 18.03.2026
   → Dauer: 12 Wochen

📅 Sommer 2026 – Entscheidung: Consulting oder Anstellung
   → Falls Consulting nicht stabil: Bewerbung Digitalisierungsmanagerin
   → Aktuelle Bewerbung: Wirtschaftsbetriebe Duisburg (Deadline 31.03.2026)