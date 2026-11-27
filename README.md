# Hochzeitsanmeldung Tim & Becci

Statische Seite plus ein n8n-Webhook, beides auf dem eigenen Oracle-Server hinter Caddy.

```
Gast ──HTTPS──> Caddy (www.hochzeit-becci-tim.de)
                 ├─ /            -> statische Dateien aus /srv/tim-becci/site
                 └─ /api/rsvp    -> n8n  /webhook/rsvp  -> Speicher (Sheet / Data Table)
```

| Ordner     | Inhalt                                                     |
|------------|------------------------------------------------------------|
| `site/`    | Die Website: `index.html`, `datenschutz.html`, lokale Schriften |
| `deploy/`  | `Caddyfile`-Block für die Domain                            |
| `n8n/`     | Workflow für die Anmeldungen (folgt, sobald die Felder feststehen) |

Die Seite lädt nichts von Dritten (keine Google Fonts, kein Tracking) und schickt die Anmeldung als JSON an die eigene Domain. Deshalb gibt es kein CORS-Problem und die Seite sieht, ob die Anmeldung wirklich angekommen ist.

---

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

## 3. Dateien auf den Server holen

```bash
sudo git clone https://github.com/Quant-Quentin/Tim-Becci.git /srv/tim-becci
```

Später aktualisieren: `sudo git -C /srv/tim-becci pull`. Caddy liefert sofort die neue Version aus, kein Neustart nötig.

## 4. Caddy erweitern

Den Block aus `deploy/Caddyfile` ans Ende von `/etc/caddy/Caddyfile` kopieren. Der n8n-Port muss derselbe sein wie in den bestehenden Blöcken (Standard `localhost:5678`).

Konfiguration prüfen und laden:

```bash
caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

Caddy holt das Let's-Encrypt-Zertifikat automatisch, sobald DNS stimmt. Ports 80 und 443 sind in der Oracle Security List und in iptables schon offen, weil die duckdns-Domains darüber laufen.

## 5. n8n-Workflow

Webhook `POST /webhook/rsvp` → prüfen und säubern → speichern → `Respond to Webhook` mit `{"ok": true}`.
Die Seite zeigt nur dann „Danke“, wenn genau diese Antwort zurückkommt. Der Workflow wird gebaut, sobald die Formularfelder feststehen.

## 6. Testen

1. `https://www.hochzeit-becci-tim.de` öffnen, `https://hochzeit-becci-tim.de` muss dorthin weiterleiten,, Schloss-Symbol prüfen.
2. Einmal Zusage, einmal Absage abschicken, beides muss im Speicher stehen. Testzeilen danach löschen.
3. `https://www.hochzeit-becci-tim.de/webhook/digest` muss 404 liefern (andere n8n-Webhooks sind über die Hochzeits-Domain nicht erreichbar).

## 7. Aufräumen

- GitHub Pages im Repo deaktivieren (Settings → Pages), sonst gibt es eine zweite, veraltete Kopie der Seite.
- Das alte Google-Apps-Script-Deployment löschen, falls es noch aktiv ist.
- In `site/datenschutz.html` Kontakt und Server-Region eintragen.

## Last

Bei 200 Gästen und höchstens rund 40 gleichzeitig ist das für den Server nichts: Caddy liefert ca. 200 KB statische Dateien aus, n8n bekommt insgesamt ein paar hundert kleine Webhook-Aufrufe. Die beiden bestehenden Workflows merken davon nichts.

## Datenschutz

- `noindex` ist gesetzt, die Seite taucht nicht bei Google auf. Jeder mit dem Link kann sich trotzdem eintragen.
- Allergien sind Gesundheitsdaten: Zugriff nur Brautpaar und Catering, nach der Feier löschen.
