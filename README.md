# FGR Hide Login

Ein WordPress-Plugin der [Freien Gestalterischen Republik](https://fgr.design).

Ändert die WordPress-Login-URL zu einer eigenen, individuellen URL und blockiert den direkten Zugriff auf `wp-login.php`. Erhöht die Sicherheit durch Security by Obscurity – erschwert automatisierte Massen-Scans auf die Standard-Login-URL. Ersetzt kein Rate-Limiting oder Zwei-Faktor-Authentifizierung: `xmlrpc.php` und der REST-API-Login (Application Passwords) sind von dieser Verschleierung nicht betroffen.

---

## Funktionen

- Login-URL frei wählbar (Standard: `/fgr-login/`)
- Direkter Zugriff auf `wp-login.php` wird geblockt (zeigt Theme-404)
- Nicht eingeloggte Benutzer im `wp-admin` werden weitergeleitet
- Weiterleitungs-URL frei wählbar (Standard: `404`)
- Benutzernamen vor nicht eingeloggten Besuchern verbergen (ab 1.4.0, Standard an): REST-Route `/wp/v2/users` in jeder Schreibweise entfernt, `/?author=<ID>` zeigt die 404-Seite statt auf `/author/<name>/` weiterzuleiten. Normale Autorenarchive und eingeloggte Benutzer (Block-Editor) sind nicht betroffen.
- Einstellungen unter **FGR Plugins → Hide Login** im WordPress-Backend

---

## Installation

1. ZIP herunterladen und in WordPress unter **Plugins → Installieren → ZIP hochladen** einspielen
2. Plugin aktivieren
3. Einstellungen unter **FGR Plugins → Hide Login** öffnen
4. Neue Login-URL notieren / als Lesezeichen speichern

---

## Einstellungen

| Option | Standard | Beschreibung |
|--------|----------|--------------|
| Login-URL | `fgr-login` | URL-Slug für die Login-Seite |
| Weiterleitungs-URL | `404` | Ziel bei unerlaubtem Zugriff auf wp-admin |
| Benutzernamen vor Besuchern verbergen | an | Fehlt die Option, gilt sie als an. Ausgeschaltet wird `0` gespeichert. |

---

## Mindestanforderungen

- PHP 8.0+
- WordPress 6.0+

---

## Autor

**Freie Gestalterische Republik** · [fgr.design](https://fgr.design)
