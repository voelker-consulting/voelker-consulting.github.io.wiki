# Weaviate – Collection: EU AI Act

## Was ist das?
Der vollständige EU AI Act ist in dieser Collection gespeichert.
n8n durchsucht diese Daten bei jeder Compliance-Anfrage.

## Daten
| Eigenschaft | Wert |
|---|---|
| Collection-Name | AIActChunk |
| Artikel | 113 |
| Chunks | 312 |
| Chunk-Größe | 1500 Zeichen |
| Überlappung | 200 Zeichen |
| Quelle | eu_ai_act.json |

## Was sind Chunks?
Lange Artikel werden in kleinere Teile aufgeteilt damit
die Suche präziser ist. 200 Zeichen Überlappung stellt sicher
dass kein Kontext verloren geht.

## Collection-Schema
| Feld | Typ | Beschreibung |
|---|---|---|
| article_number | INT | Artikelnummer (z.B. 4) |
| title | TEXT | Titel des Artikels |
| chunk_number | INT | Welcher Teil |
| total_chunks | INT | Wie viele Teile gesamt |
| content | TEXT | Der Artikeltext |
| url | TEXT | Link zum Original |

## Daten importieren
### Voraussetzungen
- Weaviate läuft (docker ps prüfen)
- eu_ai_act.json liegt in /root/stack/
- 30 Sekunden nach Start warten

### Import starten
cd /root/stack
python3 import_chunk.py

### JSON neu hochladen (falls neue EU AI Act Version)
Aus PowerShell auf dem PC:
scp eu_ai_act.json root@178.104.31.25:/root/stack/
Dann Import erneut starten.

## Datei-Speicherort auf Server
| Datei | Pfad |
|---|---|
| Import-Script | /root/stack/import_chunk.py |
| JSON-Quelldatei | /root/stack/eu_ai_act.json |