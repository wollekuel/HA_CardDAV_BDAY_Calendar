# Sicherheitsanalyse: HA CardDAV Birthday Calendar

**Untersuchtes Projekt:** [max-t-d/HA_CardDAV_BDAY_Calendar](https://github.com/max-t-d/HA_CardDAV_BDAY_Calendar)  
**Untersuchungsgegenstand:** öffentlich verfügbarer Quellcode der Home-Assistant-Integration  
**Bewertungsart:** statisches Code-Review  
**Stand der zugrunde liegenden Analyse:** 18. Dezember 2026

> **Gesamturteil:** Die Integration enthält einige sinnvolle Sicherheitsmaßnahmen, weist aber insbesondere bei der Validierung von CardDAV-Zieladressen und der Weitergabe von HTTP-Basic-Auth-Zugangsdaten eine relevante Schwachstelle auf. Zusätzlich fehlen wirksame Grenzen für die Größe eingehender Antworten. Ein uneingeschränkt gehärteter Produktiveinsatz lässt sich auf Basis des geprüften Codes daher nicht empfehlen.

## 1. Zusammenfassung der Befunde

| Nr. | Befund | Einstufung | Handlungsbedarf |
|---|---|---|---|
| 1 | Zugangsdaten können bei Redirects bzw. über vom Server gelieferte DAV-URLs an fremde Hosts gelangen | **Hoch** | Unbedingt beheben |
| 2 | HTTP ohne TLS ist möglich; Zertifikatsprüfung kann deaktiviert werden | **Hoch** | Beheben bzw. strikt begrenzen |
| 3 | HTTP-Antworten und XML werden ohne erkennbare Größenbegrenzung vollständig eingelesen | **Mittel** | Beheben |
| 4 | Protokollierung kann Teile potenziell personenbezogener Inhalte bzw. URL-Parameter offenlegen | **Niedrig** | Verbessern |

Die Einstufungen beschreiben das Risiko auf Grundlage des statisch untersuchten Codes. Sie sind keine Aussage darüber, dass ein Angriff auf eine konkrete Installation bereits stattgefunden hat.

## 2. Detaillierte Analyse

### 2.1 Zugangsdaten können an fremde Hosts weitergegeben werden

**Einstufung: Hoch**

In `carddav.py` wird HTTP-Basic-Auth mit Benutzername und Passwort eingerichtet:

```python
self._auth = aiohttp.BasicAuth(username, password)
```

Bei HTTP-Anfragen wird diese Authentifizierung übergeben. Die Redirect-Behandlung folgt anschließend dem vom Server gelieferten `Location`-Ziel:

```python
if response.status in (301, 302, 307, 308) and location:
    target = urljoin(url, location)
    if urlsplit(url).scheme == "https" and urlsplit(target).scheme != "https":
        raise CardDavError("Refusing redirect from https to http")
    url = target
    continue
```

Die vorhandene Prüfung verhindert zwar eine Herabstufung von HTTPS auf HTTP, kontrolliert aber nicht, ob der Zielhost weiterhin vertrauenswürdig ist. Da die Authentifizierung bei der nächsten Anfrage erneut übergeben wird, kann ein CardDAV-Server einen Redirect auf einen fremden HTTPS-Host veranlassen und dadurch die Zugangsdaten dorthin lenken.

Ein ähnliches Problem besteht bei URLs, die aus CardDAV-/WebDAV-Antworten übernommen werden, etwa bei `current-user-principal`, `addressbook-home-set` oder Addressbook-Ressourcen. Die Verwendung von `urljoin()` allein stellt keine Vertrauensprüfung für den resultierenden Host dar.

Die vorhandenen Tests scheinen dieses Verhalten ausdrücklich zu bestätigen: Ein Redirect auf einen anderen Host wird verfolgt und die Basic-Auth-Zugangsdaten werden bei der Folgeanfrage erneut mitgegeben. Das dürfte unter anderem der Unterstützung von iCloud mit wechselnden bzw. unterschiedlichen Subdomains dienen. Die Kompatibilitätsanforderung rechtfertigt jedoch keine pauschale Freigabe beliebiger Hosts.

**Mögliches Angriffsszenario:**

1. Home Assistant verbindet sich mit dem konfigurierten CardDAV-Server.
2. Der Server antwortet mit einem Redirect auf eine vom Angreifer kontrollierte HTTPS-Adresse.
3. Die Integration folgt dem Redirect.
4. Die Folgeanfrage enthält erneut Benutzername und Passwort.

Ein Angreifer müsste dazu Einfluss auf den CardDAV-Server, dessen Antworten oder den Netzwerkpfad haben. Es handelt sich nicht um einen nachgewiesenen unauthentifizierten Fernzugriff auf Home Assistant.

**Empfohlene Maßnahmen:**

- Eine zentrale URL-Validierung vor jeder Anfrage implementieren.
- Standardmäßig nur den konfigurierten CardDAV-Host akzeptieren.
- Für iCloud eine eng begrenzte, dokumentierte Host-Allowlist verwenden, die die tatsächlich benötigten Apple-Hosts abdeckt.
- Redirect-Ziele und sämtliche aus DAV-Antworten übernommenen URLs nach denselben Regeln prüfen.
- Zugangsdaten niemals an nicht freigegebene Hosts senden.
- Wenn ein Serverwechsel erforderlich ist, diesen explizit und nachvollziehbar behandeln, statt beliebige Hosts zu akzeptieren.

### 2.2 TLS ist nicht verpflichtend und die Zertifikatsprüfung ist abschaltbar

**Einstufung: Hoch**

Die Konfiguration enthält eine Option für die Zertifikatsprüfung mit aktiviertem Standardwert:

```python
vol.Optional(CONF_VERIFY_SSL, default=True): bool
```

Die Einstellung wird beim Erzeugen der Home-Assistant-HTTP-Session weitergereicht:

```python
session = async_get_clientsession(
    hass,
    verify_ssl=entry.data[CONF_VERIFY_SSL]
)
```

Damit ist die Zertifikatsprüfung standardmäßig eingeschaltet, kann aber durch die Konfiguration deaktiviert werden. Außerdem ist anhand des beschriebenen Prüfpfads keine konsequente Erzwingung von HTTPS erkennbar. Wird ein Server über HTTP angesprochen, können Basic-Auth-Zugangsdaten und Kontaktdaten unverschlüsselt übertragen werden.

Bei deaktivierter Zertifikatsprüfung kann ein Man-in-the-Middle-Angreifer die Verbindung unter geeigneten Netzwerkbedingungen leichter abfangen oder manipulieren.

**Empfohlene Maßnahmen:**

- HTTPS für CardDAV-Verbindungen verpflichtend machen.
- TLS-Zertifikate standardmäßig und grundsätzlich prüfen.
- Eine Ausnahme für selbstsignierte Zertifikate nur dann ermöglichen, wenn es einen konkreten Anwendungsfall gibt, und diese mit einem deutlichen Sicherheitshinweis versehen.
- Keine unsichere Konfiguration stillschweigend akzeptieren.

### 2.3 Keine ausreichende Begrenzung der HTTP-Antwortgröße

**Einstufung: Mittel**

In `carddav.py` wird die vollständige HTTP-Antwort eingelesen:

```python
return response.status, await response.read(), url
```

Danach wird die XML-Antwort geparst:

```python
root = ET.fromstring(data)
```

Eine explizite maximale Antwortgröße ist in dem geprüften Codepfad nicht erkennbar. Die Integration besitzt außerdem eine Fallback-Abfrage, bei der sämtliche Kontakte bzw. vCard-Daten angefordert werden können:

```python
_QUERY_ALL = """...
  <c:address-data/>
  <c:filter/>
</c:addressbook-query>"""
```

Bei großen Adressbüchern oder zusätzlichen Inhalten wie eingebetteten Kontaktfotos können dadurch umfangreiche Antworten entstehen. Ein Zeitlimit von 60 Sekunden begrenzt zwar die Dauer einer Anfrage, nicht aber die maximal eingelesene Datenmenge.

**Mögliche Folgen:**

- Erhöhter RAM-Verbrauch des Home-Assistant-Prozesses.
- Hohe CPU-Auslastung beim Einlesen und Parsen großer XML-Dokumente.
- Verzögerungen anderer Home-Assistant-Integrationen.
- Im Extremfall ein Absturz des Home-Assistant-Prozesses durch Ressourcenerschöpfung.

**Empfohlene Maßnahmen:**

- Antworten über Streaming einlesen und eine maximale Bytezahl erzwingen.
- Eine sinnvolle Obergrenze für die Anzahl der verarbeiteten Kontakte einführen.
- Wo möglich, nur benötigte vCard-Eigenschaften abrufen und große Kontaktfotos ausschließen.
- Große Adressbücher in kleinere Abfragen aufteilen.
- Größenlimits sowohl für normale als auch für Fallback-Abfragen durchsetzen.

### 2.4 Datenschutz und Protokollierung

**Einstufung: Niedrig**

Der Code enthält bereits Maßnahmen, um personenbezogene Daten in bestimmten Fehlermeldungen zu maskieren. Beispielsweise werden Ziffern in fehlerhaften Geburtstagswerten durch `9` ersetzt. Tests prüfen außerdem, dass Kontaktnamen in bestimmten Warnmeldungen nicht auftauchen.

Diese Maskierung ist jedoch nicht vollständig: Nichtnumerische Bestandteile eines fehlerhaften `BDAY`-Werts können weiterhin in Protokollen erscheinen. Außerdem können vollständig protokollierte Addressbook-URLs problematisch sein, wenn sie vertrauliche Query-Parameter, Tokens oder andere Geheimnisse enthalten.

**Empfohlene Maßnahmen:**

- Keine vollständigen URLs mit potenziell vertraulichen Parametern protokollieren.
- Zugangsdaten, Query-Parameter und URL-Fragmente vor dem Logging entfernen.
- Fehlerhafte Geburtstagswerte nicht vollständig ausgeben; stattdessen nur den Fehlertyp bzw. das erkannte Format protokollieren.
- Sicherstellen, dass keine vollständigen vCard-Inhalte oder Kontaktinformationen in Logs gelangen.

## 3. Weitere geprüfte Sicherheitsbereiche

| Bereich | Ergebnis der statischen Prüfung |
|---|---|
| SQL-Injection | Kein entsprechender Angriffsweg erkennbar; keine Datenbankabfragen im betrachteten Integrationspfad |
| Command Injection | Kein entsprechender Ausführungspfad gefunden |
| Remote Code Execution | Im geprüften Code kein offensichtlicher Ansatzpunkt gefunden |
| Unsichere Deserialisierung | Keine entsprechenden Mechanismen im geprüften Pfad erkannt |
| Dateizugriffe | Keine auffälligen Dateizugriffe festgestellt |
| XML-Verarbeitung | Nutzung von `xml.etree.ElementTree`; keine offensichtliche XXE-Verarbeitung im betrachteten Code erkannt |
| Authentifizierung | HTTP Basic Auth; die Weitergabe an fremde Hosts ist problematisch |
| TLS | Standardmäßig aktiv, aber abschaltbar; HTTPS ist nicht erkennbar verpflichtend |
| Abhängigkeiten | Keine zusätzlichen auffälligen Laufzeitabhängigkeiten im betrachteten Integrationsumfang festgestellt |

**Wichtig:** „Nicht gefunden“ bedeutet bei einem statischen Code-Review nicht, dass eine Schwachstelle mit absoluter Sicherheit ausgeschlossen ist. Es bedeutet lediglich, dass im geprüften Code kein offensichtlicher entsprechender Angriffsweg erkannt wurde.

## 4. Positive Sicherheitsmaßnahmen

Folgende bereits vorhandene Maßnahmen sind positiv zu bewerten:

- Die Zertifikatsprüfung ist standardmäßig aktiviert.
- HTTPS-zu-HTTP-Redirects werden abgelehnt.
- Die Anzahl der Redirects ist begrenzt (im geprüften Code auf fünf).
- Netzwerkzugriffe besitzen ein Timeout (im geprüften Code 60 Sekunden).
- Die Integration arbeitet lesend und verändert keine CardDAV-Kontakte.
- Die bevorzugte Abfrage beschränkt die angeforderten vCard-Eigenschaften auf die benötigten Informationen.
- Bestimmte personenbezogene Inhalte werden vor der Protokollierung maskiert.

Diese Maßnahmen reduzieren einzelne Risiken, gleichen die Schwächen bei Hostvalidierung und Ressourcenbegrenzung aber nicht aus.

## 5. Priorisierte Maßnahmen für einen gehärteten Fork

| Priorität | Maßnahme | Ziel |
|---|---|---|
| **P0** | Host-Allowlist bzw. Vertrauensmodell für Redirects und DAV-URLs implementieren | Verhindert die Weitergabe von Zugangsdaten an beliebige Hosts |
| **P0** | HTTPS erzwingen und Zertifikatsprüfung standardmäßig verbindlich aktivieren | Schützt Zugangsdaten und Kontaktdaten während der Übertragung |
| **P1** | Begrenzung der eingelesenen Antwortgröße implementieren | Verhindert unverhältnismäßigen Speicherverbrauch |
| **P1** | Anzahl der Kontakte und Größe einzelner vCards begrenzen | Reduziert Ressourcenrisiken beim Parsen |
| **P2** | Logging von URLs und fehlerhaften Kontaktdaten bereinigen | Reduziert das Risiko unbeabsichtigter Offenlegung personenbezogener Daten |
| **P2** | Tests für fremde Hosts, Redirect-Ketten, HTTP, ungültige Zertifikate und übergroße Antworten ergänzen | Sichert die Schutzmaßnahmen gegen Regressionen ab |

### Anforderungen an die Hostvalidierung

Die Hostvalidierung sollte nicht nur bei HTTP-Redirects stattfinden. Sie muss sämtliche URLs abdecken, die die Integration verwendet:

1. Die ursprünglich konfigurierte Server-URL.
2. Redirect-Ziele aus HTTP-Antworten.
3. `current-user-principal`.
4. `addressbook-home-set`.
5. Addressbook- und Collection-URLs.
6. Weitere URLs, die aus Serverantworten oder XML-Dokumenten abgeleitet werden.

Für iCloud sollte die Integration nur die konkret benötigte Apple-Domainstruktur freigeben. Eine pauschale Freigabe beliebiger Subdomains oder fremder Hosts wäre keine ausreichende Härtung.

## 6. Fazit und Einsatzempfehlung

Die Integration ist funktional relativ kompakt und enthält mehrere sinnvolle Sicherheitsvorkehrungen. Im geprüften Code finden sich keine offensichtlichen Hinweise auf absichtlich schädliche Funktionen oder eine direkte Möglichkeit zur Übernahme des Home Assistant.

Der Umgang mit Redirects und aus CardDAV-Antworten übernommenen URLs ist jedoch ein echter Sicherheitsmangel: Basic-Auth-Zugangsdaten können dadurch an einen fremden HTTPS-Host weitergegeben werden. Die fehlende Größenbegrenzung eingehender Daten ist ein zusätzlicher Stabilitäts- und Verfügbarkeitsmangel. Die Möglichkeit, HTTP oder eine deaktivierte Zertifikatsprüfung zu verwenden, verschärft das Risiko.

**Empfehlung:** Die Integration in der untersuchten Form nicht uneingeschränkt produktiv einsetzen. Für den vorgesehenen Zweck – Geburtstage aus iCloud-Kontakten in Home Assistant verfügbar zu machen – ist ein gehärteter Fork eine sinnvolle Option. Dabei sollte die iCloud-Kompatibilität erhalten bleiben, ohne beliebigen fremden Hosts zu vertrauen. Die vorhandene Geburtstagserkennung und Kalenderdarstellung müssen dafür voraussichtlich nicht neu entwickelt werden.

## 7. Grenzen dieser Analyse

Diese Auswertung ist ein statisches Code-Review der öffentlich verfügbaren Dateien und der im Rahmen der Analyse betrachteten Tests. Es wurde kein dynamischer Penetrationstest gegen eine laufende Home-Assistant-Installation, keinen realen CardDAV-Server und keine konkrete iCloud-Umgebung durchgeführt.

Die Ergebnisse belegen daher konkrete Schwächen im untersuchten Implementierungsverhalten, nicht aber eine erfolgreiche Ausnutzung in einer bestimmten Installation. Vor einem produktiven Rollout sollten die Änderungen zusätzlich durch gezielte automatisierte Tests und einen dynamischen Sicherheitstest validiert werden.

## 8. Projektverweis

- Repository: https://github.com/max-t-d/HA_CardDAV_BDAY_Calendar
- Für die Überprüfung sollten insbesondere `carddav.py`, `__init__.py`, die Konfigurationsdefinitionen sowie die zugehörigen Tests herangezogen werden.
