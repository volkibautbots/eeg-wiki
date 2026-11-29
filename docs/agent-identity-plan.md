# Technische Agentenidentitäten – Entwurf 0.1

Pilot EEG-2004-001 bleibt blockiert. Die aktuell sichtbare Connector-Installation ist dem gemeinsamen Benutzerkonto zugeordnet. Die ChatGPT-Projekte sind keine getrennten Sicherheitsprinzipale.

## Zielarchitektur
Vorgeschlagen: drei private GitHub Apps (AG-00, AG-01, AG-06) mit getrennten Schlüsseln und kurzlebigen Installationstokens, ausgeführt durch einen externen Agenten-Runner. Keine Schlüssel in Chats, Drive oder Repository. Die vorhandene ChatGPT-Verbindung bleibt davon getrennt.

## Berechtigungen
- AG-00: Auftragsverwaltung, Freigabeentscheidung nach positivem Review; kein eigenmächtiges Übergehen negativer Prüfungen.
- AG-01: Originalquellen lesen, Rechercheentwürfe schreiben, keine Freigabe.
- AG-06: Originalquellen und eingefrorene Entwürfe lesen, unabhängige kritische Prüfprotokolle schreiben, keine Änderung der Rechercheentwürfe.

GitHub-App-Berechtigungen sind repositoryweit, nicht pfadbezogen. Für erzwungene Trennung separate Schreib-Repositories je Rolle oder einen authentifizierenden Vermittlungsdienst mit serverseitiger Pfad- und Statuskontrolle verwenden. Zentraler Veröffentlichungsbereich nur über geschützten Freigabeprozess; keine Admin-/Bypass-Rechte für Agenten. Drive-Berechtigungen separat prüfen.

## Abnahme
1. Apps registrieren und gezielt installieren; Identitäten anhand App-ID und authentifizierter API-Antwort verifizieren.
2. Runner mit getrennten Secrets und Rollen konfigurieren.
3. Erlaubte und verbotene Schreiboperationen in Testbereichen pro Rolle prüfen; insbesondere darf AG-01 keine Freigabe und AG-06 keine Rechercheänderung ausführen.
4. Review an unveränderlichen Commit/Hash binden; offene Beanstandungen blockieren Freigabe.
5. Nachweise im Issue #2 dokumentieren; erst dann Pilotfreigabe.

Status: Entwurf, keine Apps registriert, keine Tokens erstellt, kein Runner eingerichtet. Die vorhandene Connector-Schnittstelle bietet keine App-Registrierung. Umsetzung erfordert GitHub-Kontoinhaber und geeignete Ausführungsumgebung.
