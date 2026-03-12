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
- SSH Key: eingerichtet

## Docker Stack starten
cd /root/stack && docker-compose up -d

## Status 10.03.2026
- n8n: läuft ✓ http://178.104.31.25:5678
- Weaviate: läuft ✓ http://178.104.31.25:8080
- SSH Zugang: ssh root@178.104.31.25
- L9RqfgeV4Rwx

## Wichtig
- PowerShell für SSH bevorzugt (nicht Hetzner Web-Konsole)
- N8N_SECURE_COOKIE: false (wichtig sonst Login-Fehler)

## Docker Compose Änderungen
- Weaviate auf 1.27.0 aktualisiert
- gRPC Port 50051 hinzugefügt (Pflicht für weaviate-client v4)
- text2vec-transformers als lokales Embedding-Modell (kein OpenAI nötig)
- t2v-transformers Container hinzugefügt

## n8n über Domain erreichbar
- URL: https://n8n.svetlana-voelker.de
- nginx als Reverse Proxy eingerichtet
- SSL Zertifikat: Let's Encrypt (läuft ab 09.06.2026, erneuert sich automatisch)

## Troubleshooting: Weaviate "leader not found"
Wenn curl http://localhost:8080/v1/schema den Fehler "leader not found" zeigt:

cd /root/stack
docker-compose down
docker volume rm stack_weaviate_data
docker-compose up -d
sleep 30 && python3 /root/stack/import_chunk.py

Achtung: Volume löschen löscht alle Weaviate-Daten!
Deshalb danach immer import_chunk.py ausführen.

Wann passiert das?
- Nach Server-Neustart
- Nach fehlerhaftem Shutdown
- Nach docker-compose down mit alten Volumes