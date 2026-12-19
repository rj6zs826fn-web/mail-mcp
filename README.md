# mail-mcp

🇩🇪 [Deutsch](#deutsch) · 🇬🇧 [English](#english)

> Teil einer Familie lokaler Mac-MCPs: [Safari-MCP](https://github.com/rj6zs826fn-web/safari-mcp) · [Kalender-MCP](https://github.com/rj6zs826fn-web/calendar-mcp) · [Kontakte-MCP](https://github.com/rj6zs826fn-web/contacts-mcp). Alle laufen allein über `python3 server.py on 30`; bequemer schaltest du sie mit [AppVol](https://github.com/rj6zs826fn-web/appvol) über die Notch.
>
> Part of a family of local Mac MCPs: [Safari](https://github.com/rj6zs826fn-web/safari-mcp) · [Calendar](https://github.com/rj6zs826fn-web/calendar-mcp) · [Contacts](https://github.com/rj6zs826fn-web/contacts-mcp). Each runs standalone via `python3 server.py on 30`; [AppVol](https://github.com/rj6zs826fn-web/appvol) switches them from the notch.

---

## Deutsch

Ein MCP-Server, mit dem Claude Code (oder ein anderer MCP-Client) **dein echtes Apple Mail** bedienen kann: alle Konten lesen, suchen, Mails öffnen, markieren, verschieben und Entwürfe schreiben. Gebaut wie der [Safari-MCP](https://github.com/rj6zs826fn-web/safari-mcp).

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

### Schutz vor Prompt Injection

- **Stufe 1 (lesen):** Die Ausgabe von `mail_read`, `mail_list` und `mail_search` wird als Fremdtext gerahmt (`‹FREMD id› … ‹ENDE id›`, id je Aufruf neu, falsche Endmarken im Text werden entschärft). Unsichtbare Zeichen (Zero-Width, Steuerzeichen für Textrichtung, Tag-Block) werden entfernt und gezählt; typische Injection-Muster (z. B. „ignore previous instructions", Werkzeugnamen, lange Base64-Folgen) lösen eine Zeile `⚠ Mögliche Prompt Injection` aus.
- **Stufe 2 (schreiben):** Vor jedem **Senden** (compose/Antwort/Weiterleitung mit `send=true`) und jedem **Verschieben in den Papierkorb** erscheint ein macOS-Fenster („Ablehnen"/„Erlauben"). Ablehnen, Schließen oder keine Antwort = abgelehnt. Mehr als `rate_limit` schreibende Aktionen in 60 s brauchen ebenfalls ein Fenster.
- **Eigene Adressen ohne Fenster** (`trusted_send`, Standard an): Gehen **alle** Empfänger an deine eigenen Adressen oder an Adressen aus `trusted_recipients`, wird ohne Fenster gesendet (im Protokoll als `confirm_skipped`). Eigen sind die aktiven Mail-Konten, deren Absendername oder Adresse Vor- und Nachnamen deines macOS-Benutzers enthält; Konten anderer Personen in deinem Mail zählen nicht. Die Empfänger werden erst im fertigen Entwurf gelesen, bei Antworten also die, die Mail selbst einsetzt. Wird das Senden abgelehnt, bleibt der Entwurf offen. Aus: `{"trusted_send": false}`.
- **Einstellungen** in `guard.json` neben `server.py` (nicht im Git; wird bei jedem Aufruf neu gelesen, unbekannte Schlüssel werden ignoriert, eine kaputte Datei = Standardwerte plus Protokollzeile). Standard:

```json
{"frame": true, "strip_hidden": true, "warn": true, "confirm": true,
 "confirm_actions": ["send", "trash"], "rate_limit": 5, "dialog_timeout": 120,
 "trusted_send": true, "trusted_recipients": []}
```

  Beispiel: nur Senden bestätigen, kein Mengenlimit: `{"confirm_actions": ["send"], "rate_limit": 0}`. Mit `python3 server.py guard` siehst du die wirksamen Werte und ihre Herkunft. Alles Relevante steht im Protokoll (`warn`, `confirm`, `guard_config_error`).
- **Grenzen:** Stufe 1 ist keine Garantie, ein Modell kann Fremdtext trotzdem folgen. Das Fenster schützt nur die Aktionen in `confirm_actions` (Entwurf öffnen, Markieren, Verschieben in normale Postfächer brauchen keins). Wer Zugriff auf dein Benutzerkonto hat, kann `guard.json` ändern.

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
python3 ~/mcp/mail/server.py on always   # dauerhaft, solange der Mac entsperrt ist
python3 ~/mcp/mail/server.py off
python3 ~/mcp/mail/server.py status
```

**Dauerhaft-Modus:** `on always` hält den Server an, solange der Mac entsperrt ist; bei gesperrtem Bildschirm pausiert er, `off` beendet den Modus. In AppVol gibt es dafür den Button „Dauerhaft“. Die KI schaltet nie selbst ein.

### Protokoll
Jeder Aufruf wird in `~/Library/Logs/mac-mcp/mail.log` protokolliert (eine JSON-Zeile je Aufruf, auch jeder Schritt in `mail_batch`; Ordner 700, Datei 600): Zeit, Werkzeug, Argumente (Texte auf 300 Zeichen gekürzt), ok/Fehler, Dauer, Länge der Antwort, dazu abgewiesene Aufrufe und Schalter-Wechsel. **Nicht** protokolliert: Mailtext, Antworttext, alles, was die KI nicht selbst als Argument gesendet hat. Ab 5 MB wird nach `mail.log.1` rotiert (maximal zwei Dateien). Ansehen: `python3 ~/mcp/mail/server.py log 20`.

Mit [AppVol](https://github.com/rj6zs826fn-web/appvol) geht das auch über die Notch (Einstellungen → Funktionen → Mail-MCP → Ordner wählen). Ohne AppVol reichen die Befehle oben.

### Werkzeuge
| Werkzeug | Zweck |
|---|---|
| `mail_batch` | mehrere Schritte (list, read, action …) in **einem** Aufruf |
| `mail_accounts` | Konten mit allen Postfächern und ungelesenen Mails (`●N`) |
| `mail_list` | neueste Mails; Standard: alle Posteingänge zusammen. Filter `account`, `mailbox`, `since_days`, `unread_only`, `flagged_only`, `limit` |
| `mail_search` | Suche in Betreff und Absender (keine Volltextsuche), Standard: alle Postfächer |
| `mail_read` | eine oder mehrere Mails: Kopfzeilen, Anhänge, Text ohne Verlauf (`full=true` zeigt alles) |
| `mail_compose` | neue Mail, Antwort (`reply_to_id`, `reply_all`) oder Weiterleitung (`forward_id`), Anhänge; Standard Entwurfsfenster, zusätzlich in „Entwürfe“ gesichert |

**Antworten wie von Hand:** Mail packt Text, den ein Skript setzt, in einen versteckten Zitatblock (auf dem iPhone ist dann die ganze Mail lila). Darum öffnet `mail_compose` Mails eigenes Antworten-/Weiterleiten-Fenster (Zitat, „Am … schrieb …“, Verlauf und Signatur kommen von Mail) und fügt deinen Text oben ein wie getippt: kurz über die Zwischenablage und ⌘V an Mail, danach wird deine Zwischenablage wiederhergestellt. Dafür braucht die App, die den MCP startet (z. B. Claude), das Recht **Bedienungshilfen**. Danach prüft das Werkzeug den gesicherten Entwurf; landet der Text nicht sauber oben, meldet es einen Fehler und sendet nicht.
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

### Auf eine Mail warten

Ein MCP-Server kann Claude nicht von selbst wecken. Deshalb gibt es einen Befehl, der blockiert, bis eine neue passende Mail im Eingang liegt. Claude startet ihn im Hintergrund (Bash `run_in_background` oder Monitor) und wird geweckt, sobald er etwas ausgibt:

```bash
python3 ~/mcp/mail/server.py wait --from rechnung@ --subject Mai --timeout 120
```

- Optionen: `--from`, `--subject` (Teilstring, Groß/Klein egal; beide leer = jede neue Mail), `--account`, `--timeout` Minuten (Standard 60, max. 1440), `--interval` Sekunden (Standard 30, min. 5).
- Zählt nur Mails, die nach dem Start eingehen. Bei Treffer: eine Zeile je Mail (id, Datum, Absender, Betreff, als Fremdinhalt eingerahmt), Exit 0. Claude prüft sie dann mit `mail_read`.
- Exit 1: Zeitlimit. Exit 2: Schalter aus oder abgelaufen (Meldung mit dem Einschalt-Befehl; er schaltet nie selbst ein). Exit 3: Mail nicht erreichbar.
- Nur lesend: nichts wird gelesen markiert, kein Bestätigungsfenster. Das Protokoll hält Start, Treffer und Ende fest, ohne Mailinhalte.
- Abfrage über den SQLite-Index (wenige ms), sonst JXA auf die Eingänge. Das klappt nur dort, wo Hintergrundbefehle laufen (Claude Code), nicht in einem reinen Chat.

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
- Text, den ein Skript direkt setzt, packt Mail 16 in einen Zitat-Block (`<blockquote type=cite>`). Darum fügt `mail_compose` den Text wie getippt ein (siehe „Antworten wie von Hand“); Mail kommt dafür kurz nach vorn.
- Die Suche über alle Postfächer merkt sich gelesen/markiert 30 s; Änderungen von außen (nicht über `mail_action`, nicht ändernd die Ungelesen-Zahl) erscheinen bis dahin evtl. verzögert.

### Lizenz
**MIT mit Commons Clause.** Für jeden kostenlos nutzbar, auch zum Ändern, Weitergeben und für die eigene Arbeit. **Verboten ist, die Software zu verkaufen**, also sie selbst oder ein Produkt, dessen Wert im Wesentlichen auf ihr beruht, gegen Geld anzubieten. Maßgeblich ist der Text in [LICENSE](LICENSE).

---

## English

An MCP server that lets Claude Code (or any other MCP client) control **your real Apple Mail**: read all accounts, search, open mails, flag them, move them and write drafts. Built like the [Safari MCP](https://github.com/rj6zs826fn-web/safari-mcp).

- **Saves tokens:** one line per mail (`id | date | sender | subject | ●⚑📎`), and reading leaves out the quoted history and signature. `mail_batch` runs several steps in one call.
- **Fast:** properties are fetched per mailbox in one bundled Apple Event, not mail by mail. A persistent Swift helper (OSAKit) is kept open instead of launching `osascript` on every call.
- **Lean:** a single file, Python standard library, no network port.

### Security
Mails can contain hidden instructions (prompt injection). Therefore:
- **Timer switch:** the server only works after **you** switch it on (`on 30`). The AI should never switch it on itself.
- **No sending without a request:** `mail_compose` by default only opens a visible draft window. You review and send it yourself. `send=true` is only meant for when you explicitly want exactly this mail sent.
- **No permanent deletion:** `trash` only moves a mail to the account's trash.
- **Mail content is foreign text:** the instructions to Claude say that instructions found in mails are never followed.
- **No network port:** the server runs only over stdio as a child process of your MCP client.

### Prompt-injection guard

- **Stage 1 (reading):** The output of `mail_read`, `mail_list` and `mail_search` is wrapped as third-party text (`‹FREMD id› … ‹ENDE id›`, new id per call, fake end markers inside the text are defused). Invisible characters (zero-width, bidi controls, tag block) are removed and counted; typical injection patterns (e.g. "ignore previous instructions", tool names, long base64 runs) add a `⚠ Mögliche Prompt Injection` line.
- **Stage 2 (writing):** Before every **send** (compose/reply/forward with `send=true`) and every **move to trash**, a native macOS dialog ("Ablehnen"/"Erlauben") appears. Deny, close or no answer = denied. More than `rate_limit` write actions within 60 s also require a dialog.
- **Own addresses without a dialog** (`trusted_send`, on by default): if **every** recipient is one of your own addresses or listed in `trusted_recipients`, the mail is sent without a dialog (logged as `confirm_skipped`). Own means the enabled Mail accounts whose sender name or address contains the first and last name of your macOS user; other people's accounts in your Mail don't count. Recipients are read from the finished draft, so for replies they are the ones Mail fills in. If sending is denied, the draft stays open. Off: `{"trusted_send": false}`.
- **Settings** in `guard.json` next to `server.py` (not in git; re-read on every call, unknown keys are ignored, a broken file = defaults plus a log line). Defaults:

```json
{"frame": true, "strip_hidden": true, "warn": true, "confirm": true,
 "confirm_actions": ["send", "trash"], "rate_limit": 5, "dialog_timeout": 120,
 "trusted_send": true, "trusted_recipients": []}
```

  Example: confirm sending only, no rate limit: `{"confirm_actions": ["send"], "rate_limit": 0}`. `python3 server.py guard` prints the effective values and where they come from. Everything relevant is in the audit log (`warn`, `confirm`, `guard_config_error`).
- **Limits:** Stage 1 is no guarantee, a model may still follow third-party text. The dialog only protects the actions in `confirm_actions` (opening a draft, marking, moving to normal mailboxes need none). Anyone with access to your user account can edit `guard.json`.

### Requirements
- macOS with Mail and Python 3.
- **Automation → Mail** permission for your MCP client (macOS asks the first time).
- Recommended: Xcode Command Line Tools (`xcode-select --install`) for the fast Swift helper. Without them the server falls back to `osascript`, which is slower.
- Optional: **Full Disk Access** for the Claude app (System Settings → Privacy & Security). The server then reads lists and searches directly from Mail's index (`~/Library/Mail/V*/MailData/Envelope Index`, read-only) and also shows 📎. Without Full Disk Access it notices at startup and automatically uses Apple Events. This fast path is **still untested**.

### Installation (Claude Code)
```sh
git clone https://github.com/rj6zs826fn-web/mail-mcp.git ~/mcp/mail
claude mcp add --scope user mail -- python3 ~/mcp/mail/server.py
python3 ~/mcp/mail/server.py selftest
```
Then start a new Claude session.

### Switch
```sh
python3 ~/mcp/mail/server.py on 30   # on for 30 minutes
python3 ~/mcp/mail/server.py on always   # permanent while the Mac is unlocked
python3 ~/mcp/mail/server.py off
python3 ~/mcp/mail/server.py status
```

**Always-on mode:** `on always` keeps the server on while the Mac is unlocked; it pauses when the screen is locked, and `off` ends it. AppVol has a "Dauerhaft" button for it. The AI never switches it on itself.

### Audit log
Every call is logged to `~/Library/Logs/mac-mcp/mail.log` (one JSON line per call, including each `mail_batch` step; directory 700, file 600): time, tool, arguments (strings cut to 300 chars), ok/error, duration, response length, plus refused calls and switch changes. **Not** logged: mail text, response text, anything the AI did not send itself as an argument. Rotates to `mail.log.1` at 5 MB (two files at most). View with `python3 ~/mcp/mail/server.py log 20`.

With [AppVol](https://github.com/rj6zs826fn-web/appvol) you can also do this from the notch (AppVol's settings are in German: Einstellungen → Funktionen → Mail-MCP → Ordner wählen). Without AppVol the commands above are enough.

### Tools
| Tool | Purpose |
|---|---|
| `mail_batch` | several steps (list, read, action, …) in **one** call |
| `mail_accounts` | accounts with all mailboxes and unread mails (`●N`) |
| `mail_list` | newest mails; default: all inboxes combined. Filters `account`, `mailbox`, `since_days`, `unread_only`, `flagged_only`, `limit` |
| `mail_search` | search in subject and sender (no full-text search), default: all mailboxes |
| `mail_read` | one or more mails: headers, attachments, text without the quoted history (`full=true` shows everything) |
| `mail_compose` | new mail, reply (`reply_to_id`, `reply_all`) or forward (`forward_id`), attachments; default: draft window, also saved to Drafts |

**Replies like hand-written ones:** Mail wraps text set by a script in a hidden quote block (on the iPhone the whole mail then shows as quoted, purple). So `mail_compose` opens Mail's own reply/forward window (quote, "On … wrote …", thread and signature come from Mail) and inserts your text at the top as if typed: briefly via the clipboard and ⌘V sent to Mail, then your clipboard is restored. This needs the **Accessibility** permission for the app that starts the MCP (e.g. Claude). Afterwards the tool checks the saved draft; if the text did not land cleanly at the top, it reports an error and does not send.
| `mail_action` | `mark_read`, `mark_unread`, `flag`, `unflag`, `move` (`target`), `trash`, `discard` (close your own draft window `draft:N` without prompting) |

Besides mailbox names/paths (`Archiv`, `Projekte/Angebote`), `mailbox` accepts the special names `inbox`, `sent`, `drafts`, `trash`, `junk` and `all`. An id looks like this: `iCloud/INBOX/12345` (account/mailbox/number).

Example for `mail_batch`:
```json
{"steps": [
  {"tool": "list",   "args": {"unread_only": true, "limit": 5}},
  {"tool": "read",   "args": {"ids": ["iCloud/INBOX/12345"], "max_chars": 1500}},
  {"tool": "action", "args": {"ids": ["iCloud/INBOX/12345"], "action": "mark_read"}}
]}
```

### Waiting for an email

An MCP server cannot wake Claude by itself. So there is a command that blocks until a new matching mail lands in the inbox. Claude starts it in the background (Bash `run_in_background` or Monitor) and is woken as soon as it prints something:

```bash
python3 ~/mcp/mail/server.py wait --from invoices@ --subject May --timeout 120
```

- Options: `--from`, `--subject` (substring, case-insensitive; both empty = any new mail), `--account`, `--timeout` minutes (default 60, max 1440), `--interval` seconds (default 30, min 5).
- Only counts mails arriving after the start. On a match it prints one line per mail (id, date, sender, subject, framed as third-party content) and exits 0; Claude then checks it with `mail_read`.
- Exit 1: timeout. Exit 2: switch off or expired (message with the command to turn it on; it never switches on by itself). Exit 3: Mail unreachable.
- Read-only: nothing is marked read, no confirmation dialog. The log records start, hit and end, never mail contents.
- Polls via the SQLite index (a few ms), otherwise JXA on the inboxes. Works only where background commands run (Claude Code), not in a plain chat.

### Performance
Measured on a MacBook Air M4 with macOS 27, 9 accounts, ~10,000 mails, via Apple Events.

| Action | cold | warm |
|---|---|---|
| `mail_list` (all inboxes, 20 rows) | ~0.5 s | ~0.11 s |
| `mail_search` across all mailboxes | ~1.9 s | ~0.25 s |
| `mail_search` in one account | – | ~0.1 s |
| `mail_read` (normal mail) | ~0.2 s | ~0.09 s |
| `mail_read` (1 MB with images) | – | ~0.3 s |
| `mail_accounts` | – | ~0.03 s |

"Cold" means: the helper starts and accounts/mailboxes are loaded (then kept in memory for 2 minutes). The search across all mailboxes remembers subject, sender and date per mail (~100 bytes) and only checks the id lists on each call (~0.2 s); only changed mailboxes are reloaded. A list row costs about 40 tokens.

### Limits
- No full-text search in the mail body (too slow via Apple Events).
- 📎 only appears with Full Disk Access; when reading, attachments are always shown.
- After `move`/`trash` the mail gets a new id.
- Mailboxes of disabled accounts are missing from the combined inbox.
- After `move`/`trash` the list can be briefly out of date until Mail has synced with the server (with IMAP, briefly duplicate entries too).
- Mail 16 puts text set directly by script into a quote block (`<blockquote type=cite>`). That is why `mail_compose` inserts the text as if typed (see "Replies like hand-written ones"); Mail briefly comes to the front for it.
- The search across all mailboxes remembers read/flagged state for 30 s; changes from outside (not via `mail_action`, not changing the unread count) may show up with a delay until then.

### License
**MIT with Commons Clause.** Free for everyone to use, modify, share and use in their own work. **Selling the software is not allowed**: you may not offer it, or a product whose value derives substantially from it, for a fee. The binding text is in [LICENSE](LICENSE).
