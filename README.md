# Hochzeitsanmeldung Tim & Becci

Statische Seite plus ein n8n-Webhook, beides auf dem eigenen Oracle-Server hinter Caddy.

```
Gast ──HTTPS──> Caddy (www.hochzeit-becci-tim.de)
                 ├─ /            -> statische Dateien aus ~/Tim-Becci/site
                 ├─ /api/rsvp    -> n8n /webhook/rsvp -> Data Table hochzeit_anmeldungen
                 └─ /admin       -> Passwort -> admin/index.html + n8n /webhook/rsvp-admin
```

| Ordner     | Inhalt                                                     |
|------------|------------------------------------------------------------|
| `site/`    | Die Website: `index.html`, `datenschutz.html`, lokale Schriften |
| `deploy/`  | `Caddyfile`-Block für die Domain                            |
| `print/`   | QR-Code (PNG + SVG) für Einladungskarten                    |
| `admin/`   | Übersichtsseite für Tim & Becci (hinter Passwort)            |

Die Seite lädt nichts von Dritten (keine Google Fonts, kein Tracking) und schickt die Anmeldung als JSON an die eigene Domain. Deshalb gibt es kein CORS-Problem und die Seite sieht, ob die Anmeldung wirklich angekommen ist.

---

## 0. Inhalte anpassen

In `site/index.html`:

- **Orte und Zeiten**: ganz unten im Script im Objekt `CONFIG` (`orte`, `datum`, `ende`). Daraus werden die Karten „Wann & wo“, die Routen-Links und der Kalendereintrag gebaut.
- **Frist**: `CONFIG.frist`
- **Gut zu wissen**: Texte mit `TODO` ersetzen, unpassende `<details>`-Blöcke löschen
- **Programm-Koordination**: Hinweis im Schritt „Programm“ (TODO-Kommentar)

Formular-Schritte: 1 Zusage, Essen, Begleitpersonen, Allergien → 2 Kuchenbuffet → 3 Programmpunkt → 4 Musikwunsch, Übernachtung, Nachricht, Zusammenfassung. Bei Absage geht es von 1 direkt zu 4.

Die Seite schickt pro Anmeldung dieses JSON an `/api/rsvp`:

```json
{
  "name": "Anna", "zusage": "Ja", "essen": "Vegetarisch",
  "begleitung": [{ "name": "Ben", "alter": "Erwachsen", "essen": "Vegan" }],
  "personen": 2, "allergien": "",
  "kuchen": "Ja", "kuchenWas": "Käsekuchen", "kuchenKuehlung": "Nein", "kuchenTel": "0170 …",
  "programm": "Ja", "programmWas": "Rede", "programmDauer": "5–10 Minuten",
  "programmTechnik": "Mikrofon", "programmTel": "0170 …",
  "musik": "", "uebernachtung": "Nein", "nachricht": "", "website": ""
}
```

`website` ist das unsichtbare Spam-Feld: ist es gefüllt, verwirft n8n die Anmeldung.

## 1. Domain bei Strato kaufen

Ein reines Domain-Paket reicht, Webhosting braucht ihr nicht.

## 2. DNS bei Strato auf den Oracle-Server zeigen lassen

Strato-Login → **Domains → Domainverwaltung** → Zahnrad neben der Domain → Reiter **DNS**.

1. **A-Record** der Domain → öffentliche IPv4 des Oracle-Servers (dieselbe IP, auf die `jsc-zimmer.duckdns.org` zeigt).
2. **AAAA-Record** (IPv6): auf **keinen** Eintrag stellen bzw. Stratos Standardwert entfernen, sofern der Oracle-Server kein IPv6 hat. Sonst landen manche Besucher und Let's Encrypt bei Stratos IPv6-Adresse und das Zertifikat schlägt fehl.
3. Subdomain **www** in der Domainverwaltung anlegen und dort ebenfalls A-Record → Server-IP, AAAA leer.
4. MX-Records nicht anfassen (nur relevant, wenn ihr Strato-Mail nutzt).

Prüfen (dauert meist wenige Minuten, maximal ein paar Stunden):

```bash
dig +short hochzeit-becci-tim.de A        # muss die Oracle-IP zeigen
dig +short hochzeit-becci-tim.de AAAA     # sollte leer sein
dig +short www.hochzeit-becci-tim.de A
```

## 3. Repo auf den Server holen

Auf dem Server (per SSH eingeloggt):

```bash
cd ~
git clone https://github.com/Quant-Quentin/Tim-Becci.git
```

Damit liegt die Seite unter `~/Tim-Becci` (also `/home/ubuntu/Tim-Becci`), direkt neben `~/JSC-Zimmereinteilung`. Das Repo ist öffentlich, ein Deploy Key ist nicht nötig.

Später aktualisieren:

```bash
cd ~/Tim-Becci && git pull
```

Neue Website-Dateien sind sofort online. Nur wenn sich `deploy/Caddyfile` geändert hat, Caddy neu laden (siehe unten).

## 4. Caddy im JSC-Stack erweitern

Caddy läuft als Container im Docker-Stack aus `~/JSC-Zimmereinteilung/deploy`. Die Konfiguration der Hochzeitsseite bleibt hier im Tim-Becci-Repo (`deploy/Caddyfile`), der JSC-Stack bindet sie nur ein. Dazu drei kleine Änderungen in `~/JSC-Zimmereinteilung/deploy`:

**a) `Caddyfile`**, ganz unten anhängen:

```
import /srv/tim-becci/deploy/Caddyfile
```

**b) `docker-compose.yml`**, beim Service `caddy`:

```yaml
  caddy:
    environment:
      DOMAIN: ${DOMAIN}
      TB_ADMIN_HASH: ${TB_ADMIN_HASH}
      TB_ADMIN_KEY: ${TB_ADMIN_KEY}
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - ../../Tim-Becci:/srv/tim-becci:ro
```

`../../Tim-Becci` ist relativ zum Ordner `deploy`, zeigt also auf `~/Tim-Becci`.

**c) `.env`**, zwei Zeilen ergänzen. Erst ein Passwort für Tim & Becci festlegen und daraus einen Hash machen:

```bash
cd ~/JSC-Zimmereinteilung/deploy
docker compose exec caddy caddy hash-password
```

Das fragt zweimal nach dem Passwort und gibt eine Zeile wie `$2a$14$…` aus. Dann in `.env`:

```
TB_ADMIN_HASH='$2a$14$…'
TB_ADMIN_KEY=<Schlüssel aus dem n8n-Workflow „Übersicht-Daten“, IF-Node „Schlüssel von Caddy?“>
```

Die einfachen Anführungszeichen beim Hash sind wichtig, sonst behandelt Docker die `$` als Variablen.

**Übernehmen und prüfen:**

```bash
cd ~/JSC-Zimmereinteilung/deploy
docker compose up -d caddy                         # Caddy mit neuer Konfiguration starten
docker compose exec caddy printenv TB_ADMIN_HASH   # muss mit $2a$ beginnen
docker compose logs -f caddy                       # warten auf "certificate obtained successfully"
```

Später, wenn sich nur `deploy/Caddyfile` im Tim-Becci-Repo geändert hat:

```bash
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Caddy holt das Let's-Encrypt-Zertifikat automatisch, sobald der DNS-Eintrag stimmt. Ports 80 und 443 sind schon offen, weil jsc-zimmer.duckdns.org darüber läuft.

## 5. n8n und Übersichtsseite

Auf dem n8n laufen schon (angelegt und aktiv):

| Workflow | Webhook | Aufgabe |
|---|---|---|
| Hochzeit Tim & Becci: Anmeldung | `POST /webhook/rsvp` | prüft die Anmeldung, speichert sie in der Data Table `hochzeit_anmeldungen`, antwortet `{"ok": true}` |
| Hochzeit Tim & Becci: Übersicht-Daten | `GET /webhook/rsvp-admin` | liefert alle Anmeldungen als JSON, aber nur mit dem Header `X-Admin-Key` |

Beide speichern erfolgreiche Ausführungen nicht im n8n-Protokoll, damit Allergien usw. nur in der Data Table liegen.

Die Übersicht für Tim & Becci liegt unter **https://www.hochzeit-becci-tim.de/admin** (Datei `admin/index.html`). Caddy fragt dort nach Benutzer und Passwort und schickt erst dann den Schlüssel an n8n weiter. Einrichten:

Passwort und Schlüssel werden in Schritt 4c eingerichtet. Benutzername für Tim & Becci ist `tim-becci`.

Die Übersicht zeigt Gästezahl (Erwachsene/Kinder), Essen, Kuchenbuffet, Programm, Allergien, Übernachtung, Musikwünsche, Nachrichten und alle Antworten. „Als Excel/CSV herunterladen“ erzeugt eine Datei, die Excel direkt öffnet. Meldet sich jemand mit demselben Namen erneut an, zählt nur die neueste Antwort.

Einträge löschen oder korrigieren: in n8n unter **Data tables → hochzeit_anmeldungen**.

## 6. Testen

1. `https://www.hochzeit-becci-tim.de` öffnen, `https://hochzeit-becci-tim.de` muss dorthin weiterleiten,, Schloss-Symbol prüfen.
2. Einmal Zusage, einmal Absage abschicken, beides muss unter `/admin` auftauchen. Testzeilen danach in der Data Table löschen.
3. `https://www.hochzeit-becci-tim.de/webhook/digest` muss 404 liefern (andere n8n-Webhooks sind über die Hochzeits-Domain nicht erreichbar).
4. `/admin` muss nach Benutzer und Passwort fragen.

## 7. Aufräumen

- GitHub Pages im Repo deaktivieren (Settings → Pages), sonst gibt es eine zweite, veraltete Kopie der Seite.
- Das alte Google-Apps-Script-Deployment löschen, falls es noch aktiv ist.
- In `site/datenschutz.html` Kontakt und Server-Region eintragen.

## Last

Bei 200 Gästen und höchstens rund 40 gleichzeitig ist das für den Server nichts: Caddy liefert ca. 200 KB statische Dateien aus, n8n bekommt insgesamt ein paar hundert kleine Webhook-Aufrufe. Die beiden bestehenden Workflows merken davon nichts.

## Datenschutz

- `noindex` ist gesetzt, die Seite taucht nicht bei Google auf. Jeder mit dem Link kann sich trotzdem eintragen.
- Allergien sind Gesundheitsdaten: Zugriff nur Brautpaar und Catering, nach der Feier löschen.
