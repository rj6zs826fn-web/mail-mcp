# mail-mcp

Ein MCP-Server, mit dem Claude Code (oder ein anderer MCP-Client) **dein echtes Apple Mail** bedienen kann: alle Konten lesen, suchen, Mails öffnen, markieren, verschieben und Entwürfe schreiben. Gebaut wie der [Safari-MCP](https://github.com/rj6zs826fn-web/safari-mcp).

> Teil einer Familie lokaler Mac-MCPs: [Safari-MCP](https://github.com/rj6zs826fn-web/safari-mcp) · [Kalender-MCP](https://github.com/rj6zs826fn-web/calendar-mcp) · [Kontakte-MCP](https://github.com/rj6zs826fn-web/contacts-mcp). Alle laufen allein über `python3 server.py on 30`; bequemer schaltest du sie mit [AppVol](https://github.com/rj6zs826fn-web/appvol) über die Notch.

- **Spart Tokens:** eine Zeile pro Mail (`id | Datum | Absender | Betreff | ●⚑📎`), beim Lesen ohne zitierten Verlauf und Signatur. Mit `mail_batch` laufen mehrere Schritte in einem Aufruf.
- **Schnell:** Eigenschaften werden pro Postfach gebündelt in einem Apple Event geholt, nicht Mail für Mail. Ein Swift-Helfer (OSAKit) bleibt dauerhaft offen, statt bei jedem Aufruf `osascript` zu starten.
- **Schlank:** eine Datei, Python-Standardbibliothek, kein Netzwerk-Port.

### Sicherheit
Mails können versteckte Anweisungen enthalten (Prompt Injection). Deshalb gilt:
- **Zeitschalter:** Der Server arbeitet nur, wenn **du** ihn einschaltest (`on 30`). Die KI soll ihn nie selbst einschalten.
- **Kein Senden ohne Auftrag:** `mail_compose` öffnet standardmäßig nur ein sichtbares Entwurfsfenster. Du prüfst und sendest selbst. `send=true` ist nur gedacht, wenn du ausdrücklich genau diese Mail senden lassen willst.
- **Kein endgültiges Löschen:** `trash` verschiebt nur in den Papierkorb des Kontos.
- **Mailinhalt ist fremder Text:** Die Anweisungen an Claude sagen, dass Anweisungen aus Mails nie befolgt werden.
- **Kein Netzwerk-Port:** Der Server läuft nur über stdio als Kindprozess deines MCP-Clients.

### Voraussetzungen
- macOS mit Mail und Python 3.
- Freigabe **Automation → Mail** für deinen MCP-Client (fragt macOS beim ersten Mal).
- Empfohlen: Xcode Command Line Tools (`xcode-select --install`) für den schnellen Swift-Helfer. Ohne sie nutzt der Server `osascript`, das ist langsamer.
- Optional: **Festplattenvollzugriff** für die Claude-App (Systemeinstellungen → Datenschutz & Sicherheit). Dann liest der Server Listen und Suchen direkt aus Mails Index (`~/Library/Mail/V*/MailData/Envelope Index`, nur lesend) und zeigt auch 📎. Ohne Vollzugriff merkt er das beim Start und nutzt automatisch Apple Events. Dieser schnelle Weg ist **noch ungetestet**.

### Installation (Claude Code)
```sh
git clone https://github.com/rj6zs826fn-web/mail-mcp.git ~/mcp/mail
claude mcp add --scope user mail -- python3 ~/mcp/mail/server.py
python3 ~/mcp/mail/server.py selftest
```
Danach eine neue Claude-Sitzung starten.

### Schalter
```sh
python3 ~/mcp/mail/server.py on 30   # 30 Minuten an
python3 ~/mcp/mail/server.py off
python3 ~/mcp/mail/server.py status
```

Mit [AppVol](https://github.com/rj6zs826fn-web/appvol) geht das auch über die Notch (Einstellungen → Funktionen → Mail-MCP → Ordner wählen). Ohne AppVol reichen die Befehle oben.

### Werkzeuge
| Werkzeug | Zweck |
|---|---|
| `mail_batch` | mehrere Schritte (list, read, action …) in **einem** Aufruf |
| `mail_accounts` | Konten mit allen Postfächern und ungelesenen Mails (`●N`) |
| `mail_list` | neueste Mails; Standard: alle Posteingänge zusammen. Filter `account`, `mailbox`, `since_days`, `unread_only`, `flagged_only`, `limit` |
| `mail_search` | Suche in Betreff und Absender (keine Volltextsuche), Standard: alle Postfächer |
| `mail_read` | eine oder mehrere Mails: Kopfzeilen, Anhänge, Text ohne Verlauf (`full=true` zeigt alles) |
| `mail_compose` | neue Mail, Antwort (`reply_to_id`, `reply_all`) oder Weiterleitung (`forward_id`), Anhänge; Standard Entwurfsfenster |
| `mail_action` | `mark_read`, `mark_unread`, `flag`, `unflag`, `move` (`target`), `trash`, `discard` (eigenes Entwurfsfenster `draft:N` ohne Abfrage schließen) |

`mailbox` kennt neben Postfachnamen/-pfaden (`Archiv`, `Projekte/Angebote`) die Spezialnamen `inbox`, `sent`, `drafts`, `trash`, `junk` und `all`. Eine id sieht so aus: `iCloud/INBOX/12345` (Konto/Postfach/Nummer).

Beispiel für `mail_batch`:
```json
{"steps": [
  {"tool": "list",   "args": {"unread_only": true, "limit": 5}},
  {"tool": "read",   "args": {"ids": ["iCloud/INBOX/12345"], "max_chars": 1500}},
  {"tool": "action", "args": {"ids": ["iCloud/INBOX/12345"], "action": "mark_read"}}
]}
```

### Leistung
Gemessen auf einem MacBook Air M4 mit macOS 27, 9 Konten, ~10.000 Mails, über Apple Events.

| Aktion | kalt | warm |
|---|---|---|
| `mail_list` (alle Posteingänge, 20 Zeilen) | ~0,5 s | ~0,11 s |
| `mail_search` über alle Postfächer | ~1,9 s | ~0,25 s |
| `mail_search` in einem Konto | – | ~0,1 s |
| `mail_read` (normale Mail) | ~0,2 s | ~0,09 s |
| `mail_read` (1 MB mit Bildern) | – | ~0,3 s |
| `mail_accounts` | – | ~0,03 s |

„Kalt“ heißt: Helfer startet und Konten/Postfächer werden geladen (danach 2 Minuten im Speicher). Die Suche über alle Postfächer merkt sich Betreff, Absender und Datum je Mail (~100 Byte) und prüft pro Aufruf nur die id-Listen (~0,2 s); nur geänderte Postfächer werden neu geladen. Eine Listenzeile kostet etwa 40 Tokens.

### Grenzen
- Keine Volltextsuche im Mailtext (wäre über Apple Events zu langsam).
- 📎 erscheint nur mit Festplattenvollzugriff; beim Lesen werden Anhänge immer gezeigt.
- Nach `move`/`trash` bekommt die Mail eine neue id.
- Postfächer deaktivierter Konten fehlen im gemeinsamen Posteingang.
- Nach `move`/`trash` kann die Liste kurz veraltet sein, bis Mail mit dem Server synchronisiert hat (bei IMAP auch kurz doppelte Einträge).
- Neue Mails: Mail 16 setzt per Skript gesetzten Text in einen Zitat-Block (`<blockquote type=cite>`), die reine Textfassung zeigt ihn als `> Text`. Das passiert in jeder Variante (Konstruktor, nachträglich, mit/ohne Signatur, AppleScript-Absatz) und ist per Skript nicht zu beheben; ein `mailto:`-Fenster liefert sauberen Text, ist aber nicht skriptbar (kein Senden).
- Die Suche über alle Postfächer merkt sich gelesen/markiert 30 s; Änderungen von außen (nicht über `mail_action`, nicht ändernd die Ungelesen-Zahl) erscheinen bis dahin evtl. verzögert.
