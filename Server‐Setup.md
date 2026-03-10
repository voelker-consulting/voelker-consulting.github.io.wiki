# Server Setup – Hetzner

## Entscheidungen
- **Anbieter:** Hetzner (deutsch, DSGVO-konform, günstig)
- **Typ:** CPX22 – Shared Regular Performance
- **Warum CPX22:** 4GB RAM reicht für Weaviate + n8n zusammen
- **Standort:** Nürnberg (Deutschland) – EU-Datenschutz

## Server Details
- **IP:** 178.104.31.25
- **OS:** Ubuntu 24.04 LTS
- **vCPU:** 2
- **RAM:** 4GB
- **SSD:** 80GB
- **Traffic:** 20TB/Monat
- **Kosten:** 5,99€/Monat

## Installierte Software
- Docker 28.2.2
- Docker Compose v2.29.2

## Zugang
- Zugang über Hetzner Web-Konsole
- SSH Key: noch einzurichten

## Nächste Schritte
- [ ] Docker Compose mit Weaviate + n8n aufsetzen
- [ ] SSH Key einrichten
- [ ] Weaviate Daten importieren
- [ ] n8n Workflow migrieren