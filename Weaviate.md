# Weaviate – Self-Hosted (Hetzner Server)

## Warum Self-Hosted?
- Unabhängig von Cloud-Abos (Weaviate Cloud lief nur 14 Tage kostenlos)
- 24/7 verfügbar
- DSGVO-konform (Daten in Deutschland)
- Kein OpenAI für Embeddings nötig
- Kosten bereits in 5,99€/Monat Hetzner enthalten

## Konfiguration
- Version: 1.27.0
- Port REST: 8080
- Port gRPC: 50051
- Vectorizer: text2vec-transformers (self-hosted, kein OpenAI)
- Modell: sentence-transformers-multi-qa-MiniLM-L6-cos-v1

## Collection: AIActChunk
- Artikel: 113
- Chunks: 312
- Chunk-Größe: 1500 Zeichen
- Overlap: 200 Zeichen

## Import
python3 /root/stack/import_chunk.py

## Troubleshooting
- "leader not found" → docker volume rm stack_weaviate_data && docker-compose up -d
- gRPC Fehler → Port 50051 in docker-compose.yml prüfen