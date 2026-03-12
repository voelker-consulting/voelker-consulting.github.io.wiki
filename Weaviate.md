# Weaviate – Self-Hosted (Hetzner Server)

## Was ist Weaviate?
Vektordatenbank – speichert Texte als mathematische Vektoren.
Dadurch ist semantische Suche möglich:
nicht "wo steht genau dieses Wort?" sondern "was bedeutet das?".

## Technische Details
| Eigenschaft | Wert |
|---|---|
| Version | 1.27.0 |
| Port REST | 8080 |
| Port gRPC | 50051 |
| Vectorizer | text2vec-transformers (lokal, kein OpenAI) |
| Embedding-Modell | sentence-transformers-multi-qa-MiniLM-L6-cos-v1 |
| Speicherort | Docker Volume: stack_weaviate_data |

## Collections (Datenbanken)
| Name | Beschreibung | Seite |
|---|---|---|
| AIActChunk | EU AI Act Artikel | [EU-AI-Act-Daten](Weaviate-EU-AI-Act) |

## Weaviate prüfen
### Läuft Weaviate?
curl http://localhost:8080/v1/meta

### Schema vorhanden?
curl http://localhost:8080/v1/schema

## Troubleshooting

### "leader not found"
Tritt auf nach: Server-Neustart, fehlerhaftem Shutdown.
Lösung (löscht alle Daten!):
cd /root/stack
docker-compose down
docker volume rm stack_weaviate_data
docker-compose up -d
sleep 30 && python3 /root/stack/import_chunk.py

### "no schema present"
Collection fehlt → Import-Script ausführen:
python3 /root/stack/import_chunk.py