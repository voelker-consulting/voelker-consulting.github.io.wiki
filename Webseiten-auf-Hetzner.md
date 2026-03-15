# Webseiten auf Hetzner erstellen

Jede Webseite bekommt eine eigene Subdomain und ein SSL-Zertifikat.

## Aktuelle Webseiten
| URL | Ordner auf Server | Beschreibung |
|-----|-------------------|--------------|
| https://home.svetlana-voelker.de | /var/www/home | Landing Page |
| https://compliance.svetlana-voelker.de | /var/www/compliance | Compliance Formular (49€) |
| https://n8n.svetlana-voelker.de | intern | n8n Automatisierung |

## Wie funktioniert das? (Erklärung)
Wenn jemand https://home.svetlana-voelker.de aufruft passiert folgendes:

1. Browser fragt: "Wo ist home.svetlana-voelker.de?"
2. Ionos antwortet: "Die IP ist 178.104.31.25" (A-Record)
3. Browser verbindet sich mit Hetzner Server
4. nginx empfängt die Anfrage
5. nginx schaut in seiner Konfiguration nach
6. nginx liefert die Datei aus /var/www/home/index.html
7. Browser zeigt die Seite an

nginx ist sozusagen der "Türsteher" – er entscheidet 
welche Anfrage zu welchem Ordner gehört.

## Neue Webseite erstellen – Schritt für Schritt

### Schritt 1: A-Record bei Ionos setzen
- ionos.de → Login → Domains & SSL
- Domain svetlana-voelker.de → DNS
- Eintrag hinzufügen:
  - Typ: A
  - Hostname: [name der subdomain, z.B. "shop"]
  - Adresse: 178.104.31.25
  - TTL: 3600
- Speichern → 5-30 Minuten warten

### Schritt 2: Auf Hetzner einloggen
```powershell
ssh root@178.104.31.25
```

### Schritt 3: Ordner erstellen
```bash
mkdir -p /var/www/[name]
```
Beispiel: `mkdir -p /var/www/shop`

### Schritt 4: nginx Konfiguration erstellen
```bash
nano /etc/nginx/sites-available/[name]
```

Inhalt einfügen:
```nginx
server {
    listen 80;
    server_name [name].svetlana-voelker.de;
    root /var/www/[name];
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```
Strg+X → Y → Enter

### Schritt 5: nginx aktivieren
```bash
ln -s /etc/nginx/sites-available/[name] /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

### Schritt 6: SSL Zertifikat
```bash
certbot --nginx -d [name].svetlana-voelker.de
```
→ Falls Frage erscheint: 1 drücken

### Schritt 7: HTML Datei hochladen
In einem neuen PowerShell Fenster (nicht Hetzner!):
```powershell
scp "C:\Users\voelk\voelker_website\[datei].html" root@178.104.31.25:/var/www/[name]/index.html
```

## HTML Datei ändern und neu hochladen
1. Datei lokal in VS Code öffnen und ändern
2. Strg+S speichern
3. Per scp hochladen (Schritt 7)
4. Browser neu laden → Änderung sichtbar

## Vorlage für neue Seiten
```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Seitentitel – Völker Consulting</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #2f3136;
      --bg2: #3a3f44;
      --purple: #4128b3;
      --purple-deep: #140076;
      --text: #d6d6d6;
      --white: #ffffff;
      --muted: #b8b8c8;
    }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'DM Sans', sans-serif;
      font-weight: 300;
      line-height: 1.7;
    }
    /* Dein CSS hier */
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav style="padding: 20px 60px; background: rgba(47,49,54,0.95); 
              border-bottom: 1px solid rgba(65,40,179,0.25);
              display: flex; justify-content: space-between;">
    <span style="font-family:'Bebas Neue'; font-size:1.6rem; 
                 letter-spacing:3px; color:#fff;">
      <span style="color:#d6d6d6">V</span>ÖLKER
    </span>
    <a href="https://home.svetlana-voelker.de" 
       style="color:#b8b8c8; text-decoration:none; font-size:0.85rem;">
      ← Zurück zur Startseite
    </a>
  </nav>

  <!-- Dein Inhalt hier -->

  <!-- Footer -->
  <footer style="padding: 28px 60px; border-top: 1px solid rgba(255,255,255,0.05);
                 display: flex; justify-content: space-between;">
    <span style="font-family:'Bebas Neue'; letter-spacing:3px; color:#b8b8c8;">
      <span style="color:#d6d6d6">V</span>ÖLKER
    </span>
    <p style="font-size:0.78rem; color:#b8b8c8;">
      AI · Governance · Prozesse · Svetlana Völker
    </p>
    <p style="font-size:0.78rem; color:#b8b8c8;">© 2026</p>
  </footer>

</body>
</html>
```

## Troubleshooting
**Seite lädt nicht**
→ A-Record bei Ionos prüfen (kann 30 Min dauern)
→ `nginx -t` ausführen – Fehler anzeigen lassen

**Änderung nicht sichtbar**
→ Browser Cache leeren (Strg+Shift+R)
→ Datei wirklich hochgeladen? scp nochmal ausführen

**SSL schlägt fehl**
→ A-Record noch nicht aktiv → 30 Min warten → nochmal versuchen

**"File exists" Fehler bei ln -s**
→ Harmlos! Link war bereits vorhanden, einfach weitermachen