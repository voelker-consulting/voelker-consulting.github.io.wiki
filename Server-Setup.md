# Server Setup – Hetzner

## Warum Hetzner?
- Deutscher Anbieter → DSGVO-konform
- Günstig: 5,99€/Monat für ausreichend Leistung
- Rechenzentrum in Deutschland (Nürnberg)
- Zuverlässig und einfach zu bedienen
- Keine versteckten Kosten

## Server Details
| Eigenschaft | Wert |
|---|---|
| Anbieter | Hetzner Cloud |
| Server-Typ | CPX22 (Shared Regular Performance) |
| IP-Adresse | 178.104.31.25 |
| Betriebssystem | Ubuntu 24.04 LTS |
| vCPU | 2 |
| RAM | 4GB |
| SSD | 80GB |
| Traffic | 20TB/Monat |
| Standort | Nürnberg (nbg1-dc3) |
| Kosten | 5,99€/Monat |

## Zugang zum Server

### Option 1: SSH per PowerShell (bevorzugt)
ssh root@178.104.31.25
L9RqfgeV4Rwx

### Option 2: Hetzner Web-Konsole (Notfall)
1. console.hetzner.cloud aufrufen
2. Projekt "voelker_compliance" öffnen
3. Server "ubuntu-4gb-nbg1-1" anklicken
4. Drei Punkte → "Konsole"
5. Login: root + Passwort (in Bitwarden gespeichert)

### SSH Key
- SSH Key ist eingerichtet
- Bei Passwort-Verlust: Hetzner Console → drei Punkte → "Root-Passwort zurücksetzen"
- Hetzner schickt neues Passwort per E-Mail

## Installierte Software
| Software | Version | Zweck |
|---|---|---|
| Docker | 28.2.2 | Container-Verwaltung |
| Docker Compose | v2.29.2 | Stack-Verwaltung |
| nginx | 1.24.0 | Reverse Proxy für n8n |
| certbot | 2.9.0 | SSL-Zertifikat (Let's Encrypt) |
| Python 3.12 | - | Import-Scripts |

## Docker Stack starten
Der komplette Stack (n8n + Weaviate + Transformer) liegt in:
/root/stack/docker-compose.yml

### Starten:
cd /root/stack && docker-compose up -d

### Stoppen:
cd /root/stack && docker-compose down

### Status prüfen:
docker ps

### Logs anschauen:
docker logs stack-n8n-1 --tail 50
docker logs stack-weaviate-1 --tail 50

## Aktuelle docker-compose.yml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    restart: always
    ports:
      - 5678:5678
    environment:
      N8N_BASIC_AUTH_ACTIVE: true
      N8N_BASIC_AUTH_USER: admin
      N8N_BASIC_AUTH_PASSWORD: n8nadmin123
      WEBHOOK_URL: https://n8n.svetlana-voelker.de/
      N8N_EDITOR_BASE_URL: https://n8n.svetlana-voelker.de/
      N8N_SECURE_COOKIE: 'false'
    volumes:
      - n8n_data:/home/node/.n8n

  weaviate:
    image: cr.weaviate.io/semitechnologies/weaviate:1.27.0
    restart: always
    ports:
      - 8080:8080
      - 50051:50051
    environment:
      PERSISTENCE_DATA_PATH: /var/lib/weaviate
      DEFAULT_VECTORIZER_MODULE: text2vec-transformers
      ENABLE_MODULES: text2vec-transformers
      TRANSFORMERS_INFERENCE_API: http://t2v-transformers:8080