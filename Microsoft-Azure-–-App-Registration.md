# Microsoft Azure – App Registration für n8n

## Wozu brauchen wir das?
n8n muss auf Microsoft Outlook zugreifen (E-Mails lesen und senden).
Dafür braucht n8n eine "App" in Azure die die Erlaubnis hat,
auf das Postfach zuzugreifen. Das nennt sich OAuth2.

## Schritt 1: Azure aufrufen
1. Gehe zu portal.azure.com
2. Login mit consulting@svetlana-voelker.de
3. Klicke oben auf "Alle Dienste"
4. Klicke auf "Microsoft Entra ID"
5. Links im Menü → "Verwalten" → "App-Registrierungen"
6. Dort die App "n8n-Compliance-Agent" auswählen

## Schritt 2: Wichtige Werte notieren (für n8n Credentials)
In der App-Übersicht findest du:
- Application (client) ID: febb9703-072b-47a2-9d0f-6f11934c0f18
- Directory (tenant) ID: 67f1784a-a375-48e0-89b6-81ff338065d1

## Schritt 3: Client Secret
- Links → "Zertifikate & Geheimnisse"
- Dort liegt der Secret mit Beschreibung "n8n", gültig bis 10.03.2028
- WICHTIG: Den "Wert" kopieren – NICHT die "ID"!
- Der Wert wird nur einmal angezeigt – bei Verlust neu erstellen

## Schritt 4: Redirect URI prüfen
- Links → "Authentifizierung"
- Dort muss stehen: https://n8n.svetlana-voelker.de/rest/oauth2-credential/callback
- WICHTIG: Muss HTTPS sein, kein HTTP!

## Schritt 5: API-Berechtigungen
- Links → "API-Berechtigungen"
- Folgende müssen vorhanden sein (alle Delegiert, Microsoft Graph):
  - Mail.Read
  - Mail.Send
  - Mail.ReadWrite
  - MailboxSettings.Read
  - User.Read

## Schritt 6: n8n Credentials einrichten
In n8n → Credentials → Microsoft Outlook OAuth2:
- Access Token URL: https://login.microsoftonline.com/67f1784a-a375-48e0-89b6-81ff338065d1/oauth2/v2.0/token
- Client ID: febb9703-072b-47a2-9d0f-6f11934c0f18
- Wert: wmo8Q~Pp2fruAoLMN-CpM4RRAcZ3L6E3KPtDAa95
- Client Secret: 8280f8c4-6bc9-422f-85e3-edbcbf80ff9a
- Dann "Connect my account" klicken und mit consulting@svetlana-voelker.de anmelden

## Troubleshooting
- "Invalid client secret" → Du hast die ID statt den Wert kopiert → nochmal kopieren
- "Redirect URI mismatch" → URI in Azure Authentifizierung prüfen
- "Unauthorized" im Browser → normal, bedeutet OAuth läuft durch
- n8n muss über https://n8n.svetlana-voelker.de aufgerufen werden, nicht über IP!

## Hinweis
- Microsoft 365 Business Basic läuft bis 01.04.2026
- Danach Umstellung auf Ionos IMAP/SMTP → Workflow anpassen