# Entscheidungslog

## Was ist das?
Hier werden alle wichtigen Entscheidungen dokumentiert –
warum wir was gewählt haben. So kann man später nachvollziehen
warum die Infrastruktur so aufgebaut ist wie sie ist.
Wichtig für EU AI Act Konformität des eigenen Systems.

---

## 01.03.2026 – Weaviate Cloud vs. Self-Hosted
**Entscheidung:** Self-Hosted auf Hetzner

**Optionen die wir hatten:**
- Weaviate Cloud (kostenlos nur 14 Tage, danach ~25€/Monat)
- Self-Hosted auf Hetzner (bereits in 5,99€/Monat enthalten)

**Warum Self-Hosted:**
- Keine laufenden Zusatzkosten
- Daten bleiben in Deutschland
- Volle Kontrolle über die Daten
- DSGVO-konform

---

## 01.03.2026 – OpenAI Embeddings vs. lokales Modell
**Entscheidung:** Lokales Transformer-Modell (text2vec-transformers)

**Optionen die wir hatten:**
- OpenAI text-embedding-3-small (kostet pro Anfrage)
- Lokales Modell auf Hetzner Server (kostenlos)

**Warum lokales Modell:**
- Keine laufenden Kosten für Embeddings
- Keine Abhängigkeit von OpenAI
- Daten verlassen den Server nicht
- 4GB RAM auf Hetzner reicht für das Modell

**Welches Modell:**
sentence-transformers-multi-qa-MiniLM-L6-cos-v1
→ Gut für Frage-Antwort Suche, leichtgewichtig, Deutsch unterstützt

---

## 05.03.2026 – KfW Kredit vs. NRW.Mikrodarlehen
**Entscheidung:** NRW.Mikrodarlehen (10.000€ beantragt)

**Optionen die wir hatten:**
- KfW Kredit über Sparkasse Vest Recklinghausen
- NRW.Mikrodarlehen über WirtschaftsSTARTERCENTER

**Warum NRW.Mikrodarlehen:**
- Bessere Konditionen für Gründer
- Regionaler Ansprechpartner (Eva Maria Wobbe)
- Passt besser zur aktuellen Unternehmensgröße

---

## 10.03.2026 – n8n Cloud vs. Self-Hosted
**Entscheidung:** Self-Hosted auf Hetzner

**Optionen die wir hatten:**
- n8n Cloud (kostenpflichtig ab bestimmter Nutzung)
- Self-Hosted auf Hetzner (bereits in 5,99€/Monat enthalten)

**Warum Self-Hosted:**
- Kostenersparnis
- Bereits Hetzner Server vorhanden
- Volle Kontrolle

---

## 10.03.2026 – IP-Adresse vs. Domain für n8n
**Entscheidung:** Domain mit HTTPS (n8n.svetlana-voelker.de)

**Warum:**
- Microsoft Azure OAuth2 erfordert HTTPS
- Ohne HTTPS kein Microsoft Outlook in n8n möglich
- Professioneller und einfacher zu merken

**Was wir gemacht haben:**
- DNS A-Record bei Ionos: n8n → 178.104.31.25
- nginx als Reverse Proxy installiert
- SSL Zertifikat per Let's Encrypt

---

## 11.03.2026 – Microsoft 365 vs. Ionos IMAP/SMTP
**Entscheidung:** Bis 01.04.2026 Microsoft, dann Ionos

**Situation:**
- Microsoft 365 Business Basic läuft zum 01.04.2026 aus
- Domain svetlana-voelker.de ist noch an Microsoft gebunden
- Ionos Mail Basic kann nicht parallel zu Microsoft genutzt werden

**Plan ab 01.04.2026:**
1. Microsoft 365 läuft aus
2. Ionos Mail Basic für consulting@svetlana-voelker.de bestellen
3. n8n Workflow anpassen:
   - Outlook Trigger → IMAP Trigger
   - Outlook Send → SMTP Node
   - IMAP Server: imap.ionos.de Port 993
   - SMTP Server: smtp.ionos.de Port 587

---

## 11.03.2026 – Dokumentationssystem
**Entscheidung:** GitHub Wiki für technische Doku

**Optionen die wir hatten:**
- Obsidian (lokal, privat)
- Notion (online, strukturiert)
- GitHub Wiki (beim Code, öffentlich)

**Warum GitHub Wiki:**
- Direkt beim Repository
- Versioniert (man sieht was wann geändert wurde)
- Kostenlos
- Für andere lesbar (falls jemand übernehmen muss)

**Obsidian zusätzlich für:**
- Persönliche Notizen
- Entscheidungen die nicht öffentlich sein sollen
- Inhalte die später automatisch dokumentiert werden sollen
