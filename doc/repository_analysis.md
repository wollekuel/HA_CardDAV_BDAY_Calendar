# Repository-Analyse: HA CardDAV Birthday Calendar

**Untersuchtes Projekt:** [max-t-d/HA_CardDAV_BDAY_Calendar](https://github.com/max-t-d/HA_CardDAV_BDAY_Calendar)  
**Untersuchungsgegenstand:** vollständiger Quellcode des Repositories (Integration, Tests, CI-Workflows, Projekt- und HACS-Konfiguration, Dokumentation)  
**Bewertungsart:** statisches Code-Review, ergänzt um gezielte lokale Nachvollziehung einzelner Laufzeiteigenschaften (Datumlogik, XML-Parser)  
**Geprüfter Stand:** Commit `642864b` (18. Dezember 2026); die letzte Codeänderung war Commit `07281ca`, `642864b` ergänzte ausschließlich `doc/analysis_results.md`  
**Bezug:** Diese Analyse verifiziert, korrigiert und erweitert `doc/analysis_results.md`. Jene Datei bleibt unverändert; diese Analyse ist eigenständig und keine Kopie.

**Hinweis:** Der aktuelle Umsetzungsstatus der hier dokumentierten Befunde und Maßnahmen ist im nachträglich ergänzten Abschnitt 9 am Dateiende festgehalten; die Abschnitte 1–8 bleiben als historischer Snapshot inhaltlich unverändert.

> **Gesamturteil:** Die Integration ist klein, übersichtlich und arbeitet rein lesend. Die vier Befunde der bestehenden Analyse (`doc/analysis_results.md`) sind gegen den aktuellen Code **alle weiterhin zutreffend**. Über diese hinaus zeigen sich weitere relevante Punkte: servergelieferte URLs werden ohne jede Host-/Scheme-Prüfung verwendet (SSRF-Pfad), Datumsrandfälle wie `BDAY:9999-…` führen zu Laufzeitfehlern, Größen-/Mengenbegrenzungen fehlen vollständig, und CI/Testabhängigkeiten sind nicht reproduzierbar gepinnt. Für einen produktiven Einsatz sollte zuerst die Host-/TLS-Härtung (P0) erfolgen; danach sind Größenlimits, Datumsrobustheit und Regressionstests (P1) erforderlich. Die Kernlogik (vCard-Parsing, Geburtstagsberechnung, Kalenderdarstellung) ist solide und muss dafür nicht neu entwickelt werden.

## 1. Zusammenfassung der Befunde

| Nr. | Befund | Einstufung | Handlungsbedarf |
|---|---|---|---|
| 1 | HTTP-Basic-Auth-Zugangsdaten werden bei Redirects und über aus DAV-Antworten übernommene URLs an beliebige Hosts gesendet | **Hoch** | Unbedingt beheben (P0) |
| 2 | Kein HTTPS-Zwang, Zertifikatsprüfung abschaltbar, Server-URL ohne jede Validierung im Config Flow | **Hoch** | Beheben (P0) |
| 3 | Servergelieferte URLs werden ohne Host-/Scheme-/IP-Prüfung verwendet und dauerhaft gespeichert (SSRF/„HA als Proxy“) | **Mittel** | Beheben – durch Host-Validierung aus Befund 1 mitabgedeckt (P0) |
| 4 | Keine Begrenzung von HTTP-Antwortgröße, XML-Menge, Kontaktanzahl und vCard-Größe; Fallback lädt vollständige vCards inkl. Fotos | **Mittel** | Beheben (P1) |
| 5 | Extreme/ungültige Geburtsjahre (z. B. `9999`) führen zu `ValueError` im Entity-State und zu O(Jahre)-Schleifen | **Mittel** | Beheben (P1) |
| 6 | Timeout gilt nur pro Redirect-Hop (bis ~360 s pro logischer Anfrage), Fallback verdoppelt REPORTs, kein Gesamt-Deadline, kein Partial-Success | **Niedrig** | Verbessern (P2) |
| 7 | Protokollierung: vollständige URLs (inkl. Query), teilmaskierte `BDAY`-Werte (Buchstaben bleiben erhalten), Log-Volumen durch Format-Dictionary | **Niedrig** | Verbessern (P2) |
| 8 | XML-Verarbeitung ohne explizite DTD-/Entity-Härtung (abhängig von expat-Laufzeitversion) | **Niedrig** | Verbessern (P2) |
| 9 | Config Flow/Options: Passwortfeld ohne Maskierung, `unique_id` aus `netloc` (inkl. Userinfo/Port, case-sensitiv), kein Reconfigure-/Options-Flow, kein Migrationspfad, direkter Zugriff auf `entry.data[CONF_VERIFY_SSL]` | **Niedrig** | Verbessern (P2) |
| 10 | README-Aussage „Rollover um Mitternacht unabhängig vom Polling“ trifft für Entity-State/Attribute nicht zu (nur Events werden on-demand berechnet) | **Niedrig** | Korrigieren bzw. Code ergänzen (P2) |
| 11 | CI/Supply Chain: Actions nicht SHA-gepinnt, `hacs/action@main` und `hassfest@master`, keine `permissions:`, Testabhängigkeit ungepinnt, kein Lint/Typecheck | **Mittel** | Verbessern (P2) |
| 12 | Testqualität: keine Regressionstests für Schutzgrenzen; vorhandener Test zementiert unsicheres Cross-Host-Redirect-Verhalten; breite `pytest.raises(Exception)` | **Mittel** | Ergänzen/Anpassen (P1/P2) |
| 13 | Home-Assistant-/HACS-Qualität und Dokumentation: `iot_class` nur `cloud_polling`, kein `loggers`/DeviceInfo, manuelle Installation ohne Versionsschutz, kein Sicherheits-/Datenschutzabschnitt im README | **Niedrig** | Verbessern (P2) |

Die Einstufungen beschreiben das Risiko auf Grundlage des statisch untersuchten Codes. Sie sind keine Aussage darüber, dass ein Angriff auf eine konkrete Installation bereits stattgefunden hat.

## 2. Detaillierte Analyse je Befund

### 2.0 Abgleich mit `doc/analysis_results.md`

| Aussage in der bestehenden Analyse | Prüfergebnis gegen aktuellen Code | Fundstelle / Korrektur |
|---|---|---|
| Befund 1: Zugangsdaten können bei Redirects an fremde Hosts gelangen | **Bestätigt und präzisiert** | Redirect-Schleife `carddav.py:221–238`, `auth=self._auth` bei jeder Anfrage `carddav.py:223–231`; zusätzlich drei weitere URL-Quellen aus DAV-Antworten (siehe Befund 1). Der zitierte Codeausschnitt stimmt (nur Zeilennummern verschoben). |
| Befund 1: Tests „scheinen“ das Verhalten zu bestätigen | **Bestätigt** | `tests/test_carddav.py:159–168` folgt Redirect auf `other.example` und prüft in Zeile 168 ausdrücklich `session.calls[1][2]["auth"].password == "app-password"`. |
| Befund 2: `verify_ssl` optional, Standard `True`, HTTPS nicht erzwungen | **Bestätigt und präzisiert** | `config_flow.py:41`, `__init__.py:27`, `config_flow.py:57`. Ergänzung: Die Server-URL wird im Schema überhaupt nicht validiert (`config_flow.py:38`, schlichtes `str`), es gibt keine Prüfung auf `https`/gültige URL. |
| Befund 3: vollständiges Einlesen ohne Größenbegrenzung | **Bestätigt und präzisiert** | `carddav.py:241` (`await response.read()`), `carddav.py:114` und `172` (`ET.fromstring`), `_QUERY_ALL` `carddav.py:57–63`. Ergänzung: Body wird auch bei Fehlerstatus gelesen; aiohttp-Dekomprimierung (Annahme: Standard) erlaubt Kompressionsbomben; auch `parse_multistatus` läuft im Event-Loop (`carddav.py:252`). |
| Befund 4: Maskierung unvollständig, URLs im Log | **Bestätigt und präzisiert** | `_masked_bday` `carddav.py:158–163` ersetzt nur Ziffern; URL-Logging in `carddav.py:312–317, 324–334, 349–353` sowie URL in `CardDavHttpError` (`carddav.py:81–83`), die über `coordinator.py:49–50` in Logmeldungen gelangt. |
| Bereichstabelle: XML-Verarbeitung „keine offensichtliche XXE“ | **Bestätigt, aber zu knapp** | Externe Entities werden von `xml.etree.ElementTree` nicht aufgelöst (lokal verifiziert), interne Entities/DTD jedoch verarbeitet; eine explizite Härtung fehlt (Befund 8). |
| Bereichstabelle: Abhängigkeiten „keine zusätzlichen auffälligen Laufzeitabhängigkeiten“ | **Für Laufzeit bestätigt** | `manifest.json:10` (`"requirements": []`). Ergänzung: Test-/CI-Abhängigkeiten und GitHub Actions sind unpinned (Befund 11). |
| Positive Maßnahmen: Timeout 60 s | **Bestätigt, aber relativiert** | `carddav.py:25, 230`; Timeout gilt je Request/Hop, nicht über die Redirect-Kette (Befund 6). |
| Priorität P2: Tests für fremde Hosts, Redirect-Ketten, HTTP, Zertifikate, übergroße Antworten ergänzen | **Bestätigt und erweitert** | Siehe Befund 12; zusätzlich muss der bestehende Test `tests/test_carddav.py:159–168` geändert werden, weil er das unsichere Verhalten als Sollzustand festschreibt. |

### 2.1 Zugangsdaten werden an fremde Hosts weitergegeben

**Einstufung: Hoch** – **Priorität: P0**

**Beschreibung und Codebelege:**

Die Integration authentifiziert sich mit HTTP Basic Auth. Die Authentifizierung wird bei **jeder** Anfrage übergeben:

```python
# carddav.py:210
self._auth = aiohttp.BasicAuth(username, password)

# carddav.py:223-231
async with self._session.request(
    method,
    url,
    auth=self._auth,
    data=body.encode(),
    headers=headers,
    allow_redirects=False,
    timeout=_TIMEOUT,
) as response:
```

Weil `allow_redirects=False` gesetzt ist, folgt der Code Redirects selbst und übernimmt `Location` ungeprüft (außer der reinen HTTPS→HTTP-Ablehnung):

```python
# carddav.py:232-238
location = response.headers.get("Location")
if response.status in (301, 302, 307, 308) and location:
    target = urljoin(url, location)
    if urlsplit(url).scheme == "https" and urlsplit(target).scheme != "https":
        raise CardDavError("Refusing redirect from https to http")
    url = target
    continue
```

Es gibt **keine Prüfung des Zielhosts** (auch nicht des Ports). `urljoin()` akzeptiert dabei absolute URLs (`https://fremd.example/…`) und protokoll-relative Ziele (`//fremd.example/…`). Der bestehende Test belegt das beabsichtigte Verhalten ausdrücklich: `tests/test_carddav.py:159–168` folgt einem Redirect auf `https://other.example/dav/` und prüft, dass das Passwort bei der Folgeanfrage erneut mitgegeben wird (Zeile 168).

Derselbe Effekt entsteht über URLs, die aus DAV-Antworten übernommen werden:

- `_inner_href()` löst `<d:href>` aus `current-user-principal` und `addressbook-home-set` mit `urljoin(base_url, href)` auf (`carddav.py:103–108`, Aufrufe `135–140`).
- `parse_multistatus()` löst jedes `<d:href>` einer `<d:response>` mit `urljoin(base_url, href)` auf (`carddav.py:119–123`).
- Diese URLs werden ohne Prüfung für weitere PROPFINDs verwendet (`carddav.py:254–280`, konkret `271`, `278`) bzw. als `AddressBook.url` zurückgegeben (`261–264`, `276–280`).
- Adressbuch-URLs werden im Config Flow dauerhaft in `entry.data[CONF_ADDRESSBOOKS]` gespeichert (`config_flow.py:92`, `111`, `129`) und bei jedem Refresh erneut mit Auth angesprochen (`coordinator.py:44–46` → `carddav.py:307–310`).

**Auswirkung / Angriffsszenario:**

Voraussetzung ist Einfluss auf den konfigurierten CardDAV-Server, dessen Antworten oder den Netzwerkpfad (z. B. kompromittierter Server, bösartiger Endpunkt, MITM mit akzeptiertem Zertifikat).

1. Home Assistant sendet PROPFIND/REPORT an den konfigurierten Server.
2. Der Server antwortet mit einem Redirect auf einen HTTPS-Host seiner Wahl (oder liefert in `current-user-principal`/`addressbook-home-set`/`href` eine absolute URL auf einen fremden Host).
3. Die Integration folgt der URL.
4. Die Folgeanfrage enthält `Authorization: Basic …` mit Benutzername und Passwort (bei iCloud typischerweise das app-spezifische Passwort, bei anderen Servern ggf. das Kontopasswort).
5. Bei Adressbuch-URLs aus XML wird die fremde URL zusätzlich in der Config Entry gespeichert und **alle 6 Stunden erneut** kontaktiert – die Exfiltration ist damit persistent, nicht einmalig.

Es handelt sich nicht um einen unauthentifizierten Fernzugriff auf Home Assistant; die Kompromittierung des Servers bzw. der Vertrauensbeziehung ist Voraussetzung. Dennoch ist die pauschale Weitergabe von Zugangsdaten an beliebige Hosts ein erheblicher Mangel.

**Empfohlene Maßnahmen:**

- Zentrale URL-Validierung (`_validate_url`) vor **jeder** Anfrage (Start-URL, jedes Redirect-Ziel, jede aus XML aufgelöste URL, gespeicherte Adressbuch-URLs).
- Standardmäßig nur den konfigurierten Host akzeptieren; für iCloud eine enge, dokumentierte Allowlist der tatsächlich benötigten Hosts (siehe Abschnitt 5 „Anforderungen an die Hostvalidierung“).
- Hostvergleich normalisiert (Kleinschreibung, IDNA, ohne Trailing-Dot, `hostname` statt `netloc`, keine Userinfo).
- Zugangsdaten niemals an nicht freigegebene Hosts senden; bei Verstoß mit klarer Fehlermeldung abbrechen.
- Protokoll-relative und absolute `Location`-Werte gleich behandeln und prüfen; 303/305 sowie fehlendes `Location` sauber behandeln.
- Serverwechsel nur explizit und nachvollziehbar (z. B. dokumentierte Allowlist), nicht durch blindes Folgen von Antworten.

### 2.2 TLS ist nicht verpflichtend, Zertifikatsprüfung abschaltbar, URL ungeprüft

**Einstufung: Hoch** – **Priorität: P0**

**Beschreibung und Codebelege:**

Die Server-URL wird im Config Flow als beliebiger String entgegengenommen, ohne Format-, Schema- oder Hostprüfung:

```python
# config_flow.py:36-43
STEP_USER_SCHEMA = vol.Schema(
    {
        vol.Required(CONF_URL, default=DEFAULT_URL): str,
        vol.Required(CONF_USERNAME): str,
        vol.Required(CONF_PASSWORD): str,
        vol.Optional(CONF_VERIFY_SSL, default=True): bool,
    }
)
```

Damit sind `http://…`, fehlerhafte Strings oder URLs mit eingebetteter Userinfo (`https://user:pass@host`) zulässig. Der Standardwert `DEFAULT_URL` ist zwar `https://contacts.icloud.com` (`const.py:9`), erzwungen wird HTTPS aber nirgends. Auch im Client selbst wird nur bei Redirects auf eine Herabstufung geprüft (`carddav.py:235–236`); eine per Konfiguration eingegebene `http://`-URL wird unverändert verwendet.

Die Zertifikatsprüfung ist standardmäßig aktiv, aber konfigurierbar abschaltbar und wird an die HA-Session durchgereicht:

```python
# __init__.py:27
session = async_get_clientsession(hass, verify_ssl=entry.data[CONF_VERIFY_SSL])

# config_flow.py:57
async_get_clientsession(self.hass, verify_ssl=data[CONF_VERIFY_SSL]),
```

**Auswirkung / Angriffsszenario:**

- Bei `http://` werden Basic-Auth-Zugangsdaten (Base64, nicht verschlüsselt) und sämtliche Kontaktdaten im Klartext übertragen; jeder im Netzwerkpfad kann sie mitlesen oder Antworten verändern (inkl. Einbringen fremder URLs gemäß Befund 1/3).
- Bei `verify_ssl=False` akzeptiert die Session beliebige Zertifikate; ein Man-in-the-Middle kann die Verbindung abfangen und manipulieren. Die Deaktivierung gilt für die gesamte Session dieses Clients einschließlich aller Redirect-Ziele.
- Die Option ist für selbstsignierte lokale Server (Radicale/Nextcloud) nachvollziehbar, wird aber ohne Warnung angeboten und nicht auf HTTPS beschränkt.

**Empfohlene Maßnahmen:**

- HTTPS im Config Flow und im Client verbindlich erzwingen (Schema-Validierung: `https`, gültiger Hostname, keine Userinfo; Laufzeitprüfung zusätzlich im Client).
- Zertifikatsprüfung grundsätzlich aktiv lassen; falls eine Ausnahme für selbstsignierte Zertifikate nötig ist, diese eng begrenzen (z. B. explizite Zustimmung, deutlicher Hinweis in UI/Doku, ggf. eigenes CA-Zertifikat statt `verify_ssl=False`).
- Keine unsichere Konfiguration stillschweigend akzeptieren; `verify_ssl` beim Laden defensiv lesen (`entry.data.get(CONF_VERIFY_SSL, True)`, siehe Befund 9).

### 2.3 Servergelieferte URLs erlauben SSRF/„Home Assistant als Proxy“

**Einstufung: Mittel** – **Priorität: durch Maßnahme aus Befund 1 mitabgedeckt (P0)**

**Beschreibung und Codebelege:**

Aus DAV-Antworten übernommene URLs werden nicht nur ohne Hostprüfung, sondern auch ohne **Scheme- oder IP-Prüfung** verwendet. Die HTTPS→HTTP-Prüfung existiert ausschließlich im Redirect-Zweig (`carddav.py:235–236`), nicht bei XML-Hrefs:

- `_inner_href()` (`carddav.py:103–108`) und `parse_multistatus()` (`carddav.py:119–123`) nutzen `urljoin(base_url, href)`.
- Ein Server kann damit z. B. `http://127.0.0.1:8123/…`, `http://169.254.169.254/…` oder eine URL im lokalen Netz liefern; `urljoin("https://server/", "http://127.0.0.1/")` ergibt genau diese HTTP-URL.
- Diese URL wird als `principal`/`home_set`/`AddressBook.url` weiterverwendet (`carddav.py:254–280`) und bei Adressbüchern dauerhaft in `entry.data[CONF_ADDRESSBOOKS]` gespeichert (`config_flow.py:92`, `111`, `129`), sodass bei jedem 6-Stunden-Refresh erneut dorthin gesendet wird (`coordinator.py:44–45`).
- Gesendet werden dabei feste DAV-Methoden (`PROPFIND`/`REPORT`) mit festem XML-Body und Basic-Auth-Header; die Antwort wird als XML geparst (`carddav.py:250–252`, `311–323`).

**Auswirkung / Angriffsszenario:**

Ein bösartiger oder kompromittierter CardDAV-Server kann Home Assistant als HTTP-Client gegen beliebige interne Ziele einsetzen (Port-/Dienst-Erkennung, Auslösen von Zustandsänderungen bei Diensten, die auf PROPFIND/REPORT reagieren) und dabei auch Zugangsdaten an das interne Ziel senden. Die Ausbeute ist begrenzt (feste Methoden/Body, XML-Antwort muss 207 sein, Fehler erscheinen nur als Logmeldung), aber die Requests erfolgen aus dem HA-Netz heraus und wiederholt. Zusätzlich kann der Server über `<d:displayname>` (`carddav.py:133–134`) die im Config Flow angezeigten Adressbuch-Bezeichnungen (`config_flow.py:114`) frei wählen.

**Empfohlene Maßnahmen:**

- Dieselbe zentrale URL-Validierung wie in Befund 1, zusätzlich mit strikter `https`-Pflicht für alle aus XML stammenden URLs.
- Servergelieferte URLs gegen Loopback-, Link-Local- und private IP-Bereiche ablehnen (Ausnahme nur für den vom Nutzer explizit konfigurierten Host, damit lokale Radicale/Nextcloud-Installationen funktionieren).
- Gespeicherte Adressbuch-URLs bei jedem Refresh erneut validieren (Defense-in-Depth gegen manipulierte/alte Config Entries).
- Keine Credentials an Ziele außerhalb der Allowlist senden.

### 2.4 Keine Begrenzung von Antwortgröße, XML-Menge, Kontaktanzahl und vCard-Größe

**Einstufung: Mittel** – **Priorität: P1**

**Beschreibung und Codebelege:**

Jede Antwort wird vollständig und ohne Größenlimit in den Speicher gelesen:

```python
# carddav.py:239-241
if response.status == 401:
    raise CardDavAuthError("Invalid credentials")
return response.status, await response.read(), url
```

- Es gibt weder eine Prüfung von `Content-Length` noch ein Streaming mit Obergrenze. `response.read()` wird für **alle** Status außer 401 ausgeführt, also auch für große Fehlerseiten.
- `_TIMEOUT = aiohttp.ClientTimeout(total=60)` (`carddav.py:25`) begrenzt die Dauer, nicht die Datenmenge; ein Server kann in 60 Sekunden sehr viel liefern.
- aiohttp dekomprimiert komprimierte Antworten standardmäßig (Annahme, da nicht im Code konfiguriert); eine kleine komprimierte Antwort kann dadurch stark expandieren („Kompressionsbombe“).
- Das XML wird per `ET.fromstring(data)` als vollständiger DOM geparst (`carddav.py:114` und `172`). `parse_report` wird in einen Executor ausgelagert (`carddav.py:321–323`), `parse_multistatus` dagegen **im Event-Loop** (`carddav.py:252` → `114`).
- Die bevorzugte Abfrage beschränkt zwar die Eigenschaften (`carddav.py:40–54`), die Fallback-Abfrage fordert aber `<c:address-data/>` vollständig an (`carddav.py:57–63`), inklusive eingebetteter Fotos. Der Fallback läuft nicht nur bei Nicht-207, sondern auch dann, wenn die gefilterte Abfrage mit 207, aber ohne Geburtstage antwortet (`carddav.py:342–345`).
- Es gibt keine Obergrenze für die Anzahl der `<c:address-data>`-Elemente (Schleife `carddav.py:178–190`) und keine Begrenzung der Größe einer einzelnen vCard. `parse_vcard` entfaltet und zerlegt den gesamten Kartentext (`vcard.py:67`); `_BDAY_LINE_RE` (`carddav.py:145`) und `_masked_bday` (`carddav.py:158–163`) laufen über die vollständige `BDAY`-Zeile, bevor auf 80 Zeichen gekürzt wird.
- Die Ergebnisdaten (alle `Birthday`-Objekte) werden im Coordinator unbegrenzt gehalten (`coordinator.py:42–54`).
- Die Diagnose-Logs geben das Wörterbuch `stats.unparsed` komplett aus (`carddav.py:324–341`).

**Mögliche Folgen:**

- Hoher RAM-Verbrauch des HA-Prozesses (Antwortbytes, DOM, vCard-Strings, Objekte gleichzeitig); im Extremfall OOM-Abbruch.
- CPU-Last und Event-Loop-Blockade durch `parse_multistatus` und das Einlesen/Dekomprimieren im Event-Loop; Verzögerungen für andere Integrationen.
- Log-Flut bei vielen unterschiedlichen unlesbaren `BDAY`-Formaten.
- Auch ohne Angreifer relevant: sehr große Adressbücher mit Fotos im Fallback-Pfad können den Refresh erheblich belasten (README erwähnt dies nur unspezifisch, `README.md:96–97`).

**Empfohlene Maßnahmen:**

- Antworten via Streaming (`response.content.iter_chunked`) lesen und eine harte Obergrenze für die **dekomprimierten** Bytes erzwingen; `Content-Length` als Vorfilter prüfen; Limit auch für Fehlerantworten und Fallback-Abfragen.
- Maximale Kontaktanzahl und maximale vCard-Größe begrenzen (überzählige/zu große Karten verwerfen und zählen).
- `parse_multistatus` ebenfalls in den Executor auslagern bzw. Antwortgröße für Discovery begrenzen.
- Fallback nur bei tatsächlichem Fehler oder fehlender `<address-data>` auslösen und ebenfalls limitieren; ggf. Eigenschaften-Grammatik (`c:prop`) beibehalten.
- Anzahl geloggter unbekannter `BDAY`-Formate begrenzen (z. B. Top 3 + Gesamtzahl).

### 2.5 Geburtsjahre ohne Plausibilitätsprüfung führen zu Ausnahmen und Laufzeitschleifen

**Einstufung: Mittel** – **Priorität: P1**

**Beschreibung und Codebelege:**

`parse_bday` akzeptiert jedes vierstellige Jahr und validiert nur Monat/Tag:

```python
# vcard.py:46-58
if match := _FULL_RE.match(value):
    year, month, day = int(match[1]), int(match[2]), int(match[3])
    if omit_year or year in (0, APPLE_PLACEHOLDER_YEAR):
        year = None
...
try:
    date(2000, month, day)  # 2000 is a leap year, so 29 Feb stays valid
except ValueError:
    return None
```

Damit wird z. B. `BDAY:9999-12-31` als Jahr 9999 akzeptiert (lokal verifiziert). `next_occurrence` berechnet das Folgejahr ungeprüft und konstruiert Datumsobjekte bis über das Jahr 9999 hinaus:

```python
# birthdays.py:23-32
def next_occurrence(birthday: Birthday, today: date) -> date | None:
    last_year = max(today.year, birthday.year or 0) + 1
    for year in range(today.year, last_year + 1):
        occurrence = occurrence_in_year(birthday, year)
        if birthday.year is not None and occurrence.year <= birthday.year:
            continue
        if occurrence >= today:
            return occurrence
    return None
```

Für `year = 9999` endet die Schleife bei `10000`; `date(10000, …)` wirft `ValueError: year must be in 1..9999, not 10000` (lokal mit Python 3.15 nachvollzogen). `next_occurrence` wird in der Entity-Property `event` für **jeden** Kontakt aufgerufen (`calendar.py:47–56`); die Ausnahme tritt damit bei jedem State-Schreiben der Entity auf und kann die Kalender-Entity funktional brechen (State-Update schlägt fehl). Für weit in der Zukunft liegende Jahre (z. B. `9998`) läuft die Schleife ~7000-mal pro Aufruf und Kontakt, obwohl das Ergebnis rechnerisch O(1) bestimmbar wäre. `occurrences_between` iteriert ebenfalls über alle Jahre des angefragten Zeitraums (`birthdays.py:35–42`) – bei sehr großen `calendar.get_events`-Bereichen und vielen Kontakten entsprechend teuer (gemessen ca. 1 ms pro Kontakt für 1..9999; bei tausenden Kontakten relevant).

Ergänzend: Die Schaltjahrprüfung validiert nur Monat/Tag gegen das Jahr 2000, nicht gegen das angegebene Geburtsjahr; `1900-02-29` (kein gültiges Datum) wird als 29. Februar akzeptiert (lokal verifiziert). `0000` und `1604` werden zu „ohne Jahr“ (`vcard.py:48–49`), was gewollt ist.

**Auswirkung:**

- Ein einzelner Kontakt mit extremem Geburtsjahr (Tippfehler, importierter Datenmüll oder gezielt vom Server geliefert) führt zu einer Ausnahme im Entity-State und zu Fehlermeldungen im Log; die Kalender-Entity liefert dann ggf. keinen `on`/`off`-Zustand mehr.
- Erhöhter CPU-Aufwand bei jedem State-Schreiben durch O(Jahre)-Schleifen.
- Fehlerhafte Daten werden still akzeptiert (falsches Datum bei ungültigen Schalttagen).

**Empfohlene Maßnahmen:**

- Geburtsjahr plausibilisieren (z. B. nur `1..heutiges Jahr` oder sinnvoller Korridor; andernfalls wie „ohne Jahr“ behandeln oder Karte verwerfen).
- `next_occurrence` ohne Jahresschleife berechnen (Kandidat im aktuellen Jahr, sonst nächstes Jahr) und niemals Jahre > 9999 konstruieren.
- Schalttag gegen das reale Geburtsjahr prüfen oder 29.02. immer als wiederkehrend behandeln.
- Tests für `9999`, `9998`, `0000`, `1900-02-29`, Zukunftsjahre und große `get_events`-Zeiträume ergänzen.

### 2.6 Timeout-, Retry- und Fehlerverhalten

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

- Der Timeout von 60 Sekunden gilt **pro HTTP-Request/Hop** (`carddav.py:25`, `230`), nicht für die gesamte logische Anfrage. Die Redirect-Schleife erlaubt bis zu 6 Requests (`_MAX_REDIRECTS = 5`, `carddav.py:26`, `221`) → im ungünstigsten Fall bis zu ~360 s pro logischer Anfrage.
- Die Discovery probiert zwei Start-URLs (`carddav.py:289`) und bis zu drei PROPFINDs je Start-URL (`carddav.py:254–280`) → bis zu 6 logische Anfragen. `fetch_birthdays` sendet pro Adressbuch bis zu zwei REPORTs (`carddav.py:307–318`, `342–345`), auch wenn die gefilterte Abfrage mit 207 ohne Geburtstage geantwortet hat (dann wird zusätzlich der vollständige Datenbestand abgefragt).
- Der Coordinator verarbeitet Adressbücher sequenziell (`coordinator.py:44–46`); die Dauer eines Refreshs wächst linear mit der Anzahl der Adressbücher. `async_config_entry_first_refresh()` (`__init__.py:37`) wartet darauf, d. h. ein sehr langsamer Server kann Setup und jeden Refresh lange blockieren; ein Gesamt-Deadline oder Abbruch existiert nicht.
- Es gibt keinen separaten Connect-/Read-Timeout und kein Retry mit Backoff innerhalb des Clients. Der `DataUpdateCoordinator` versucht es erst wieder zum nächsten Intervall (`SCAN_INTERVAL = 6 h`, `const.py:10`, `coordinator.py:36`). Beim Setup greift HA-Retry (`ConfigEntryState.SETUP_RETRY`, belegt durch `tests/test_integration.py:160–166`).
- Kein Partial-Success: Schlägt ein Adressbuch fehl, schlägt der ganze Update fehl (`coordinator.py:44–50`); Daten anderer Adressbücher bleiben bis zum nächsten erfolgreichen Zyklus unverändert.
- Positiv: `CardDavAuthError` wird zu `ConfigEntryAuthFailed` (`coordinator.py:47–48`) und startet den Reauth-Flow (`config_flow.py:132–164`, Test `tests/test_integration.py:135–157`); `CardDavError` wird zu `UpdateFailed` und HA behält die letzten Daten.

**Auswirkung:**

Verfügbarkeits-/UX-Risiko (Startverzögerung, lange Refreshs, doppelte Last) bei langsamen oder fehlerhaften Servern; keine direkte Vertraulichkeits- oder Integritätsauswirkung. Kein Backoff führt bei Dauerfehlern zu gleichmäßigen 6-Stunden-Versuchen (kein Retry-Sturm, aber auch keine Eskalation).

**Empfohlene Maßnahmen:**

- Gesamt-Deadline pro logischer Anfrage/Refresh zusätzlich zum Per-Hop-Timeout; ggf. separate `sock_connect`/`sock_read`-Timeouts.
- Fallback-Abfrage nur bei tatsächlichem Fehler oder fehlender `<address-data>` ausführen (nicht bei leerem, aber gültigem 207-Ergebnis) und ggf. per Konfiguration abwählbar.
- Optional: Adressbücher mit begrenzter Parallelität abfragen und Teilergebnisse zulassen.

### 2.7 Datenschutz und Protokollierung

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

Positiv sind die vorhandenen Maskierungen (`_masked_bday`, `carddav.py:158–163`; Tests `tests/test_carddav.py:242–265`). Dennoch bleiben Lücken:

- **Vollständige URLs in Logs:** `addressbook_url` wird bei Debug- und Warnmeldungen ausgegeben (`carddav.py:312–317`, `324–334`, `349–353`). Diese URLs stammen aus Serverantworten und können Query-Parameter oder Tokens enthalten. Zusätzlich baut `CardDavHttpError` die URL in die Fehlermeldung ein (`carddav.py:81–83`), die über `UpdateFailed` (`coordinator.py:49–50`) in HA-Logs landet und im Config Flow debuggt wird (`config_flow.py:75`). Auch `CardDavConnectionError(str(err))` (`carddav.py:243`) kann Host/URL aus aiohttp-Fehlern enthalten.
- **Unvollständige BDAY-Maskierung:** `_masked_bday` ersetzt ausschließlich Ziffern durch `9` (`re.sub(r"\d", "9", …)`) und kürzt auf 80 Zeichen. Buchstaben, Parameter und Freitext bleiben erhalten: Ein `BDAY:um 1980` wird zu `BDAY:um 9999` (wie im Test `tests/test_carddav.py:264` sichtbar), ein `BDAY:1980 Erika` würde `Erika` im Warn-Log zeigen. Auch Parameter vor dem Doppelpunkt (`match[1]`) bleiben ungefiltert.
- **Log-Volumen:** `dict(stats.unparsed)` wird vollständig ins Debug- und Warn-Log geschrieben (`carddav.py:324–341`); viele unterschiedliche Formate erzeugen lange Einträge.
- **Tracebacks:** `config_flow.py:78` und `152` loggen `_LOGGER.exception(...)` mit vollständigem Traceback (inkl. Fehlermeldungstext, potenziell mit URL).
- Keine vollständigen vCard-Inhalte, Namen oder Geburtstage werden geloggt; die Zählwerte in `ReportStats` sind inhaltsfrei (`carddav.py:148–155`). Das ist gut.

**Auswirkung:**

Personenbezogene Daten (Teile von `BDAY`-Freitext, ggf. Namen) und möglicherweise vertrauliche URL-Bestandteile können in HA-Logs (Datei/UI/Diagnostics) erscheinen. Zugriff auf Logs setzt i. d. R. Admin-/Systemzugriff voraus; Risiko daher niedrig, aber unnötig.

**Empfohlene Maßnahmen:**

- URLs nur ohne Query/Fragment/Userinfo loggen (z. B. `scheme://host/path`) oder durch eine ID/Anzeigenamen ersetzen; `CardDavHttpError` ohne Query-Parameter.
- `BDAY`-Diagnostik auf Formatklassifikation umstellen (z. B. „ISO-Datum“, „Freitext“, „unbekannt“) statt Text mit Ziffernmaskierung; keine Parameter ausgeben.
- Anzahl unterschiedlicher Formate im Log begrenzen.
- Fehlermeldungen auf bekannte, nicht sensible Bestandteile beschränken.

### 2.8 XML-Parsing ohne explizite DTD-/Entity-Härtung

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

Beide Parser nutzen `xml.etree.ElementTree` ohne Härtung:

```python
# carddav.py:11
import xml.etree.ElementTree as ET

# carddav.py:113-116 (parse_multistatus)
try:
    root = ET.fromstring(data)
except ET.ParseError as err:
    raise CardDavError(f"Invalid XML from server: {err}") from err

# carddav.py:171-174 (parse_report) – identisches Muster
```

`defusedxml` wird nicht verwendet (`manifest.json:10` hat keine Requirements), DOCTYPE/DTD werden nicht abgelehnt. Lokal mit Python 3.15 nachvollzogen:

- Interne Entities werden expandiert (`<!ENTITY x "EXPANDED">` → `EXPANDED`).
- Externe Entities (`<!ENTITY x SYSTEM "file:///etc/hostname">`) werden von ElementTree **nicht** aufgelöst; es entsteht `ParseError: undefined entity &x;` – ein XXE-Datei- oder SSRF-Angriff über diesen Pfad war im Standardverhalten von CPython nicht möglich.
- Die Tiefe/Amplifikation von Entity-Expansionen hängt von der mitgelieferten expat-Version ab; aktuelle CPython-Builds begrenzen die Expansion (in der lokalen Prüfung wurde eine 10-fache Kaskadierung ohne Fehler abgeschnitten). Ob die spätere HA-Laufzeit denselben Schutz bietet, ist eine **Annahme**, nicht im Repository garantiert.

ParseError-Meldungen enthalten nur Parser-Positionen, keinen XML-Inhalt; sie werden als `CardDavError` weitergegeben und im Coordinator zu `UpdateFailed` (`coordinator.py:49–50`).

**Auswirkung:**

DTD-/Entity-Verarbeitung ist für CardDAV-Antworten nicht erforderlich. Das verbleibende Risiko (Entity-Expansion/DoS, Verhalten je nach Parser-Version) ist gering, aber ohne explizite Härtung von der Laufzeitumgebung abhängig. Kombiniert mit fehlenden Größenlimits (Befund 4) bleibt ein Restrisiko.

**Empfohlene Maßnahmen:**

- DTDs/Entities explizit ablehnen (z. B. Vorprüfung auf `<!DOCTYPE`/`<!ENTITY` vor dem Parsen oder Einsatz von `defusedxml` bzw. eines gehärteten Parsers).
- Zusammen mit den Größenlimits aus Befund 4 umsetzen und per Test absichern.

### 2.9 Konfigurations- und Options-Validierung

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

- **URL-Validierung:** siehe Befund 2 (`config_flow.py:38` – schlichtes `str`). Es werden weder Schema noch Hostname noch Userinfo geprüft. Eine URL mit eingebetteter Userinfo (`https://user:pass@host`) landet zudem in `netloc` und damit in der `unique_id`:
  ```python
  # config_flow.py:84-88
  host = urlsplit(user_input[CONF_URL]).netloc
  await self.async_set_unique_id(
      f"{user_input[CONF_USERNAME].lower()}@{host}"
  )
  self._abort_if_unique_id_configured()
  ```
  `netloc` enthält Port und Userinfo und ist case-sensitiv; `Contacts.iCloud.com` und `contacts.icloud.com` ergeben unterschiedliche `unique_id`s (doppelte Einträge möglich, Annahme: HA vergleicht `unique_id` exakt). Umgekehrt ist eine abweichende Schreibweise des Benutzers ausgeschlossen (`.lower()`), was korrekt ist.
- **Passwortfeld:** `vol.Required(CONF_PASSWORD): str` (`config_flow.py:40`, ebenso `161`) nutzt keinen Passwort-Selector; im Fehlerfall werden die Eingaben als Suggested Values erneut vorbefüllt (`config_flow.py:97–99`). Annahme (Frontend nicht Teil dieses Repos): HA rendert das Feld als Klartext-Eingabe; empfohlen wäre `TextSelector(TextSelectorConfig(type=TextSelectorType.PASSWORD))`.
- **Fehlender Migrationspfad:** `VERSION = 1` (`config_flow.py:49`), aber `__init__.py` enthält keine `async_migrate_entry`. Zugriffe wie `entry.data[CONF_VERIFY_SSL]` (`__init__.py:27`) und `entry.data[CONF_ADDRESSBOOKS]` (`__init__.py:35`) schlagen bei älteren/unvollständigen Einträgen mit `KeyError` fehl.
- **Kein Reconfigure-/Options-Flow:** Es existieren nur `async_step_user`, `async_step_addressbooks`, `async_step_reauth`/`reauth_confirm`. Server-URL, `verify_ssl` oder Adressbuch-Auswahl lassen sich nachträglich nur durch Löschen und Neuanlegen des Eintrags ändern (zugehörige Übersetzungen fehlen entsprechend).
- **Adressbuch-Auswahl:** Die im Discovery-Schritt ermittelten URLs werden unverändert gespeichert (`config_flow.py:92`, `111`, `129`); eine erneute Discovery/Validierung beim Speichern findet nicht statt (siehe Befund 1/3).

**Auswirkung:**

Fehlkonfigurationen werden nicht abgefangen (schlechte UX, schwer diagnostizierbare Fehler), doppelte Einträge/Duplikate möglich, Passwort einem Schulterblick ausgesetzt, spätere Schemaänderungen ohne Migrationspfad erschwert. Keine direkte Sicherheitslücke.

**Empfohlene Maßnahmen:**

- URL-Schema-Validierung und Passwort-Selector; `hostname` normalisiert (lowercase, ohne Port/Userinfo) für die `unique_id` verwenden.
- `async_migrate_entry` ergänzen bzw. `.get(...)`-Zugriffe mit sinnvollen Defaults.
- Reconfigure- und/oder Options-Flow (mindestens für `verify_ssl` und Adressbuch-Auswahl) ergänzen.

### 2.10 Dokumentation vs. tatsächliches Verhalten (Entity-State, Mitternachtswechsel)

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

Das README behauptet:

> „…which birthday is "next" and the `on`/`off` state are calculated locally and roll over at midnight, independent of the polling and of server availability“ (`README.md:80–81`)

Tatsächlich wird die Property `event` zwar bei jedem Zugriff mit `dt_util.now().date()` neu berechnet (`calendar.py:46–56`), der Entity-State (`on`/`off` samt Attributen `message`, `start`, `end`) wird aber nur geschrieben, wenn HA die Entity aktualisiert – d. h. beim Coordinator-Update (alle 6 Stunden, `const.py:10`, `coordinator.py:36`) oder bei explizitem `homeassistant.update_entity`. Ein Mitternachts-Timer (`async_track_time_change` o. ä.) existiert nicht. Der Integrationstest belegt dies indirekt: Nach dem Zeitsprung wird die Entity explizit mit `async_update_entity` aktualisiert, um den neuen Zustand zu erhalten (`tests/test_integration.py:185–197`, Aufruf Zeile 194).

`calendar.get_events` wird dagegen bei jedem Aufruf neu berechnet (`calendar.py:58–75`) und ist damit tagesaktuell. Die Aussage ist also für Events korrekt, für State/Attribute irreführend; nach einem fehlgeschlagenen Refresh kann der Zustand deutlich länger als 6 Stunden veraltet bleiben.

Weitere Doku-Beobachtungen:

- „No extra Python dependencies; refresh every 6 hours“ (`README.md:26`) ist korrekt (`manifest.json:10`, `const.py:10`).
- Das README empfiehlt korrekt ein app-spezifisches Passwort (`README.md:52–55`).
- Das Troubleshooting verweist auf Logzeilen mit vollständiger Adressbuch-URL (`README.md:108–117`) – konsistent mit Befund 7.
- Es fehlt ein Abschnitt zu Datenschutz/Sicherheit (gelesene Daten, Speicherung der Zugangsdaten in HA-Config-Entries, Bedeutung von `verify_ssl`, HTTP-Verbot).

**Empfohlene Maßnahmen:**

- Entweder Code ergänzen (Mitternachts-Update per `async_track_time_change` + `async_write_ha_state`) oder README korrigieren (State wird spätestens beim nächsten Refresh aktualisiert).
- Sicherheits-/Datenschutzabschnitt im README ergänzen.

### 2.11 CI-Workflows, Abhängigkeiten und Supply Chain

**Einstufung: Mittel** – **Priorität: P2**

**Beschreibung und Codebelege:**

```yaml
# .github/workflows/tests.yaml:11-17
steps:
  - uses: actions/checkout@v5
  - uses: actions/setup-python@v6
    with:
      python-version: "3.13"
  - run: pip install -r requirements_test.txt
  - run: pytest

# .github/workflows/validate.yaml:15-18 und 24-25
- uses: actions/checkout@v5
- uses: hacs/action@main
...
- uses: actions/checkout@v5
- uses: home-assistant/actions/hassfest@master
```

- **Floating References:** `hacs/action@main` und `home-assistant/actions/hassfest@master` zeigen auf Branches, nicht auf Commit-SHAs; ein Upstream-Kompromiss oder eine unerwartete Änderung wirkt unmittelbar. Auch `actions/checkout@v5` und `actions/setup-python@v6` sind Tags (verschiebbar).
- **Keine `permissions:`-Blöcke:** Beide Workflows nutzen die Default-Rechte des `GITHUB_TOKEN`; empfohlen wäre `permissions: contents: read` (Annahme: Repo-Default ist nicht eingeschränkt; im Repo ist nichts Gegenteiliges konfiguriert).
- **Ungepinnte Testabhängigkeit:** `requirements_test.txt:1` enthält nur `pytest-homeassistant-custom-component` ohne Version/Hash → nicht reproduzierbare CI, neue Releases können Tests brechen oder Code ausführen; kein Lockfile.
- **Kein Lint/Typecheck/Coverage:** `pyproject.toml:1–4` konfiguriert nur pytest (`asyncio_mode`, `pythonpath`, `testpaths`); es gibt weder Ruff/mypy noch einen CI-Schritt dafür.
- **Kein automatisierter Dependency-Update-Mechanismus** (keine `dependabot.yml`/Renovate-Konfiguration im Repo).
- Positiv: Tests laufen auf Push/PR; HACS-/Hassfest-Validierung zusätzlich wöchentlich per Cron; Python 3.13 passend zu `hacs.json` (`homeassistant: 2024.11.0`).

**Auswirkung:**

Supply-Chain- und Reproduzierbarkeitsrisiko für CI und Repository (bei Schreibrechten des Tokens theoretisch Codeänderungen über kompromittierte Actions möglich – Annahme). Für Nutzer der Integration entsteht kein direkter Laufzeiteinfluss, da `manifest.json` keine Laufzeitabhängigkeiten deklariert.

**Empfohlene Maßnahmen:**

- Alle Actions auf Commit-SHAs pinnen (inkl. `hacs/action`, `hassfest`), `permissions: contents: read` setzen.
- Testabhängigkeit sinnvoll eingrenzen (Version passend zur Ziel-HA-Version, ggf. Constraints-Datei) und dokumentieren.
- Optional Ruff/mypy und Coverage-Schwelle in CI ergänzen; Dependabot für Actions/Pip aktivieren.

### 2.12 Testqualität und -abdeckung

**Einstufung: Mittel** – **Priorität: P1 (Regressionstests für Schutzmaßnahmen), sonst P2**

**Beschreibung und Codebelege:**

Positiv:

- Alle Netzwerkzugriffe sind gemockt: `FakeSession`/`FakeResponse` (`tests/test_carddav.py:81–112`), Integrationstests patchen `CardDavClient.fetch_birthdays`/`discover_addressbooks` (`tests/test_integration.py:29`, `56`, `65`, `106`). Es gibt keine echten Netzwerkzugriffe.
- Die reine Logik (`vcard.py`, `birthdays.py`) wird ohne HA-Abhängigkeit umfangreich getestet (`tests/test_vcard.py`, `tests/test_birthdays.py`), inklusive Schaltjahr (29.02. → 01.03.), Unfolding, Apple-Platzhalterjahr, ungültige Daten.
- Reauth, Setup-Retry, Konfigurationsflow und Kalender-Service sind als HA-Integrationstests vorhanden (`tests/test_integration.py`).

Probleme/Lücken:

- **Test zementiert unsicheres Verhalten:** `test_redirect_is_followed_with_credentials` (`tests/test_carddav.py:159–168`) erwartet, dass Basic-Auth an einen fremden Host geht. Bei der Härtung muss dieser Test umgekehrt werden (Ablehnung bzw. keine Credentials an fremde Hosts).
- **Keine Regressionstests für vorhandene/empfohlene Schutzgrenzen:** kein Test für `verify_ssl`-Weitergabe an `async_get_clientsession` (`__init__.py:27`, `config_flow.py:57`), für das Redirect-Limit/„Too many redirects“ (`carddav.py:221–244`), für 307/308, protokoll-relative `Location` oder fehlendes `Location`, für eine initiale `http://`-URL, für Größenlimits (Antwort, Kontakte, vCard), für die Ablehnung von DTDs sowie für Datumsrandfälle (`9999`, Zukunftsjahre, große `get_events`-Zeiträume, `1900-02-29`).
- **Verdeckte Doppelanfrage:** `test_fetch_birthdays_without_any_birthday_is_empty_not_an_error` (`tests/test_carddav.py:234–239`) prüft nicht, dass bei leerem 207-Ergebnis die Fallback-Abfrage zusätzlich läuft (`len(session.calls)` wird nicht geprüft).
- **Breite Ausnahmen:** `pytest.raises(Exception, match="Refusing redirect")` (`tests/test_carddav.py:175`) und `pytest.raises(Exception, match="Invalid XML")` (`269`) sollten auf `CardDavError` eingegrenzt werden.
- **Kein Test für den Mitternachtswechsel** (der Test bei `tests/test_integration.py:185–197` umgeht das Problem per `async_update_entity`), kein Test für `async_unload_entry` (`__init__.py:44–46`), kein Test für teilweisen Fehler bei mehreren Adressbüchern, kein Test für `unique_id`-Normalisierung.
- **Keine Abdeckungsmessung** (kein `pytest-cov`, keine Schwelle in `pyproject.toml`).

**Empfohlene Maßnahmen:**

- Negative Tests für jede neue Schutzmaßnahme (fremder Host bei Redirect und DAV-Hrefs, HTTP-URL, Zertifikatsoption, Größen-/Mengenlimits, DTD).
- Den bestehenden Redirect-Test in einen Ablehnungstest umwandeln und den iCloud-Mehrhost-Flow (`tests/test_carddav.py:119–130`) mit der neuen Allowlist weiter grün halten.
- `pytest.raises(CardDavError)` statt `Exception`; Coverage in CI messen.

### 2.13 Home-Assistant-/HACS-Qualität, Wartbarkeit und Dokumentation

**Einstufung: Niedrig** – **Priorität: P2**

**Beschreibung und Codebelege:**

- **`manifest.json`:** enthält `domain`, `name`, `codeowners`, `config_flow: true`, `documentation`, `integration_type: "service"`, `iot_class: "cloud_polling"`, `issue_tracker`, `requirements: []`, `version: "0.1.4"`. Es fehlt der optionale `loggers`-Eintrag (empfohlen für Custom-Integrationen); `iot_class: cloud_polling` passt zum iCloud-Fokus, während das README explizit lokale Server (Radicale, Nextcloud) bewirbt (`README.md:3–4`, `20–21`) – für diese wäre `local_polling` treffender (pro Integration ist nur ein Wert zulässig, daher Einordnungs-/Dokumentationsfrage). Die Dokumentations-URLs verwenden Kleinschreibung (`ha_carddav_bday_calendar`), bei GitHub unkritisch.
- **Versionsschutz:** `hacs.json:3` setzt `homeassistant: "2024.11.0"`, was HACS berücksichtigt. Bei manueller Installation (`README.md:43–46`) gibt es keinen Laufzeit-Check; der Code nutzt `entry.runtime_data` (`__init__.py:39`, `calendar.py:25`) und `type CardDavConfigEntry = ConfigEntry[BirthdayCoordinator]` (`__init__.py:22`), was neuere HA-Versionen voraussetzt (Annahme: ab 2024.6/2024.8; genaue Mindestversion ist im Repo nicht dokumentiert).
- **Entity:** `BirthdayCalendar` setzt `_attr_has_entity_name`, `_attr_translation_key`, `_attr_icon`, `unique_id = entry.entry_id` (`calendar.py:36–45`) – sauber. Es gibt kein `DeviceInfo`/Device-Registry-Eintrag; für eine reine Kalender-Entity ohne Gerätebezug vertretbar, aber eine Qualitätsverbesserung.
- **Übersetzungen:** `translations/de.json` und `en.json` decken alle im Code genutzten Schritte, Fehler (`cannot_connect`, `invalid_auth`, `no_addressbooks`, `no_addressbook_selected`, `unknown`), Abbrüche (`already_configured`, `reauth_successful`) und den Entity-Namen ab – vollständig für den aktuellen Funktionsumfang. Übersetzungen für nicht vorhandene Flows (Reconfigure/Options) fehlen zwangsläufig.
- **Brand-Assets:** `brand/icon.png` (256×256) und `brand/icon@2x.png` (512×512) entsprechen den üblichen HA-Anforderungen (per `file`-Prüfung verifiziert).
- **Lizenz:** MIT (`LICENSE`), im README verlinkt (`README.md:99–101`).
- **Wartbarkeit:** kleines, gut strukturiertes Gesamtbild (~850 Zeilen Integrationscode, ~660 Zeilen Tests); durchgängige Typannotationen, `from __future__ import annotations`, unveränderliche Dataclasses mit `slots`, klare Trennung von HA-freien Modulen (`vcard.py`, `birthdays.py`) und HA-Schicht; sinnvolle Docstrings. Der Hilfsname `_name_from_href` (`carddav.py:194–195`) ist etwas eigenwillig, aber funktional.
- **Dokumentation:** Das README beschreibt Installation, iCloud-App-Passwort (positiv), Refresh-Verhalten und Troubleshooting. Es fehlen Sicherheits-/Datenschutzhinweise und die Korrektur der Mitternachtsaussage (Befund 10).
- **Repository-Hygiene:** `.gitignore` schließt `__pycache__`, `.pytest_cache`, venvs und IDE-Dateien aus; es sind keine Zugangsdaten, Tokens oder `.storage`-Dumps im Repository enthalten (Dateiliste geprüft).

**Empfohlene Maßnahmen:**

- `loggers` im Manifest ergänzen, Mindest-HA-Version dokumentieren (und ggf. beim Setup prüfen), optional `DeviceInfo`.
- Sicherheits-/Datenschutzabschnitt im README; `iot_class`-Einordnung dokumentieren.
- Reconfigure-/Options-Flow ergänzen (siehe Befund 9).

## 3. Weitere geprüfte Bereiche

| Bereich | Ergebnis der statischen Prüfung |
|---|---|
| SQL-Injection | Kein Angriffsweg erkennbar; keine Datenbankzugriffe und keine SQL-Strings im Repository (Stichwortsuche über `custom_components/`) |
| Command Injection | Kein Ausführungspfad gefunden; kein `subprocess`, `os.system`, `eval`/`exec` (Stichwortsuche) |
| Remote Code Execution | Kein offensichtlicher Ansatzpunkt; keine dynamische Codeausführung, kein Laden externer Skripte |
| Unsichere Deserialisierung | Keine Mechanismen gefunden; kein `pickle`, kein `yaml.load`, kein `eval` (XML siehe Befund 8) |
| Dateizugriffe | Keine Dateizugriffe in der Integration (`open()`, Pfadoperationen nicht vorhanden); Persistenz erfolgt ausschließlich über HA-Config-Entries |
| XML-Verarbeitung | `xml.etree.ElementTree` ohne DTD-/Entity-Härtung (Befund 8); externe Entities werden im Standardverhalten nicht aufgelöst (lokal verifiziert); Größenlimits fehlen (Befund 4) |
| Authentifizierung | HTTP Basic Auth, preemptiv pro Request (`carddav.py:210`, `226`); Weitergabe an fremde Hosts (Befund 1); 401 → `ConfigEntryAuthFailed`/Reauth (positiv) |
| TLS | Standardmäßig `verify_ssl=True` (`config_flow.py:41`), abschaltbar; kein HTTPS-Zwang (Befund 2); HTTPS→HTTP-Redirect wird abgelehnt (`carddav.py:235–236`, positiv); TLS-Version/Cipher nicht explizit gesetzt (OpenSSL-/aiohttp-Defaults) |
| SSRF / URL-Vertrauen | Servergelieferte URLs ohne Host-/Scheme-/IP-Prüfung (Befunde 1 und 3) |
| Header-Injection | Header sind statisch (`Content-Type`, `Depth`, `carddav.py:220`); keine Nutzdaten in Headern gefunden |
| Log-Injection | Logging mit `%s`-Parametern (kein direkter Format-String-Bau), aber Serverinhalte/URLs können Zeilenumbrüche enthalten (Befund 7) |
| Kryptographie | Keine eigene Kryptografie; Basic Auth (Base64) ausschließlich über TLS sinnvoll (Befund 2) |
| Secrets im Repository | Keine Zugangsdaten/Tokens/Zertifikate im Repo; keine `.storage`-Dateien; `.gitignore` schließt übliche Artefakte aus |
| Rechte / Netzwerk | Ausschließlich ausgehende HTTP(S)-Anfragen; kein Listener, kein Socket, kein Dateisystemzugriff |
| Abhängigkeiten | Laufzeit: keine zusätzlichen Requirements (`manifest.json:10`); Test-/CI-Abhängigkeiten und GitHub Actions nicht reproduzierbar gepinnt (Befund 11) |
| Datenschutz | Gelesen werden Name, UID, Organisation und Geburtstag; Daten liegen im Speicher des Coordinators und werden als Kalender-Events exponiert; Logs siehe Befund 7; Zugangsdaten liegen wie bei HA üblich in den Config-Entry-Daten (Klartext-JSON unter `.storage`, HA-Verhalten) |
| Verfügbarkeit / DoS | Siehe Befunde 4 (Größe/Menge), 5 (Datumsrandfälle), 6 (Timeouts/Fallback) |
| Konfigurationsvalidierung | Siehe Befunde 2 (URL/TLS) und 9 (Options/Unique-ID/Passwortfeld) |
| CSRF / Web-Angriffe | Nicht anwendbar: keine Weboberfläche, keine HTTP-Endpunkte der Integration |
| Rechteausweitung / Privilegien | Keine erhöhten Rechte nötig; läuft im HA-Prozess; keine Nutzung von Shell/Systemdateien |

**Wichtig:** „Nicht gefunden“ bedeutet bei einem statischen Code-Review nicht, dass eine Schwachstelle mit absoluter Sicherheit ausgeschlossen ist. Es bedeutet lediglich, dass im geprüften Code kein offensichtlicher entsprechender Angriffsweg erkannt wurde.

## 4. Positive / bereits vorhandene Schutzmaßnahmen

- Zertifikatsprüfung standardmäßig aktiv (`config_flow.py:41`) und an die HA-Session durchgereicht (`__init__.py:27`, `config_flow.py:57`).
- HTTPS→HTTP-Redirects werden abgelehnt (`carddav.py:235–236`) und sind getestet (`tests/test_carddav.py:171–177`).
- Redirect-Anzahl begrenzt (`_MAX_REDIRECTS = 5`, `carddav.py:26`, `221`, `244`).
- Netzwerk-Timeout vorhanden (`_TIMEOUT = aiohttp.ClientTimeout(total=60)`, `carddav.py:25`, `230`).
- `allow_redirects=False` (`carddav.py:229`) verhindert implizites, unkontrolliertes Redirect-Handling durch aiohttp (die manuelle Schleife ist allerdings die Ursache von Befund 1).
- Rein lesender Zugriff: ausschließlich `PROPFIND` und `REPORT` (`carddav.py:248`, `309`); keine schreibenden DAV-Methoden.
- Bevorzugte Abfrage beschränkt sich auf `UID`, `FN`, `N`, `ORG`, `BDAY` (`carddav.py:40–54`) und vermeidet so Fotos im Normalfall.
- Deduplizierung nach UID in Parser (`carddav.py:176–186`) und Coordinator (`coordinator.py:46`).
- XML-Fehler und HTTP-401 werden in domänenspezifische Fehler übersetzt (`carddav.py:115–116`, `173–174`, `239–240`); 401 startet den Reauth-Flow (`coordinator.py:47–48`, `config_flow.py:132–164`), Netzwerkfehler führen zu HA-Setup-Retry (`tests/test_integration.py:160–166`).
- `parse_report` läuft im Executor (`carddav.py:321–323`) und blockiert den Event-Loop nicht.
- Diagnose-Maskierung von `BDAY`-Ziffern und Verzicht auf Kontaktnamen in Logmeldungen (`carddav.py:148–155`, `158–163`; Tests `tests/test_carddav.py:255–265`) – als Basis positiv, aber nicht vollständig (Befund 7).
- Keine zusätzlichen Laufzeitabhängigkeiten (`manifest.json:10`); keine Datenbank-, Shell- oder Dateizugriffe.
- Verbindliche Mindest-HA-Version für HACS (`hacs.json:3`); Config Flow mit `unique_id` gegen Doppel-Einrichtung (`config_flow.py:84–88`).
- Übersetzungen vollständig für DE/EN; Brand-Icons in korrekten Größen; MIT-Lizenz.
- Tests vollständig offline/mockt (`tests/test_carddav.py:81–112`, Patches in `tests/test_integration.py`); CI führt Tests sowie HACS-/Hassfest-Validierung aus (inkl. wöchentlichem Lauf).
- README empfiehlt ausdrücklich app-spezifische Passwörter für iCloud (`README.md:52–55`).

Diese Maßnahmen reduzieren einzelne Risiken, gleichen die Schwächen bei Hostvalidierung, TLS-Zwang und Ressourcenbegrenzung aber nicht aus.

## 5. Priorisierte Maßnahmen

| Priorität | Maßnahme | Ziel |
|---|---|---|
| **P0** | Zentrale URL-/Host-Validierung für Start-URL, Redirects, `current-user-principal`, `addressbook-home-set`, Addressbook-`href`s und gespeicherte Adressbuch-URLs (Befunde 1, 3) | Verhindert Weitergabe von Zugangsdaten an beliebige Hosts und SSRF gegen interne Ziele |
| **P0** | HTTPS erzwingen (Schema-Validierung im Config Flow und im Client), Zertifikatsprüfung nur restriktiv und transparent abschaltbar (Befund 2) | Schützt Zugangsdaten und Kontaktdaten während der Übertragung |
| **P1** | Streaming mit harter Größenobergrenze, Limits für Kontaktanzahl/vCard-Größe, Begrenzung des Fallback-Pfads, `parse_multistatus` aus dem Event-Loop (Befund 4) | Verhindert unverhältnismäßigen Speicher-/CPU-Verbrauch und Event-Loop-Blockaden |
| **P1** | Plausibilitätsprüfung des Geburtsjahres, O(1)-Berechnung in `next_occurrence`, Schalttagprüfung (Befund 5) | Verhindert Ausnahmen im Entity-State und unnötige Berechnungsschleifen |
| **P1** | Regressionstests für Host-Validierung, HTTPS-Zwang, `verify_ssl`, Redirect-Limit, Limits und Datumsrandfälle; unsicheren Redirect-Test umkehren (Befund 12) | Sichert die Schutzmaßnahmen gegen Regressionen ab |
| **P2** | Gesamt-Deadline pro logischer Anfrage/Refresh, Fallback nur bei echtem Fehler, ggf. Teilfehler zulassen (Befund 6) | Verbessert Verfügbarkeit und Vorhersagbarkeit bei langsamen/fehlerhaften Servern |
| **P2** | Logging bereinigen: URLs ohne Query/Userinfo, BDAY-Formatklassifikation statt Ziffernmaskierung, Log-Volumen begrenzen (Befund 7) | Reduziert Offenlegung personenbezogener/vertraulicher Daten |
| **P2** | DTD/Entities ablehnen bzw. gehärteten XML-Parser verwenden (Befund 8) | Schließt verbleibende Parser-abhängige Risiken |
| **P2** | Config Flow/Options: URL-Validierung, Passwort-Selector, `hostname`-basierte `unique_id`, `async_migrate_entry`/`.get`-Defaults, Reconfigure-/Options-Flow (Befund 9) | Bessere Robustheit, UX und Nachvollziehbarkeit der Konfiguration |
| **P2** | Mitternachts-Rollover im Code ergänzen oder README korrigieren; Sicherheits-/Datenschutzabschnitt ergänzen (Befund 10) | Dokumentation und Realität in Übereinstimmung bringen |
| **P2** | GitHub Actions auf SHAs pinnen, `permissions: contents: read`, Testabhängigkeiten eingrenzen, optional Lint/Typecheck/Coverage, Dependabot (Befund 11) | Reduziert Supply-Chain- und Reproduzierbarkeitsrisiken |
| **P2** | `loggers` im Manifest, Mindest-HA-Version dokumentieren/prüfen, optional `DeviceInfo`, `iot_class`-Einordnung dokumentieren (Befund 13) | Bessere HA-/HACS-Konformität und Diagnosefreundlichkeit |

### Anforderungen an die Hostvalidierung

Die Hostvalidierung muss zentral erfolgen und **alle** URLs abdecken, die die Integration verwendet (nicht nur HTTP-Redirects):

1. Die ursprünglich konfigurierte Server-URL (Schema `https`, gültiger Hostname, keine Userinfo; Normalisierung: Kleinschreibung, IDNA, kein Trailing-Dot).
2. Jedes Redirect-Ziel aus `Location` – absolut, relativ und protokoll-relativ (`//host/…`); Ports vergleichen.
3. `current-user-principal` aus PROPFIND-Antworten.
4. `addressbook-home-set` aus PROPFIND-Antworten.
5. Addressbook- und Collection-URLs aus `<d:href>` von `<d:response>`.
6. Bereits gespeicherte Adressbuch-URLs (`entry.data[CONF_ADDRESSBOOKS]`) – erneut bei jedem Refresh, als Defense-in-Depth gegen manipulierte/veraltete Einträge.
7. Jede weitere URL, die aus Serverantworten oder XML-Dokumenten abgeleitet oder per `urljoin` gebildet wird.

Konkrete Anforderungen:

- **Scheme:** ausschließlich `https`; `http`, `file`, `ftp` usw. werden abgelehnt. Die bisherige HTTPS→HTTP-Prüfung nur im Redirect-Zweig genügt nicht (XML-Hrefs umgehen sie).
- **Host-Allowlist:** Standardmäßig nur der konfigurierte Host. Für iCloud eine eng begrenzte, dokumentierte Allowlist der tatsächlich benötigten Apple-Hosts (im Test-/Praxisbeispiel `contacts.icloud.com` und Hosts nach dem Muster `pNN-contacts.icloud.com`; die Liste muss exakt definiert und getestet sein). Keine pauschale Freigabe beliebiger Subdomains oder fremder Hosts.
- **Zielbereiche:** Servergelieferte URLs auf Loopback-, Link-Local- und private IP-Bereiche ablehnen; eine Ausnahme gilt nur für den vom Nutzer explizit konfigurierten Host (lokale Radicale-/Nextcloud-Instanzen), nicht für aus Antworten übernommene Ziele.
- **Credentials:** Keine Weitergabe an nicht freigegebene Hosts; Verstoß führt zum Abbruch mit klarer, nicht-sensibler Fehlermeldung. Bei erforderlichem Serverwechsel diesen explizit und nachvollziehbar behandeln.
- **Tests:** Der Test „Redirect auf fremden Host“ muss die Ablehnung prüfen; ein Test muss belegen, dass `auth` nie an nicht erlaubte Hosts übergeben wird; der iCloud-Mehrhost-Flow (`tests/test_carddav.py:119–130`: Wechsel von `contacts.icloud.com` auf `p56-contacts.icloud.com`) muss mit der Allowlist weiter funktionieren.

## 6. Fazit und Einsatzempfehlung

Die Integration ist funktional kompakt, gut strukturiert und enthält mehrere sinnvolle Sicherheitsvorkehrungen (Standard-TLS-Prüfung, HTTPS-Downgrade-Schutz, Timeout, rein lesender Zugriff, eingeschränkte Eigenschaftsauswahl, Offline-Tests). Hinweise auf absichtlich schädliche Funktionen oder eine direkte Möglichkeit zur Übernahme von Home Assistant wurden nicht gefunden.

Für einen produktiven Einsatz sprechen dennoch gewichtige Mängel dagegen:

1. **Zugangsdaten-Weitergabe an beliebige Hosts** über Redirects und über aus DAV-Antworten übernommene URLs (inklusive dauerhafter Speicherung solcher URLs) – Befunde 1 und 3.
2. **Kein HTTPS-Zwang und abschaltbare Zertifikatsprüfung**, ohne Validierung der eingegebenen URL – Befund 2.
3. **Fehlende Ressourcenbegrenzungen** (Antwortgröße, Kontaktanzahl, vCard-Größe) und **Datumsrandfall `9999`** als Stabilitäts-/Verfügbarkeitsrisiken – Befunde 4 und 5.

**Empfehlung:** Die Integration in der untersuchten Form nicht uneingeschränkt produktiv einsetzen. Für den vorgesehenen Zweck – Geburtstage aus CardDAV-Kontakten (insbesondere iCloud) in Home Assistant verfügbar zu machen – ist ein gehärteter Fork bzw. eine gehärtete Weiterentwicklung sinnvoll. Die erforderlichen Änderungen sind überschaubar: zentrale URL-/Host-Validierung mit HTTPS-Zwang, Größen- und Mengenlimits, Datumsrobustheit sowie Regressionstests. Die vorhandene Geburtstagserkennung und Kalenderdarstellung können unverändert übernommen werden. Bis zur Härtung sollte mindestens ein app-spezifisches Passwort mit minimalen Rechten verwendet und `verify_ssl` nicht deaktiviert werden.

## 7. Grenzen dieser Analyse

- Diese Auswertung ist ein **statisches Code-Review** des Repositories (Commit `642864b`). Es wurde kein dynamischer Penetrationstest gegen eine laufende Home-Assistant-Installation, keinen realen CardDAV-Server und keine reale iCloud-Umgebung durchgeführt.
- Einzelne reine Python-Funktionen (`vcard.py`, `birthdays.py`) und das XML-Verhalten von `xml.etree.ElementTree` wurden lokal mit Python 3.15 nachvollzogen (z. B. `BDAY:9999-12-31` → `ValueError`, `1900-02-29` akzeptiert, externe Entities nicht aufgelöst). Die HA-Integrationstests (`tests/`) konnten in der Analyseumgebung **nicht ausgeführt** werden, da `homeassistant`/`pytest-homeassistant-custom-component` nicht installiert waren; ihre Aussagen beruhen auf Codelektüre.
- Annahmen, die nicht im Repository selbst belegt sind: HA-Verhalten von `async_get_clientsession` (Session-Caching, `verify_ssl`-Wirkung), aiohttp-Standardverhalten (automatische Dekomprimierung, Timeout-Semantik inkl. Body-Lesen), expat-Version und Entity-Amplifikationsschutz der späteren HA-Laufzeit, exakte HA-Mindestversion für `entry.runtime_data`/`ConfigEntry[...]`, Frontend-Darstellung des Passwortfelds sowie exakte HA-Vergleichslogik für `unique_id`.
- Die Ergebnisse belegen konkrete Schwächen im untersuchten Implementierungsverhalten, nicht aber eine erfolgreiche Ausnutzung in einer bestimmten Installation. Vor einem produktiven Rollout sollten die Änderungen durch gezielte automatisierte Tests und einen dynamischen Sicherheitstest validiert werden.
- Das Repository enthält keine Zugangsdaten; Aussagen über den Konfigurationsspeicher (`.storage/core.config_entries`) beziehen sich auf dokumentiertes HA-Standardverhalten und wurden nicht an einer laufenden Instanz geprüft.
- „Nicht gefunden“ in Abschnitt 3 ist keine Garantie für Abwesenheit von Schwachstellen, sondern das Ergebnis der statischen Prüfung des vorliegenden Codes.

## 8. Projektverweis und betrachtete Dateien

- **Repository:** https://github.com/max-t-d/HA_CardDAV_BDAY_Calendar
- **Geprüfter Stand:** Commit `642864b` (18. Dezember 2026); letzte Codeänderung: `07281ca`
- **Vorgängeranalyse (unverändert):** `doc/analysis_results.md`

### Betrachtete Dateien

| Datei | Umfang / Hinweis |
|---|---|
| `custom_components/carddav_bday_calendar/__init__.py` | 46 Zeilen; Setup/Unload, Session mit `verify_ssl`, Coordinator-Erzeugung |
| `custom_components/carddav_bday_calendar/carddav.py` | 354 Zeilen; CardDAV-Client, Discovery, Redirects, XML-Parsing, REPORT-Abfragen, Logging |
| `custom_components/carddav_bday_calendar/coordinator.py` | 54 Zeilen; Datenaktualisierung, Fehlerabbildung, Deduplizierung, Sortierung |
| `custom_components/carddav_bday_calendar/vcard.py` | 101 Zeilen; vCard-/BDAY-Parsing |
| `custom_components/carddav_bday_calendar/birthdays.py` | 49 Zeilen; Datumslogik (Vorkommen, Schaltjahr, Titel) |
| `custom_components/carddav_bday_calendar/calendar.py` | 75 Zeilen; CalendarEntity, `event`-Property, `async_get_events` |
| `custom_components/carddav_bday_calendar/config_flow.py` | 164 Zeilen; User-/Adressbuch-/Reauth-Flow, Schema |
| `custom_components/carddav_bday_calendar/const.py` | 10 Zeilen; Domain, Default-URL, Scan-Intervall |
| `custom_components/carddav_bday_calendar/manifest.json` | Manifest (Version 0.1.4, Requirements leer) |
| `custom_components/carddav_bday_calendar/translations/de.json` | Deutsche Übersetzungen |
| `custom_components/carddav_bday_calendar/translations/en.json` | Englische Übersetzungen |
| `custom_components/carddav_bday_calendar/brand/icon.png`, `icon@2x.png` | Brand-Assets (256×256, 512×512; per `file`-Prüfung) |
| `tests/conftest.py` | 11 Zeilen; HA-Test-Plugin, Custom-Integrationen aktiviert |
| `tests/test_carddav.py` | 270 Zeilen; FakeSession, Discovery, Redirects, Fehler, Report-Statistik |
| `tests/test_birthdays.py` | 58 Zeilen; Datumslogik |
| `tests/test_vcard.py` | 69 Zeilen; BDAY-/vCard-Parsing |
| `tests/test_integration.py` | 251 Zeilen; Config Flow, Reauth, Setup-Retry, Kalender-Entity/Service |
| `.github/workflows/tests.yaml` | Pytest-CI (Push/PR/Workflow-Dispatch) |
| `.github/workflows/validate.yaml` | HACS-/Hassfest-Validierung (inkl. wöchentlicher Cron) |
| `pyproject.toml` | Pytest-Konfiguration |
| `requirements_test.txt` | Ein ungepinnter Testabhängigkeits-Eintrag |
| `hacs.json` | HACS-Metadaten (Mindest-HA 2024.11.0) |
| `README.md` | Funktionsbeschreibung, Installation, Refresh-Verhalten, Troubleshooting |
| `.gitignore` | Übliche Python-/IDE-/venv-Ausschlüsse |
| `LICENSE` | MIT-Lizenz |
| `doc/analysis_results.md` | Bestehende Analyse (Ausgangspunkt; unverändert) |

## 9. Umsetzungsstatus (Nachtrag, Stand 18. Dezember 2026)

**Charakter dieses Abschnitts:** Die Abschnitte 1–8 sind ein historischer Snapshot und werden nicht nachgeführt. Dieser Abschnitt dokumentiert ausschließlich, welche der dort beschriebenen Befunde und Maßnahmen inzwischen umgesetzt sind.

**Bezug der Analyse:** Die Analyse wurde mit Commit `a2352f7` (18. Dezember 2026) in das Repository aufgenommen; inhaltlich bezieht sie sich auf den Codestand `642864b` (letzte Codeänderung `07281ca`). **Alle Befunde, Einstufungen und Zeilenangaben in den Abschnitten 1–8 beschreiben diesen Snapshot-Stand**; im aktuellen Code haben sich Zeilennummern und teils der Code selbst verschoben. Die im Folgenden genannten Zeilenangaben beziehen sich – sofern nicht anders vermerkt – auf den aktuellen Stand `5bc1940`.

**Seit dem Snapshot im Repository vorhandene Commits** (Reihenfolge = Historie nach `a2352f7`): `20ba1a8` (AGENTS.md), `7b0bc3e` (GitHub-Workflows gehärtet), `fe4b5f0` (doc/installations_7a0bf.md), `8ed4c29` (HTTPS erzwingen, `verify_ssl` defensiv), `de79b79` (URLs aus Translations entfernt, Manifest `categories`), `0d4b62c` (zentrale URL-/Host-Validierung inkl. Tests), `5bc1940` (weitere Regressionstests: Redirect-Limit, Fallback-Abfrage, Unload, Teilfehler, Username-Normalisierung). `20ba1a8` und `fe4b5f0` sind reine Prozess-/Dokumentations-Commits ohne Einfluss auf die Befunde.

**Prüfgrundlage:** Statische Prüfung von `carddav.py`, `config_flow.py`, `__init__.py`, `coordinator.py`, `calendar.py`, `vcard.py`, `birthdays.py`, `const.py`, `manifest.json`, `translations/`, `tests/`, `.github/`, `README.md`, `requirements_test.txt`, `pyproject.toml`, `hacs.json`. Die Tests wurden nicht ausgeführt (AGENTS.md); die Belegung erfolgt über Codelektüre und die GitHub-CI.

### 9.1 Status der Befunde (Nummerierung wie Abschnitt 1)

| Nr. | Befund (Kurzform) | Prio | Status | Beleg | Verbleibende Punkte |
|---|---|---|---|---|---|
| 1 | Zugangsdaten bei Redirects/DAV-URLs an beliebige Hosts | P0 | **Erledigt** | `0d4b62c`: zentrale Validierung `_normalize_host`/`_parse_url`/`_is_blocked_host`/`_UrlValidator`/`_validate_url` (`carddav.py:98–202`), Prüfung vor jedem Request (`carddav.py:361`), für jedes Redirect-Ziel (`carddav.py:380–382`), für XML-Hrefs inkl. `current-user-principal`/`addressbook-home-set` (`carddav.py:222–235`, `256–258`, `271–276`) und damit auch für gespeicherte Adressbuch-URLs; 303/305 und Redirects ohne `Location` werden abgelehnt (`carddav.py:374–387`). Tests: `tests/test_carddav.py:164–291` (fremder Host, protokoll-relativ, Port, Schema, `test_credentials_are_never_sent_to_non_approved_hosts`), `tests/test_carddav.py:442–503`; der frühere Test, der Credentials an `other.example` erwartete, ist umgekehrt. | – |
| 2 | Kein HTTPS-Zwang, TLS abschaltbar, URL ungeprüft | P0 | **Erledigt** | `8ed4c29`: Config Flow prüft Schema `https`, Hostname und eingebettete Credentials (`config_flow.py:49–81`, Aufruf `:109–111`); gleiche Regeln zur Laufzeit im Client (`carddav.py:117–136`); `verify_ssl` defensiv mit Default `True` (`__init__.py:28`, `config_flow.py:96`); Warnhinweise in UI und README (`translations/en.json:15`, `README.md:107–110`). Tests: `tests/test_integration.py:148–171` (7 ungültige URLs), `tests/test_integration.py:266–330` (`verify_ssl`-Default), `tests/test_carddav.py:176–240`. | `verify_ssl=False` bleibt als ausdrücklich als unsicher gekennzeichnete Ausnahme zulässig – entspricht der P0-Empfehlung „restriktiv und transparent abschaltbar“. |
| 3 | Servergelieferte URLs ohne Host-/Scheme-/IP-Prüfung (SSRF) | P0 | **Erledigt** | `0d4b62c`: Allowlist exakt konfigurierter Host+Port (`carddav.py:169–190`), enge iCloud-Ausnahme (`carddav.py:30–33`, `93–95`), Ablehnung von Loopback/Link-Local/privaten IPs für servergelieferte Ziele (`carddav.py:139–149`, `178–181`); gespeicherte Adressbuch-URLs werden bei jedem Refresh erneut validiert (`carddav.py:361`). Tests: `tests/test_carddav.py:342–439`, `:483–503`, `tests/test_integration.py:249`. | – (Die IP-Sperre ist Defense-in-Depth; fremde Hostnamen werden unabhängig von ihrer Auflösung abgelehnt.) |
| 4 | Keine Größen-/Mengenlimits, Fallback lädt volle vCards | P1 | **Offen** | Keine Umsetzung erkennbar: Antwort wird weiterhin vollständig gelesen (`await response.read()`, `carddav.py:390`), `_QUERY_ALL` unverändert (`carddav.py:64–70`), Schleife über alle `<c:address-data>` ohne Obergrenze (`carddav.py:314–326`), `parse_multistatus` läuft weiterhin im Event-Loop (`carddav.py:401` → `238`), Fallback auch bei leerem 207 (`carddav.py:494–497`); kein Streaming, keine Limits für Kontaktanzahl/vCard-Größe. | Vollständig offen (siehe Abschnitt 2.4). |
| 5 | Extreme Geburtsjahre (`9999`) → Ausnahmen/O(Jahre)-Schleifen | P1 | **Erledigt** | dieser Task/Commit: Jahres-Korridor 1..`today.year` mit injizierbarem Referenzdatum (`today`), unplausible Jahre/0000/1604/`X-APPLE-OMIT-YEAR` → „ohne Jahr“ und Schalttagprüfung gegen das reale Geburtsjahr (`vcard.py:13–19`, `42–82`, `85–111`); O(1)-`next_occurrence` über aktuelles/folgendes Jahr ohne Jahre > 9999 mit `None`-Rückgabe, Jahresgrenzen-Schutz in `occurrence_in_year`/`occurrences_between` (`birthdays.py:10–58`); `calendar.py` prüft `None` in `event` bereits (`calendar.py:55–57`), kappt das Event-Ende am `date.max` (`calendar.py:28–35`) und erhält nur gültige Daten aus `occurrences_between`. Tests: `tests/test_vcard.py:39–64`, `:94–104`; `tests/test_birthdays.py:39–72`; `tests/test_integration.py:414–456` (Randjahr-Kontakte 9998/9999, `get_events`-Ende 9999). | – |
| 6 | Timeout nur pro Hop, Fallback verdoppelt REPORTs, kein Partial-Success | P2 | **Offen** | `_TIMEOUT` gilt weiterhin pro Request (`carddav.py:26`, `371`), keine Gesamt-Deadline; Fallback auch bei leerem 207 (`carddav.py:494–497`, belegt durch `tests/test_carddav.py:547–569`); ein fehlerhaftes Adressbuch lässt den gesamten Refresh fehlschlagen (`coordinator.py:44–50`, Test `tests/test_integration.py:223`). | Vollständig offen. |
| 7 | Protokollierung: URLs, unvollständige `BDAY`-Maskierung, Log-Volumen | P2 | **Offen** | URLs werden weiterhin vollständig in Debug-/Warnmeldungen geschrieben (`carddav.py:464–505`), `CardDavHttpError` enthält die URL (`carddav.py:88–90`), `_masked_bday` ersetzt weiterhin nur Ziffern (`carddav.py:294–299`), `dict(stats.unparsed)` wird vollständig geloggt (`carddav.py:476–493`), `_LOGGER.exception` mit Traceback unverändert (`config_flow.py:121`, `195`). | Vollständig offen. |
| 8 | XML ohne DTD-/Entity-Härtung | P2 | **Offen** | Beide Parser nutzen weiterhin `ET.fromstring` ohne DOCTYPE-/ENTITY-Ablehnung (`carddav.py:247`, `308`); `defusedxml` nicht eingeführt (`manifest.json:11`: `"requirements": []`). | Vollständig offen. |
| 9 | Config Flow/Options: Passwortfeld, `unique_id`, kein Options-/Migrationspfad | P2 | **Teilweise** | Erledigt durch `8ed4c29`: URL-Validierung im Flow (`config_flow.py:64–81`), defensive `verify_ssl`-Zugriffe (`__init__.py:28`, `config_flow.py:96`). Offen: Passwortfeld weiterhin `str` ohne Passwort-Selector (`config_flow.py:43`, `204`), `unique_id` weiterhin aus `netloc` (`config_flow.py:127–131`), kein Reconfigure-/Options-Flow, keine `async_migrate_entry` (`VERSION = 1`, `config_flow.py:87`), direkter Zugriff `entry.data[CONF_ADDRESSBOOKS]` (`__init__.py:37`). | Passwort-Selector, `hostname`-basierte `unique_id`, Options-/Reconfigure-Flow, Migration bzw. `.get`-Defaults. |
| 10 | README: Mitternachtswechsel, Datenschutz | P2 | **Teilweise** | Ergänzt durch `8ed4c29`/`0d4b62c`: Sicherheits-/TLS-Hinweise im README (`README.md:98–110`). Unverändert: Aussage „roll over at midnight, independent of the polling“ (`README.md:80–81`); im Code kein `async_track_time_change`/`async_write_ha_state` (Suche über `custom_components/` ohne Treffer); ein eigener Datenschutzabschnitt (Speicherung der Zugangsdaten in Config Entries) fehlt weiterhin. | Mitternachts-Rollover im Code oder korrigierte README-Formulierung; Datenschutzabschnitt. |
| 11 | CI/Supply Chain | P2 | **Teilweise** | Erledigt durch `7b0bc3e`: alle Actions auf Commit-SHAs gepinnt inkl. `hacs/action` und `hassfest` (`.github/workflows/tests.yaml`, `.github/workflows/validate.yaml`), `permissions: contents: read`, Concurrency und Timeouts, nicht-blockierender `pip-audit`-Lauf, Dependabot für `github-actions` und `pip` (`.github/dependabot.yml`). Offen: `requirements_test.txt:1` weiterhin ohne Version/Hash, kein Lint-/Typecheck-/Coverage-Schritt in der CI (`pyproject.toml` unverändert), das Docker-Image von `hacs/action` bleibt ein beweglicher Tag (im Workflow-Kommentar dokumentiert). | Testabhängigkeit eingrenzen; optional Ruff/mypy/Coverage. |
| 12 | Testqualität und Regressionstests | P1/P2 | **Teilweise** | Erledigt: unsicherer Redirect-Test in einen Ablehnungstest umgewandelt (`tests/test_carddav.py:164–173`), `pytest.raises` auf domänenspezifische Fehler eingegrenzt, neue Tests für Redirect-Limit (`:331–339`), 303/305 und fehlendes `Location` (`:304–328`), private Ziele (`:342–391`), iCloud-Allowlist (`:407–439`), gespeicherte Adressbuch-URLs (`:483–503`, `tests/test_integration.py:249`), `verify_ssl`-Default (`tests/test_integration.py:266–330`), tatsächliche Fallback-Anfrage (`tests/test_carddav.py:560–569`), Unload, Teilfehler und Username-Normalisierung (`tests/test_integration.py:134–145`, `211`, `223`) – Commits `8ed4c29`, `0d4b62c`, `5bc1940`. Durch den vorherigen Task/Commit: Datumsrandfall-Tests (`tests/test_vcard.py:39–64`, `:94–104`, `tests/test_birthdays.py:39–72`, `tests/test_integration.py:414–456`). Durch diesen Task/Commit: Coverage-Messung in der CI (`pytest-cov` in `requirements_test.txt:2`, Konfiguration `pyproject.toml:6–11` mit `source`/`omit`/`show_missing`, Aufruf `pytest --cov --cov-report=term-missing` in `.github/workflows/tests.yaml:35–38`; bewusst keine `fail_under`-Schwelle, weil ohne lokalen Testlauf kein belastbarer Basiswert vorliegt); Tests für 307/308- und protokoll-relative Redirects auf demselben Host (`tests/test_carddav.py:603–640`), IPv4-gemappte IPv6- und Unspezifiziert-Ziele (`:643–661`), leere Discovery (`:664–672`), erster Fehler der konfigurierten URL (`:675–679`), ungültige Ports, malformed URL und ungültige Hostnamen (`:682–694`), präzisere `.well-known`-Assertion (`:161`), fehlende Adressbuchauswahl (`tests/test_integration.py:552–571`), Reauth-Fehlerpfade (`:574–596`) und `STATE_OFF` ohne Geburtstage (`:599–609`). Offen und abhängig: Tests für Größen-/Mengenlimits (setzt Befund 4 voraus), Tests für DTD-Ablehnung (setzt Befund 8 voraus), Test für den Mitternachtswechsel (README-Aussage `README.md:86–87` und Implementierung widersprechen sich; bewusst kein Test, der das festschreibt – abhängig von Befund 10). | Abhängige Restarbeiten: Limit-Tests nach Befund 4, DTD-Tests nach Befund 8, Mitternachtswechsel-Test nach Entscheidung zu Befund 10. |
| 13 | HA-/HACS-Qualität und Dokumentation | P2 | **Erledigt** | Erledigt durch `de79b79`/`8ed4c29`/`0d4b62c`: `categories` im Manifest (`manifest.json:4`), URLs aus den Übersetzungen entfernt (`translations/en.json:14`, `36`), Sicherheits-/TLS-Hinweise im README (`README.md:110–122`). Erledigt durch diesen Task/Commit: `loggers`-Eintrag `["custom_components.carddav_bday_calendar"]` (`manifest.json:11`; `iot_class: "cloud_polling"` unverändert `manifest.json:9`); Mindest-HA-Version `MIN_HA_VERSION = (2024, 11, 0)` (`const.py:11`), dokumentiert in `README.md:30–33` (HACS und manuelle Installation) und als abhängigkeitsfreier Laufzeit-Check im Setup (`__init__.py:31–37`, `:42–47`, `ConfigEntryError`; unbekannte Versionsschemata blockieren nicht), Tests `tests/test_integration.py:354–382` (alte Versionen abgelehnt, 2024.11.0/Prerelease/Dev akzeptiert); Konsistenzprüfung Manifest/`hacs.json`/`MIN_HA_VERSION` in `tests/test_manifest.py:18–28`; `DeviceInfo` als Service-Gerät mit `identifiers={(DOMAIN, entry.entry_id)}`, Name = Config-Entry-Titel, Manufacturer `CardDAV`, Model `Birthday Calendar` (`calendar.py:52–58`; Entity-Übergabe `calendar.py:27`), abgesichert inkl. Geräteentfernung beim Löschen des Eintrags (`tests/test_integration.py:225–242`); README um Mindestversion, `iot_class`-Einordnung und Geräteeintrag ergänzt (`README.md:30–33`, `:101–107`). Manifest-Version bleibt bewusst `0.1.4` (Versionssprung ist Release-Pflege; die vorangegangenen Härtungen haben die Version ebenfalls nicht angehoben). | Keine offenen Punkte aus Befund 13. |

### 9.2 Status der priorisierten Maßnahmen (Abschnitt 5)

| Prio | Maßnahme (Kurzform) | Status | Beleg / verbleibender Rest |
|---|---|---|---|
| **P0** | Zentrale URL-/Host-Validierung für Start-URL, Redirects, `current-user-principal`, `addressbook-home-set`, Adressbuch-`href`s und gespeicherte Adressbuch-URLs (Befunde 1, 3) | **Erledigt** | `0d4b62c`: `_UrlValidator`/`_validate_url` (`carddav.py:98–202`), angewandt an allen genannten Stellen (`carddav.py:361`, `380–382`, `256–258`, `271–276`); Tests `tests/test_carddav.py:164–503`, `tests/test_integration.py:249`. |
| **P0** | HTTPS erzwingen, Zertifikatsprüfung nur restriktiv/transparent abschaltbar (Befund 2) | **Erledigt** | `8ed4c29`: Flow-Validierung (`config_flow.py:49–81`), Laufzeitprüfung (`carddav.py:117–136`), `verify_ssl`-Default `True` (`__init__.py:28`, `config_flow.py:96`), Warnhinweise (`translations/en.json:15`, `README.md:107–110`); Tests `tests/test_integration.py:148–171`, `:266–330`, `tests/test_carddav.py:176–240`. |
| **P1** | Streaming mit Größenobergrenze, Kontakt-/vCard-Limits, Fallback-Begrenzung, `parse_multistatus` aus dem Event-Loop (Befund 4) | **Offen** | Keine Umsetzung; Belege siehe Befund 4 in Abschnitt 9.1. |
| **P1** | Geburtsjahr-Plausibilisierung, O(1)-`next_occurrence`, Schalttagprüfung (Befund 5) | **Erledigt** | dieser Task/Commit: Korridor/Schalttagprüfung (`vcard.py:42–82`), O(1)/Jahresgrenzen (`birthdays.py:10–58`); Tests `tests/test_vcard.py:39–64`, `:94–104`, `tests/test_birthdays.py:39–72`, `tests/test_integration.py:414–456`; Details in Abschnitt 9.1 (Befund 5). |
| **P1** | Regressionstests (Host-Validierung, HTTPS-Zwang, `verify_ssl`, Redirect-Limit, Limits, Datumsrandfälle), unsicheren Redirect-Test umkehren (Befund 12) | **Teilweise erledigt** | `8ed4c29`, `0d4b62c`, `5bc1940`: Host-/HTTPS-/`verify_ssl`-/Redirect-/Fallback-/Unload-/Teilfehler-Tests vorhanden, Redirect-Test umgekehrt (`tests/test_carddav.py:164–173`). Datumsrandfall-Tests durch den vorherigen Task/Commit ergänzt (`tests/test_vcard.py:39–64`, `:94–104`, `tests/test_birthdays.py:39–72`, `tests/test_integration.py:414–456`). Dieser Task/Commit: Coverage-Messung in der CI (`requirements_test.txt:2`, `pyproject.toml:6–11`, `.github/workflows/tests.yaml:35–38`) und weitere Regressionstests (`tests/test_carddav.py:603–694`, `tests/test_integration.py:552–609`). Offen und abhängig: Limit-Tests (setzt Befund 4 voraus), DTD-Tests (setzt Befund 8 voraus), Mitternachtswechsel-Test (Entscheidung zu Befund 10). |
| **P2** | Gesamt-Deadline, Fallback nur bei echtem Fehler, Teilfehler zulassen (Befund 6) | **Offen** | Keine Umsetzung; Belege siehe Befund 6 in Abschnitt 9.1. |
| **P2** | Logging bereinigen: URLs ohne Query/Userinfo, Formatklassifikation statt Ziffernmaskierung, Log-Volumen begrenzen (Befund 7) | **Offen** | Keine Umsetzung; Belege siehe Befund 7 in Abschnitt 9.1. |
| **P2** | DTD/Entities ablehnen bzw. gehärteten XML-Parser verwenden (Befund 8) | **Offen** | Keine Umsetzung; Belege siehe Befund 8 in Abschnitt 9.1. |
| **P2** | Config Flow/Options: URL-Validierung, Passwort-Selector, `hostname`-basierte `unique_id`, `async_migrate_entry`/`.get`-Defaults, Reconfigure-/Options-Flow (Befund 9) | **Teilweise erledigt** | Erledigt: URL-Validierung (`8ed4c29`, `config_flow.py:64–81`) und defensive `verify_ssl`-Zugriffe (`__init__.py:28`, `config_flow.py:96`). Offen: Passwort-Selector, `hostname`-basierte `unique_id`, Options-/Reconfigure-Flow, Migration bzw. `.get`-Defaults. |
| **P2** | Mitternachts-Rollover ergänzen oder README korrigieren; Sicherheits-/Datenschutzabschnitt ergänzen (Befund 10) | **Teilweise erledigt** | Sicherheits-/TLS-Hinweise ergänzt (`8ed4c29`/`0d4b62c`, `README.md:98–110`); Mitternachtsaussage unverändert (`README.md:80–81`), Datenschutzabschnitt offen. |
| **P2** | GitHub Actions auf SHAs pinnen, `permissions: contents: read`, Testabhängigkeiten eingrenzen, optional Lint/Typecheck/Coverage, Dependabot (Befund 11) | **Teilweise erledigt** | `7b0bc3e`: SHAs, `permissions`, Timeouts/Concurrency, `pip-audit` (nicht-blockierend), Dependabot. Offen: `requirements_test.txt:1` ungepinnt, kein Lint/Typecheck/Coverage, bewegliches `hacs/action`-Docker-Tag. |
| **P2** | `loggers` im Manifest, Mindest-HA-Version dokumentieren/prüfen, optional `DeviceInfo`, `iot_class`-Einordnung dokumentieren (Befund 13) | **Erledigt** | `de79b79`: Manifest `categories` (`manifest.json:4`), URLs aus den Übersetzungen entfernt. Dieser Task/Commit: `loggers` (`manifest.json:11`), Laufzeit-Versionscheck (`__init__.py:31–37`, `:42–47`, `const.py:11`) mit Tests (`tests/test_integration.py:354–382`), Manifest-/HACS-Konsistenztest (`tests/test_manifest.py:18–28`), `DeviceInfo` (`calendar.py:52–58`, Test `tests/test_integration.py:225–242`), README-Doku (`README.md:30–33`, `:101–107`). Details in Abschnitt 9.1 (Befund 13). |

### 9.3 Einordnung und offene Punkte

- **P0 vollständig umgesetzt und getestet:** Die beiden schwerwiegendsten Mängel des Snapshots – Weitergabe von Zugangsdaten an fremde Hosts/SSRF (Befunde 1 und 3) sowie fehlender HTTPS-Zwang/ungeprüfte Server-URL (Befund 2) – sind durch `8ed4c29` und `0d4b62c` behoben und mit negativen Tests abgesichert. Damit sind die drei im Fazit (Abschnitt 6) genannten Hauptpunkte zu zwei Dritteln entschärft.
- **P1 teilweise umgesetzt:** Datumsplausibilität (Befund 5) ist durch diesen Task/Commit umgesetzt (Jahres-Korridor/Schalttagprüfung in `vcard.py:13–19`, `42–82`; O(1)-`next_occurrence` und Jahresgrenzen in `birthdays.py:10–58`; Tests siehe 9.1). Die Größen-/Mengenlimits (Befund 4) sind unverändert offen. Die Einsatzempfehlung aus Abschnitt 6 ist daher weiterhin nur teilweise entschärft: Die Vertraulichkeitsmängel sind behoben und der Datumsrandfall `BDAY:9999-…` ist entschärft; die Verfügbarkeits-/Stabilitätsrisiken durch fehlende Speicher-/CPU-Begrenzungen (Befund 4) bestehen fort.
- **P1 Regressionstests teilweise erledigt:** Die umgesetzten Schutzmaßnahmen sind getestet; Datumsrandfälle sind durch den vorherigen Task/Commit abgedeckt (`tests/test_vcard.py:39–64`, `:94–104`, `tests/test_birthdays.py:39–72`, `tests/test_integration.py:414–456`). Durch diesen Task/Commit ist die Coverage-Messung in der CI aktiv (`pytest-cov` in `requirements_test.txt:2`, Konfiguration `pyproject.toml:6–11`, Aufruf `pytest --cov --cov-report=term-missing` in `.github/workflows/tests.yaml:35–38`): Der Term-Missing-Report mit den fehlenden Zeilen erscheint im CI-Log; auf eine `fail_under`-Schwelle wird bewusst verzichtet, weil in der Agent-Umgebung gemäß AGENTS.md keine Testläufe möglich sind und damit kein belastbarer Basiswert vorliegt (die Schwelle kann nach Vorliegen der ersten CI-Reporte nachgezogen werden). Zusätzlich geschlossen wurden die verbliebenen Lücken ohne Produktänderung: 307/308- und protokoll-relative Redirects auf demselben Host, IPv4-gemappte IPv6- und Unspezifiziert-Ziele, leere Discovery, erster Fehler der konfigurierten URL, ungültige Server-URLs, fehlende Adressbuchauswahl, Reauth-Fehlerpfade und `STATE_OFF` ohne Geburtstage (`tests/test_carddav.py:603–694`, `tests/test_integration.py:552–609`). Offen bleiben die Tests für Größen-/Mengenlimits (setzen Befund 4 voraus) und DTD-Ablehnung (setzt Befund 8 voraus); ein Mitternachtswechsel-Test wird bewusst nicht ergänzt, weil die README-Aussage (`README.md:86–87`) und die Implementierung (State wird nur beim Coordinator-Update geschrieben, Befund 10) einander widersprechen und der Test sonst falsches Verhalten festschreiben würde. Eine Task-ID wird hier bewusst nicht genannt.
- **Alle übrigen P2-Punkte** (Logging, DTD/Entities, Timeout/Fallback, Config-Flow-UX/`unique_id`, README-Mitternachtswechsel) sind offen bzw. nur teilweise umgesetzt; die Belege stehen in Abschnitt 9.1. Befund 13 (`loggers`, Mindest-HA-Version dokumentiert und im Setup geprüft, `DeviceInfo`, `iot_class`-Einordnung) ist durch diesen Task/Commit erledigt; die Manifest-Version bleibt bewusst `0.1.4` (Begründung in Abschnitt 9.1).
- **Nebenbefund aus der Testprüfung (nicht umgesetzt):** `BirthdayCalendar.async_get_events` erhöht ein lokales Enddatum ungleich Mitternacht um einen Tag (`calendar.py:80`); für ein Ende am `9999-12-31` (z. B. `9999-12-31 23:59:59`) kann das einen `OverflowError` auslösen. Außerdem normalisiert `CalendarEvent.__post_init__` in Home Assistant (geprüft in 2024.11.0) ein All-Day-Ereignis mit `start == end` auf `start + 1 Tag`, sodass die `date.max`-Kappung in `_all_day_event` (`calendar.py:32`) den Fall `occurrence == date.max` nicht absichert. Beides bleibt in diesem Task unverändert (kein Produktivcode); ein Test dazu würde aktuell fehlschlagen und wurde daher nicht ergänzt.
- **Prüfstatus:** Alle Aussagen dieses Abschnitts beruhen auf statischer Code-Prüfung. Die Tests konnten in der Agent-Umgebung gemäß AGENTS.md nicht ausgeführt werden; die Verifikation erfolgt über die GitHub-CI (`.github/workflows/tests.yaml`, `.github/workflows/validate.yaml`), deren Tests-Lauf den Coverage-Report mit ausgibt. Der erste Coverage-Basiswert und die Laufzeit der neuen Tests sind erst nach dem CI-Lauf bekannt.

