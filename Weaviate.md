# Weaviate – Lokale Installation (Hetzner)

## Konfiguration
- Version: 1.27.0
- Port REST: 8080
- Port gRPC: 50051
- Vectorizer: text2vec-transformers (lokal, kein OpenAI)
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